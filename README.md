# Ghostty Config

Modular Ghostty configuration using `config-file` snippet files. Each visual
aspect (font, theme, shader, opacity, etc.) lives in its own directory so it
can be swapped quickly via `fzf` without editing the main config.

---

## Structure

```
~/.config/ghostty/
├── config                  # Main config — loads snippet files
├── font/                   # Font + size + cell-height snippets
├── theme/                  # Color theme snippets
├── shader/                 # Shader pointer snippets (one line each)
├── ghostty-shaders/        # Actual GLSL shader source files
├── leading/                # Line-height adjustment snippets (0–20 + default)
├── opacity/                # Background opacity + blur snippets
├── thicken/                # font-thicken on/off
└── oldstyle/               # Oldstyle numerals (onum) on/off
```

---

## Active Configuration

| Setting  | Active value       |
|----------|--------------------|
| Font     | JetBrains Mono NF, size 15 |
| Theme    | Ayu                |
| Shader   | fractal-cartoon    |
| Opacity  | 85% + blur 20      |
| Leading  | font default       |
| Thicken  | on                 |
| Oldstyle | off                |

---

## Snippet System

The main `config` ends with a block of `config-file =` lines, one per category:

```ini
config-file = font/jetbrains-mono
config-file = leading/default
config-file = theme/ayu
config-file = opacity/85%
config-file = shader/fractal-cartoon
config-file = thicken/on
config-file = oldstyle/off
```

To switch e.g. the font, change `font/jetbrains-mono` → `font/berkeley-mono`
and reload Ghostty (`Cmd/Ctrl + Shift + ,`).

### Quick-switch with fzf (`gc` function)

Add to your shell rc (`.zshrc` / `.bashrc`):

```sh
function gc {
  local GHOSTTY_DIR="$HOME/.config/ghostty"
  local CMD="sed -i 's:\(config-file = [^/]*\)/.*:\1/{2}:' $GHOSTTY_DIR/config"
  fd --type f --exclude 'config' --base-directory $GHOSTTY_DIR \
  | fzf \
    --header="<enter> to apply" \
    --preview "cat $GHOSTTY_DIR/{}" \
    --delimiter=/ \
    --bind="enter:become:$CMD && ghostty --reload-config"
}
```

---

## Fonts (`font/`)

43 fonts available. Each snippet sets `font-family`, `font-size`,
`adjust-cell-height`, and optionally `adjust-cursor-height` / leading.

Notable options: `berkeley-mono`, `jetbrains-mono`, `operator-mono`,
`pragmata-pro`, `monaspace-*`, `iosevka`, `maple-mono`, `commit-mono`

---

## Themes (`theme/`)

21 themes available:

| Theme | Style |
|-------|-------|
| `ayu` | Dark orange accent |
| `catppuccin-mocha` | Pastel dark |
| `everforest` | Green-tinted dark |
| `gruvbox-material` | Warm retro |
| `kanagawa-wave` | Japanese ink |
| `nord` | Arctic blue |
| `rose-pine` | Muted purple |
| `tokyonight-*` | 4 variants (day/moon/night/storm) |
| `matrix` | Green on black |
| `minihues-*` | mini.nvim generated (purple, winter) |
| `vague`, `zenbones`, `mellow`, `iceberg`, `oasis-*` | Minimal/zen |

---

## Shaders (`shader/` + `ghostty-shaders/`)

Each file in `shader/` is a single line pointing to a `.glsl` file:

```
custom-shader = /home/devpham/.config/ghostty/ghostty-shaders/<name>.glsl
```

Use `shader/none` (empty value) to disable shaders entirely.

### All Available Shaders

