# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`esysunhome` is a Home Assistant custom integration (HACS) for ESY energy devices (inverters/batteries). It logs into the ESY cloud backend, polls device data, exposes it as HA sensors/select/switch entities, and ships a custom Lovelace card plus a sidebar panel for a daily power chart. There is no build system, test suite, or lint config in this repo — it's plain Python (targeting the Home Assistant runtime) and plain JS web components, deployed by copying `custom_components/esy_app` into a Home Assistant instance.

## Development / verification

There are no automated tests, linters, or CI configured. To verify changes:

- Python: `python -m py_compile custom_components/esy_app/*.py` catches syntax errors only — there's no HA environment here to actually run the integration.
- JS: `node --check custom_components/esy_app/www/*.js` for syntax; the widgets are vanilla `HTMLElement` custom elements with no bundler/transpile step, loaded directly by Home Assistant's frontend.
- Real verification requires a running Home Assistant instance with this repo (or a symlink) under `custom_components/esy_app`, restarting HA, and exercising the config flow / entities / panel manually. State this limitation explicitly if you can't do it.

## Architecture

**Backend flow (`__init__.py` → `coordinator.py` → `api.py`):**
- `api.py` (`EsyAppApiClient`) is the only thing that talks to the ESY cloud backend (`DEFAULT_BASE_URL` in `const.py`). It handles login (tries two login endpoints/payload shapes), bearer-token auth with automatic re-login on `HTTP 401`, and unwraps the backend's `{code, msg, data}` envelope. Response shapes from the backend are inconsistent (sometimes a list, sometimes `{records|list|rows|items: [...]}`, sometimes nested under `data`), so `_extract_list`/`_extract_pattern_records` defensively probe several keys — follow that pattern rather than assuming a fixed shape when touching new endpoints.
- `coordinator.py` (`EsyAppCoordinator`, a `DataUpdateCoordinator`) polls all configured devices every `DEFAULT_SCAN_INTERVAL` (60s), merging `get_device_data` (by SN) with `get_device_detail` and `get_mode_patterns` (by numeric `device_id`) into one dict per device. Polling can be paused via `polling_enabled` (driven by the `switch.py` entity) — `_async_update_data` short-circuits and returns cached data when paused instead of skipping the coordinator update.
- Operating-mode handling is two-layered: `MODE_LABELS_BY_CODE` is a static, known code→label table; `_build_mode_options` builds the *actual* per-device options dict from whatever `/api/lsypattern/page` returns for that device (falling back to the backend's own labels if a code isn't in the static table). `select.py`'s `FALLBACK_MODE_LABELS` is a last-resort duplicate of the same table used only if the coordinator has no data yet — keep these two tables in sync if mode codes change.
- One config entry = one ESY device (the config flow lets the user pick a single SN after login), but the coordinator/entity code is written to support multiple devices per entry (`coordinator.devices`/`coordinator.sns` are lists) — that's for potential future multi-device entries, not currently reachable through the config flow.

**Entities (`sensor.py`, `select.py`, `switch.py`):** all are `CoordinatorEntity` subclasses keyed by device SN, reading from `coordinator.data[sn]`. `sensor.py`'s `SENSOR_DESCRIPTIONS` maps a stable entity `key` to the raw `json_key` from the backend payload; `STATUS_VALUE_MAPS` and `STATE_VALUE_MAP` translate raw numeric/Chinese-string backend values into English display values. When adding a sensor, add both the `EsySensorEntityDescription` entry and, if the raw value isn't self-explanatory, an entry in `SENSOR_NAMES`/`strings.json`.

**Frontend (`__init__.py` websocket API → `www/*.js`):** `__init__.py` registers two HA websocket commands (`esy_app/devices`, `esy_app/power_data`) and serves `www/` as static files at `/esy_app_static/`. `esy-power-chart-card.js` is a standalone custom Lovelace card (`custom:esy-power-chart-card`) that can be added manually to any dashboard. `esy-power-panel.js` registers an automatic sidebar panel ("ESY Power") that wraps the same chart card with a device picker fed by the `esy_app/devices` websocket call — it's only registered if at least one config entry has `show_power_page` enabled (`_should_register_power_panel`). Both files are vanilla `HTMLElement` web components (Shadow DOM, no framework, no build step) — edit them directly, there's nothing to compile.

**Registration idempotency:** static path, websocket commands, and the panel are all guarded by flags in `hass.data[DOMAIN]` (`static_registered`, `websocket_registered`, `panel_registered`) since `async_setup_entry` runs once per config entry but these are process-global registrations.
