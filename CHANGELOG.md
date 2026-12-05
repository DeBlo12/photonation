# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/). Each merged pull request that
adds features is a minor release and each fix-only one a patch release;
changes to CI alone are not released.

## [Unreleased]

## 0.27.1 - 2026-12-05

### Fixed

- Dependencies: url 2.5.9, which fixes a stack overflow on nested `blob:` URLs
  (RUSTSEC-2026-0592; it reaches Photonation only through eframe's link
  opener), and pin-project-lite 0.2.19 in place of the yanked 0.2.17.

## 0.27.0 - 2026-11-16

### Added

- **Check for Updates** (the Photonation menu on macOS, Help elsewhere): asks
  GitHub for the latest release and shows what changed in it. **Install Update**
  downloads the release's installer, checks it against the size and SHA-256
  GitHub recorded for it, and puts it in place: on macOS the app is replaced and
  restarts, on Windows the installer opens as Photonation quits. Preferences,
  presets, models and edits stay as they are. Nothing is checked unless the item
  is chosen, and a copy built from source is pointed to the release's page
  instead. It has something to find once a release with installers is published.

### Changed

- Dependencies: moxcms 0.9.2 (colour management fixes), tract-onnx 0.23.10,
  trash 5.3.0 and rfd 0.18.0.

## 0.26.1 - 2026-11-07

### Fixed

- The changelog links 0.26.0 to its tag, and Unreleased now compares from it.

## [0.26.0] - 2026-11-07

### Added

- **People masks**: the Masks panel has the same People section as the Remove
  panel. A click on a person makes a brush mask of them, and ⇧-click adds them to
  the selected mask's brush. The mask is ordinary painted strokes with a soft
  edge, so the brush refines it and the model isn't needed afterwards.

- Model cards link each model's own page (*About LaMa*, *About RF-DETR Seg
  Medium*), where its makers describe it, besides the page the download is on;
  so does a working model's status line.

### Changed

- A person's outline is traced four times finer than the model's mask (was twice),
  so its steps are about 14 px on a 24 MP photo.

## 0.25.0 - 2026-11-07

### Added

- **Select People** in the Remove panel: an RF-DETR segmentation model outlines
  the people in the photo, and a click removes one (⇧-click adds them to the
  selected removal). The person becomes ordinary brush strokes with a small
  margin, so the removal edits and saves like a painted one and needs no model
  afterwards. The model (`rfdetr-seg-medium.onnx`, 138 MB, Apache-2.0) is a
  separate download, like LaMa, and runs on this computer only.

### Changed

- The Remove panel's model card says, before anything is downloaded, what each
  model does, who made it, what it learned from, its file and size, its licence
  and what that allows, where it comes from and its SHA-256. Only the Download
  button then opens the file in the browser; Photonation downloads nothing itself.
  A working model's line links its licence.
- A download kept under its own name is found for each model separately: files
  named `rfdetr…` are people models, any other ONNX file an inpainting model.

### Fixed

- The Remove help page no longer says fills are computed again when a photo is
  reopened; since 0.24.0 they come back from disk.

## 0.24.1 - 2026-11-07

### Fixed

- The changelog's comparison links no longer point at versions that were never
  tagged: 0.21.0, 0.22.0 and 0.24.1 have none, and 0.24.0 now compares with 0.20.0.

## [0.24.0] - 2026-11-06

### Added

- Removal fills are kept on disk, so reopening a photo, even after a restart, shows
  them at once instead of computing them again. The cache stays under 2 GB, in the
  `fills` folder next to the thumbnails.

## 0.22.0 - 2026-11-06

### Added

- A true full screen. **View › Full Screen Photo** (⌃F on a Mac, `F` on Windows and
  Linux), or the new button in the toolbar, shows the photo alone on the whole screen,
  on black, with every panel hidden. Zoom, Compare, the arrow keys, ratings and flags
  still work; the same key or `Esc` leaves. On Windows and Linux, **View › Full Screen Window** (`F11`) makes the window
  full screen with its panels, as macOS's own item does.

## 0.21.0 - 2026-11-06

### Added