| Snippet name | Description |
|---|---|
| `none` | No shader |
| `animated-gradient` / `animated-gradient-shader` | Smooth color gradient animation |
| `auto-tracking-spotlight` | Spotlight that follows activity |
| `bettercrt` | Enhanced CRT scanline effect |
| `bloom` | Soft glow bloom |
| `cineShader-Lava` | Cinematic lava flow |
| `crt` | Classic CRT monitor effect |
| `cubes` | 3D rotating cubes |
| `cursor` / `cursor-blaze` | Cursor fire/blaze effect |
| `cyber-mech` | Animated mechanical walker + circuit board (srtuss 2014) |
| `dither` | Ordered dithering pattern |
| `drunkard` | Distortion / drunk walk effect |
| `fireworks` / `fireworks-rockets` | Fireworks animation |
| `fractal-cartoon` | Cartoon-style fractal |
| `galaxy` | Rotating galaxy field |
| `gears-and-belts` | Steampunk gears animation |
| `glitchy` | Glitch / corruption effect |
| `glow-rgbsplit-twitchy` | RGB split with glow and twitch |
| `gradient-background` | Static gradient background |
| `in-game-crt` / `in-game-crt-cursor` | In-game style CRT (with/without cursor) |
| `inside-the-matrix` | Matrix code rain |
| `just-snow` | Falling snow |
| `matrix-hallway` | Matrix hallway scene |
| `mnoise` | Animated multi-layer noise |
| `negative` | Color inversion |
| `retro-terminal` | Amber/green retro terminal |
| `sin-interference` | Sine wave interference pattern |
| `smoke-and-ghost` | Wispy smoke effect |
| `sparks-from-fire` | Fire sparks particle effect |
| `spiral-galaxy` | 3D spiral galaxy with ray-marching (CC0) |
| `spotlight` | Static/manual spotlight |
| `starfield` / `starfield-colors` | Warp-speed starfield |
| `tft` | TFT LCD pixel grid simulation |
| `underwater` | Underwater caustics effect |
| `water` | Water ripple surface |

### Terminal Compositing

All custom shaders use `iChannel0` to sample the terminal content and
composite it on top:

```glsl
vec4 terminal = texture(iChannel0, fragCoord.xy / iResolution.xy);
// ... render shader into col ...
fragColor = mix(vec4(col, 1.0), terminal, terminal.a);
```

This ensures text and UI remain fully visible over the shader background.

---

## Opacity (`opacity/`)

| Snippet | Opacity | Blur radius |
|---------|---------|-------------|
| `70%` | 0.70 | 20 |
| `75%` | 0.75 | 20 |
| `80%` | 0.80 | 20 |
| `85%` | 0.85 | 20 |
| `90%` | 0.90 | 20 |
| `95%` | 0.95 | 20 |
| `100%` | 1.00 | — |

---

## Neovim Integration

To let shaders show through neovim's background, add to your neovim config
(e.g. `plugin/mini/00_mini.hues.lua` or `init.lua`):

```lua
-- Re-apply on every colorscheme change
vim.api.nvim_create_autocmd("ColorScheme", {
  pattern = "*",
  callback = function()
    vim.api.nvim_set_hl(0, "Normal",      { bg = "none" })
    vim.api.nvim_set_hl(0, "NormalNC",    { bg = "none" })
    vim.api.nvim_set_hl(0, "NormalFloat", { bg = "none" })
    vim.api.nvim_set_hl(0, "SignColumn",  { bg = "none" })
    vim.api.nvim_set_hl(0, "EndOfBuffer", { bg = "none" })
  end,
})
-- Also apply immediately on startup
vim.api.nvim_set_hl(0, "Normal",      { bg = "none" })
vim.api.nvim_set_hl(0, "NormalNC",    { bg = "none" })
vim.api.nvim_set_hl(0, "NormalFloat", { bg = "none" })
vim.api.nvim_set_hl(0, "SignColumn",  { bg = "none" })
vim.api.nvim_set_hl(0, "EndOfBuffer", { bg = "none" })
```

Requires `background-opacity < 1.0` in the active opacity snippet.

---

## Key Bindings

| Binding | Action |
|---------|--------|
| `Super+Ctrl+.` | Toggle quick terminal (global) |
| `Super+[` / `Super+]` | Previous / next split |
| `Super+Shift+[` / `Super+Shift+]` | Previous / next tab |
| `Super+=` | Increase font size |
| `Super+Shift+↑` / `Super+Shift+↓` | Jump between shell prompts |
| `Ctrl+Enter` | Send plain Enter (avoid `^[[;5;13~`) |

---

## Window

- Opens maximized (`window-maximize = true`)
- Default size: 220 cols × 50 rows (used when not maximized)
- Auto-updates from the `tip` channel
