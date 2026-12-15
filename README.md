# hermes-themes

Custom skins for [Hermes](https://hermes-agent.nousresearch.com/docs/) — one YAML file per theme that recolors the CLI, TUI, and desktop app at once, with a dash of `customCSS` for CSS-level desktop effects.

## Themes

| Theme | Vibe | Accent | Background |
|---|---|---|---|
| [`matrix`](skins/matrix.yaml) | Neon green glyph rain on black glass — CRT scanlines, green glow, "Wake up, Neo…" | `#00ff6e` | `#010703` |
| [`pond`](skins/pond.yaml) | Duck pond — teal water, lily pads, tiny floating ducks, duck-yellow accents | `#ffd447` | `#06201f` |
| [`pond-static`](skins/pond-static.yaml) | Same duck-pond theme with all motion removed — frozen ripples, lily pads and ducks | `#ffd447` | `#06201f` |
| [`cannabis`](skins/cannabis.yaml) | Forest night — realistic fan leaves, floating joints / blunts / bong, drifting smoke, purple-kush haze | `#a3e635` | `#07120c` |
| [`cannabis-static`](skins/cannabis-static.yaml) | Same cannabis theme with all motion removed — frozen leaves, joints, blunts, bong and smoke texture | `#a3e635` | `#07120c` |

Each theme sets:

- **Palette** — background, text hierarchy, status colors, diff/syntax colors, completion menu, status bar.
- **Branding & spinner** — agent name, prompt symbol, welcome/goodbye lines, theme-tuned spinner faces, verbs and wings.
- **`customCSS`** — subtle full-window desktop effects built from inline SVG tiles:
  - `matrix`: animated falling glyph rain + CRT scanlines/vignette.
  - `pond`: drifting ripple/lily-pad/duck tile + surface sunlight gradient.
  - `pond-static`: identical pond look with every animation removed (no drifting ripples).
  - `cannabis`: drifting tile of serrated cannabis fan leaves, joints, blunts and a bong + blurred curling smoke layer + purple/lime haze.
  - `cannabis-static`: identical cannabis look with every animation removed (no drifting leaves or smoke motion).

All effects stay faint (≤ ~15% opacity) and pause when the renderer animations are paused or `prefers-reduced-motion` is set, so chat text stays crisp.

## Install

Copy a skin into your Hermes home (`~/.hermes`, or `$HERMES_HOME` for a profile) and activate it:

```bash
mkdir -p ~/.hermes/skins
cp skins/*.yaml ~/.hermes/skins/
hermes config set display.skin matrix     # or: pond, pond-static, cannabis, cannabis-static
```

The gateway's skin watcher repaints every surface live within a second — no restart needed. Confirm with:

```bash
hermes config get display.skin
hermes skin list
```

## Tweak

Change one color on the active skin without touching the rest of the palette:

```bash
hermes skin set ui_accent "#ffd447"
```

Switch between installed skins or revert to the built-in default:

```bash
hermes skin use pond
hermes skin use default
```

## Authoring notes

- `customCSS` is camelCase in the skin YAML and capped at 32 KiB — keep SVG tiles compact.
- Avoid naming a user skin after a desktop built-in (`mono`, `slate`, `cyberpunk`, `nous`, `midnight`, `ember`, `classic`, `noir`, …) if you want its palette to apply to the desktop app.
- Keep full-window overlays faint (roughly 0.05–0.16 opacity) and verify legibility on a screenshot before shipping.

## License

MIT — see [LICENSE](LICENSE).
