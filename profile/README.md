<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gogpu/.github/main/assets/logo.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gogpu/.github/main/assets/logo.png">
    <img src="https://raw.githubusercontent.com/gogpu/.github/main/assets/logo.png" alt="GoGPU Logo" width="180" />
  </picture>
</p>

<h1 align="center">GoGPU</h1>

<p align="center">
  <strong>Pure Go GPU Computing Ecosystem</strong><br>
  1.6M+ lines of code. GPU power, Go simplicity. Zero CGO.
</p>

<p align="center">
  <a href="https://github.com/gogpu/gogpu"><img src="https://img.shields.io/badge/Go-1.27+-00ADD8?style=flat&logo=go" alt="Go Version"></a>
  <a href="https://github.com/gogpu/gogpu/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License"></a>
  <a href="https://github.com/gogpu"><img src="https://img.shields.io/badge/Pure_Go-Zero_CGO-brightgreen?style=flat" alt="Pure Go"></a>
  <a href="https://github.com/gogpu/gogpu/discussions"><img src="https://img.shields.io/github/discussions/gogpu/gogpu?style=flat&labelColor=555&color=blue" alt="Discussions"></a>
  <a href="https://opencollective.com/gogpu"><img src="https://img.shields.io/opencollective/all/gogpu?style=flat&label=sponsors&color=brightgreen" alt="Open Collective"></a>
</p>

---

## Why GoGPU?

**GoGPU is to Go what Flutter is to Dart, Qt is to C++, and JavaFX is to Java** — a professional, complete GPU computing ecosystem, not just a single library. From shader compilation and GPU abstraction to 2D/3D rendering, GUI toolkit with themed widgets, and platform integration — all in **Pure Go with zero CGO**.