- A brush for masks. **+ Brush** paints a mask straight on the photo, with Size,
  Feather and Flow, and the adjustments follow the stroke as you paint. Erase, or
  hold Option (Alt on Windows and Linux), to take away from it; `[` and `]` change
  the size. A mask keeps one brush, which combines with its gradients like any
  other shape. Older versions can't read a photo's sidecar once a mask on it has
  a brush: they say so and open the photo without its edits, and editing it there
  would replace them.
- Gradients can be drawn on the photo. After **+ Linear** or **+ Radial**, drag on
  the photo to place the new shape: a linear gradient runs from full effect where
  you press to none where you let go, and a radial one grows as a circle from its
  centre. Its handles still adjust it, and it starts in the usual place if you
  don't drag.

### Changed

- Exports and other CPU renders with masks are faster: masks that can't reach a
  row of the photo are skipped there, and local Saturation no longer makes a second
  trip through Oklab where a colour control is set. With both, a few pixels may
  land one output level from where they were (about 1 sample in 400 at 16 bits, 1
  in 100 000 at 8 bits), which isn't visible.

### Fixed

- Masks while comparing: the tint stays on the Edited side, since the Original has
  no masks, and a drag on the divider moves only the divider. It used to also edit
  a mask or removal under it, or pan a zoomed photo. While a tool is open, grab the
  divider by its knob, so the tool still works right next to the line.

## [0.20.0] - 2026-11-06

### Added

- **Open Photo…** opens one raw file, with the rest of its folder in the
  filmstrip, alongside **Open Folder…**. The toolbar's **Open** button, the File
  menu and the welcome screen offer both (⇧⌘O, or Ctrl+Shift+O).

## [0.19.0] - 2026-11-06

### Added

- Opening a folder that holds only folders, such as one per month, now shows
  an overview of the ones with raw photos, with a cover and how many photos
  each holds, instead of saying there are no raw files. Click one to open it;
  the path in the toolbar leads back up. A folder with photos of its own too
  opens on them, with a button that shows the folders inside.
- A light mode. The app now follows macOS or Windows between dark and light,
  also when the system switches while it runs. Light mode uses warm Paper
  surfaces with a neutral mid-grey behind the photo, so the surfaces do not
  skew how it looks. **Settings › General › Appearance** can keep the app in
  Light or Dark instead of following the system.
- On macOS 26 and later the window is Liquid Glass, with the inspector and the
  filmstrip as glass panes on it, so the desktop and other windows show through.
  Only the photo is solid, with a small border.

### Changed

- The inspector now runs the full height of the window, with the filmstrip
  beside it.

- Faint text in dark mode is a little brighter, so it stays readable on
  controls.

### Fixed

- Clicking a photo in the filmstrip or grid, or opening a folder, no longer
  counts as editing the photo that opens. Merely looking at a photo with
  Lightroom edits wrote a Photonation sidecar that then took over from the
  XMP, and looking at one whose sidecar could not be read deleted that sidecar.

## [0.18.0] - 2026-11-04

### Added

- Lens corrections on a new **Lens Corrections** card: **Enable Profile
  Corrections** straightens distortion and brightens vignetted corners with
  the lens's profile, **Remove Chromatic Aberration** lines up the colour
  channels, and Distortion and Vignetting sliders set how much of the
  profile to apply, with manual ones on top. Profiles come from the Lensfun
  database (CC BY-SA 3.0, credited in About), included so they work
  offline. The corrected photo is enlarged just enough to fill its frame;
  masks and removals stay on what they cover. Lightroom's lens corrections
  now import, and `photonation info` names the profile found
  (`photonation edit --lens-profile` turns it on).

- Noise reduction on the Detail card: **Luminance** smooths grain,
  **Detail** keeps fine texture, **Color** removes coloured speckles and
  blotches. It runs before Texture and Clarity and matches between previews
  and exports. Lightroom's noise reduction now imports. On the graphics card
  it adds about 13 ms to a 1600 px preview.

- Straighten by drawing a line: in the crop tool, turn on **Level** (or hold
  Ctrl/⌘) and drag along the horizon or something upright, and the frame
  turns to make it level or plumb. **Auto** finds the horizon or the
  verticals itself and levels the photo by them (up to 20°), and leaves it
  alone when the photo has no clear straight lines.

- On macOS the menus are in the system menu bar, as in other Mac apps, with
  About, Settings and Quit in the Photonation menu and a new Window menu. Windows
  and Linux keep them in the window. Resting on a preset in the Mac menu no longer
  previews it; the Presets card still does.
