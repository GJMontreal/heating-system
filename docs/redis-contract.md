# Redis contract

Redis is the interface between `mqtt-bridge`, `boiler-relay`, `hb-heating-plugin`, `heating-web`, `heating-alarm` and `heating-outside`. A key name or payload shape change in one repo needs the matching change in the others.

## Prefix

Every key starts with a sensor path such as `/home/sensors/kitchen`. Three settings must name the same path:

- `<name>` in `mqtt-bridge`, the gateway device `Name`, or the device id such as `0xE1AC` when it has none.
- `sensor_path` of the zone in `boiler-relay/config/system_config.json`.
- `path` of the device in the `hb-heating-plugin` platform config.

The status keys in the second table do not start with a sensor path. They start with `heating/<mode>/`.

## Keys

`SET+PUB` means the writer calls `SET` and then `PUBLISH` on the same key with the same payload. A `PUB` subscriber sees changes. A `GET` reader sees the last value.

| Key suffix | Payload | Writer | Delivery | Readers |
| --- | --- | --- | --- | --- |
| `current_temperature` | JSON `{"value", "units", "time"}`, `units` is `C` | `mqtt-bridge` | SET+PUB | `boiler-relay` GET, `heating-web` GET, `heating-alarm` GET, plugin PUB |
| `current_relative_humidity` | JSON `{"value", "units", "time"}`, `units` is `%` | `mqtt-bridge` | SET+PUB | plugin PUB |
| `current_battery_level` | JSON `{"value", "units", "time"}`, `units` is `%` | `mqtt-bridge` | SET+PUB | plugin PUB |
| `current_battery_voltage` | JSON `{"value", "units", "time"}`, `units` is `V` | `mqtt-bridge` | SET+PUB | none |
| `target_temperature` | JSON `{"value", "units"}`, `units` is `C` | plugin | SET+PUB | `boiler-relay` GET, `heating-web` GET, plugin GET at startup |
| `target_heatingcooling_state` | integer, 0 off, 1 heat | plugin | SET+PUB | `boiler-relay` GET, `heating-web` GET, plugin GET at startup |
| `boost` | `true` or `false` | plugin | SET, with an expiry while `true` | `boiler-relay` GET, `heating-web` GET |
| `control_value` | float from 0 to 1 | `boiler-relay` | SET | `heating-web` GET |
| `heating_cooling_state` | integer, 0 or 1 | `boiler-relay` | SET+PUB | `heating-web` GET, plugin PUB, plugin GET at startup |

`time` is UTC ISO 8601 to the second with a `Z` suffix. `boiler-relay` treats a `current_temperature` whose `time` has not changed for two hours as no heat. `boiler-relay` treats any `target_heatingcooling_state` other than 1 as off. The plugin ends a boost after its `boostMinutes` setting, 60 by default, by writing `false`, and it sets `true` with an expiry 60 seconds longer as a safety net. `boiler-relay` reads a missing `boost` key as no boost.

## Status keys

`<mode>` is `active` for the running service or `shadow` for `python -m boiler_relay --shadow`. A shadow run writes only under `heating/shadow/`. Every payload is JSON with a `time` field. Delivery is SET only.

| Key | Payload | Writer | Readers |
| --- | --- | --- | --- |
| `heating/<mode>/zones/<zone name>` | `{"system", "control_value", "state", "pid", "confirmed", "confirmed_time", "confirmed_silent", "time"}`, `system` is `hydronic` or `electric`, `state` is 0, 1 or null, `pid` is `{"kp", "ki", "kd", "integral_cap"}`, `confirmed` is 0, 1 or null, `confirmed_time` is a UTC time or null, `confirmed_silent` is true, false or null | the zone thread | `heating-web` |
| `heating/<mode>/hydronic/boiler` | `{"call", "time"}`, `call` is 0 or 1 | the boiler thread, once per poll | none |
| `heating/<mode>/heartbeat` | `{"time"}` | the boiler thread, once per poll | `heating-alarm`, for the active mode only |

`<zone name>` is the zone `name` in `system_config.json`, not the sensor path. `state` is null until the zone has a target state. `pid` holds the gains that zone's controller runs and is written every tick, including before the zone has a target state. The shadow may run a different profile from the active service, set by the `shadow` section of the config. The legacy controller publishes no status keys, so a reader treats legacy as the defaults 1, 0.01, 0.5 and a cap of 1.0. `confirmed` is the last `Power` the electric zone's relay reported on `tele/<gateway>/+/SENSOR` as a `ZbReceived` message for its configured device, and `confirmed_time` is when the controller received that report, in the same time format as `time`. Both are null for hydronic zones, in shadow mode, and before the first report. The relay answers each command about a second later, so a `confirmed` that differs from `state` for more than a few seconds means a missed command or a relay switched by hand. `confirmed_silent` is true once the zone has had an unconfirmed command for 5 seconds, measured from the first unconfirmed command so resends do not reset it, and false otherwise. A matching report clears it and a mismatching one does not. It is null for hydronic zones and in shadow mode. The relay output also re-sends its state every `mqtt.refresh_interval` seconds, 60 by default. A reader must tolerate a payload without these three fields. In shadow mode `call` comes from the zones' decided states, not from the end-switch pins. The boiler key sits under `hydronic` because the electric system has no boiler.

## Version keys

Each service writes its version once at startup. Delivery is SET only. Every key is `heating/versions/<service name>`, and the payload is `{"version", "commit", "time"}`. `time` is the start time. `commit` is the short git hash of the deployed source, with `-dirty` appended for uncommitted changes, or `unknown`. A service that starts while redis is down runs without its key until the next restart. The plugin deploy writes `build_info.json` with the commit, so its `commit` reads `unknown` only for a build without that file.

