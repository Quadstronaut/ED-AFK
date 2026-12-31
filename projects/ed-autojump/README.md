# ed-autojump

An assistive exploration harness for Elite Dangerous: Odyssey, and the first
tool in the ED-AFK monorepo. It flies a plotted route end to end — honk on
arrival, scoop fuel at scoopable stars, orient the ship, jump, and dock at the
end — performing the sustained, timing-critical piloting that a player's hands
or input hardware may not be able to. `ed-core`'s **real-time scene monitor**
preempts mid-flight to recover from a fresh-system arrival, a star-smack drop,
and even a server-drop **CONNECTION ERROR** screen (clear it → re-enter in Solo
→ re-plot the route). Optional game launch via MinEdLauncher. FSS and DSS
scanning remain framework-only stubs.

See the [repo-root README](../../README.md) for what the project is for and the
Terms-of-Service warning. This file is the operator's manual: setup,
calibration, and the CLI.

> **Status: alpha — but the jump loop is live-validated.** The 11 scene
> procedures (`startup`, `arrival`, `traversal`, `smack_recovery`,
> `exploration`, `sc_resume`, `dock`, `dock_resume`, `route_complete_park`,
> `honk`, `connection_recovery`) and MinEdLauncher
> launch all **ship on `master`** and are covered by a large
> offline unit + replay suite. The **steady-state jump loop is live-validated
> over hundreds of consecutive jumps** — including a cross-galaxy run toward
> Colonia. But **docking and the rarer recovery paths are still under live
> validation**, the fuel-scoop pit-stop is explicitly **not live-tested**, and
> there are **open edges that can strand a run** — `sc_resume` can throttle a
> star-parked ship into the star, and `smack_recovery` can mis-flip. The
> historical per-step audit was
> [`docs/ACTION_MEGASHEET.md`](../../docs/ACTION_MEGASHEET.md) — **STALE (frozen
> 2026-06-08, pre-C-series)**; current truth is the C-series ratified specs in
> [`docs/superpowers/specs/`](../../docs/superpowers/specs/), the canonical action
> reference `procedures/procedures.md`, and the live step lists in
> `procedures/*.toml`. `calibration/README.md` and `calibration/overnight-runbook.md`
> cover what to validate in-game.

## Quick start

```pwsh
cd projects/ed-autojump
py -3.11 -m venv .venv      # 3.11, 3.12, 3.13, or 3.14 all work
.\.venv\Scripts\Activate.ps1
# The sibling packages are not on PyPI: install them from this checkout in the same command.
# ed-explore, [navocr] and [cv] are what the full test suite imports.
pip install -e "../ed-vision[navocr]" -e ../ed-core -e ../ed-explore -e ".[dev,hotkey,cv]"
pytest                       # offline suite; @requires_game tests are deselected
ed-autojump doctor           # pre-flight: binds, journal-dir, sessions-dir, status files, pydirectinput, panic hotkey
ed-autojump --help

# ── ONE-TIME CONTROLS SETUP (required, or the bot's keypresses won't move the ship) ──
# The bot drives the keyboard. ED must use a preset whose keys match what the bot
# sends. Install the bundled keyboard preset, then select it inside the game:
ed-autojump install-binds    # copies ED-AFK.4.2.binds into ED's Options\Bindings\
#   then in ED:  Options > Controls > preset dropdown > select "ED-AFK"
#   (maps pitch/throttle/FSD/honk to keys. Switch back to your own preset for manual flight.)
#   No stock preset works as-is: ED ships pitch on the mouse + honk on a mouse button,
#   which a keyboard sender can't drive — hence this dedicated keyboard preset.

# Unattended overnight capture (Tier 2 — see calibration/overnight-runbook.md)
.\scripts\nightly-run.ps1 -DurationHours 6

# Real bot run (records + drives keys; plot the route in game first)
ed-autojump run --record --engage-keys --duration 21600

# Overnight one-shot: launch ED as CmdrOne, join CmdrFour private group,
# AFK travel for 6h, record everything to ~/ed-afk-sessions/
ed-autojump run --launch --commander CmdrOne --group CmdrFour \
    --record --engage-keys --duration 21600
```

