# TODO

Work that spans more than one service. Each service keeps its own `TODO.md` for the rest.

## Open

- [ ] Review the week that began 2026-11-14 at 16:50, when the live controller restarted on `boiler-relay` v0.8.1 with the valve limiter. `heating-web` v0.13.0 was already running. Study is excluded because its sensor went offline. Every other zone has good data. Check these at the end of the week:
  - Calls under 5 minutes per zone should be about zero. The replay over the week before predicted about 21 calls in Study, 22 in Kitchen, 21 in Bedrooms and 19 in Common.
  - Each room still reaches its target. A zone below target for hours is the sign to roll back.
  - Peak overshoot after a heat-up with a steady target was 0.02 to 0.55 C before the limiter. It should be no worse.
  - Read the Trends curve on a few heat-ups and choose `pchip` or `linear` in `heating-web` `web/curve.js`.
- [ ] Roll back the limiter if rooms miss their targets. Remove the `valve_limits` block from `/var/lib/boiler_relay_v2/config/system_config.json` on the device, then restart `boiler_relay_v2` and `boiler_relay_v2_shadow`. The other way back is a clean clone of the `boiler-relay` `v0.6.0` tag deployed with `deploy.sh`.
- [ ] Decide whether the Study needs an off time above 13 minutes. Its end switch fell about 13 minutes after the close command in the three calls measured, and about 6 minutes on 2026-11-07. The `boiler-relay` `TODO.md` holds the same item.
- [ ] Report temperature faster on the hourly sensors. Bedrooms, Common and Kitchen send one reading about every 60 minutes, and the Study sends one every 6 to 12 minutes while it heats. A reading that arrives up to an hour late explains most of the 0.2 to 0.55 C overshoot, because the rooms rise 0.13 to 0.24 C per hour. Look up how to lower the reportable change on a Zigbee sensor through the Tasmota gateway before touching one, and check the battery cost.
- [ ] Choose between PID gains and a hysteresis loop for the hydronic zones once the faster reports are in. Hysteresis would need a lead term, closing at target minus the rise rate times the report delay. The shadow and the Compare page can run a candidate beside the live controller. The shadow now runs the same limiter as the live service, so Compare shows the effect of the gains alone.
- [ ] Look at the live integral cap. The live defaults are `kp 1, ki 0.01, kd 0.5, integral_cap 1.0`. After the 2026-11-14 restart cleared the controller's state, Bedrooms and Kitchen fell from a control value of 1.0 to 0.16 and 0.04. That suggests the integral held them open while the rooms were near target. The shadow profile is `kp 1, ki 0.001, kd 0, integral_cap 0.3`. The Study runs that profile in its own config block.
- [ ] Add a HomeKit service that shows the boost time remaining. Boost stays a Switch for now.
- [ ] Finish the boost device checks: a boost with the default length, with a saved zone length and with a saved default, a boost that times out, and a length change during a running boost. Check the Homebridge UI names the six Boost accessories, which still read "<name> Thermostat Boost" in the cache although the plugin sets the short name. The Home app uses the names the user set.
- [ ] Remove the two stale links to the old plugin clone on the device. `homebridge-plugin-name` still points at `/home/debian/heating`, and `homebridge-hydronic-heating` points there again. Homebridge loads the first of the three and skips the others, so only `homebridge-central-heating` matters. Keep them until 1.3.1 has run for a few days, because `/home/debian/heating` is the rollback.
- [ ] Answer the two open questions in the `heating-alarm` `TODO.md`: what `since` should read after a restart, and how a missing reading on a flagged zone should read.
- [ ] Check the Alarms page and the alarm notification on the phone. A flag on one zone with a lowest limit above its current temperature should raise "Heating alarm" in the Home app.
- [ ] Add `heating-alarm` and `heating-outside` to `docs/architecture.drawio` and its SVG. They do not show either yet. The user keeps that file.
- [ ] Build `heating-outside` and the outside line on the Trends page (ADR 0009). Settle the open questions in the ADR: the age at which the service switches from McTavish to Trudeau, the age at which Trends leaves a gap, whether Trends names the station, and which charts get the line. Check the ECCC licence version.

