# 💎 Hermes Glasswork

Frosted organic noise grain, dual specular refraction lights, and pure window translucency for Hermes Desktop.

Give Hermes Desktop an organic, frosted-glass atmosphere inspired by VisionOS and high-end glassmorphism design.

## Features

- **Non-Repeating Film Grain**: Two independently generated random grain tiles with coprime sizes stack into a pattern with no visible repetition, across the entire chat window and status bar.
- **Grain Tone & Size**: Choose `Mixed`, `Light`, or `Dark` grain, and scale it from fine (`0.5×`) to coarse film grain (`3×`). Coarse grain is re-rendered soft, not stretched.
- **Dual Specular Light Points**: Two independent, customizable light refraction sources (`Light Point 1` & `Light Point 2`) with live `Pos X`, `Pos Y`, `Radius`, and `Intensity` controls.
- **Pure Non-Breaking Translucency**: Thins chrome layers without breaking window alpha channels or washing out contrast.
- **Custom User Presets**: Create, save, name, and delete your own visual presets with one click.
- **Frosted Input Dock**: Optional glass styling for the composer area with specular rim lighting.
- **Native Integration**: Seamless status bar chip and Command Palette command (`Hermes Glasswork Settings`).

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
- **Specular Lights**: Toggle Light Point 1 and Light Point 2 to position atmospheric highlights across your workspace.
- **Presets**: Save your favorite setups with **+ New Preset** or switch between configurations instantly.

## Architecture & Compatibility

- **Desktop-Only Surface**: Runs entirely in the Desktop renderer process via `@hermes/plugin-sdk`.
- **Zero Network Overhead**: All assets, noise textures, and styles are self-contained and work 100% offline.
- **Clean Agent Boundary**: Ships an inert Python entrypoint (`__init__.py`) to satisfy the Hermes plugin contract without registering unnecessary agent tools or hooks.
- **Requires**: Hermes `>=0.21.3`.

## License

MIT © [Hassan Tavangar](https://github.com/Goodrich347)
