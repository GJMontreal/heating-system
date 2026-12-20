# 0007. Edit the default boost length in the web interface

Status: Proposed
Date: 2026-12-20

## Context

ADR 0006 made the web setting the only per zone boost length and left the default in the top level `boostMinutes` of the Homebridge config. The Boost page cannot show that default, because `heating-web` cannot read the plugin config. It cannot change it either. The user tested the page and expects to see the default and edit it there. Today the page says only that an empty field uses "the default from the Homebridge plugin config".

## Decision

Proposed:

- The default boost length is part of the boost settings. `heating/boost/settings` gains a top level `default_minutes`, an integer from 5 to 240, beside `zones`.
- The Boost page shows the default and edits it with save on change. A zone with an empty field shows the default as its effective length.
- The plugin resolves a length in this order: the zone's `minutes`, then `default_minutes`, then the top level `boostMinutes` of the Homebridge config, then 60.
- The top level `boostMinutes` stays in the Homebridge config as a fallback for a device that has never saved a default. It is not removed.

## Consequences

- `docs/redis-contract.md` changes first: the payload and the resolution order.
- `heating-web` changes its validation, its `GET` and `PUT /api/boost` payloads, its UI and its tests. `hb-heating-plugin` changes `BoostLength` and its tests.
- A `heating-web` that is older than the plugin writes no `default_minutes`, and the plugin falls through to its own value. A plugin older than `heating-web` ignores the extra field.
- This amends 0006 for the default only. The per zone rules in 0006 stand.

## Open questions

- Should the Homebridge `boostMinutes` stay as a fallback, as proposed, or be removed? Removing it changes nothing for a device that has saved a default, and breaks a config that still sets it.
- Is one default for all zones enough, or should each zone's empty field show something else?
