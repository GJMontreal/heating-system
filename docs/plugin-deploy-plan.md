# Plan: deploy hb-heating-plugin 1.3.0 to the device

Status: draft, nothing has been changed on the device. Every step below needs the user's go-ahead.

## What runs today

- Homebridge 1.1.7 with config-ui-x 4.36.0, started by the `homebridge` systemd unit as user `homebridge`, working directory `/var/lib/homebridge`. Node is 14.15.4 and npm is 6.14.10.
- The plugin is an `npm link`: `/usr/lib/node_modules/homebridge-hydronic-heating` points at `/home/debian/heating`. That folder is a clone of `GJMontreal/heating` at `189b90d`, version 1.0.3, built in January 2022. `hb-heating-plugin` has the same history, so `189b90d` is an ancestor of `develop`.
- One platform, `HydronicHeating`, with 6 thermostats. A thermostat's accessory UUID comes from its `path`. 1.3.0 generates it the same way, so the cached accessories stay.
- All boost keys are `false` with no expiry.
- The Homebridge UI makes an instance backup of the config, `persist` and `accessories` every night at 01:15.
- Heating control does not depend on the plugin. `boiler_relay_v2` reads the redis keys. While Homebridge is down the last targets stay in force.

## What 1.3.0 changes

- A boost ends after `boostMinutes`, 60 by default.
- A new Heating alarm contact sensor appears, and it reads active when `heating/alarm/state` says so or goes more than 60 seconds old.
- `redis` is a runtime dependency. The uncommitted `package.json` change does this, and the plugin cannot start without it.
- The plugin writes `heating/versions/hb-heating-plugin`.

## Risks

| Risk | Mitigation |
| --- | --- |
| Code written for Node 24 fails on Node 14 | Build and smoke test in a `node:14` container. Run the compiled plugin inside Homebridge 1.1.7 in a container with a local redis before touching the device. |
| A new lockfile that npm 6 on the device cannot read | Build the artifact in the container with npm 6 and ship `node_modules`. Run no `npm install` on the device. |
| Thermostats lose their rooms or automations in the Home app | UUIDs are unchanged. Back up `accessories` and `persist` first, and compare the six thermostats before and after. |
| Homebridge fails to start | The old folder stays untouched, and the rollback is one symlink and one restart. |
| A boost ends earlier than the user expects | All boosts are off now. Test one boost after the switch. |

## Steps

### 0. Prepare, no device change

1. The user decides what to do with the uncommitted `package.json` and `package-lock.json` changes. The `redis` move is needed. The 1,499-line lockfile rewrite needs a look.
2. Bump the version to 1.3.0 and commit. Push and tag `v1.3.0` only with the user's approval.
3. Build in `node:14`: `npm ci`, `npm run build`, `npm prune --production`. Pack `dist`, `node_modules`, `package.json` and `config.schema.json`.
4. Run the artifact in a container with Homebridge 1.1.7, a local redis and one test thermostat. Check that it starts, registers the thermostat and the alarm sensor, and that setting `heating/alarm/state` to active opens the sensor.

### 1. Stage on the device, no restart

1. Take a backup before anything else: `tar` of `/var/lib/homebridge` without `homebridge.log`, kept in `/home/debian/backups` and copied to the Mac.
2. Save `redis-cli --scan` and the `/home/sensors/*` target, mode and boost values to a file.
3. Copy the artifact to a new folder, `/home/debian/hb-heating-plugin-1.3.0`. The folder `/home/debian/heating` stays as it is.
4. As the `homebridge` user, run `node -e "require('/home/debian/hb-heating-plugin-1.3.0/dist')"` on the device's Node 14.

### 2. Switch, about 2 minutes

Preconditions: no boost is active, `boiler_relay_v2` and `heating_alarm` are active, and the user is holding the phone with the Home app open.

```
sudo ln -sfn /home/debian/hb-heating-plugin-1.3.0 /usr/lib/node_modules/homebridge-hydronic-heating
sudo systemctl restart homebridge
```

Watch `/var/lib/homebridge/homebridge.log` for the restart. A start takes up to a minute on this board, and the Home app shows "No Response" until then.

### 3. Verify, about 15 minutes

- Homebridge stays active and the log has no stack traces or repeating errors.
- The Home app shows the same six thermostats with the same names and rooms, and their targets and modes match the redis values saved in step 1.2.
- `heating/versions/hb-heating-plugin` reads 1.3.0, and `/api/versions` shows it.
- A new Heating alarm sensor appears.
- Test the alarm: flag one zone on the Alarms page with a lowest limit above its current temperature. The notification should arrive on the phone. Clear the flag.
- Test a boost on one zone, then end it. The valve opens and closes.
- `heating/active/heartbeat` and the zone `control_value` keys keep updating.

### 4. Roll back

Triggers: Homebridge restarts more than twice, a thermostat is missing or wrong after 5 minutes, errors repeat in the log, or anything touches `boiler_relay_v2`.

```
sudo ln -sfn /home/debian/heating /usr/lib/node_modules/homebridge-hydronic-heating
sudo systemctl restart homebridge
```

If the Home app still looks wrong after that, stop Homebridge and restore `accessories` and `persist` from the step 1.1 backup, then start it. The Heating alarm accessory stays cached after a rollback. Remove it in the Homebridge UI.

## Open questions

- What are the uncommitted `package.json` and `package-lock.json` changes meant to be, beyond moving `redis`?
- Is 1.3.0 the version you want?
- When do you want the switch to happen, and is the Apple TV hub reachable from the phone while you test?
- Should I write a `deploy.sh` for the plugin afterwards, so the next deploy follows these steps?
