# 0006. Show boost as a separate accessory per zone

Status: Proposed
Date: 2026-12-20

## Context

Boost is a Switch service inside each thermostat accessory. The Home app shows a thermostat with an integrated boost control. The user expected a separate boost switch and a separate thermostat for each zone.

## Decision

Not decided. The proposal is that each zone gets its own Boost switch accessory beside its thermostat.

## Consequences

- A new accessory needs its own UUID per zone. The thermostat UUIDs come from the zone `path` and stay as they are.
- The integrated Boost service leaves the thermostat accessory, so each thermostat in the Home app loses its boost control until the user adds the new switch to a room.
- The change lands in `hb-heating-plugin` only. The `<path>/boost` key and its payload do not change.
- The TODO item for a boost time remaining service depends on this choice.

## Open questions

- What is the reason for the change: the Home app layout, automations, Siri, or something else?
- Is a separate switch per zone what is wanted, or one boost control for the house?
- Should the new switch keep the timeout that ends a boost after `boostMinutes`?
