# Changelog

## 0.2.0

Fixed
- Tile ids are unique across runs, so new tiles no longer overwrite stored ones.
- `advance_tick` reports the tiles created and cost spent since the last tick.
- `Allowance::use_api` refuses negative and non-finite costs.
- `describe` no longer panics on multi-byte text.
- Stricter names for tile ids and child shells; stricter `can_access` (paths over 4096 bytes are refused).
- A failed `load` leaves the store as it was; replacing a tile does not index it twice.

Changed
- `ShellKernel` can no longer be built with a struct literal (two private counters).
- `conservation_delta` in a tick result is the amount for that tick, not the total.
- Tile ids look different, and `spawn_child` refuses a name that already exists.
