# graincloud

A granular sampler that runs in the browser. Drop in sounds, place grain clouds
("emitters") over them, and play them on a shared tempo grid through delay, chorus
and reverb.

**Live:** https://popsyne.github.io/graincloud/

## Getting started

1. Drop audio files onto the page (WAV, MP3, OGG, FLAC or AIFF), use **load wav**,
   or press **♪ spawn some noise** to generate a sound.
2. Double-click a sound to start an emitter on it. The emitter sprays short grains
   from whatever part of the sound sits under it.
3. Drag the emitter across the sound to scrub. Open **cloud** to shape the grains
   (size, density, pitch, filter, sends, per-grain randomness) or sync them to the tempo.

Finished patches are in **✧ examples**.

Browsers keep a page silent until it has been clicked. If nothing plays, click anywhere
on the page; the display shows **AUDIO OFF** while the browser is holding the audio back.

## Controls

| | |
|---|---|
| Double-click a sound | add an emitter (double-clicking an emitter opens it) |
| Drag an emitter or sound | move it; drag a sound's corners or edges to resize it |
| Drag empty space / middle-drag | pan the view |
| Mouse wheel | zoom; `0` resets the view |
| `Space` | run / stop |
| `Delete` / `Backspace` | delete the selected emitter or sound |
| `Ctrl+Z`, `Ctrl+Y` / `Ctrl+Shift+Z` | undo, redo |
| `Ctrl+S` | save the patch |
| Double-click a slider | reset it to its default |
| Click a slider's value | type an exact value (some go past the slider's range) |

To record a path: arm **● record path** in the cloud window, then drag the emitter.
It loops the motion; the **motion** window lists recorded paths.

**● rec** records the output and downloads it as a WAV file (up to 10 minutes).

## Patches

**save patch** downloads a `.json` file with the sounds embedded (16-bit WAV), the
emitters, effects, tempo and look. **load patch** (or dropping the `.json` onto the page)
loads it again.

The page also saves the session in the browser every few seconds, sounds included.
On the next visit, **↺ restore last session** under the start hint, or **↺ last session**
in the examples menu, brings it back, even after you have started something new.

## Running it locally

It is a single `index.html` with no build step. The example patches in `patches/`
are fetched on demand, so serve the folder rather than opening the file directly:

```
python -m http.server 8000
```

then open http://localhost:8000.

## License

MIT, see [LICENSE](LICENSE).