> **Dependency note:** the bot uses `pydirectinput-rgx` (the fork
> with explicit `scancode_keyDown`/`scancode_keyUp`), NOT the upstream
> `pydirectinput`. If you have the wrong package, `doctor` fails loudly:
> `pip uninstall pydirectinput && pip install pydirectinput-rgx`.

## Orienting the ship — nav-compass alignment

A blind key-presser can engage the FSD but can't *point* at the next system,
so it would fire while still aimed at the arrival star. Alignment closes that
loop: the bot reads the in-cockpit **nav compass** (item 13 on the HUD — the
small disc left of the radar), then pitches/yaws until the target dot is
centred and **in front** (filled, not hollow) before it jumps. A second,
finer pass then drives the reticle ring onto the HUD widget. A failed
alignment **blocks** the jump — vision uncertainty fails safe.

This closed-loop alignment is exactly the burden the harness exists to remove:
holding an analog axis steady on a moving target through an FSD spool is a
precise, sustained input task. The bot performs it from the compass read so the
pilot doesn't have to.

It reads the compass with a small YOLO model (reused from EDAPGui), with a
colour-free OpenCV fallback so it works regardless of your HUD colour /
EDHM mods. Backends:

- `yolo-onnx` (default) — light `onnxruntime` on the vendored `compass.onnx`.
- `ultralytics` (opt-in) — heavier PyTorch runtime on `compass.pt`; flip to
  this only if the light path misbehaves in-game.
- `opencv` — no model, colour-free shape detector; also the always-on fallback.

```pwsh
pip install -e .[vision]          # onnxruntime + opencv + dxcam (light path)
# pip install -e .[vision-heavy]  # add this ONLY for the ultralytics backend

# One-time: be in the cockpit with the nav compass visible, then:
ed-autojump calibrate-compass     # auto-locates the disc, prints a [vision] block
#   paste the printed [vision] block (enabled=true + region=[...]) into config.toml
```

> **License note:** the bundled compass model (from `ed-vision`) carries
> **AGPL-3.0** weights (Ultralytics), which is why this shipped distribution is
> AGPL-3.0-or-later. See `THIRD_PARTY_NOTICES.md` → "Bundled ML model" before
> redistributing a build that includes the weights. The `opencv` backend needs
> no model and avoids this entirely.

With `[vision].enabled = true` and a calibrated `region`, `run --engage-keys`
aligns before every jump and logs an `Align` outcome (offset, in_front,
aligned) to the session JSONL so the timings can be tuned.

### Nav robustness — route re-targeting + Supercruise Assist

- **Route re-targeting:** the `target_next_route` step in the
  `procedures/*.toml` files presses `TargetNextRouteSystem` (H), so the next
  route star is locked deterministically, without nav-panel scrolling, and the
  compass has a target to align to. The `[nav].retarget_route_before_engage`
  config key is not read by any code.
- **Supercruise Assist (orbit get-around + docking approach — load-bearing):**
  ED has **no keybind** for Supercruise Assist, so the bot can't toggle it with
  a key. The supported path is the nav-panel macro: lock a target, then engage
  assist through the panel. This is how `arrival` orbits the star to clear the
  next hop's geometry, and how the `dock` lane flies the station approach — so
  **the ship must have Supercruise Assist available (blue-zone throttle mode
  fitted) and an Advanced Docking Computer installed.** ED exposes no
  assist-engaged flag, so engagement is unprovable in-code; the steps post-check
  "still in supercruise" and degrade to a direct path if assist refuses.

## Launching the game

The bot can drive `MinEdLauncher.exe` (rfvgyhn fork) end-to-end:

1. **First-time setup — per commander cred onboarding.** On the
   non-sandboxie install, each Frontier account needs a `.cred` file
   under `%LOCALAPPDATA%\min-ed-launcher\` (DPAPI binds these to your
   user+machine so sandbox copies don't transfer). Run the wizard once:

   ```pwsh
   ed-autojump setup-frontier-creds --commanders CmdrOne CmdrTwo CmdrThree CmdrFour
   ```

   For each commander missing a cred, the wizard spawns MEL interactively
   so you can log in. Once the cred file lands the wizard moves on.

2. **Calibrate the main-menu navigator (per commander).** ED's main menu
   has no CLI flag for private-group selection — the bot navigates the UI
   with arrow keys after launch. Calibration captures the press counts:

   ```pwsh
   ed-autojump calibrate-menu --commander CmdrOne
   ed-autojump calibrate-menu --commander CmdrFour --is-owner
   ```

   The wizard prints a TOML snippet to paste into `config.toml`. Repeat
   per commander you want to launch through the bot. Set
   `[menu_nav].enabled = true` after at least one is calibrated.

3. **Standalone launch (no AFK loop after):**

   ```pwsh
   ed-autojump launch --commander CmdrOne --group CmdrFour
   ```

   The flow: spawn MEL (add `--dryrun` for a pre-flight that catches a stale `.cred` hang)
   → wait for sustained menu audio (`menu_audio_sustain_s`, up to `launch_timeout_s`) → navigate to PG →
   verify `LoadGame` group matches → exit.

4. **All-in-one overnight:**

   ```pwsh
   ed-autojump run --launch --commander CmdrOne \
       --record --engage-keys --duration 21600
   ```

   Launches, navigates, and hands off to the AFK loop in one invocation.

The `nightly-run.ps1` wrapper invokes `ed-autojump run --record` and tees
output to `%USERPROFILE%\ed-afk-sessions\`. The Tier-1 regression suite
(`tests/test_recorded_sessions.py`) auto-discovers those JSONL files and
asserts safety invariants: no HullDamage, no engagement on danger
StarClass, no fuel starvation, no abandoned routes.

## Layout

> **Note:** the layout below reflects the current workspace after the Phase-1
> reorg (landed master @ f36f1e7, 2026-06-15). The old monolith is gone.
> Subsystems that formerly lived inside `src/ed_autojump/` have migrated:
> journal/status/keys/launcher → **`ed-core`**;
> compass/widget-ring/nav-panel CV → **`ed-vision`**; body-tour → **`ed-explore`**.
> Only the exploration-harness-specific logic remains here.

```
projects/ed-autojump/
  pyproject.toml
  config.toml             # runtime config (vision region, nav knobs, ...)
  procedures/             # editable step-list TOML files (arrival, startup, ...)
  src/ed_autojump/
    __init__.py
    cli.py                # entry point (registered as `ed-autojump`)
    session_audit.py      # pure functions for safety asserts on recorded sessions
    binds/                # bundled ED-AFK.4.2.binds preset
    data/                 # bundled constants (fsd_modules.json, fuel_scoops.json)
    executor/             # step executor / interpreter glue
    flow/                 # boot_routes (domain event-routes/classifiers), steps, dispatcher wiring
    fsd/                  # fuel math + danger list (coriolis-data constants)
  tests/
    fixtures/journals/    # anonymized real-journal samples
    test_*.py             # offline test suite
  scripts/
    nightly-run.ps1       # Tier-2 unattended runner (manual or task-scheduled)
    ed-afk-nightly.xml    # Task Scheduler XML (manual import only)
  calibration/
    README.md             # what to validate in-game for tier-C behaviour
    overnight-runbook.md  # Tier-1/2 capture + morning regression-check loop