| Key | Writer | Readers |
| --- | --- | --- |
| `heating/versions/boiler-relay` | `boiler-relay`, in active and shadow mode | `heating-web` |
| `heating/versions/mqtt-bridge` | `mqtt-bridge`, after its redis ping succeeds | `heating-web` |
| `heating/versions/heating-web` | `heating-web`, once at startup | `heating-web` |
| `heating/versions/heating-alarm` | `heating-alarm`, once at startup | `heating-web` |
| `heating/versions/hb-heating-plugin` | `hb-heating-plugin`, once when Homebridge finishes launching | `heating-web` |
| `heating/versions/heating-outside` | `heating-outside`, once at startup | `heating-web` |

## Alarm keys

`heating-alarm` reads the settings and writes the state every 10 seconds. Delivery is SET only. Times are in the same format as `time` above.

| Key | Payload | Writer | Readers |
| --- | --- | --- | --- |
| `heating/alarm/settings` | `{"stale_seconds", "heartbeat_seconds", "zones": {"<zone name>": {"alarm", "min", "max"}}}`, `alarm` is a boolean, `min` and `max` are numbers or null | `heating-web`, from the Alarms page | `heating-alarm` |
| `heating/alarm/state` | `{"active", "since", "reasons", "time"}`, `reasons` is a list of `{"zone", "kind", "detail"}` | `heating-alarm` | `hb-heating-plugin`, which polls it every 10 seconds, and `heating-web` |

`stale_seconds` defaults to 7200 and `heartbeat_seconds` to 60. A zone has no alarm unless its `alarm` is true, and `alarm` gates the stale and range checks for that zone. The heartbeat check always runs on `heating/active/heartbeat`. A missing key, invalid JSON or a field of the wrong type gives the defaults for that part, and `heating-alarm` logs one warning. `since` is the UTC time the alarm last went from clear to active, or null while clear. `kind` is `stale`, `out_of_range` or `heartbeat`, `zone` is the zone `name` or null for `heartbeat`, and `detail` is a short text for people. A reader ignores a `kind` it does not know. `hb-heating-plugin` shows the alarm as active when `time` is more than 60 seconds old or cannot be parsed, so a stopped `heating-alarm` raises it.

## Boost keys

`heating-web` writes the boost lengths and `hb-heating-plugin` reads them each time a boost starts. Delivery is SET only. `heating-web` saves them to a file on the SD card first, then copies them to redis, and copies them again within 30 seconds if redis loses the key.

| Key | Payload | Writer | Readers |
| --- | --- | --- | --- |
| `heating/boost/settings` | `{"default_minutes", "zones": {"<sensor path>": {"minutes"}}}`, `default_minutes` and `minutes` are integers from 5 to 240, and `default_minutes` may be absent | `heating-web`, from the Boost page | `hb-heating-plugin`, with GET at the start of each boost |

The zone key is the zone's `sensor_path`, the same value as `path` in the plugin config. The plugin takes the length in this order: the zone's `minutes`, then `default_minutes`, then the top level `boostMinutes` of the plugin config, then 60. A missing key, invalid JSON, an absent field or a value outside 5 to 240 falls through to the next source, and the plugin logs one warning for an invalid value. A change applies to the next boost. A boost already running keeps the length it started with. The key and its readers are the decisions in `docs/adr/0006-boost-in-homekit.md` and `docs/adr/0007-default-boost-length-in-the-web-interface.md`.

## Outside keys

`heating-outside` polls the MSC GeoMet `swob-realtime` collection of Environment and Climate Change Canada at the interval in its config file and writes the newest accepted observation. Delivery is SET only. The decision is `docs/adr/0009-outside-temperature-fetcher-service.md`.

| Key | Payload | Writer | Readers |
| --- | --- | --- | --- |
| `heating/outside/temperature` | `{"value", "units", "time", "station"}`, `units` is `C`, `station` is the display name of the station that supplied the value | `heating-outside` | `heating-web`, which records each new `time` in the history database |

`time` is the UTC time of the observation as the source reports it, in the same format as the other `time` fields, not the time of the poll. The config file `/etc/heating/outside.json` lists the stations in order of preference, each as an `id` and a display `name`. The service uses the first station with an observation newer than its age limit, and otherwise the newest observation of any station. `station` is the `name` the config file gives that station, not the name the source returns. A reader tolerates a payload without `station`, from a writer older than this field. `heating-outside` accepts a reading only when `air_temp` is present and its quality flag is 100. A failed request leaves the key as it was, so a reader judges the age of the reading from `time`. `heating-outside` writes no estimate and no default. A key that was never written means no outside temperature.

## Rules

- Do not rename a key or change a payload field without changing every reader in the table.
- A reader ignores fields it does not use. `boiler-relay` ignores `units`.
- A new key gets a row here in the same change that adds it.

## Open items

- The plugin reads no `current_temperature` at startup, only subscribes. After a plugin restart the temperature is empty until the next sensor report.
- `current_battery_voltage` and `control_value` have no reader.
- The age at which `heating-web` stops drawing the outside temperature as current is open in ADR 0009, and so is the age at which `heating-outside` switches from McTavish to Trudeau.
- `heating-web` reads only the zone keys of the status keys. `hydronic/boiler` has no reader yet. `heating-alarm` reads `heating/active/heartbeat`.
- Nothing checks this table against the code. A contract test that reads each repo's key names would catch a rename.