Inspired by [this discussion on r/golang](https://www.reddit.com/r/golang/comments/1pdw9i7/go_deserves_more_support_in_gui_development/). Go waited 17 years for a professional graphics ecosystem. We're building it — together with you.

---

## Ecosystem

| | Library | Purpose | Version | Stars | Issues | PRs |
|:-:|:--------|:---------------------------------------------------------------------|:-------:|:-----:|:------:|:---:|
| | | ***Foundation*** | | | | |
| 🧱 | **[gputypes](https://github.com/gogpu/gputypes)** | WebGPU types shared across the ecosystem (the webgpu.h types and members) | [![](https://img.shields.io/github/v/release/gogpu/gputypes?style=flat-square&label=)](https://github.com/gogpu/gputypes/releases) | [![](https://img.shields.io/github/stars/gogpu/gputypes?style=flat-square&label=)](https://github.com/gogpu/gputypes/stargazers) | [![](https://img.shields.io/github/issues/gogpu/gputypes?style=flat-square&label=)](https://github.com/gogpu/gputypes/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/gputypes?style=flat-square&label=)](https://github.com/gogpu/gputypes/pulls) |
| 🧱 | **[naga](https://github.com/gogpu/naga)** | WGSL, SPIR-V and GLSL (preview) → SPIR-V/MSL/GLSL/HLSL shader compiler; DXIL experimental (~534K LOC) | [![](https://img.shields.io/github/v/release/gogpu/naga?style=flat-square&label=)](https://github.com/gogpu/naga/releases) | [![](https://img.shields.io/github/stars/gogpu/naga?style=flat-square&label=)](https://github.com/gogpu/naga/stargazers) | [![](https://img.shields.io/github/issues/gogpu/naga?style=flat-square&label=)](https://github.com/gogpu/naga/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/naga?style=flat-square&label=)](https://github.com/gogpu/naga/pulls) |
| | | ***GPU Core*** | | | | |
| ⚙️ | **[wgpu](https://github.com/gogpu/wgpu)** | Unified Go WebGPU — Pure Go + Rust FFI + Browser (Vulkan/Metal/DX12/GLES/Software, ~404K LOC) | [![](https://img.shields.io/github/v/release/gogpu/wgpu?style=flat-square&label=)](https://github.com/gogpu/wgpu/releases) | [![](https://img.shields.io/github/stars/gogpu/wgpu?style=flat-square&label=)](https://github.com/gogpu/wgpu/stargazers) | [![](https://img.shields.io/github/issues/gogpu/wgpu?style=flat-square&label=)](https://github.com/gogpu/wgpu/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/wgpu?style=flat-square&label=)](https://github.com/gogpu/wgpu/pulls) |
| ⚙️ | **[gpucontext](https://github.com/gogpu/gpucontext)** | Shared interfaces (DeviceProvider, PlatformProvider, EventSource, SurfaceCompositor, DamageReporter) | [![](https://img.shields.io/github/v/release/gogpu/gpucontext?style=flat-square&label=)](https://github.com/gogpu/gpucontext/releases) | [![](https://img.shields.io/github/stars/gogpu/gpucontext?style=flat-square&label=)](https://github.com/gogpu/gpucontext/stargazers) | [![](https://img.shields.io/github/issues/gogpu/gpucontext?style=flat-square&label=)](https://github.com/gogpu/gpucontext/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/gpucontext?style=flat-square&label=)](https://github.com/gogpu/gpucontext/pulls) |
| ⚙️ | **[galloc](https://github.com/gogpu/galloc)** | O(1) offset allocator for GPU memory sub-allocation (~2.6K LOC) | [![](https://img.shields.io/github/v/release/gogpu/galloc?style=flat-square&label=)](https://github.com/gogpu/galloc/releases) | [![](https://img.shields.io/github/stars/gogpu/galloc?style=flat-square&label=)](https://github.com/gogpu/galloc/stargazers) | [![](https://img.shields.io/github/issues/gogpu/galloc?style=flat-square&label=)](https://github.com/gogpu/galloc/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/galloc?style=flat-square&label=)](https://github.com/gogpu/galloc/pulls) |
| | | ***Framework*** | | | | |
| 🖥️ | **[gogpu](https://github.com/gogpu/gogpu)** | Graphics framework, windowing, compositor (ADR-067, ~128K LOC) | [![](https://img.shields.io/github/v/release/gogpu/gogpu?style=flat-square&label=)](https://github.com/gogpu/gogpu/releases) | [![](https://img.shields.io/github/stars/gogpu/gogpu?style=flat-square&label=)](https://github.com/gogpu/gogpu/stargazers) | [![](https://img.shields.io/github/issues/gogpu/gogpu?style=flat-square&label=)](https://github.com/gogpu/gogpu/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/gogpu?style=flat-square&label=)](https://github.com/gogpu/gogpu/pulls) |
| | | ***Graphics*** | | | | |
| 🎨 | **[gg](https://github.com/gogpu/gg)** | 2D graphics, 5-engine smart rasterizer, GPU acceleration (~303K LOC) | [![](https://img.shields.io/github/v/release/gogpu/gg?style=flat-square&label=)](https://github.com/gogpu/gg/releases) | [![](https://img.shields.io/github/stars/gogpu/gg?style=flat-square&label=)](https://github.com/gogpu/gg/stargazers) | [![](https://img.shields.io/github/issues/gogpu/gg?style=flat-square&label=)](https://github.com/gogpu/gg/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/gg?style=flat-square&label=)](https://github.com/gogpu/gg/pulls) |
| 🎨 | **[g3d](https://github.com/gogpu/g3d)** | Pure Go 3D rendering (scene graph, PBR materials, forward renderer, ~16K LOC) | [![](https://img.shields.io/github/v/release/gogpu/g3d?style=flat-square&label=)](https://github.com/gogpu/g3d/releases) | [![](https://img.shields.io/github/stars/gogpu/g3d?style=flat-square&label=)](https://github.com/gogpu/g3d/stargazers) | [![](https://img.shields.io/github/issues/gogpu/g3d?style=flat-square&label=)](https://github.com/gogpu/g3d/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/g3d?style=flat-square&label=)](https://github.com/gogpu/g3d/pulls) |
| 🎨 | **[gg-pdf](https://github.com/gogpu/gg-pdf)** | PDF export backend for gg recording | [![](https://img.shields.io/github/v/release/gogpu/gg-pdf?style=flat-square&label=)](https://github.com/gogpu/gg-pdf/releases) | [![](https://img.shields.io/github/stars/gogpu/gg-pdf?style=flat-square&label=)](https://github.com/gogpu/gg-pdf/stargazers) | [![](https://img.shields.io/github/issues/gogpu/gg-pdf?style=flat-square&label=)](https://github.com/gogpu/gg-pdf/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/gg-pdf?style=flat-square&label=)](https://github.com/gogpu/gg-pdf/pulls) |
| 🎨 | **[gg-svg](https://github.com/gogpu/gg-svg)** | SVG export backend for gg recording | [![](https://img.shields.io/github/v/release/gogpu/gg-svg?style=flat-square&label=)](https://github.com/gogpu/gg-svg/releases) | [![](https://img.shields.io/github/stars/gogpu/gg-svg?style=flat-square&label=)](https://github.com/gogpu/gg-svg/stargazers) | [![](https://img.shields.io/github/issues/gogpu/gg-svg?style=flat-square&label=)](https://github.com/gogpu/gg-svg/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/gg-svg?style=flat-square&label=)](https://github.com/gogpu/gg-svg/pulls) |
| | | ***Application*** | | | | |
| 📱 | **[ui](https://github.com/gogpu/ui)** | Enterprise GUI toolkit (27 widgets, 4 design systems, Layer Tree compositor, ~250K LOC) | [![](https://img.shields.io/github/v/release/gogpu/ui?style=flat-square&label=)](https://github.com/gogpu/ui/releases) | [![](https://img.shields.io/github/stars/gogpu/ui?style=flat-square&label=)](https://github.com/gogpu/ui/stargazers) | [![](https://img.shields.io/github/issues/gogpu/ui?style=flat-square&label=)](https://github.com/gogpu/ui/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/ui?style=flat-square&label=)](https://github.com/gogpu/ui/pulls) |
| 📱 | **[editor](https://github.com/gogpu/editor)** | Text/Code editor widget — GPU-accelerated, embeddable (like Monaco) | [![](https://img.shields.io/badge/-early_dev-orange?style=flat-square)](https://github.com/gogpu/editor) | [![](https://img.shields.io/github/stars/gogpu/editor?style=flat-square&label=)](https://github.com/gogpu/editor/stargazers) | [![](https://img.shields.io/github/issues/gogpu/editor?style=flat-square&label=)](https://github.com/gogpu/editor/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/editor?style=flat-square&label=)](https://github.com/gogpu/editor/pulls) |
| | | ***Platform Services*** | | | | |
| 🔧 | **[systray](https://github.com/gogpu/systray)** | Pure Go system tray (Win32/macOS/Linux, zero CGO, ~15.4K LOC) | [![](https://img.shields.io/github/v/release/gogpu/systray?style=flat-square&label=)](https://github.com/gogpu/systray/releases) | [![](https://img.shields.io/github/stars/gogpu/systray?style=flat-square&label=)](https://github.com/gogpu/systray/stargazers) | [![](https://img.shields.io/github/issues/gogpu/systray?style=flat-square&label=)](https://github.com/gogpu/systray/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/systray?style=flat-square&label=)](https://github.com/gogpu/systray/pulls) |
| 🔧 | **[audio](https://github.com/gogpu/audio)** | Pure Go audio engine (WASAPI driver, WAV, Mixer; zero CGO) | [![](https://img.shields.io/github/v/release/gogpu/audio?style=flat-square&label=)](https://github.com/gogpu/audio/releases) | [![](https://img.shields.io/github/stars/gogpu/audio?style=flat-square&label=)](https://github.com/gogpu/audio/stargazers) | [![](https://img.shields.io/github/issues/gogpu/audio?style=flat-square&label=)](https://github.com/gogpu/audio/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/audio?style=flat-square&label=)](https://github.com/gogpu/audio/pulls) |
| 🔧 | **[compose](https://github.com/gogpu/compose)** | Multi-process composition (Unix socket IPC, LZ4, ~10K LOC) | [![](https://img.shields.io/github/v/release/gogpu/compose?style=flat-square&label=)](https://github.com/gogpu/compose/releases) | [![](https://img.shields.io/github/stars/gogpu/compose?style=flat-square&label=)](https://github.com/gogpu/compose/stargazers) | [![](https://img.shields.io/github/issues/gogpu/compose?style=flat-square&label=)](https://github.com/gogpu/compose/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/compose?style=flat-square&label=)](https://github.com/gogpu/compose/pulls) |
| 🎮 | **[gamepad](https://github.com/gogpu/gamepad)** | Pure Go gamepad/joystick input — not yet functional (XInput, evdev, IOKit, W3C Gamepad API planned) | [![](https://img.shields.io/badge/-early_dev-orange?style=flat-square)](https://github.com/gogpu/gamepad) | [![](https://img.shields.io/github/stars/gogpu/gamepad?style=flat-square&label=)](https://github.com/gogpu/gamepad/stargazers) | [![](https://img.shields.io/github/issues/gogpu/gamepad?style=flat-square&label=)](https://github.com/gogpu/gamepad/issues) | [![](https://img.shields.io/github/issues-pr/gogpu/gamepad?style=flat-square&label=)](https://github.com/gogpu/gamepad/pulls) |

**Pure Go** | Zero CGO | Cross-platform

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│              Your Application                               │
├─────────────────────────────────────────────────────────────┤
│   gogpu/ui (GUI)   │   born-ml/born   │   Your Framework    │
├─────────────────────────────────────────────────────────────┤
│  gogpu/gg (2D Graphics)  │  gogpu/g3d (3D Rendering)        │
│   Smart Rasterizer: Scanline│4×4 Tiles│16×16│SDF│Compute    │
│                 ↓ export to ↓                               │
│           gg-pdf (PDF)    gg-svg (SVG)                      │
├─────────────────────────────────────────────────────────────┤
│              gogpu/gogpu (Graphics Framework)               │
│    Windowing, compositor (ADR-067), damage overlay, input   │
│  gogpu/systray   gogpu/audio   gogpu/gamepad (🚧)           │
├─────────────────────────────────────────────────────────────┤
│    gogpu/gpucontext (Shared Interfaces)                     │
│ DeviceProvider, SurfaceCompositor, EventSource,             │
│ DamageReporter, PlatformProvider                            │
├─────────────────────────────────────────────────────────────┤
│    gogpu/gputypes (WebGPU Types, webgpu.h members)          │
│       TextureFormat, BufferUsage, PresentMode, etc.         │
├─────────────────────────────────────────────────────────────┤
│       gogpu/wgpu (Unified WebGPU: Pure Go │ Rust FFI │ WASM)│
├─────────────────────────────────────────────────────────────┤
│                   gogpu/naga (Shader Compiler)              │
│       (WGSL → SPIR-V/MSL/GLSL/HLSL/DXIL)                    │
├─────────────────────────────────────────────────────────────┤
│        Vulkan │ Metal │ DX12 │ OpenGL │ Software            │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Features

| Feature | Description |
|:--------|:------------|
| **Zero CGO** | No C compiler required, simple `go build` |
| **WebGPU API** | Modern, portable GPU abstraction |
| **Smart Rasterizer** | 5 algorithms with per-path auto-selection (scanline, 4×4 tiles, 16×16 tiles, SDF, compute) |
| **GLSL input (preview)** | naga reads Vulkan GLSL 440/450/460 and the GL 3.30 core / ES 3.00 dialects into the same IR it compiles WGSL to; the frontend is a preview — the remaining limits are named in the naga release notes |
| **Triple Backend** | Pure Go (default), Rust FFI (`-tags rust`), Browser WASM — same API, build tag selects |
| **Layered Design** | Use only what you need |
| **webgpu.h Coverage** | The same types and members as webgpu.h; the Rust FFI backend converts them at the C boundary |

---

## Quick Start

```go
package main

import (
    "github.com/gogpu/gogpu"
    "github.com/gogpu/gogpu/gmath"
)

func main() {
    app := gogpu.NewApp(gogpu.DefaultConfig().
        WithTitle("Hello GoGPU").
        WithSize(800, 600))

    app.OnDraw(func(dc *gogpu.Context) {
        dc.DrawTriangleColor(gmath.DarkGray)
    })

    app.Run()
}
```

**Result:** A window with a rendered triangle in ~20 lines of code.

---

## gg + gogpu Integration

Use 2D graphics from **gg** directly in **gogpu** windows — with smart rasterizer auto-selection and GPU-direct rendering (zero CPU readback):

```go
package main

import (
    "log"

    "github.com/gogpu/gg"
    _ "github.com/gogpu/gg/gpu" // Register GPU accelerator
    "github.com/gogpu/gg/integration/ggcanvas"
    "github.com/gogpu/gogpu"
)

func main() {
    app := gogpu.NewApp(gogpu.DefaultConfig().
        WithTitle("gg + gogpu").
        WithSize(800, 600))

    var canvas *ggcanvas.Canvas

    app.OnDraw(func(dc *gogpu.Context) {
        w, h := dc.Width(), dc.Height()
        if canvas == nil {
            var err error
            canvas, err = ggcanvas.New(app.GPUContextProvider(), w, h)
            if err != nil {
                log.Fatal(err)
            }
        }

        canvas.Draw(func(cc *gg.Context) {
            cc.SetRGB(1, 0, 0)
            cc.DrawCircle(400, 300, 100)
            cc.Fill()
        })

        canvas.Render(dc.RenderTarget()) // GPU-direct, zero-copy
    })

    app.Run()
}
```

---

## Related Projects

| Project | Organization | Purpose | Version | Stars | Issues | PRs |
|:--------|:-------------|:--------|:-------:|:-----:|:------:|:---:|
| **[webgpu](https://github.com/go-webgpu/webgpu)** | go-webgpu | Zero-CGO WebGPU bindings (wgpu-native FFI) | [![](https://img.shields.io/github/v/release/go-webgpu/webgpu?style=flat-square&label=)](https://github.com/go-webgpu/webgpu/releases) | [![](https://img.shields.io/github/stars/go-webgpu/webgpu?style=flat-square&label=)](https://github.com/go-webgpu/webgpu/stargazers) | [![](https://img.shields.io/github/issues/go-webgpu/webgpu?style=flat-square&label=)](https://github.com/go-webgpu/webgpu/issues) | [![](https://img.shields.io/github/issues-pr/go-webgpu/webgpu?style=flat-square&label=)](https://github.com/go-webgpu/webgpu/pulls) |
| **[goffi](https://github.com/go-webgpu/goffi)** | go-webgpu | Pure Go FFI library (88-114ns overhead) | [![](https://img.shields.io/github/v/release/go-webgpu/goffi?style=flat-square&label=)](https://github.com/go-webgpu/goffi/releases) | [![](https://img.shields.io/github/stars/go-webgpu/goffi?style=flat-square&label=)](https://github.com/go-webgpu/goffi/stargazers) | [![](https://img.shields.io/github/issues/go-webgpu/goffi?style=flat-square&label=)](https://github.com/go-webgpu/goffi/issues) | [![](https://img.shields.io/github/issues-pr/go-webgpu/goffi?style=flat-square&label=)](https://github.com/go-webgpu/goffi/pulls) |
| **[born](https://github.com/born-ml/born)** | born-ml | Pure Go ML framework (97%+ MNIST) | [![](https://img.shields.io/github/v/release/born-ml/born?style=flat-square&label=)](https://github.com/born-ml/born/releases) | [![](https://img.shields.io/github/stars/born-ml/born?style=flat-square&label=)](https://github.com/born-ml/born/stargazers) | [![](https://img.shields.io/github/issues/born-ml/born?style=flat-square&label=)](https://github.com/born-ml/born/issues) | [![](https://img.shields.io/github/issues-pr/born-ml/born?style=flat-square&label=)](https://github.com/born-ml/born/pulls) |

**[Viridarius](https://github.com/viridarius)** — pure Go parsing runtimes from the same developers: incremental, tree-sitter-compatible parsing for Go tools, zero CGO. Its first runtime, [`treesitter`](https://github.com/viridarius/treesitter), is in early development; the API is not published yet.

**[Aerobasis](https://github.com/aerobasis)** — the Aero Browser Project from the same developers: an enterprise-grade web browser built from scratch in pure Go — own JS engine, own renderer, headless-by-design, zero CGO — in early development, with its UI shell built on GoGPU for GPU-accelerated rendering.

---

## Built with GoGPU

Real applications and games built by others on the GoGPU stack.

- **[goro](https://github.com/kivutar/goro)** — an open Ragnarok Online client recreated in Go on GoGPU: the
  window and presentation path use wgpu (Vulkan, Wayland), the UI is built with `gogpu/ui`, and desktop builds
  stay CGO-free. MIT.
- **[Ironwail-Go](https://github.com/darkliquid/ironwail-go)** — a port of the Ironwail Quake engine from C to
  pure Go (`CGO_ENABLED=0`) on a GoGPU renderer, with desktop and WebAssembly builds. GPL-2.0.
- **[Lens](https://github.com/Pairti-Pty-Ltd/lens)** — a project-based Markdown editor for Git projects on macOS,
  written in Go and drawn with GoGPU (ui, gg, wgpu, gogpu). [Pairti Pty Ltd](https://pairti.com.au) ships it under
  the MIT licence as a signed, notarised Homebrew cask, with Typst PDF preview and export, Pandoc Word export, a
  built-in terminal, Git history, and a local MCP connection for agents; browser hosting via WebAssembly is in
  progress. Its [website](https://lens.pairti.com.au/) thanks the people behind GoGPU.

---

## Tutorials & Articles

We haven't had time to write comprehensive tutorials yet — we've been focused on building the ecosystem itself. But the community has started filling that gap:

### Community Tutorials

🇨🇿 **Pavel Tišnovský** ([root.cz](https://www.root.cz) — Czech Republic's leading tech portal) wrote three in-depth tutorials on GoGPU — the `gg` 2D graphics library and building GUI applications — with 54 working [examples](https://github.com/tisnik/go-root):

1. [Creating 2D/3D Graphics and Animations in Go with GoGPU](https://www.root.cz/clanky/tvorba-2d-i-3d-grafiky-a-animaci-v-go-s-vyuzitim-projektu-gogpu/) — 49 min read. Paths, Bézier curves, transforms, text, animations.
2. [GoGPU Part 2: Gradients, SVG & PDF Export](https://www.root.cz/clanky/tvorba-2d-i-3d-grafiky-a-animaci-v-go-s-vyuzitim-projektu-gogpu-2-cast/) — 39 min read. Gradients, vector export, GUI integration.
3. [Interactive Applications with GUI using GoGPU](https://root.cz/clanky/tvorba-interaktivnich-aplikaci-s-gui-s-vyuzitim-projektu-gogpu/) — ~40 min read. Windowing, ggcanvas, keyboard/mouse input, interactive Bezier editor.

> Articles are in Czech — use [Google Translate](https://translate.google.com/) for other languages. The code examples are universal.

### Our Articles

More on the [GoGPU organization page on Dev.to](https://dev.to/gogpu).

- [A Shader Loop That Never Ran: What GPU Readback Found in gogpu/naga, a Go WGSL Compiler](https://dev.to/gogpu/a-shader-loop-that-never-ran-what-gpu-readback-found-in-gogpunaga-a-go-wgsl-compiler-41ja) — Dev.to
- [gogpu/ui v0.1.54: Flutter's Gesture System in Pure Go — Arena, Recognizers, and All](https://dev.to/gogpu/gogpuui-v0154-we-built-flutters-gesture-system-in-pure-go-arena-recognizers-and-all-31bl) — Dev.to
- [Google Says Go Is Ideal for AI-Assisted Engineering. We've Been Proving It for a Year.](https://dev.to/kolkov/google-says-go-is-ideal-for-ai-assisted-engineering-weve-been-proving-it-for-a-year-2j7p) — Dev.to
- [Extracting a GPU Compositor in Pure Go — Patterns from Flutter and Chromium](https://dev.to/gogpu/gogpu-extracting-a-gpu-compositor-in-pure-go-patterns-from-flutter-and-chromium-9ig) — Dev.to
- [We Built a Pure Go 3D Renderer — Then Embedded It Inside a GUI Widget](https://dev.to/gogpu/we-built-a-pure-go-3d-renderer-then-embedded-it-inside-a-gui-widget-4mo4) — Dev.to
- [gogpu/compose: Multi-Process GUI Composition in Pure Go](https://dev.to/gogpu/gogpucompose-multi-process-gui-composition-in-pure-go-387i) — Dev.to
- [GoGPU: From Idea to 100K Lines](https://dev.to/kolkov/gogpu-from-idea-to-100k-lines-in-two-weeks-building-gos-gpu-ecosystem-3b2) — Dev.to
- [GoGPU Announcement](https://dev.to/kolkov/gogpu-a-pure-go-graphics-library-for-gpu-programming-2j5d) — Dev.to
- [First Pure Go DXIL Generator](https://dev.to/kolkov/we-built-the-first-pure-go-dxil-generator-because-optimizing-the-wrong-path-wasnt-enough-35en) — Dev.to

---

## Status

The ecosystem modules declare **Go 1.27 or newer** — the move landed in December 2026: every released module except galloc and compose declares Go 1.27 (`go 1.27.0`; gputypes v0.9.3 declares `go 1.27`). galloc (v0.2.1) and compose (v0.2.0) still declare `go 1.25` and move on their next release; gamepad has no Go module yet.

| Layer | Component | Status | Description |
|:------|:----------|:------:|:------------|
| Foundation | **gputypes** | ✅ v0.9.3 | WebGPU types shared across the ecosystem (the webgpu.h types and members) |
| Foundation | **naga** | ✅ v0.22.12 | WGSL, SPIR-V and GLSL (preview) → SPIR-V, MSL, GLSL, HLSL shader compiler (DXIL experimental), ~534K LOC |
| GPU Core | **wgpu** | ✅ v0.35.15 | Triple-backend: Pure Go (Vulkan/Metal/DX12/GLES/Software), Rust FFI, Browser WASM; three public packages (root, thin `hal`, `wgputest`); adapter enumeration and hardware identity (UUID/PCI/LUID), ~404K LOC |
| GPU Core | **galloc** | ✅ v0.2.1 | O(1) offset allocator (TLSF-inspired, 256 bins, zero heap allocs) |
| GPU Core | **gpucontext** | ✅ v0.32.3 | Shared interfaces — DeviceProvider, PlatformProvider, EventSource, SurfaceCompositor, DamageReporter |
| Framework | **gogpu** | ✅ v0.56.6 | Graphics framework, windowing, compositor, native printing, ~128K LOC |
| Graphics | **gg** | ✅ v0.52.14 | 2D graphics, 5-engine rasterizer, GPU acceleration, recording, ggcanvas, ~303K LOC |
| Graphics | **g3d** | ✅ v0.1.15 | Pure Go 3D rendering — scene graph, PBR materials, forward renderer, ~16K LOC |
| Graphics | **gg-pdf** | ✅ v0.2.3 | PDF export backend for gg |
| Graphics | **gg-svg** | ✅ v0.2.3 | SVG export backend for gg |
| Application | **ui** | ✅ v0.1.59 | Enterprise GUI toolkit — 27 widgets, 4 design systems, Layer Tree compositor, ~250K LOC |
| Application | **editor** | 🚧 Early dev | Text/Code editor widget — GPU-accelerated, embeddable (like Monaco) |
| Platform | **systray** | ✅ v0.4.3 | System tray — Win32/macOS/Linux, dark mode, notifications, ~15.4K LOC |
| Platform | **audio** | ✅ v0.1.1 | Pure Go audio engine — WASAPI driver, WAV decoder, Mixer |
| Platform | **compose** | ✅ v0.2.0 | Multi-process composition — Unix socket transport, LZ4, pull-based flow, ~10K LOC |
| Platform | **gamepad** | 🚧 Early dev | Pure Go gamepad/joystick input — not yet functional; XInput, evdev, IOKit, W3C Gamepad API planned |

### Platforms

| Platform | Vulkan | DX12 | Metal | GLES | Software | Rust FFI | Browser |
|:---------|:------:|:----:|:-----:|:----:|:--------:|:--------:|:-------:|
| Windows | ✅ | ✅ | — | ✅ | ✅ | ✅ | — |
| macOS | — | — | ✅ | — | ✅ | ⚠️ | — |
| Linux (X11) | ✅ | — | — | ✅ | ✅ | ✅ | — |
| Linux (Wayland) | ✅ | — | — | ✅ | ✅ | ✅ | — |
| **Browser/WASM** | — | — | — | — | — | — | ✅ |

Android/arm64 is in preview (Vulkan); iOS is untested. On macOS, Vulkan is opt-in through MoltenVK (`-tags wgpu_moltenvk`) and not run in CI.

See each project's ROADMAP.md, where it exists, for detailed roadmaps.

---

## Support

GoGPU is free and open source. If you find it useful, please consider supporting continued development:

🥇 **First Sponsor:** [Inkflow](https://opencollective.com/inkflow) ([@omer316](https://github.com/omer316)) — the person who asked "is there a way to support this project?" and then became the answer!

<a href="https://opencollective.com/gogpu/donate"><img src="https://opencollective.com/gogpu/donate/button@2x.png?color=blue" width="200" /></a>

### Backers

<a href="https://opencollective.com/gogpu#backer"><img src="https://opencollective.com/gogpu/backers.svg?avatarHeight=36&width=600" /></a>

### Sponsors

<a href="https://opencollective.com/gogpu#sponsor"><img src="https://opencollective.com/gogpu/sponsors.svg?avatarHeight=60&width=600" /></a>

---

## Star History

<a href="https://starhistory.io">
 <picture>
   <img alt="GoGPU Ecosystem Star History" src="https://api.starhistory.io/png?repos=gogpu/gogpu,gogpu/ui,gogpu/gg,gogpu/wgpu,gogpu/naga&style=comparison" width="800" />
 </picture>
</a>

---

## Contributing

We welcome contributions! See individual repository CONTRIBUTING.md files.

**Areas where we need help:**
- GUI widgets and themes for gogpu/ui
- Cross-platform testing (macOS, Linux)
- WebGPU examples and tutorials
- Documentation

---

## License

All projects are licensed under the **MIT License**.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/gogpu/.github/main/assets/go-love-gpu.png" alt="GO ❤ GPU" width="280" />
</p>

<p align="center">
  <sub>Building the GPU computing ecosystem Go deserves</sub><br>
  <a href="https://gogpu.dev">gogpu.dev</a> · <a href="mailto:info@gogpu.io">info@gogpu.io</a> · <a href="https://github.com/gogpu">GitHub</a>
</p>
