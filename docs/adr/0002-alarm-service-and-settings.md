# 0002. A separate alarm service and settings saved by heating-web

Status: Accepted
Date: 2026-12-20

## Context

The alarm needs a process that watches redis, and limits the user can edit in the web interface. `heating-web` was read-only and deploys apart from `boiler-relay`. Settings must survive a device reset.

## Decision

- `heating-alarm` is a new submodule and service. It reads redis and writes only `heating/alarm/state`.
- `heating-web` gains one write route, `PUT /api/alarms`, and an Alarms page that saves on change.
- `heating-web` saves the settings to `alarm_settings.json` on the SD card in `/var/lib/heating_history/data` and copies them to `heating/alarm/settings`. A 30 second thread copies them again if redis loses the key. It refuses to save, with a 503, while the card is not mounted.
- Limits are per zone. A zone has an optional alarm flag and no range until set. Defaults: stale limit 2 hours, heartbeat limit 60 seconds. The heartbeat check always runs.
- Anyone on the LAN may change the settings.

## Consequences

- `heating-web` is no longer strictly read-only. A test fails if any other write route appears.
- The keys are in `docs/redis-contract.md`.
- Open: what `since` reads after a restart of `heating-alarm`, and how a missing reading on a flagged zone reads. Both are in the `heating-alarm` `TODO.md`.
