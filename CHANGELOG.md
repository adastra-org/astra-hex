# Changelog

## 0.2.0 — 2026-11-13

First public release on npm as `@adastrarp/hex` (MIT). The baseline was
developed as `@adastra/hex` 0.1.0, which was never published; 0.2.0 renames
the scope and ships the scheduler.

### Added

- Hex maths: pointy-top axial `(q, r)` grid, `size` in metres from a cell's
  centre to a corner, X/Y ground plane (`worldToHex`, `hexCenter`,
  `hexCorners`, `hexDisk`, `hexRing`, `hexNeighbors`, ...), same convention
  as AstraMapper.
- `HexLayer<T>`: typed data per cell with JSON in/out.
- `PresenceTracker`: which cell each entity is in, `enter`/`leave` events
  with a dead band.
- `ActiveSet`: cells alive around sources (radius + hysteresis ring) with an
  activated/deactivated diff.
- `TickScheduler`: per-cell tickers by tier (`hot`/`warm`/`cold`), per-step
  budget, round-robin fairness across cells, deterministic jitter, error
  isolation and JSON-safe metrics.
- Subpath exports: `./hex`, `./layer`, `./presence`, `./activation`,
  `./scheduler`. The package ships TypeScript source (`src/`); consumers
  bundle or transpile it (Bun, FiveM resource bundle via `bun run build`).
- Release tooling: `bun run release` packs with Bun and publishes with npm;
  CI publishes on merge to `main` via npm Trusted Publishing once the first
  manual release exists.

### Notes

- The recommended server loop in `README.md` is not tested in game yet.
