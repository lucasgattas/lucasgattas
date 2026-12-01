<div align="center">

```text
███╗   ███╗██████╗         ██████╗  █████╗ ████████╗████████╗ █████╗ ██╗  ██╗
████╗ ████║██╔══██╗       ██╔════╝ ██╔══██╗╚══██╔══╝╚══██╔══╝██╔══██╗╚██╗██╔╝
██╔████╔██║██████╔╝       ██║  ███╗███████║   ██║      ██║   ███████║ ╚███╔╝ 
██║╚██╔╝██║██╔══██╗       ██║   ██║██╔══██║   ██║      ██║   ██╔══██║ ██╔██╗ 
██║ ╚═╝ ██║██║  ██║██╗    ╚██████╔╝██║  ██║   ██║      ██║   ██║  ██║██╔╝ ██╗
╚═╝     ╚═╝╚═╝  ╚═╝╚═╝     ╚═════╝ ╚═╝  ╚═╝   ╚═╝      ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝
                                                                             
```

<sub><b>Lucas Elias Gattás</b> · developer · São Paulo, Brazil (UTC-3)</sub>

<p><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"> <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL"></p>

</div>

I write the tools an image or audio pipeline is missing, then document what they do. Most of my public work is ComfyUI node packs: latent geometry, blending and scheduling code that has to survive real graphs and real GPUs. The rest is a desktop app and the platform underneath it.

I came to code through image making. Visual Arts degree, master's in Computing and the Arts in Berlin, generative models in daily production since 2021, and from there the tooling I wanted and could not find.

---

## ▍ 01 · Open source

| Repository | What it does | ★ |
| :-- | :-- | --: |
| **[Audio Super Resolution](https://github.com/lucasgattas/ComfyUI-Egregora-Audio-Super-Resolution)** | FlashSR super-resolution for music and audio, as a ComfyUI node. | 61 |
| **[Adaptive Colorfix](https://github.com/lucasgattas/ComfyUI-Egregora-Adaptive-Colorfix)** | Reference-guided colour transfer with wavelet analysis, multiscale chroma and edge-aware masks, to hold colour across shots. | 35 |
| **[Divide And Enhance](https://github.com/lucasgattas/ComfyUI-Egregora-Divide-And-Enhance)** | Tiled processing with deterministic planning and adaptive recombination, without seams, ghosting or duplicated detail. | 3 |
| **[Frames Animation Nodes](https://github.com/lucasgattas/ComfyUI-Egregora-Frames-Animation-Nodes)** | Frame kit: batch loading, extraction, RIFE and FILM interpolation, multi-format encoding. | 2 |
| **[ARMD](https://github.com/lucasgattas/ComfyUI-Egregora-ARMD)** | Region-based diffusion for semantic upscaling: one prompt per area, context-aware denoising, soft blending, ControlNet. | 0 |
| **[Forma Audio Converter](https://github.com/lucasgattas/Forma-Audio-Converter)** | Desktop batch audio converter for Windows in Rust and Tauri. Local processing, six formats, tags and cover art preserved. | 1 |

ARMD has a technical report, **[Adaptive Regional Mixture of Diffusers for Hallucination-Reduced Creative Upscaling](https://doi.org/10.5281/zenodo.19656760)**, published on Zenodo under CC-BY-4.0. It describes the failure mode the node was written to fix.

## ▍ 02 · Stack

- **Node packs:** Python, PyTorch, ComfyUI. Example graphs checked in as JSON, so a result can be reproduced without screenshots.
- **Desktop:** Rust and Tauri on the native side, TypeScript and React on the interface.
- **Platform:** Next.js, TypeScript, PostgreSQL, Supabase, Cloudflare Workers, Runpod for GPU jobs, CI and observability.

---

[mrgattax.com](https://mrgattax.com) · [Egrégora Labs](https://egregoralabs.com)
