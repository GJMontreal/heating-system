# 0009. Fetch the outside temperature in a separate service

Status: Accepted
Date: 2026-12-21

## Context

The system has no outside temperature. The Trends page should show it beside the zone curves. The site is in Montreal. An internet source has to supply it. `heating-web` requests nothing outside the device, and `boiler-relay` and `heating-alarm` read only redis. A call to an internet service from either would break those rules.

## Decision

- A new service, `heating-outside`, is a new submodule that tracks `main`. It is the only service that calls the weather source.
- It polls the source on a timer and writes the result to one redis key, `heating/outside/temperature`. Delivery is SET only.
- The payload is `{"value", "units", "time", "station"}`, `units` is `C`. `station` is the display name of the station that supplied the value, taken from the config file, because the source returns names such as `MCTAVISH` that are not friendly. `time` is the UTC time of the observation as the source reports it, in the format of the other `time` fields.
- A failed request leaves the key as it was. The key holds the newest accepted observation from either station, and a Trudeau reading does not replace a newer McTavish one. The service writes no estimate and no default. A reader decides what an old `time` means.
- The service sends no site name, address or device identifier to the source. It sends only a station id and a generic client name.
- The service writes `heating/versions/heating-outside` once at startup, like the others.
- `heating-web` reads the key and its sampler records each new observation, with its station name, in the history database. Trends shows the station name in the tooltip of the Outside line. Trends draws the outside temperature from that history, because the page shows a time range and a single live value cannot fill it.

Options considered for the fetch:

- Inside `heating-web`: rejected. It breaks the rule that the web interface requests nothing outside the device.
- Inside `boiler-relay` or `heating-alarm`: rejected. The control and alarm paths must not wait on or fail with an internet service.
- A separate service: chosen. An internet outage stops one key from updating and touches nothing else.

The source is the MSC GeoMet OGC API of Environment and Climate Change Canada, `swob-realtime` collection, with no key:

- The station ids are not in the code. A config file on the device, `/etc/heating/outside.json`, holds an ordered list of stations, each an id and a display name, and the seconds between polls. The service tries them in that order and refuses to start without a valid file. The first list is McTavish, then Trudeau, described below.
- First: the McTavish automatic station, `msc_id` 7024745, about 2 km from the site. It reported once a minute when checked on 2026-12-21.
- Second: the Trudeau manned station, `msc_id` 7025251, about 15 km away. It reported every 20 to 60 minutes. The service uses it only when no earlier station has an observation newer than a set age.
- Query: `GET https://api.weather.gc.ca/collections/swob-realtime/items?f=json&limit=1&sortby=-date_tm-value&msc_id-value=<id>`. `date_tm-value` is the UTC observation time, `air_temp` is in C, and `air_temp-qa` is the quality flag, 100 when checked. The service rejects a reading with no `air_temp` or a flag other than 100.
- The licence asks for acknowledgement of ECCC as the source. Source: https://eccc-msc.github.io/open-data/licence/readme_en/, no date found. The licence version needs checking before use.
- Rejected: Open-Meteo, which limits the free API to non-commercial use and may change its terms at any time. MET Norway, which needs a contact email or website in the User-Agent.
- The poll interval is in the same config file. The first value is 300 seconds. No source page states a rate limit, so this is my choice.

## Consequences

- `docs/redis-contract.md` changes first: a row for `heating/outside/temperature` and a row for the version key.
- A new repo, `heating-outside`, with its own deploy script and systemd unit, kept apart from the other services.
- `docs/architecture.drawio` needs the new service. The user keeps that file.
- The device needs outbound internet access, and today only the control side talks to the LAN.
- The source's attribution requirement shows wherever a reader displays the value.
- `heating-web` gains a reader of the key, a history table for it and a line on the Trends chart. Its README changes with that work. The sampler stays the only writer of the history database.
- The history table gains a station name column, and `/api/history` returns the name for each observation. The history grows by one row per observation on the SD card. Nothing is written to the eMMC.

## Open questions

- How old may a McTavish observation be before the service switches to Trudeau? Trudeau reports every 20 to 60 minutes, so the age must exceed that gap or the key flips between stations.
- At what age does `heating-web` stop drawing the last value as current? The chart could instead leave a gap.
- Does the line go on the Bedrooms temperature chart or on every zone's chart?
