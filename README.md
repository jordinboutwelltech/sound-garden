# 🌱 Sound Garden

A generative audio-visual toy that runs entirely in the browser. Click anywhere to plant a seed — it blooms into a glowing flower that sings a note on its own loop, built from the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) and rendered on an HTML canvas.

## Running it

No build step or dependencies — just open the file in a browser:

```bash
open index.html
```

Or serve it locally and visit the printed URL:

```bash
python3 -m http.server
```

## How it works

- **Click anywhere** to plant a seed. Each one grows into a flower that replays its note on a loop.
- **Click a flower again** to pluck it away.
- **Vertical position** sets pitch (higher on screen = higher pitch).
- **Horizontal position** sets the note's loop tempo and stereo pan.
- **Volume** and **Reverb** sliders shape the overall sound.
- **Scale** switches between pentatonic minor/major, whole tone, and dorian.
- **Drone** toggles a low sustained backing tone.
- **Clear all** removes every flower from the garden.

Your garden is saved to `localStorage`, so it's still there next time you open the page.
