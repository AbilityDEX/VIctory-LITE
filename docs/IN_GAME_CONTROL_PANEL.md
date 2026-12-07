# In-game control panel

The GPU panel can be opened and hidden while the game is running.

## Keys

- **F3**: show or hide the performance HUD.
- **F4**: open or close the in-game control panel.
- **Tab**: move to the next category.
- **Up / Down**: select a row.
- **Enter / Left / Right**: activate the selected supported action.
- **Escape**: close the menu.

The HUD remains opt-in at launch with `VICTORY_PANEL=1`; F4 can open the menu even when the HUD was not enabled at launch.

## Implemented controls

- Performance category: toggle the frame-time graph.
- Tools category: save panel preferences, reset panel preferences, and close the menu.
- Panel preferences are stored in `victory-menu.ini` in the game's working directory.

## Porting status

The current panel is an initial native Rust port of the in-game navigation and visual shell. It deliberately does **not** pretend that all OldWolf controls are already implemented:

- Pipeline/shader counters are not yet connected to the live pipeline and shader subsystems.
- Render scale and texture limits remain launch-time settings.
- World-detail and render-pass controls require safe live hooks into the relevant renderer code.
- The shader page currently directs users to the run log rather than displaying fabricated live counts.

The menu identifies these limitations on the corresponding pages. Do not treat an entry marked as a launch setting or not yet hooked as an active runtime control.

## Build and test

Build the Windows target as usual from the repository root:

```sh
cargo xwin build --release --locked -p victory --target x86_64-pc-windows-msvc
```

Run the existing GPU crate tests on a supported Windows build environment:

```sh
cargo test --locked -p victory-gpu
```

The panel uses the existing D3D12 HUD upload/copy path; it does not add a second graphics API or a separate overlay process.
