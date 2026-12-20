# 0004. Deploy the plugin by staging a folder and moving the link

Status: Accepted
Date: 2026-12-20

## Context

Homebridge on the device runs the plugin from an `npm link` to a clone of the old repo in `/home/debian/heating`, version 1.0.3. The system was live, so the deploy needed a fast way back. Heating control does not depend on the plugin.

## Decision

- Build on the Mac in a `node:14` container, because the device runs Node 14 and npm 6. `package-lock.json` stays at lockfileVersion 1 for npm 6.
- `deploy.sh` backs up `/var/lib/homebridge` and the redis values, copies the artifact to a new `/home/debian/hb-heating-plugin-<version>` and loads it as the `homebridge` user. It restarts nothing.
- `deploy/switch.sh` moves the link, restarts Homebridge and moves the link back by itself if Homebridge is not active after 60 seconds. It refuses to run with a boost active or a required unit stopped.
- `/home/debian/heating` is never modified. It is the rollback.
- Three links on the device name the same plugin. Homebridge loads the first, `homebridge-central-heating`, and skips the others. The scripts move that link.

## Consequences

- The first switch moved the wrong link and changed nothing, so the plan missed the duplicates. Check the Homebridge log for the loaded version after every switch.
- Rollback to 1.0.3 is `deploy/switch.sh <user> <host> rollback --confirm`.
- The two stale links stay until 1.3.1 has run for a few days.
- A thermostat showed no current temperature after any restart until its sensor reported, which 1.3.1 fixes with a read at startup.
