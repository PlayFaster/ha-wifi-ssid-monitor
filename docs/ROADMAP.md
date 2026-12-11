<!-- Generated from task queues by .workbench/generate_roadmap.py. Do not edit by hand. -->
# Roadmap: ha-wifi-ssid-monitor

Forward view for `ha-wifi-ssid-monitor`, and the record of what has been decided against. The integration counts visible networks, separates known from unknown, and records signal, band and history for them. What remains is mostly one large item — per-network entities, in three phases — plus a few small filters over history that is already persisted.

Format document `roadmap_format.md` v1.2.0 used, with one deliberate carry-over: **nothing that was in the predecessor `FUTURE.md` has been dropped.** Where the format would have excluded something — the off-roadmap v2.0.0 deliveries, and one future option retired without ever being built — it is kept under **Done** in a clearly separated subsection rather than discarded, so this first conversion loses no record.

**Reviewed 2026-08-03** against the v2.0.0 source and the current entity set.

---

## To Be Done

### Appearance / disappearance events

Bus events fired when any network appears in scan or disappears after consecutive misses.

### get_networks should scan, not read the last scan

Service action get_networks triggers a fresh live scan rather than returning cached poll results.

### History browser action

Service action to query historical network sightings and first-seen/last-seen timestamps.

### Per-network entities

Dedicated presence and signal quality entities for tracked user-configured SSIDs.

### Prevent every band switch being off at once

Safety interlock preventing 2.4GHz and 5GHz band switches from both being turned off simultaneously.

### Visit-count threshold

Configurable number entity setting the observation count required before a new network is recorded.

## Maybe

### Case-insensitive known-SSID matching

Option for case-insensitive matching in known-network and denylist rules.

### Proximity alert hysteresis

Dual-threshold hysteresis to prevent rapid flapping of proximity alert binary sensors.

## Parked

### Channel crowding map

Histogram or sensor matrix mapping channel crowding and interference across bands.

**Reason:** : Reopens if a dedicated dashboard visualization card is developed.

## Declined

### Multi-interface aggregation

Aggregating scans from multiple physical WiFi adapters into one entry was declined as multi-instance covers it.

**Reason:** 2026-08-03: Multi-interface scan aggregation was declined because users with multiple WiFi adapters can install independent config entries per adapter.

### System Role attribute

Adding a System Role attribute was declined as legacy script baggage with no active user use case.

**Reason:** 2026-08-03: System Role attribute was declined as historical script residue that provides no concrete monitoring value in Home Assistant.