- A macOS installer: `packaging/macos/build-installer.sh` builds
  `Photonation.app`, with the `photonation` CLI inside, and a disk image to drag
  it to Applications from. It ships the same licence texts as the Windows
  installer, says how to approve the first launch when the app isn't notarized,
  and can sign and notarize with a Developer ID.

### Changed

- The About window shows the copyright, the GPL's no-warranty notice and
  links to the licence, this version's source code and the third-party
  licences; `photonation --version` prints the same notice.
- The Windows installer ships `THIRD-PARTY-LICENSES.txt`, the licence texts
  of every compiled-in crate, generated with cargo-about.
- On macOS, photos and presets go to the Trash without asking for permission to
  control Finder, and much faster. macOS may not offer Put Back for them; drag
  them out of the Trash instead.

### Fixed

- In narrow windows the toolbar's photo details no longer run under the
  buttons on the right, or take their clicks. The camera summary goes first,
  then the file name shortens, then the colour labels go; they stay in the
  Library menu.
- Saving an edit while a photo's thumbnail was loading no longer decodes and
  renders that thumbnail twice.

## [0.17.1] - 2026-11-01

### Changed

- Straightened crops and removals preview on the graphics card too, so
  every preview renders there: a straightened 24 MP photo previews in about
  10 ms instead of 470 ms on the CPU, one with removals in about 11 ms
  instead of 330 ms. Slider drags on those photos are as smooth as on any
  other. ([#26](https://github.com/DeBlo12/photonation/pull/26))

## [0.17.0] - 2026-11-01

### Added

- Highlight reconstruction (process 2): where the sensor clipped one or two
  colour channels, the others rebuild the detail, about a stop more of it.
  Clouds, bright skies and white walls keep their gradients when
  Highlights or Whites pull them down, bright colours that process 1
  clipped keep their colour, and blown areas stay neutral. New photos use
  it; photos edited before keep their look and offer **Update to Process
  2** in the inspector. Previews render it on the GPU as well.
  ([#25](https://github.com/DeBlo12/photonation/pull/25))

## [0.16.0] - 2026-11-01

### Added

- Presets: a Presets card at the top of the inspector and Edit › Apply
  Preset. Resting the pointer on a preset shows it on the photo; a click
  applies it to the photo and every selected one. A preset sets only the
  settings it was saved with, so one with Exposure leaves Contrast alone.
- Ten built-in looks (Natural, Vivid, Punchy, Soft, Faded, Warm Film, Cool
  and three black & white ones) that keep each photo's white balance and
  exposure corrections.
- New Preset… saves the photo's settings, with a checklist of what to
  include, as a JSON file in the presets folder; a user preset can be
  deleted from its context menu.
- Import Presets… adds Lightroom develop presets (`.xmp`) and Photonation
  presets, applying just the settings each holds and naming what had to be
  left out (profiles, grain and the like).
- Copy Settings… (Ctrl/⌘+Shift+C) with Lightroom's checklist of settings,
  and Paste Settings (Ctrl/⌘+Shift+V) onto the photo and every selected one.
- A Help page on presets and copying settings.

### Changed

- Lightroom black & white edits import as Saturation −100 instead of being
  left out; the per-colour mix and toning are named as not imported.
  ([#23](https://github.com/DeBlo12/photonation/pull/23))

## [0.15.1] - 2026-10-31

### Changed

- Without a generative model, the Remove panel links the LaMa download, shows
  its SHA-256 to check it against, opens the models folder and checks again
  without a restart. The download can keep its own name
  (`lama_fp32.onnx`) when it is the only model in the folder.

### Fixed

- With the masks, crop or Remove tool open, the grid button (or G, N, the
  filter chip) flashed the grid for a moment and closed it again. Now the
  grid waits: a message names the tool to finish first, and its panel is
  outlined. ([#20](https://github.com/DeBlo12/photonation/pull/20))

## [0.15.0] - 2026-10-31

### Added

- Culling: rate photos 0–5 stars (0–5, `]` `[`), pick (P), reject (X) or
  unflag (U) them and give them a colour label (6–9), from the keyboard,
  the stars next to the photo name or the new Library menu. Ratings are
  saved in the sidecar at once and are not edits. Ratings and labels from
  Lightroom XMP sidecars come along.
- Auto-advance moves to the next photo after a rating or flag.
- Filter (stars, flag, label, edited) and sort (file name, capture time,
  rating, edited first); the filmstrip, ← → and batch export follow them.
- Grid view (G) with Ctrl/⌘- and Shift-click selection, Select All and a
  thumbnail size slider; ratings apply to every selected photo.
- Survey view (N): 2–8 selected photos side by side, rated one at a time.
- Library › Move Rejected Photos to Recycle Bin (Trash on a Mac) moves the
  rejects and their sidecars to the bin after asking.
- The filmstrip shows stars, flags and labels while open, and a scroll bar
  while it moves: drag it to cross a long folder, with the photo's name and
  date shown as you go.
- Export can cover the selected or the shown photos.

### Changed

- Thumbnails show the camera's embedded preview at once, then
  Photonation's rendering, which is kept in a disk cache (up to 512 MB) so
  folders open with their renders next time.
  ([#19](https://github.com/DeBlo12/photonation/pull/19))

## [0.14.0] - 2026-10-31

### Added

- Curves draw the photo's histogram behind the curve: brightness behind the
  parametric and RGB curves, the channel itself behind the red, green and
  blue ones.

### Fixed

- Curve points follow the pointer for the whole drag; before, they stopped
  after the first few pixels. A quick drag on a point moves it instead of
  adding a new one, and dragging a point placed right next to another no
  longer crashes the editor. ([#18](https://github.com/DeBlo12/photonation/pull/18))

## [0.13.0] - 2026-10-31

### Added

- Help ▸ Keyboard Shortcuts lists every shortcut.

### Changed

- The Help popover is replaced by a Help window: the ? button, Help ▸
  Photonation Help or F1 opens a window with one page per feature, listed
  on the left: getting started, how a photo is developed (the order of the
  steps), each adjustment card, masks and mask groups, crop and straighten,
  Remove, compare and zoom, export (formats, colour spaces, file name
  templates, metadata), Settings, Lightroom import and the keyboard
  shortcuts. It opens on the page of the tool in use (masks, crop, Remove,
  the export sheet or Settings) and otherwise where it was left; Esc
  closes it. ([#16](https://github.com/DeBlo12/photonation/pull/16))

## [0.12.0] - 2026-10-31

### Added

- GPU previews: the editor renders previews with wgpu compute shaders,
  about 30–40 times faster than the CPU on a 24 MP photo (≈10 ms at
  1600 px, with or without masks; ≈16 ms with Texture and Clarity),
  identical to the CPU render but for rare one-level differences.
  Straightened crops and removals still render on the CPU, as do exports.
  `PHOTONATION_GPU_RENDER=off` turns it off.
  ([#15](https://github.com/DeBlo12/photonation/pull/15))

## [0.11.0] - 2026-10-31

### Added

- Photonation look: the editor keeps Photomator's layout (photo first, a
  rounded inspector floating at the right) in the brand's colours and type.
  Surfaces lean toward Ink, Photon amber marks what is on (tools, switches,
  slider fills, selections, the Export button, with Ink text on amber), text
  is Paper, and the bundled Inter and Sora fonts replace the system font on
  every platform. The welcome screen shows the iris and the wordmark.
- Help: a ? button in the toolbar opens a popover that explains how a photo
  is developed (the order of the steps) and what each card, slider, mask,
  crop, removal and export setting changes. Toolbar tooltips now say what
  each tool does, and appear on disabled tools as well.
- Settings (File ▸ Settings…, Ctrl+, / ⌘,): choose the graphics processor
  (automatic, integrated first, software, or a specific adapter; applied at
  the next start), a default export folder (where the folder dialog starts,
  or where exports go without asking), and the format, size, colour space,
  file name and metadata new exports start with. Saved between launches.
- Menu bar with File, Edit, View and Help menus listing every action and its
  shortcut, and an About window.
  ([#14](https://github.com/DeBlo12/photonation/pull/14))

## [0.10.0] - 2026-10-31

### Added

- Windows installer: `packaging\windows\build-installer.ps1` builds
  `photonation-<version>-windows-x64-setup.exe` (Inno Setup), a per-user
  install with a Start menu entry, an optional desktop shortcut, the CLI
  optionally on `PATH`, and an uninstaller. On Windows the editor runs
  without a console window, the toolbar no longer leaves room for macOS
  window buttons, and tooltips and hints show Ctrl and Shift.
- Brand icons: the editor's toolbar, colour pickers, crop, mask and card
  controls draw the Photonation stroke icons (library, crop, layers,
  retouch, rotate, flip, focus) instead of Unicode symbols, crisp at any
  size and the same on every platform. Undo, redo, compare and the gradient
  shapes, which the set lacks, are drawn to its rules.
- App icon: the Photonation iris (Ink) in the title bar, taskbar and Dock,
  embedded in the Windows executable and the installer, with an `.icns`
  for the macOS app bundle. `assets/icon` holds the SVG masters of all four
  variants (Ink, Paper, Photon, Mono); `packaging/icons` regenerates them.
  ([#13](https://github.com/DeBlo12/photonation/pull/13))

## [0.9.0] - 2026-10-28

### Added

- Export metadata: exported JPEG, PNG and TIFF files carry EXIF and XMP with
  the camera, lens, exposure and capture time, the creator and copyright
  (from the raw file or entered in the export sheet, remembered between
  launches) and, only if chosen, the GPS position. The export sheet offers
  All / Copyright Only / None and a checkbox per group;
  `photonation export` takes `--metadata`, `--location`, `--creator` and
  `--copyright`. Orientation is written as normal and the ICC profile is
  kept. `photonation info` also shows exposure compensation, artist,
  copyright and location.
  ([#12](https://github.com/DeBlo12/photonation/pull/12))

## [0.8.0] - 2026-10-28

### Added

- Mask groups: gather masks in collapsible folders in the masks panel, each
  with a name, a visibility switch and an amount that scale every mask in it.
  Drag masks into, out of and between groups, reorder groups, ungroup or delete
  them. Existing sidecars load unchanged. Mask thumbnails and the overlay now
  show a mask's amount (and its group's) and dim while it is hidden.
  ([#11](https://github.com/DeBlo12/photonation/pull/11))

## [0.7.1] - 2026-10-28

### Fixed

- In the masks panel, the selected row's highlight no longer covers the next
  row and the hint below the list; long mask names end in "…" instead of
  running out of the row.
  ([#10](https://github.com/DeBlo12/photonation/pull/10))

## [0.7.0] - 2026-10-28

### Added

- Export file names: the export sheet and `photonation export --name` take
  a name, or a template with `{name}` (original name) and `{n}` (number in
  the batch); the sheet previews the resulting file name.
  ([#9](https://github.com/DeBlo12/photonation/pull/9))

## [0.6.0] - 2026-10-28

### Added

- Object removal: paint over a distraction (Remove panel, `Q`) and it is
  replaced by a content-aware fill (PatchMatch) or, with an installed LaMa
  or MI-GAN ONNX model, a generative fill. Fills are computed in the
  background and cached; removals are stored in the sidecar.
  ([#8](https://github.com/DeBlo12/photonation/pull/8))

## [0.5.1] - 2026-10-28

### Fixed

- The filmstrip scrolls with the mouse wheel and trackpad, anywhere on the
  strip, and keeps the selected photo in view when ← and → change it.
  ([#7](https://github.com/DeBlo12/photonation/pull/7))

## [0.5.0] - 2026-10-27

### Added

- Crop and straighten: a crop tool (R) with aspect ratios, an angle slider and
  dragging outside the frame to turn it. Turned crops render with bicubic
  resampling; masks, the overlay and the eyedropper follow them.
- Photos edited in Lightroom open with their edits: white balance, light,
  presence, colour, curves, colour mixer, colour grading, sharpening and crop
  are read from the `.xmp` sidecar (never written). The editor names edits it
  could not bring along, such as masks.
  ([#6](https://github.com/DeBlo12/photonation/pull/6))

### Fixed

- Compare (◐) shows the original with the edit's crop, so the two line up.

## [0.4.0] - 2026-10-27

### Added

- Point colours: pick up to eight colours in the photo and shift the hue,
  saturation and luminance of everything similar, with adjustable hue,
  saturation and luminance ranges and a "Visualize range" overlay (the Color
  Mixer's Point Color tab). The Mixer tab gets a picker that selects the band
  of a colour clicked in the photo.
  ([#5](https://github.com/DeBlo12/photonation/pull/5))

### Fixed

- Texture and Clarity no longer change by a rounding step depending on how the
  render is split into bands.

## [0.3.0] - 2026-10-27

### Added

- Mask layers: a mask combines up to eight linear and radial shapes with
  Add, Subtract or Intersect, then applies invert and an amount. Sidecars
  with a single shape load unchanged.
  ([#4](https://github.com/DeBlo12/photonation/pull/4))

### Changed

- A layer panel replaces the floating mask window and takes the sidebar's
  place while masking (◎ / `M`): rows with a tinted thumbnail, a summary and
  a visibility switch; drag to reorder, right-click to invert, duplicate,
  move or delete. On the photo, rings mark the selected mask's other shapes
  and pins the other masks.
- The filmstrip rests as a thin strip of tiny thumbnails and opens to full
  size, over the photo, while the pointer is on it or just after the photo
  changes.

## [0.2.0] - 2026-10-27

### Added

- Masks: linear and radial gradients with invert, and local temperature, tint,
  exposure, contrast, highlights, shadows, dehaze and saturation. The desktop
  editor has a mask window (M), draggable handles and a GPU-drawn overlay.
- The desktop editor prefers a discrete GPU, falling back to integrated
  graphics and then software rendering; `PHOTONATION_GPU` overrides the order.
  ([#3](https://github.com/DeBlo12/photonation/pull/3))

### Fixed

- A panic while decoding or rendering one file no longer stops previews,
  thumbnails or exports for the rest of the session.
- Zooming to 1:1 on photos larger than the GPU's texture limit no longer crashes.
- Batch exports from the editor no longer replace existing files.

### Security

- Atomic writes (sidecars, exports) no longer follow symlinks planted at a
  predictable temporary path.
- Sidecar reads are capped at 4 MiB, masks at 32 per photo, and raw file
  dimensions are checked for overflow.

## [0.1.0] - 2026-10-25

### Added

- Raw decoding for Bayer cameras, Fujifilm X-Trans and linear DNG (Apple ProRAW),
  with EXIF orientation and DNG baseline exposure.
- Band-parallel develop pipeline: white balance, exposure, contrast,
  highlights, shadows, whites, blacks, texture, clarity, dehaze, vibrance,
  saturation, parametric and point tone curves, colour mixer, colour grading,
  sharpening.
- Export to JPEG, PNG and TIFF (8/16-bit) in sRGB, Display P3, Adobe RGB and
  ProPhoto RGB with ICC profiles.
- JSON develop sidecars with process versions; undo/redo.
- Desktop editor with viewer, compare, filmstrip, adjustment cards and export.
- `photonation` CLI: `info`, `export`, `edit`.

### Changed

- Licensed under GPL-3.0-or-later.

[Unreleased]: https://github.com/DeBlo12/photonation/compare/v0.26.0...HEAD
[0.26.0]: https://github.com/DeBlo12/photonation/compare/v0.24.0...v0.26.0
[0.24.0]: https://github.com/DeBlo12/photonation/compare/v0.20.0...v0.24.0
[0.20.0]: https://github.com/DeBlo12/photonation/compare/v0.19.0...v0.20.0
[0.19.0]: https://github.com/DeBlo12/photonation/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/DeBlo12/photonation/compare/v0.17.1...v0.18.0
[0.17.1]: https://github.com/DeBlo12/photonation/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/DeBlo12/photonation/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/DeBlo12/photonation/compare/v0.15.1...v0.16.0
[0.15.1]: https://github.com/DeBlo12/photonation/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/DeBlo12/photonation/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/DeBlo12/photonation/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/DeBlo12/photonation/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/DeBlo12/photonation/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/DeBlo12/photonation/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/DeBlo12/photonation/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/DeBlo12/photonation/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/DeBlo12/photonation/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/DeBlo12/photonation/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/DeBlo12/photonation/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/DeBlo12/photonation/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/DeBlo12/photonation/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/DeBlo12/photonation/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/DeBlo12/photonation/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/DeBlo12/photonation/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/DeBlo12/photonation/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/DeBlo12/photonation/releases/tag/v0.1.0
