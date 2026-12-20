# 0001. Raise alarms through a HomeKit sensor

Status: Accepted
Date: 2026-12-20

## Context

A stale sensor, a temperature far outside its zone's range or a stopped controller went unnoticed until a room was cold. The user wants a notification on the phone wherever the phone is. An Apple TV already acts as the home hub.

## Decision

`hb-heating-plugin` shows the alarm as a Heating alarm contact sensor. It is open while the alarm is active. The Home app turns that into a notification through the Apple TV hub.

The plugin reads `heating/alarm/state` at startup and every 10 seconds. A `time` older than 60 seconds or one that does not parse counts as active. A missing key or invalid JSON reads clear with one warning. A redis read error keeps the last state.

## Consequences

- A notification service on the Synology NAS was raised and not chosen.
- If the alarm service or the plugin stops, the sensor goes quiet. The 60 second rule makes a stopped alarm service read active, but a stopped plugin cannot raise anything.
- `heating-web` shows the reasons. The notification itself says only "Heating alarm".
