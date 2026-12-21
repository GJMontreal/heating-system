# heating-system

Parent repo for a zone-valve heating system. It holds six submodules and no code of its own.

- `boiler-relay`: zone PID control for both heating systems. Has its own `CLAUDE.md`.
- `mqtt-bridge`: MQTT to redis bridge. Has its own `CLAUDE.md`.
- `hb-heating-plugin`: Homebridge plugin in TypeScript. Reads and writes the redis keys.
- `heating-web`: API and web interface. Reads redis and writes only the alarm settings. It is deployed and versioned apart from `boiler-relay`.
- `heating-alarm`: raises an alarm for a stale sensor, a temperature outside a zone's range or a stopped controller. Reads redis and writes `heating/alarm/state`.
- `heating-outside`: fetches the outside temperature from MSC GeoMet and writes `heating/outside/temperature`. It is the only service that calls the internet. See ADR 0009.

The house has two systems. Hydronic is a boiler, pump and zone valves on GPIO, with an end switch on each valve. Electric is a radiator on a Zigbee relay over MQTT, with no feedback. The name `boiler-relay` covers both. Each zone has a `system` field, `hydronic` or `electric`.

`boiler-relay`, `mqtt-bridge` and `hb-heating-plugin` track `develop`. `heating-web`, `heating-alarm` and `heating-outside` track `main`. Work inside a submodule on its own branch and commit there. Ask the user before every push, in any repo including this one, and before every tag. Commit the new pointer here after the submodule push.

## Redis contract

Redis is the interface between `mqtt-bridge`, `boiler-relay`, the Homebridge plugin, `heating-web`, `heating-alarm` and `heating-outside`. `docs/redis-contract.md` lists every key, its payload, its writer and its readers. A change to a key in one repo needs the matching change in the others and in that file.

## Working as coordinator

The interactive Claude session coordinates. It talks to the user, decides what each task needs and spawns a subagent for work that fits one repo or one question. It does small edits and quick lookups itself.

- Give each subagent a self-contained brief: the goal, the files to read first, what is already decided, the repo it may change and the repos it must leave alone.
- Subagents commit locally inside their own repo. They do not push, tag, deploy, create a remote repo or message anyone. The coordinator asks the user first.
- Work that crosses repos goes in order. Fix the redis contract in `docs/redis-contract.md` first, then give each repo's agent the agreed keys and payloads.
- Run agents in parallel only when they touch different repos or files.
- A subagent's report is a claim. The coordinator runs the tests or reads the diff before it tells the user the work is done.
- Decisions that belong to the user go to the user as questions. A subagent does not settle them. It lists them in its report.
- The coordinator keeps the parent `TODO.md` and `docs/redis-contract.md` current. Before work starts on a change to how the services fit together, it writes a Proposed record in `docs/adr/` with what the change will be and why, and the user accepts it first. The user keeps `docs/architecture.drawio`.

## Commands

- Sync submodules to their branch tips: `git submodule update --remote`
- Fresh clone: `git clone --recurse-submodules <url>`

Run tests from inside each submodule. See its own docs.
