# Home Assistant Compatibility

What Home Assistant versions this integration supports and the status of any changing core APIs.

**Reviewed 2026-12-02.**

> [!IMPORTANT]
>
> The Supervisor scan uses `SUPERVISOR_TOKEN`, which Home Assistant 2026.12 deprecates with a repair; it stops working in 2027.6.0 (`HAC-022`, queued). The reauth and reconfigure steps reload the entry while an update listener is registered, which logs a deprecation warning (`HAC-001`); core withdrew the 2026.12 break for custom integrations. It has no device registry exposure: it uses a single-device architecture without sub-devices, requires no device registry lookups, and explicitly passes `config_entry` to its coordinator.

---

## Supported versions

| Type | Version / Status | Note |
| :-- | :-- | :-- |
| **Minimum** | **2025.2.0** | Declared in `README.md` |
| **Tested against** | **2026.10.4** | `pytest-homeassistant-custom-component` 0.13.375 (development container; last coverage report 2026-10-04, before the `pytest-homeassistant` harness) |
| **Enforced by** | `hacs.json` | `"homeassistant": "2025.2.0"` |
| **Functional floor** | `ConfigFlowResult`, typed entry handlers | Established in HA 2024.8 |
| **Python** | 3.13 or later | Required by Home Assistant 2025.2.0. Tests run on Python 3.14 |

---

## Deprecation & compatibility ledger

| API / Feature | Deprecated in | Removed in | Integration Exposure | Status |
| :-- | :-- | :-- | :-- | :-- |
| `DeviceInfo.via_device` identifier tuple (`HAC-012`) | 2026.8 | **2027.8** | None — single device | **Not Needed** |
| `async_get_device(identifiers=…)` (`HAC-012`) | 2026.8 | **2027.8** | None — no lookups | **Not Needed** |
| Implicit coordinator `config_entry` detection (`HAC-016`) | 2024.8 | **2026.8** | `DataUpdateCoordinator` | **Already Handled**: passed explicitly |
| `BaseTrackerEntity.battery_level` (`HAC-015`) | 2026.6 | **2027.7** | None — no tracker platform | **Not Needed** |
| `TrackerEntity.location_name` (`HAC-015`) | 2026.6 | **2027.7** | None — no tracker platform | **Not Needed** |
| `data_entry_flow.section` | N/A (added 2024.11) | N/A | None — flat config schema | **N/A** |
| `voluptuous` imports (`HAC-009`) | N/A (replaced by probatio in 2026.9) | None announced | Config flow and schemas | **Held**: works through Home Assistant's `install_as_voluptuous()` alias. Done when HA removes or announces removal of the alias, which needs a 2026.9.0 floor (`HAC-009`, triage 2026-11-04). |
| Flow and service schema types (probatio) (`HAC-010`) | 2026.10, type hints only | None announced | `voluptuous` imports in the config flow, services and schemas | **Already Handled**: runtime is unaffected, and a shared `pyproject.toml` override makes Mypy treat `voluptuous` as untyped. Mypy Strict passes (C-037). |
| Device-class enums in `const` modules (`HAC-011`) | 2026.10, type hints only | None announced | `BinarySensorDeviceClass` imported from the platform package | **Already Handled**: the package re-export still works, and a shared `pyproject.toml` override makes Mypy count it as an export. Mypy Strict passes (C-037). |
| Config entry update listener with `async_update_reload_and_abort` (`HAC-001`) | 2026.6 | None (2026.12 withdrawn for custom integrations) | Reauth and reconfigure steps (`config_flow.py`), listener in `__init__.py` | **Queued**: cross-project chore C-040 (reload once on reauth and reconfigure) |
| Entity re-added on entity ID change without `async_entity_id_changed` (`HAC-004`) | 2026.11 | **2027.11** | `number.py` lifecycle hook | **Not Needed**: no lifecycle hook in this integration depends on the entity ID, so in-place renaming, the default from 2027.11, is correct for it. Checked by reading the hooks and every use of the entity ID; not live-tested (`HAC-004`, triage 2026-11-04). |
| `PERCENTAGE` as a unit of measurement (`HAC-005`) | 2026.7 | Not announced | 2 sensors | **Held**: `PERCENTAGE` and `UnitOfRatio.PERCENTAGE` give the same `"%"` value, so nothing can break. Done when HA rejects `PERCENTAGE` units or the floor reaches 2026.7.0 (`HAC-005`, triage 2026-11-04). |
| Boolean return from config entry methods (`HAC-019`) | 2026.11, core integrations only | Not announced for custom integrations | `async_setup_entry` and `async_unload_entry` return booleans (`__init__.py:151` setup, `:154` unload) | **Held**: booleans work for custom integrations; forced by Home Assistant reporting them; floor none, a feature-detected shim covers it |
| `UpdateFailedUnreachable` for unreachable devices (`HAC-020`) | N/A (added 2026.12) | N/A | `UpdateFailed` on communication errors (`coordinator.py:533`) logs at error level once per outage, after the project's own warning or error | **Queued** 2026-12-03: feature-detected shim with the removal of the project's repeating error line, in `log_an_outage_once_in_every_project.md` (cross-project) |
| Supervisor API calls with `SUPERVISOR_TOKEN` (`HAC-022`) | 2026.12 | **2027.6** | `api.py` scan and network info calls to `http://supervisor` with the token | **Queued** 2026-12-05: move to core's `get_supervisor_client`, in `call_the_supervisor_through_core_not_with_the_token.md` |