## Done

- [x] Show boost as an optional Boost switch accessory per zone, with the length set in the `heating-web` Boost page (ADRs 0006 and 0007). It is live on the device from 2026-12-20: `hb-heating-plugin` 1.5.0 and `heating-web` 0.15.0. Each zone's `boostSwitch` flag lives in the Homebridge config. The length for a boost is the zone's saved value, then the saved default, then the Homebridge `boostMinutes`, then 60.
- [x] Delete the `more_better_modular` branch on origin in `boiler-relay` and `mqtt-bridge` on 2026-12-20. Both were already contained in `develop`.
- [x] Add the alarm for a stale sensor, a temperature outside a per zone range and a stopped controller heartbeat. It went live on 2026-12-20:
  - `heating-alarm` is a new submodule and service. It reads redis and writes `heating/alarm/state`.
  - `heating-web` has an Alarms page that saves on change. It writes `alarm_settings.json` to the SD card, copies it to `heating/alarm/settings` and refuses to save while the card is not mounted.
  - `hb-heating-plugin` shows the state as a Heating alarm contact sensor. A state older than 60 seconds or an unparsable time reads active.
  - The defaults are a 2 hour stale limit, a 60 second heartbeat limit and no zone flagged.
- [x] Add a custom time window to the Trends page in `heating-web` and remove the Table view. The range chips still mean now minus the period.
- [x] Deploy `hb-heating-plugin` to the device on 2026-12-20, version 1.3.1 with the boost timer, the Heating alarm sensor and a startup read of the current temperature, humidity and battery level. Version 1.0.3 in `/home/debian/heating` is the rollback. The deploy script, the switch script and the pre-flight are in the plugin repo. Homebridge on the device loads `homebridge-central-heating`, one of three links to the same plugin name.
- [x] Replace the BackRoom end switch (`P8_27`), which stayed high after the output turned off. The new switch is verified.
- [x] Explain and clear the retained `Offline` on `tele/tasmota_E3738F/LWT` and `tele/zigbee_bridge/LWT`. The gateway publishes its `Online` and will messages without the retain flag, so an old retained `Offline` from an earlier setup was never overwritten. A restart of the gateway on 2026-11-14 showed `Offline` then `Online`, both non-retained. Both retained messages were cleared the same day. A reader that wants the gateway state must watch the live messages, because the topic holds nothing for a new subscriber.
- [x] Move live control from the legacy `boiler_relay` to `boiler_relay_v2` on 2026-11-08. The legacy unit is installed and disabled, and `boiler_relay_v2_shadow` runs beside `v2` and starts at boot.
- [x] Add a minimum valve on time of 5 minutes and off time of 13 minutes to the hydronic zones, in `boiler-relay` v0.8.1. A short demand accumulates and releases as one call. A restart or a power cut starts with both minimums satisfied, and an outage counts as time closed. It is live on the device from 2026-11-14.
- [x] Record each real temperature report in a `readings` table and draw the Trends curve from it, in `heating-web` v0.13.0. The device migrated the history on 2026-11-14.
- [x] Confirm the Stairwell relay from its own reports, send only on change and refresh every 60 seconds.
- [x] Verify every zone's end-switch pairing on the device. Common and Kitchen were swapped in the legacy config and are fixed in `v2`. Study, BackRoom and Bedrooms match. BackRoom's end switch was faulty and has been replaced.
- [x] Set the second Bedrooms end switch, `P8_17`, to gpio mode with the pull off. The legacy patch is on `GJMontreal/boiler-relay` `main` at `da30afc`, and the `v2` fix is in `boiler-relay` `54b6bda`.
- [x] Prove that the SD card and the journal mount at boot with the 30 second device timeout. The second reboot on 2026-11-07 mounted both in 12 seconds.
- [x] Replace the README diagram with a draw.io SVG. The source is `docs/architecture.drawio.svg`.
