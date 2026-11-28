# Reference coverage gaps

Last updated: November 28, 2026 at 22:25:22 GMT

Symbols tracked by the signature tracker that the analysis cannot currently answer for.

Snapshot: `14201`. Tracker: https://github.com/mrc4tt/cs2-signatures

## Signatures whose symbol is not in the snapshot (1)

These signatures resolve in the binaries, but the snapshot has no record under this name, so nothing can say whether the pattern is still the one the analysis uses.

| Symbol | Platforms | Used by |
|---|---|---|
| `CPlayer_WeaponServices_RemovePlayerItem` | linux, windows | CounterStrikeSharp |

## Symbols analysed without a byte pattern (3)

The symbol is in the snapshot but its record carries no byte pattern, so there is nothing to compare the tracked signature against.

| Symbol | Platforms | Used by |
|---|---|---|
| `CCSGameRules_CanPlayerHear_CoachCommGate` | linux, windows | MatchZy |
| `CNavPhysicsInterface_vtable` | linux, windows | CounterStrikeSharp |
| `CTraceFilterLOS_vtable` | linux, windows | CounterStrikeSharp |

Generated from the tracker's own reports; it updates itself as symbols get covered.
