# Pips — Power Distribution

The ship's power distributor ("pips") is driven by the four arrow keys. Each tap shifts
one pip toward that target; **Down** balances them back to an even split.

| Direction | Target | What it feeds | ED bind | Key | Scancode |
|-----------|--------|---------------|---------|-----|----------|
| **Left**  | SYS | systems — shields, utilities | `IncreaseSystemsPower`   | Key_LeftArrow  | `0xE0 0x4B` |
| **Up**    | ENG | engines — speed, boost       | `IncreaseEnginesPower`   | Key_UpArrow    | `0xE0 0x48` |
| **Right** | WEP | weapons                      | `IncreaseWeaponsPower`   | Key_RightArrow | `0xE0 0x4D` |
| **Down**  | —   | reset to equal / balanced distribution | `ResetPowerDistribution` | Key_DownArrow | `0xE0 0x50` |

## Status (checked 2026-12-31)
- All four binds exist in the preset `projects/ed-autojump/src/ed_autojump/binds/ED-AFK.4.2.binds` (lines 413–428).
- Pip management was removed on 2026-06-08 and restored on 2026-06-18: the steps `pips_engines` and `reset_power_distribution` are registered in `ed_autojump/flow/steps.py`.
- No procedure `*.toml` calls them at the moment.