---

## Upcoming milestones

- **Home Assistant 2027.6:** calls to the Supervisor API with `SUPERVISOR_TOKEN` stop working; from 2026.12 they raise the repair "Deprecated use of the Supervisor API token" (`HAC-022`). The scan moves to core's Supervisor client before then.
- **Home Assistant 2027.12:** dict-style access to a `DeviceInfo` or `ChildDeviceInfo` stops working; it logs a warning from 2026.12 (`HAC-002`). A plain dict returned as `device_info` is not affected.
- **No device-registry actions:** Because WiFi SSID Monitor binds all entities to a single host device without sub-devices, future Home Assistant core device-registry scoping changes (2026.8+ / 2027.8) do not require changes or compatibility shims.
- **Home Assistant 2026.10:** core types flow and service schemas as probatio and moves the device-class enums to `const` modules. This affects type checking only. The two Mypy overrides in the shared `pyproject.toml` are removed when the integration imports probatio directly or the floor passes the move.

---

## Version Control

| Version | Date | Author | Description |
| :-- | :-- | :-- | :-- |
| **v1.0.0** | 2026-08-21 | Antigravity | Initial creation addressing chore C-001. |
| **v1.1.0** | 2026-08-21 | Antigravity | Streamlined to standard lean project compatibility format (Option A). |
| **v1.2.0** | 2026-09-23 | Claude | Compatibility audit: tested-against updated to 2026.9.3; `voluptuous` → probatio row added. |
| **v1.2.1** | 2026-09-23 | Claude | Added Python row to supported versions; recorded the planned 2025.2.0 minimum for the next release. |
| **v1.3.0** | 2026-09-23 | Claude | Minimum raised from 2024.8.0 to 2025.2.0 (Python 3.13); planned-floor milestone removed. |
| **v1.4.0** | 2026-09-30 | Claude | Compatibility audit: tested-against updated to 2026.9.4 (`pytest-homeassistant-custom-component` 0.13.367); rows for probatio-typed schemas and `const`-module device classes; 2026.10 milestone. |
| **v1.5.0** | 2026-10-28 | Claude | Retroactive compatibility audit: tested-against 2026.10.2 (0.13.373); ledger rows cite `ha_compat_findings_register.md` IDs; rows added for this integration's new exposures; callout and milestones name the 2026.12 break. |
| **v1.5.1** | 2026-11-01 | Claude | Compatibility audit: tested-against 2026.10.4 (`pytest-homeassistant-custom-component` 0.13.375). |
| **v1.6.0** | 2026-11-04 | Claude | Compatibility audit: `HAC-001` no longer breaks in 2026.12 for custom integrations (core #189565); callout, ledger row and 2026.12 milestone restated. |
| **v1.6.1** | 2026-11-15 | Claude | Compatibility audit: ledger row for `HAC-019`. |
| **v1.6.2** | 2026-11-15 | Claude | `HAC-019` Status cell set to Held by triage. |
| **v1.6.3** | 2026-12-02 | Claude | Compatibility audit: `HAC-002` deprecated 2026.12, removal 2027.12; ledger row for `HAC-020`; tested-against note dated. |
| **v1.6.4** | 2026-12-02 | Claude | `HAC-020` Status cell set to Held by triage; exposure cell corrected to once per outage. |
| **v1.6.5** | 2026-12-03 | Claude | `HAC-020` Status cell Held to Queued: shim adopted with the cross-project logging item by owner decision. |
| **v1.6.6** | 2026-12-05 | Claude | Triage: `HAC-022` ledger row, callout and 2027.6 milestone (Supervisor token calls); Status Queued. |
