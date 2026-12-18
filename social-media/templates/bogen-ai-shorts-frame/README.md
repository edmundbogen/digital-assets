# Bogen.AI YouTube Shorts frame

A 1080×1920 vertical frame for Shorts, built to the Bogen.AI brand v3 (`bogen-ai-brand` skill).

| File | What it is |
|---|---|
| `bogen-ai-shorts-frame-blank.png` | The frame with no hook text. The video window is transparent. |
| `preview.png` | A review render with a sample hook and a headshot in the window. |
| `frame.html` | The source. It renders a frame with any hook text. |
| `assets/` | The white EB emblem and the Montserrat fonts the page uses. |

## Layout

- **0–600 px, top band:** the Bogen.AI lockup sits below YouTube's top controls, with the hook line underneath.
- **600–1500 px, video window:** transparent, edged top and bottom with 4 px AI Cyan lines.
- **1500–1920 px, bottom band:** plain Dark Navy. YouTube covers this area with the channel name, caption and buttons, so it holds nothing.

## Making a frame with a hook

Open `frame.html?hook=Your%20first%20line` in Chrome. Put a number in square brackets to set it in AI Cyan, e.g. `I built a CMA in [4 minutes]`. Long hooks shrink to fit the band. Add `&preview=1` to fill the window with the sample photo.

Render a transparent PNG with headless Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=1080,1920 --default-background-color=00000000 \
  --virtual-time-budget=3000 --allow-file-access-from-files --screenshot=frame.png \
  "file://$PWD/frame.html?hook=Your%20first%20line"
```
