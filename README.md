# 💎 Hermes Glasswork

Frosted organic film grain, colored specular lights you place by hand, and pure window translucency for Hermes Desktop.

Give Hermes Desktop an organic, frosted-glass atmosphere inspired by VisionOS and high-end glassmorphism design.

## Features

- **Non-Repeating Film Grain**: Two independently generated random grain tiles with coprime sizes stack into a pattern with no visible repetition, across the entire chat window and status bar.
- **Grain Tone & Size**: Choose `Mixed`, `Light`, or `Dark` grain, and scale it from fine (`0.5×`) to coarse film grain (`3×`). Grain renders at your display's native resolution; coarse sizes are built from real, irregular particles instead of stretched pixels.
- **Specular Lights**: Up to six independent light points with `Pos X`, `Pos Y`, `Radius`, `Intensity`, and a cool-to-warm `Color` control. Each light fades on a smooth bell curve, so there's no visible edge.
- **Place on Screen**: Drag lights directly on the window, scroll over a light to resize it, `Esc` to finish.
- **Pure Non-Breaking Translucency**: Thins chrome layers without breaking window alpha channels or washing out contrast.
- **Custom User Presets**: Create, save, name, and delete your own visual presets with one click.
- **Works with the new Portal shell**: Punches through the redesign's opaque artwork/veil layers so the glass reaches the chat stage and the sidebar too; the composer keeps its own native positioning.
- **Hermes Tint**: Bring back the app's own colour layer at any opacity (0% = fully clear).
- **Saved Accent Color**: OKLCH picker, hex field and swatches for the theme accent. The pick is saved (presets carry it) and re-applied whenever the app resets its preview accent; On the Portal shell it also drives the shell's brand accent (send button, composer glow, selections). `Reset` returns to the theme's own.
- **Native Integration**: Status bar chip plus Command Palette commands (`Hermes Glasswork Settings`, `Hermes Glasswork: Place Lights on Screen`).

## Installation

```bash
hermes plugins install Goodrich347/hermes-glasswork
```

Once installed, reload desktop plugins via `Cmd + K` → **Reload desktop plugins** or press `Shift + Cmd + R`.

## Usage

Click the **Glass** button on the bottom-right status bar to open the settings popover:
- **Grain Noise**: Controls the tactile texture density (0% - 70%).
- **Grain Tone**: `Mixed` (light + dark specks), `Light` (frosted), or `Dark` (deep).
- **Grain Size**: Grain scale from `0.5×` to `3×`.
- **Translucency (Glass)**: Adjusts how much of your desktop background shines through (0% - 85%).
- **Hermes Tint**: Opacity of Hermes' own colour layer over the chat and sidebar (0% - 100%).
- **Accent Color**: Expand the section to pick an accent; it stays saved across launches.
- **Specular Lights**: **Add Light** for more highlights (up to 6), `×` to remove one, and tint each from cool to warm with **Color**.
- **Place on Screen**: Position lights by dragging them on the window instead of using sliders.
- **Presets**: Save your favorite setups with **+ New Preset** or switch between them instantly. New installs start with one starter preset, **Glasswork** (the author's own look); delete it and it stays gone. Each preset has a separate delete button, with a 6-second **Undo** for the last delete. Presets from earlier versions still load.

## Architecture & Compatibility

- **Desktop-Only Surface**: Runs entirely in the Desktop renderer process via `@hermes/plugin-sdk`.
- **Zero Network Overhead**: All assets, noise textures, and styles are self-contained and work 100% offline.
- **Clean Agent Boundary**: Ships an inert Python entrypoint (`__init__.py`) to satisfy the Hermes plugin contract without registering unnecessary agent tools or hooks.
- **Requires**: Hermes `>=0.21.3`.

## License

MIT © [Hassan Tavangar](https://github.com/Goodrich347)
