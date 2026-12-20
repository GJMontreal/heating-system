# 0003. `develop` is the development branch

Status: Accepted
Date: 2026-12-20

## Context

`boiler-relay` and `mqtt-bridge` carried the refactor on `more_better_modular`, with the legacy code on `main`.

## Decision

`boiler-relay`, `mqtt-bridge` and `hb-heating-plugin` track `develop`. `heating-web` and `heating-alarm` track `main`. `boiler-relay` keeps the legacy scripts on `main`, tagged `legacy-final` at `da30afc`. `more_better_modular` was deleted on origin after a check that `develop` contained every commit.

## Consequences

The parent repo's submodules follow `develop` for three repos and `main` for two.
