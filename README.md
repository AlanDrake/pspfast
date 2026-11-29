# PaintShop Pro 2023 Performance Patch

A native DLL patch that makes Corel PaintShop Pro 2023 (64-bit) faster and smoother to work in. It speeds up canvas rendering, panning, brush-tool switching and the Crop tool. It also fixes a few display bugs in the stock application.

The patch is a `d2d1.dll` proxy. It forwards every normal Direct2D call to Windows' own `d2d1.dll` and applies its fixes in memory while PSP 2023 is running. No Corel file is modified, and removing the DLL restores stock behaviour.

## Supported versions

| PaintShop Pro 2023 build | Status |
|---|---|
| 25.3.0.16 | Supported |
| 25.2.0.58 | Supported |
| Any other build | Detected at startup; the patch stays inactive and PSP runs as stock |

Each fix also checks the code it patches before hooking it. If that code is not what it expects, that fix switches itself off and the others keep working.

## Installation

1. Download `d2d1.dll` from the [releases page](https://github.com/AlanDrake/pspfast/releases).
2. Close PaintShop Pro.
3. Copy `d2d1.dll` into the PaintShop Pro installation folder (administrator rights needed):

```text
C:\Program Files\Corel\Corel PaintShop Pro 2023 (64-bit)
```

The patch is applied when PaintShop Pro starts.

To uninstall, delete `d2d1.dll` from that folder and restart PaintShop Pro.

## What it fixes

Figures below were measured on a 3996 × 4662 layered image with a vector layer.

### Canvas speed

- **Rendering:** every canvas frame used to allocate three view-sized buffers, re-render the whole view, blend the transparency checkerboard, copy everything twice and upload a brand-new GPU texture. The patch keeps its buffers and GPU bitmap between frames and composites in a single pass.
- **Panning:** only the strip of canvas that scrolls into view is rendered; the rest of the previous frame is reused.
- **Zoomed-in small images:** these are drawn by a separate GDI path that split the view into thousands of tiles at high zoom. Repainting a 16 × 16 image at 5000 % dropped from about 285 ms to about 10 ms.
- **Background work:**
  - OpenMP worker threads no longer spin at 100 % on every core while you are zoomed out.
  - A registry value the renderer read on every render call is cached.
  - The idle UI update no longer deep-copies the in-app-purchase catalogue every time.
- **UI repaints:**
  - The status bar and scrollbars no longer force a synchronous repaint on every mouse move.
  - Skinned scrollbars no longer rebuild their background on every scroll step.
  - MFC's temporary-object map is purged so long drags do not slow down.
- **Tabbed mode:** each zoom step renamed the tab, which re-laid out every toolbar and palette. Tab updates are now coalesced.

| Action (test image) | Stock | Patched |
|---|---|---|
| Panning at 100 % | 46 fps | 113 fps |
| Panning at 60 % | 29 fps | 80 fps |
| Panning at about 40 % | 19 fps | 59–89 fps |
| Brush stroke, CPU per input event | 4.5 ms | 2.45 ms |
| Mouse-wheel zoom, CPU | — | about 40 % less |
| Tabbed mode, wheel step to painted frame | 120–196 ms | 48–85 ms |

### Tool switching

Switching to a brush tool took about 1 s; it now takes about 0.55 s. The savings come from three changes:

- **Brush Variance palette:** its rows (about 30 windows) are built only when the palette is visible.
- **Brush-tip picker:** created the first time you open the drop-down, which costs about 0.13 s on that first click.
- **Blend-mode list:** its redraw is suspended while it is filled, instead of re-theming its scroll bar 22 times.

### Crop tool

- Moving or resizing the crop rectangle showed a blurred, shifted preview under a grey veil while you dragged. The drag now uses the same correct view as the static display.
- Dragging out a new rectangle repaints in about 26–35 ms instead of about 72 ms.
- While resizing, the edge snaps to whole pixels, so it no longer jumps half a pixel when you release the mouse.

### Transparency checkerboard

- The checkerboard moves with the image instead of staying fixed to the window.
- It no longer jumps when you start and stop dragging a selection while zoomed in. Stock PSP drew the drag background with a different alignment.

### Image quality

At 100 % zoom the output is identical to stock. When zoomed out, a panned frame can differ from a full redraw by at most 2/255 per channel (resampling phase), which is not visible.

## Known limitations

- Zoom transitions and *Fit to window* use another render path that is not accelerated yet.
- Tool switching is still dominated by the Tool Options palette being rebuilt.
- Pen and tablet input hooks are not touched.

## Diagnostic switches

Create an empty file with the corresponding name in `%TEMP%` to turn a switch on, for example:

```cmd
type nul > "%TEMP%\pspfast.off"
```

Delete the file to turn the switch off. Most switches are checked about once a second while PaintShop Pro is running, so no restart is needed. The exceptions are marked in the table.

| Switch | Effect |
|---|---|
| `pspfast.off` | Disables the canvas and UI fixes (stock behaviour). |
| `pspfast.noincr` | Disables incremental rendering while panning. |
| `pspfast.novariance` | Disables the lazy Brush Variance palette rows. |
| `pspfast.notip` | Disables lazy creation of the brush-tip picker. |
| `pspfast.nocombo` | Disables the blend-mode list optimisation. |
| `pspfast.notile` | Disables the larger tiles for zoomed-in small images. |
| `pspfast.nocropsnap` | Crop tool: keeps the stock blurred preview while moving or resizing. |
| `pspfast.nocropcache` | Crop tool: re-renders the image on every mouse move, as stock does. |
| `pspfast.nocropoverlay` | Crop tool: uses the stock (slower) shading outside the crop rectangle. |
| `pspfast.nocropround` | Crop tool: disables whole-pixel snapping while resizing. |
| `pspfast.nockanchor` | Keeps the stock checkerboard alignment while dragging a selection. |
| `pspfast.log.on` | Writes diagnostic information to `%TEMP%\pspfast.log`. |
| `pspfast.verify` | Compares incremental frames against full renders. Slow; for debugging only. |
| `pspfast.vsync` | Keeps the stock vertical-sync present. Applies to canvas windows opened afterwards. |
| `pspfast.ompspin` | Keeps the stock OpenMP spin-waiting. Read only when PaintShop Pro starts. |

## Disclaimer

This is an independent, unofficial project. It is not affiliated with, endorsed by or supported by Corel Corporation or Alludo. Corel and PaintShop Pro are trademarks of their respective owners.

The patch is provided as is, without warranty of any kind. Use it at your own risk and keep backups of your work. If PaintShop Pro misbehaves, delete `d2d1.dll` to return to stock behaviour.

## Keywords

PaintShop Pro 2023 slow, PaintShop Pro 2023 lag, PSP 2023 laggy canvas, Corel PaintShop Pro 2023 performance fix, PaintShop Pro 2023 Ultimate slow panning, slow zoom, brush lag, slow brush tool switching, high CPU usage, PaintShop Pro 2023 64-bit speed up, PSP 25 performance, PaintShop Pro 25.3.0.16, PaintShop Pro 25.2.0.58, crop tool blurry preview, crop tool lag, transparency checkerboard moving, checkerboard jumps when moving selection, d2d1.dll proxy, Direct2D, Corel PSP patch, PaintShop Pro faster, make PaintShop Pro 2023 faster.
