# In-game calibration

What you calibrate today, all from `projects/ed-autojump/` with the game running:

| Command | What it does |
|---|---|
| `ed-autojump calibrate-compass` | Finds the nav compass and prints the `[vision]` block for `config.toml`. Saves `calibration/compass_calibration.png`. Required for steering. |
| `ed-autojump calibrate-menu --commander NAME [--is-owner]` | Records the main-menu key presses used by `launch` / `run --launch`. |
| `ed-autojump calibrate-overlay` | Lines up the CV-debug boxes (needs EDMCOverlay). Optional. |

FSS and DSS scanning are not built, so there is nothing to calibrate for them.

Tests that need the live game are deselected by default. Run them with:

```pwsh
pytest -m requires_game
```