```

## Capability status

Honest state on `master`. "Shipped" means wired into the live path and covered
by the offline suite; "live-validated" means proven in-game at scale. The
historical per-step audit is [`docs/ACTION_MEGASHEET.md`](../../docs/ACTION_MEGASHEET.md)
— **STALE (frozen 2026-06-08, pre-C-series)**; see
[`docs/superpowers/specs/`](../../docs/superpowers/specs/) (C-series ratified specs),
`procedures/procedures.md` (canonical action reference), and `procedures/*.toml`
(live step lists) for current truth.

| Capability | Status |
|---|---|
| Journal / Status / NavRoute readers, in-memory FSM | shipped |
| Bundled binds preset (`install-binds [--swap]`, `restore-binds`; `run` does not swap or restore) | shipped |
| Honk (parallel discovery-scan track) | shipped |
| Steady-state jump loop (`arrival` / `traversal` + escape) | **live-validated — hundreds of consecutive jumps** |
| Real-time scene monitor (FSDJump / star-smack / connection-error preempts + never-strand re-dispatch) | shipped |
| `connection_recovery` (server-drop modal → Solo re-enter → re-plot) | shipped — under live validation |
| `exploration` in-system unexplored body tour | **DOES NOT WORK** — code ships, behaviour fails: every body times out at 120s with no `AutoScan`. Disabled in config, removed from the launcher menu. |
| Fuel scoop (`scoop_refuel`) | shipped — **NOT live-tested** |
| EDDN publisher | **not implemented** (the flags and config keys do nothing) |
| Compass calibration (`calibrate-compass`) | shipped |
| EDHM detection | not implemented |
| Nav-compass + widget-ring alignment (fail-closed) | shipped — used every jump |
| Main loop + panic + doctor | shipped |
| Spansh route auto-plot (`--route-plot`) | **not implemented** |
| MinEdLauncher launch + main-menu / private-group nav | shipped |
| Docking lane (`dock` / `dock_resume`) + Starport Services | shipped — **under live validation** |
| `sc_resume` fast-resume lane | shipped — **can ram a star** (open edge) |
| `smack_recovery` exclusion-zone escape | shipped — **can mis-flip** (open edge) |
| FSS keyboard sweep / FSS CV-assisted | framework stub — not built |
| DSS 6-direction surface scan | framework stub — not built |
| Ships without SC-assist / Advanced Docking Computer | unsupported |

## CV debug overlay (opt-in)

See what the bot is looking at, live: with [EDMCOverlay](https://github.com/inorton/EDMCOverlay)
installed, every CV read (compass, widget-ring, nav-panel, sun probe, …)
flashes an outlined box over the captured region in-game — white = looked,
green = detector hit, red = looked but found nothing. Cosmetic and fail-soft;
it can never slow or crash a flight, and it ships **off**.

Turn it on (pick one):

- `config.toml` / `config.local.toml` (the latter is gitignored —
  machine-local): `[overlay]` → `cv_debug = true`
- env var: `ED_AUTOJUMP_OVERLAY_CV_DEBUG=1` (also honored from a gitignored
  `.env` file next to `config.toml`)

Overlay coordinates aren't 1:1 with screen pixels, so first run
`ed-autojump calibrate-overlay` (in-game, docked or in a menu): nudge the
test outline with the arrow keys (shift+arrows scales, PgUp/PgDn changes the
step) until it hugs the target, then press `s` to save. Keep Elite focused
while tuning — the overlay only renders over the foreground game window.

## Attribution

Patterns and constants borrowed from:

- **SumZer0-git/EDAPGui** (MIT) — DirectInput scancode table, .binds parser
  shape, Status.json poller pattern, NavRoute parser pattern.
- **EDCD/coriolis-data** (MIT) — FSD constants per class/rating
  (`modules/standard/frame_shift_drive.json`).
- **EDCD/EDDN** (BSD-2) — schema field reference for `fssdiscoveryscan-v1.0`,
  `fssallbodiesfound-v1.0`, `fssbodysignals-v1.0`, `journal-v1.0`,
  `navroute-v1.0`.

See `THIRD_PARTY_NOTICES.md` at repo root for full attribution.

## Safety

- The bot does **not** modify your existing `.binds`. `install-binds` writes a
  separate `ED-AFK.4.2.binds`; only `--swap` edits line 2 of
  `StartPreset.4.start`, and `restore-binds` puts it back.
- **The bot does not refuse dangerous stars.** A white dwarf, neutron star,
  black hole or Wolf-Rayet on the plotted route is noted in the session file and
  jumped to. Plot your route with that in mind.
- A heat sink fires when the game reports overheating.
- Panic hotkey (default Ctrl+Alt+P) stops the run and releases all held keys.
  It does not throttle to zero or restore the binds preset.

## License

**AGPL-3.0-or-later** (see `LICENSE`).

The bot's own code began as MIT-style work, but the shipped distribution
bundles the nav-compass detection model (from `ed-vision`:
`ed-vision/src/ed_vision/model/compass.onnx` / `compass.pt`), whose weights are
**AGPL-3.0** (Ultralytics). AGPL is viral over the combined work, so the whole
package is licensed AGPL-3.0 to stay honest and compliant. The colour-free
OpenCV compass fallback needs no weights, so a build that ships without the
model does not attach this obligation. In
practice that means: use it freely, and if you fork it or run it as a service
for others, share your source too. See `THIRD_PARTY_NOTICES.md` for the full
attribution chain.
