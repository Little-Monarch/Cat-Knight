# Cat Knight - JIN2

An interactive ASCII/glyph art player in Python (`NumPy` + `Pygame`) that renders precomputed animation frames from `cat_knight_frames.npz` with per-cell color and brightness tinting, motion trails, multi-scale bloom/glow, and live telemetry (`zoom`, `wind`, `letters`, and elapsed time `t`).

## Repository Layout

Keep `cat_knight_frames.npz` in the **same directory** as `Cat.py`:

.
├── Cat.py
└── cat_knight_frames.npz

## How It Works

### 1. Precomputed Archive Loading (`cat_knight_frames.npz`)
- Verifies that `cat_knight_frames.npz` exists next to `Cat.py` before initializing playback.
- Loads the pre-baked arrays for the animation loop:
  - `char`: glyph indices into `CHARS` across frames and grid cells (`(frames, rows, cols)`).
  - `lum`: per-cell luminance values (`0.0`–`1.0`).
  - `tag` and `colors`: per-cell color indices and palette RGB values for elements such as the knight, cape, and grass.
  - `zoom`, `wind`, and `count`: per-frame HUD telemetry values.

### 2. Glyph Atlas & Shaded Compositing (`glyphs`, `Canvas`)
- Renders each character in `CHARS` using a monospace font (`7x11` cell size, `12px` font) into a `NumPy` glyph mask atlas.
- On each frame (`i`), `Canvas` builds a white glyph mask, multiplies it by each cell's palette color and luminance, fades the previous frame using `TRAIL = 0.4` (`BLEND_MULT`), and merges the new frame with `BLEND_MAX` to create smooth motion trails.

### 3. Bloom / Glow, HUD & Playback Loop (`blur`, `glow_layer`, `main`)
- Applies two blurred additive bloom passes (`blur` + `glow_layer` with `BLEND_ADD`) over the composited frame on a `1080x960` logical surface, scaling down automatically to fit smaller or high-DPI displays (`window_size`).
- Displays the signature (`@Little-Monarch · 2026`), live `zoom` / `wind` / `letters` readouts, and a blinking timestamp indicator (`t`) at `40 FPS` (`LOOP = len(LETTERS) / FPS`).

## Controls

- **`Space`**: Pause / resume playback
- **`R`**: Reset playback time `t` to `0.0` and clear motion trails
- **`S`**: Save the current frame as `cat_knight_<timestamp>.png` next to `Cat.py`
- **`Esc`** or **Close window**: Exit cleanly

## Requirements

- Python 3.x
- `numpy`
- `pygame`
- `cat_knight_frames.npz` placed in the same directory as `Cat.py`

pip install numpy pygame

## Usage

python3 Cat.py
