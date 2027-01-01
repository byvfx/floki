# Floki

[![Rust](https://img.shields.io/badge/Rust-1.92+-orange.svg)](https://www.rust-lang.org)
[![egui](https://img.shields.io/badge/GUI-egui-blue)](https://github.com/emilk/egui)
[![wgpu](https://img.shields.io/badge/wgpu-Native-green.svg)](https://wgpu.rs)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Floki-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/byvfx)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-lockup-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/readme-lockup-light.png">
  <img alt="Floki · BYVFX" src="docs/images/readme-lockup-dark.png" width="595">
</picture>

**Inspect, compare, and play multi-layer image sequences with color-accurate OCIO viewing.**

## Download

Prebuilt binaries are on [GitHub Releases](https://github.com/byvfx/floki/releases/latest). Those artifacts are the self-contained vendored-OCIO builds.

| Platform | Binary |
| --- | --- |
| Linux x86_64 | [`floki-linux-x86_64`](https://github.com/byvfx/floki/releases/latest/download/floki-linux-x86_64) |
| macOS Apple Silicon | [`floki-macos-arm64`](https://github.com/byvfx/floki/releases/latest/download/floki-macos-arm64) |
| Windows x86_64 | [`floki-windows-x86_64.exe`](https://github.com/byvfx/floki/releases/latest/download/floki-windows-x86_64.exe) |

Documentation: <https://byvfx.github.io/floki/>. Brand kit: [`brand/BRAND.md`](brand/BRAND.md).

**Floki** is a fast, hardware-accelerated Rust GUI application tailored for Technical Directors, Compositors, and LookDev Artists who need to deeply inspect and compare multi-layered OpenEXR files. 

Powered by `egui`, `wgpu`, and the pure-Rust `exr` crate, it allows you to instantly view dense pixel data, isolate color channels, explore unbounded floating-point histograms, and stack renders as layers to composite and pixel-perfect diff them against each other — all rendered natively on your GPU — as well as **play image sequences in real time**.

![Floki viewer](assets/floki_base.png)

---

## Key Features

### Hardware-Accelerated Rendering
* **Vulkan/Metal/DX12 Backend:** All image exposure scaling, gamma correction, sRGB mapping, and difference-matte compositing are executed via custom WGSL shaders on the GPU.
* **GPU-Required Pipeline:** All rendering runs on the GPU via `wgpu` (Vulkan/Metal/DX12); a working GPU and driver are required to launch. *(An internal CPU render path exists for contact-sheet thumbnails and headless tests — it is not a runtime fallback for a missing GPU.)*

### Layers & Compositing
Every EXR you open becomes a **layer** in an ordered stack — there is no special "first" image and no separate reference slot. Drop files onto the window, use `File ▸ Open EXR...`, or hit **➕ Add source…** in the panel; stack as many as the shot needs.
* **Per-layer controls:** visibility and **solo** sit in the row gutter; the row's `⋮` menu holds blend mode (Over, Under, Add, Multiply, Screen), opacity, the **pass/AOV picker** for that layer's source, a pixel-aspect override, reorder, and remove. **Duplicate layer** gives you a second view of the same source with no extra decode — useful for comparing two AOVs of one render against each other.
* **Timeline tracks:** each layer is a clip on a shared frame axis. Drag a clip to slide that layer against the global playhead (or type an exact offset) to line up takes that start on different frames; a fill strip under each track shows what is resident in the cache.
* **The current layer** — click a row's name — is what the histogram and the contact sheet act on, and it is what pane A shows in a compare. Channel isolation and the tone controls are *global* view settings: they apply to the whole view, not to the selected row. The pixel readout follows whatever is actually on top — the composite's topmost drawable layer in Stacked mode, pane A's layer in a compare. The composite keeps rendering underneath.
* Toggle the panel from **View ▸ Layer tracks**.

![Layers panel](assets/floki_layers.png)
*The Layers panel — an ordered stack of sources with per-layer blend, opacity, solo and trim, laid out as timeline tracks over a shared frame axis.*

![AOV picker](assets/floki_aov_picker.png)
*Each layer picks its own pass, so one render's AOVs can be stacked, blended, and compared against each other.*

### Image-Sequence Playback
Open one frame of a numbered sequence (e.g. `render.0101.exr`) and play the whole shot — Floki is a review player, not just a still viewer.
* **Transport & timeline:** Play/pause, step, reverse, and stop-in-place, with a scrubber/timeline that highlights the trimmed region and marks any missing frames (holes). Editable target fps with a live measured-fps readout.
* **Loop & pacing:** Loop, Once, or Ping-Pong; choose **Stutter** (play every frame; fps drops under load) or **Drop-frames** (hold the wall-clock rate; skip frames) pacing.
* **In/out trim:** Set in/out points to review just a section — the cache and playback respect the trim.
* **Smart cache:** A byte-budgeted ring keeps decoded frames resident in RAM within a *live* memory budget, so scrub-backs and loops are instant and playback degrades gracefully instead of crashing under memory pressure.
* **On-screen pass while playing:** Playback and scrub decode the pass currently on screen, not always the beauty. The beauty/first pass still uses the beauty or proxy path; any other pass that lives in its own EXR part is decoded with `load_layer` (or a proxy of that pass). A full decode is used when the layers on one source want different passes, or when those passes share a single part. Pausing re-decodes the playhead in full so the pixel readout and AOV switch stay accurate.
* **Eager precache:** Optionally cache the whole in/out range up front — a green fill bar under the scrubber shows what's resident — so the span plays and loops with the decoder idle.
* **Live render-watch:** Watch the sequence folder and pick up frames as a render writes them (new frames extend the range; re-rendered frames refresh), optionally parking the playhead on the newest frame.

<!-- TODO(#362): playback clip. Attach assets/gif_frames/floki_playback_readme.mp4 to a PR
     comment and paste the user-attachments URL in place of this block — a repo-relative
     <video> is stripped by GitHub's sanitiser and raw.githubusercontent.com video is blocked,
     so the attachment URL is the only route that renders. Caption to restore with it:
     *Real-time sequence playback — the scrubber highlights the trimmed in/out region, the
     green bar shows the cached range, and target/measured fps read out live.* -->

### Deep Inspection
* **Precision Pixel Sampling:** Hover over any pixel to reveal exact floating-point values (R, G, B, A) regardless of bit-depth (F16, F32, U32).
* **Persistent Swatches:** `Shift + Click` on the image to drop a permanent color swatch into your toolbelt for cross-referencing.
* **Metadata Explorer:** Cleanly displays embedded EXR attributes (like V-Ray/Arnold custom tags), passes, and bounding box data in collapsible panels — the current layer's source first, then the rest of the stack, so a mixed-format comp can be read top to bottom in one place.
* **Contact Sheet:** Press `T` (or **View ▸ Contact Sheet**) to see every AOV and pass of the current layer's source as a scrollable grid of thumbnails. Click a cell to point that layer at the pass — the fastest way to go from "what is in this render" to looking at it.

![Contact sheet](assets/floki_contact_sheet.png)
*Contact sheet — every AOV and pass of the current layer as a thumbnail grid; click one to switch the layer to it.*

### Comparison
With more than one layer in the stack, a **Compare** picker appears in the toolbar. Outside **Stacked**, side A is the **current layer alone** — not the composite — and the **vs:** picker chooses which layer it is shown against, so changing the current layer changes what you are comparing.
* **Stacked:** the ordinary composite — layers blended in stack order by their own blend modes and opacities.
* **Wipe:** split-screen slider for boundary checks, with adjustable centre, rotation angle, and divider-line opacity — drag the on-image handle, or scroll it to rotate. Wipes at any orientation.
* **Side-by-Side:** the two panes glued into a continuous panorama sharing one camera, so panning and zooming stay synchronized. **Normalize Size** matches the compare layer's height to pane A's when the two are different formats.
* **Diff:** renders the magnitude of the difference as a false-colour heat map to spot fractional floating-point discrepancies. Choose the colormap (black-body, grayscale, turbo, viridis, magma, inferno) or build a custom multi-stop gradient in the editor; select the magnitude metric (max channel, Rec.709 luminance, or per-channel RGB); set a noise-floor threshold to ignore sub-threshold noise; and read values off the on-screen legend.
* **Blink:** alternates the two panes on a timer, with an adjustable interval from 0.05 s to 5 s. It runs on its own clock, so it keeps flipping while you pan, zoom, and sample.

The comp toolbar stays a single row: each arrangement's parameters live behind its own `Wipe ▾` / `Diff ▾` menu, next to the picker that selected it.

![Wipe compare mode](assets/floki_wipe.png)
*Wipe — drag the divider at any angle to check the current layer against any other layer in the stack.*

![Side-by-side compare mode](assets/floki_sidebyside.png)
*Side-by-side — both panes share one camera for synchronized panning and zooming.*

![Diff matte](assets/floki_diff.png)
*Diff — the magnitude of the difference as a false-colour heat map, with the value legend on-screen.*

### Image Analysis
* **Dynamic Luminance Histogram:** Real-time histogram mapped to Exposure Values (EV stops). Effortlessly spot floating-point highlights over `1.0` using the Logarithmic view.
* **Log view:** switch the histogram to a logarithmic scale to pull detail out of the shadows without losing the highlights above `1.0`.
* **Channel Isolation:** Quickly isolate `R`, `G`, `B`, `A`, or view `RGB` composite with single-key shortcuts.

![Luminance histogram](assets/floki_hist.png)
*EV histogram — the current layer's luminance mapped to exposure stops, so highlights over 1.0 stay visible instead of clipping off the end.*

### Color Management
* **OpenColorIO:** Point Floki at a config and pick the display/view transform to see your footage in the right space; it auto-enables when a config loads and can be toggled on/off from **Color Management**. The transform runs on the GPU and can optionally be baked to a 3D LUT for smoother pan/zoom on weaker GPUs. The default and vendored builds link a native OpenColorIO. `--no-default-features` still compiles the `floki-ocio` crate, but every OCIO call returns `NotCompiled`, so only the built-in transforms and `.cube` LUTs work. See [Installation & Building](#installation--building).
* **3D LUT Support:** Load Adobe `.cube` 3D LUTs and apply them in real time on the GPU as a display transform, alongside the built-in Exposure/Gamma/sRGB controls.

![OpenColorIO color management](assets/floki_ocio.png)
*Color Management — point Floki at an OCIO config and pick the display/view transform; the transform runs on the GPU.*

### Customizable Viewport Background
* **Background Modes:** Replace the default transparency checkerboard with a checkerboard (custom cell colours and size), a solid colour, or a multi-stop gradient at any angle — set from **View ▸ Viewport Background**. Save named presets that persist across sessions. The background composites consistently across the GPU and OCIO display paths.

### Snapshot & Review
* **Snapshot to Clipboard:** Copy exactly what's on screen to the system clipboard with `Cmd/Ctrl + Shift + S` (or **View ▸ Snapshot to Clipboard**) — background, compare mode, OCIO, and annotations all included. Optionally also save a timestamped PNG to `~/.floki/snapshots/`.
* **Annotation Overlay:** Mark up the view with arrows, boxes, a freehand pen, and text labels (adjustable colour and stroke width) before snapshotting. Annotations anchor to image pixels so they track pan/zoom, support undo/redo and clear-all, and are flattened into the snapshot automatically.

![Annotation overlay](assets/floki_annotation.png)
*Annotation overlay — arrows, boxes, freehand pen, and text labels anchor to image pixels and flatten into the snapshot.*

### Batch Tooling
* **EXR Header Converter:** Bulk-rename channels across an entire directory to standard RGBA — available both as an in-app Tools window and a headless `convert_dir` CLI, parallelized across CPU cores via `rayon` with live progress and cancellation.

### High-Performance UI
* **Immediate-Mode UI:** Built on `egui` for a responsive, minimal-overhead interface.
* **Light / Dark / System Themes:** The interface defaults to a neutral obsidian studio chrome — silver focus, no brand color in the viewing room. Switch Light, Dark, or System from the **Theme** menu; `System` tracks the OS setting live. The choice persists across sessions. **Help ▸ About Floki** shows the version, license, and links to the repository, releases, and docs.
* **Recent Files:** `File ▸ Open Recent` opens a recent EXR as a new layer. If that file is already in the stack it focuses the layer it is already on instead of loading a second copy — use **Duplicate layer** when you want a second view of the same source.
* **Drag & Drop Loading:** Drop EXRs anywhere on the window to add them to the stack — a single overlay confirms the drop, and dropping several at once adds them all, in drop order. A file already in the stack focuses its existing layer rather than adding a duplicate.
* **Persistent State:** Remembers your UI layout, recent files list, theme, preferences, and the layer stack across sessions. Each layer is restored from its path, name, AOV, blend, opacity, visibility, solo, trim, and pixel-aspect override; a file that has moved or been deleted is skipped.
* **Software Tone Mapping:** Apply Exposure, Gamma, and sRGB transforms instantly without altering the underlying raw data.
* **Resource Monitor:** A discrete status-bar readout tracks floki's own memory footprint and system RAM, plus live GPU **VRAM** usage on macOS — handy when loading heavy EXRs or sequences. It samples about once a second and tucks into the bottom-right. (The VRAM figure is macOS/Metal only for now; Windows and Linux show RAM.)

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `F` | Frame Image (Reset Zoom & Pan to fit screen) |
| `R` | Isolate Red Channel |
| `G` | Isolate Green Channel |
| `B` | Isolate Blue Channel |
| `A` | Isolate Alpha Channel |
| `C` | View Full RGB (Color) |
| `T` | Show / hide the Contact Sheet |
| `E` | Reset exposure to 0 EV |
| `Shift + G` | Reset gamma to 1.0 |
| `F11` | Toggle fullscreen (hides the menu bar and panels) |
| `Cmd/Ctrl + Shift + S` | Snapshot the current view to the clipboard |
| `Esc` | Cancel the active annotation tool (or exit fullscreen) |
| `Shift + Click` | Sample pixel and save to swatch palette |
| `Scroll Wheel` | Zoom in/out at cursor |
| `Click + Drag` | Pan Image |
| `Drag & Drop` | Drop EXRs anywhere on the window to add them as layers |

With a sequence loaded, the transport keys are live:

| Shortcut | Action |
|----------|--------|
| `Space` | Play / pause |
| `←` / `→` | Step one frame back / forward |
| `I` / `O` | Set the in / out points of the play range |

---

## Installation & Building

Make sure you have [Rust and Cargo](https://rustup.rs/) installed (Rust 1.92 or newer — `egui` 0.34.3 requires it).

On Linux, install the same GUI libraries CI does (`.github/workflows/build.yml`):

```bash
sudo apt-get install -y libxkbcommon-dev libwayland-dev libx11-dev libasound2-dev libudev-dev libgtk-3-dev
```

```bash
# Clone the repository
git clone https://github.com/byvfx/floki.git
cd floki

# Build and run — needs no OpenColorIO installed (see the tiers below)
cargo run --release --no-default-features
```

> **On a clean machine, use `--no-default-features`.** The default build links an
> *installed* OpenColorIO and fails at build time if it can't find one. The flag
> selects the pure-Rust stub backend — no native OCIO, no C++ toolchain —
> which is also what CI builds and lints. Colour management is then limited to the
> built-in transforms; see the three tiers below to get full OCIO. Launching still
> needs a GPU that supports `FLOAT32_FILTERABLE`.

### Color management (OpenColorIO)

`floki-ocio` is always linked. The cargo features choose its backend; they do not
omit the crate. A bare `cargo run` enables the default `system-ocio` feature and
fails at build time without an installed OpenColorIO. `--no-default-features`
compiles the pure-Rust stub: the crate still builds, and every OCIO call returns
`OcioError::NotCompiled`.

| Tier | Command | Needs | Gets you |
|---|---|---|---|
| **Stub** | `cargo run --release --no-default-features` | Rust, and a GPU with `FLOAT32_FILTERABLE` to launch | No OpenColorIO and no C++ toolchain. Built-in transforms and `.cube` LUTs only. **This is what CI builds, lints, and tests.** |
| **System** (default) | `cargo run --release` | An installed OpenColorIO (`OPENCOLORIO_ROOT`, or Homebrew on macOS), a C++ toolchain for the cxx shim and shaderc, `python3`, `make` or `ninja`, and `cmake` (shaderc's build script uses it; `floki-ocio` does not cmake-build OCIO on this tier). Imath headers from `IMATH_ROOT` or Homebrew `imath` when present. | Full OCIO. OCIO is linked, not built from source. |
| **Vendored** | `cargo ocio-run` | A C++ toolchain, `cmake` ≥ 3.14, `make` or `ninja`, `python3`, and the OCIO submodule | Full OCIO, self-contained — what the [release binaries](https://github.com/byvfx/floki/releases) ship. `cmake` builds OCIO here, as well as shaderc. |

**Fast dev — link an installed OCIO (system, the default):** a plain `cargo run --release`
links an OCIO found via `OPENCOLORIO_ROOT` (any OS) or Homebrew (macOS). Imath headers
come from `IMATH_ROOT` if it is set, otherwise from `brew --prefix imath`. This tier does not
cmake-build OCIO; shaderc still needs `cmake`, `python3`, and `make` or `ninja`.

```bash
cargo run --release
```

**Recommended for distribution — self-contained (vendored):** statically builds OCIO 2.4.2
from the vendored submodule, so nothing needs to be installed system-wide. Works the same on
Windows, Linux, and macOS. The first build is slow (minutes); then it's cached.

```bash
# One short command on any OS (cargo alias from .cargo/config.toml):
cargo ocio-run

# …or, to also init the submodule in one shot (requires `just`):
just ocio
```

Prerequisites: a C++ toolchain (MSVC "Desktop development with C++" on Windows; clang/gcc
elsewhere), **cmake ≥ 3.14**, **make or ninja**, **python3**, and the OCIO submodule checked out
(`git submodule update --init --recursive` — done automatically by `just ocio`).

Once running, enable it in **Color Management…** (check *Enable OCIO*). With the config-path
field empty it uses the built-in ACES config, or `$OCIO` if that environment variable is set
(e.g. `OCIO=ocio://studio-config-latest`). See [`floki-ocio/README.md`](floki-ocio/README.md)
for backend/build details.

### Windows quick build (`scripts/run-windows.ps1`)

Because OCIO (and its shaderc dependency) build native code, a Windows dev box needs
`cmake` + `ninja` + `python` + the MSVC toolchain on `PATH`, plus a prebuilt OpenColorIO to
link against for the default `system-ocio` backend. Those tools usually exist but aren't on
`PATH` (cmake/ninja ship inside Visual Studio 2022; python via Anaconda). The helper script
assembles that environment (imports `vcvars64`, prepends the bundled tools, points
`system-ocio` at a vcpkg OCIO) and then runs cargo:

```powershell
scripts\run-windows.ps1 test          # fmt --check, clippy -D warnings, cargo test
scripts\run-windows.ps1               # cargo run --release  (default task)
scripts\run-windows.ps1 run -- "D:\shots\comp.exr"
```

Paths default to a common layout and are overridable via `FLOKI_VCPKG`, `FLOKI_ANACONDA`,
and `FLOKI_VSPATH`. It's a **local dev convenience only** — CI does not use it. Its
`test` task runs `cargo fmt`, `cargo clippy`, and `cargo test` against the default
`system-ocio` backend. CI's Test & Lint job passes `--no-default-features` instead.

## Launching

```bash
floki path/to/frame.exr
```

The first argument is opened through the same path as **File ▸ Open EXR…** and a
drag-and-drop (`open_cli_path` → `open_layer`), after any saved layer stack has been
restored. The file is added as a layer, or the existing layer is focused if that path
is already in the stack. A path that does not exist is shown as `No such file: …` in
the EXR Info panel and logged; nothing is opened. Further arguments are ignored.

### `WGPU_BACKEND`

wgpu reads `WGPU_BACKEND` when it lists adapters, and Floki's startup check uses that
same list. The app needs an adapter with `FLOAT32_FILTERABLE`. If none qualifies it
prints the reason, shows an error dialog, and exits — it does not open a window.

The message depends on what the probe found:

* **No adapter at all.** Unset `WGPU_BACKEND` and try again. A value naming a backend
  this machine does not have leaves the list empty.
* **Adapters, but none with `FLOAT32_FILTERABLE`.** Unset `WGPU_BACKEND` if it is set —
  it may be hiding a capable adapter. If it is not set, try forcing one with
  `vulkan`, `dx12`, or `metal`, or launch Floki on the discrete GPU.

If the probe found a capable adapter but the one eframe then picks lacks the feature,
the log says to set `WGPU_BACKEND` or select the discrete GPU.

## Debugging & Logging

The app initializes [`env_logger`](https://docs.rs/env_logger), so runtime logging is
controlled by the `RUST_LOG` environment variable. Launch the app from a terminal so
log output (written to `stderr`) is visible.

```powershell
# PowerShell — watch the EXR Header Converter work through a batch
$env:RUST_LOG = "floki=debug"
cargo run --release
```

```bash
# bash / zsh
RUST_LOG=floki=debug cargo run --release
```

Useful levels (prefix the target with `floki=` to filter out noisy `wgpu`/`eframe` logs):

| `RUST_LOG` value | What you see |
|------------------|--------------|
| `floki=info` | Conversion start line, final summary (`N of X files converted`), and any errors |
| `floki=debug` | The above plus a line per converted file and any layer left unchanged by the rename guard |
| `info` | Everything at info level, including `wgpu`/`eframe` startup |
| `floki=info,wgpu=warn` | App info logs while silencing graphics-backend chatter |

> **Note:** During batch conversion, files are processed in parallel across CPU cores, so
> per-file log lines appear interleaved/out of order. The count in the final summary is
> authoritative.

## Architecture

A birds-eye view of the workspace. The app ships as a single binary backed by a
library crate (so benches and integration tests can reach the internals), plus a
standalone `floki-ocio` crate that wraps OpenColorIO.

**App shell**
- **`main.rs`** — entry point and `eframe` / `wgpu` initialization.
- **`app.rs`** — the top-level `eframe::App`: window and menus, async EXR + LUT loading, snapshot capture, persistence, and the panel layout that hosts the viewer.
- **`resource_monitor.rs`** — throttled RAM / GPU-VRAM sampler feeding the status-bar readout.

**Image data**
- **`exr_loader.rs`** — threaded OpenEXR decode and logical-layer grouping via the `exr` crate (the load hot path the benches exercise).

**Viewer & rendering**
- **`viewer.rs`** — the heavy lifter: canvas pan/zoom, the five compare modes, pixel sampling, histograms, contact sheets, and the GPU render path (plus a CPU path used for contact-sheet thumbnails and headless tests, not as a missing-GPU fallback).
- **`gpu/`** — the `wgpu` backend: `mod.rs` (pipelines, uniforms, bind groups), `shader.wgsl` (the display / compare / diff / background fragment shader), `ocio_pass.rs` (the two-pass OCIO display transform and blit), `thumbnail.rs` (GPU contact-sheet thumbnails), and `resources.rs` (app-owned `GpuState` and the OCIO pass publisher).
- **`render_math.rs`** — shared tone-mapping math (exposure / gamma / sRGB), unit-tested in one place.

**Visualization & overlays**
- **`gradient.rs`** — reusable multi-stop gradients and the diff colormaps (shared by the heat map and the gradient background).
- **`background.rs`** — the customizable viewport background (checker / solid / gradient), sampled identically across every render path.
- **`annotation.rs`** — the transient arrow / box / pen / text overlay model.
- **`snapshot.rs`** — framebuffer-screenshot capture plus the clipboard / PNG helpers.

**Color management**
- **`color/cube.rs`** — Adobe `.cube` 3D-LUT parsing.
- **`floki-ocio/`** — a standalone crate wrapping OpenColorIO over FFI, with a GLSL→WGSL shader transpiler; always linked (the `system-ocio` / `vendored` features select the native backend).

**Sequence playback**
- **`sequence.rs`** — numbered-sequence detection: parsing, numeric sort, and hole detection.
- **`playback.rs`** — the transport state machine (playhead, loop modes, in/out trim, pacing) and the pure frame-advance logic.
- **`scheduler.rs`** — the pure decode want-list / next-frame scheduler (priority order, prefetch window).
- **`cache.rs`** — the byte-budgeted T1 ring of decoded frames with directional-ring + LRU eviction.
- **`budget.rs`** — the RAM budget math sizing the T1 ring from a live memory sample.
- **`pixels.rs`** — pure pixel access over decoded EXR channels + thumbnail decimation.
- **`prefetch.rs`** — read-ahead file warmer; overlaps the next frame's file read with the current decode via the OS page cache.
- **`proxy_cache.rs`** — persistent on-disk proxy cache (`~/.floki/proxy-cache`), so a scrub proxy's first-touch decode is paid once ever.
- **`tex_upload.rs`** — off-thread comp-texture upload; the paint thread submits a frame and collects a finished GPU texture instead of interleaving and uploading inline.
- **`layer.rs`** — the comp layer stack: ordered layers (blend, opacity, solo, trim, per-layer AOV) and the viewport `Arrangement` (Stacked, Wipe, Side-by-Side, Diff, Blink).

**Tooling & CLI**
- **`tools.rs`** — the multi-threaded EXR Header Converter (batch channel renaming via `rayon`) with progress reporting and `RUST_LOG` logging.
- **`bin/`** — headless helpers: `convert_dir` (batch rename), `inspect_exr`, and `check_types`.

## Acknowledgements

Floki is built and maintained by [Brandon Young](https://github.com/byvfx). Thanks to
everyone who has taken the time to file a bug, share an EXR that broke something, or
send a patch:

- [@VedantMadane](https://github.com/VedantMadane) — made the on-device GPU tests skip
  cleanly when the adapter lacks `FLOAT32_FILTERABLE` instead of failing the run
  ([#228](https://github.com/byvfx/floki/pull/228)).

Floki also stands on a lot of other people's work — chiefly the pure-Rust
[`exr`](https://github.com/johannesvollmer/exrs) crate, [`egui`](https://github.com/emilk/egui)
and [`eframe`](https://github.com/emilk/egui/tree/master/crates/eframe),
[`wgpu`](https://github.com/gfx-rs/wgpu), and [OpenColorIO](https://opencolorio.org/).

## Related projects

- [BIF](https://github.com/byvfx/bif) — Assemble and render OpenUSD scenes in Rust.
- [Comfyless](https://github.com/byvfx/comfyless) — Run ComfyUI workflows on a cloud GPU.

[More experiments and software](https://byvfx.github.io/)

## License

Copyright (C) Brandon Young.

Licensed under the [GNU Affero General Public License v3.0 or later](LICENSE) (AGPL-3.0-or-later).
You may use, change and share it, commercially too, provided that whatever you distribute, or run
for others over a network, with this code in it is released under the same licence, with its source.

Releases made before 2026-12-30 were under the MIT licence, and those copies stay MIT.

Commercial licences, for use in a closed-source product or service, are available: contact
Brandon Young through [byvfx.com](https://byvfx.com).
