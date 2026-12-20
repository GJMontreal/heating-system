# 0006. Show boost as a separate accessory per zone

Status: Proposed
Date: 2026-12-20

## Context

Boost is a Switch service inside each thermostat accessory. The Home app groups it with the thermostat. Every zone has it, and its length comes from `boostMinutes` in the Homebridge config.

Reasons for a separate accessory, as the coordinator sees them. The user should correct any that miss the intent:

- A separate accessory has its own name, room, automations, scenes and Siri phrase. A service inside the thermostat shares the thermostat's.
- A zone that never needs boost gets no switch. With a service inside the thermostat, an optional boost means adding and removing a service on a cached accessory.
- The Home app can show a service as a separate tile, as far as the coordinator knows. That setting lives on the user's phone, and the plugin cannot set it.
- The boost length lives in the Homebridge config today. The web interface already holds the other settings the user edits.

## Decision

- Each zone has an optional Boost switch accessory beside its thermostat. The thermostat keeps no Boost service.
- Whether a zone has the switch is a flag per zone in the Homebridge config, next to `thermostats[]`. The web interface does not edit it.
- Each zone has its own boost length. The user edits it in the web interface, as with the alarm settings in 0002.
- The lengths have a settings file of their own on the SD card and a redis key of their own, apart from the alarm settings.
- A length change applies to the next boost. A boost already running keeps the length it started with.

## Consequences

- A new accessory needs its own UUID per zone. The thermostat UUIDs come from the zone `path` and stay as they are.
- Each thermostat in the Home app loses its boost control until the user adds the new switch to a room. Any automation that used the old control needs rebuilding.
- `heating-web` gets a second write route and a settings file for boost lengths. The plugin reads the lengths from redis when a boost starts. The new key goes in `docs/redis-contract.md` first.
- `boostMinutes` in the Homebridge config becomes unused or a fallback. See the open questions.
- The `<path>/boost` key and its payload do not change.
- The TODO item for a boost time remaining service depends on this record.

## Open questions

- Where does a zone's length come from when more than one place has a value? The user said `boostMinutes` stays per zone in the Homebridge config, with the top level value as the default, and that the web interface edits each zone's length. The coordinator proposes one order: the web setting, then the zone's `boostMinutes`, then the top level value. The coordinator also recommends dropping the per zone `boostMinutes` from the Homebridge config, so the web setting is the only per zone value and the top level value is the default.
