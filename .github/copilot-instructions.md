# Watt Guidelines

opencode-watt: the energy-cost plugin for OpenCode - live power sampling,
pricing and the cost view in the TUI.

## Purpose & Scope

- `src/sampler.ts` + `src/probes.ts` collect the consumption samples;
  `src/store.ts` keeps the history; `src/engine.ts` converts and prices.
- `src/tui.tsx` renders the sidebar/dialog; `src/rpc.ts` exposes the
  client surface.
- These instructions apply to every code change in this repository.

## Commands

- `pnpm verify` = the full gate: `biome check .`, both typechecks, vitest
  with the coverage thresholds, build, smoke-dist.
- `pnpm format` = `biome format --write .` (the only formatter).

## Code Style

- `biome check .` must pass with zero errors.
- Comments explain WHY, never restate the code. English only. Never include
  hostnames, real names or session-specific details in committed artifacts.
- The existing comment voice stays. Do not rewrite untouched comments.

## Unit Conventions

- Joules are the canonical internal unit. Convert only through the helpers
  in `src/engine.ts` (`WH_TO_J`, `JOULES_PER_KWH`, `kwh()`); never
  hand-roll a 3600 or a 3_600_000 factor inline.
- Display strings come from the conversion helpers, never string maths.
- Config is normalized at load (`normalizeConfig`): unknown keys fail
  fast naming the option, no silent defaults.

## Testing

- Vitest. New code carries its own tests; a bug fix lands with a failing
  regression test first.
- The coverage thresholds in `vitest.config.ts` never move down.
- Conversions and pricing get property-style cases around the boundary
  (zero, the unit boundary, a rounding edge).

## Example

```ts
// Good: the named conversion helper
const display = kwh(joules);

// Bad: the factor inlined, drift-prone
const display = (joules / 3_600_000).toFixed(4);
```
