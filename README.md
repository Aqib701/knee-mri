# Knee MRI viewer

A self-contained static web viewer for a 1.5 T knee MRI study. No build step,
no dependencies, no server-side code — open `index.html` and it runs.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The whole viewer: markup, styles and script in one file |
| `manifest.json` | Series metadata and per-slice value ranges |
| `img/` | 116 slices across 4 series, 8-bit lossless WebP |

Four series: sagittal PD fat-sat (30), coronal PD fat-sat (28),
axial PD fat-sat (30), coronal T1 (28).

## Controls

| Input | Action |
|---|---|
| Scroll wheel | Previous / next slice |
| Drag | Window/level (brightness & contrast) |
| Shift + drag | Pan |
| Ctrl + scroll | Zoom |
| ← → ↑ ↓ | Previous / next slice |
| `M` | Measure — click two points for a distance in mm |
| `I` | Invert greyscale |
| `R` | Reset view |
| Space | Play / pause cine |

## How it works

The source files were DICOM with JPEG 2000 lossless compression
(transfer syntax `1.2.840.10008.1.2.4.90`), which browsers can't decode
natively. Each slice was decoded ahead of time and written as 8-bit WebP,
with its true 16-bit minimum and maximum recorded in `manifest.json`.

Window/level therefore operates in original intensity units rather than as a
CSS filter: the viewer builds a 256-entry lookup table per slice, mapping the
stored 8-bit value back to its real range before applying the window. The
measurement tool reads `PixelSpacing` from the DICOM headers (0.273 mm/px on
the PD series, 0.199 mm/px on T1), so in-plane distances are true
millimetres. Distances between slices are not measured.

## Privacy

Patient identifiers are not included. The original DICOM files carry name and
date of birth in their headers and are deliberately not part of this
repository; `manifest.json` holds only study date, laterality and acquisition
parameters.

## Not a diagnostic tool

Display images are 8-bit and lossy relative to the source in dynamic range.
This is for looking at and learning from a scan, not for reading one.
