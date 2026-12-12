<div align="center">

# 🧠 OpenNR

### An open neural rendering SDK: a finisher for frames that are already good

**Vulkan compute, any vendor's GPU, one full set of inputs from your renderer.**

![Status](https://img.shields.io/badge/status-design%20stage-orange)
[![Last commit](https://img.shields.io/github/last-commit/k8se10/OpenNR)](https://github.com/k8se10/OpenNR/commits/main)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Support on Ko-fi](https://img.shields.io/badge/support-ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/officialk8)

**[📐 Design](docs/design.md)** ·
**[🗺️ Roadmap](#-roadmap)** ·
**[🤝 Contributing](CONTRIBUTING.md)** ·
**[📝 Patch notes](PATCHNOTES.md)**

</div>

---

> [!IMPORTANT]
> **There is no code yet.** This repository holds the design while the first pieces are proven. Nothing here can be
> built or integrated today.

## 📑 Contents

- [What it is](#-what-it-is)
- [What it is not](#-what-it-is-not)
- [Inputs](#-inputs)
- [Roadmap](#-roadmap)
- [Relationship to MW32011NCP](#-relationship-to-mw32011ncp)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ What it is

Neural rendering used as the **last step** of a frame, not as the thing that creates it. Your renderer produces the
lighting, detail and shape; a small network adds a bounded correction before the HUD is drawn.

- **A finisher, not a definer.** With it switched off, the picture is already good.
- **Any GPU.** NVIDIA, AMD and Intel, as ordinary Vulkan compute. Ray tracing, DLSS and DLAA are never required.
- **An SDK for developers.** A library, headers, documentation, training code and a reference integration.

## 🚫 What it is not

- **Not plug and play.** There is no injector, drop-in DLL or auto-detection. Integrating it means producing every
  input it asks for.
- **Not a reduced-input filter.** There is one full-featured version.
- **Not NVIDIA's model.** It contains no NVIDIA files, weights or analysis of NVIDIA binaries, and it is unrelated to
  other projects with "OpenNR" in their names.

## 🧩 Inputs

All required:

| Input | Why |
|---|---|
| Colour | The finished frame before the HUD |
| Depth | Geometry and edges |
| Normals | Surface direction |
| Albedo | Separates material from light |
| Motion | Stability over time |
| Lighting | What the renderer already computed |
| Masks | What must not be changed |

## 🗺️ Roadmap

1. Capture matching frame pairs: the real-time frame and the same scene rendered far more expensively.
2. Produce every input in the reference host, and validate each one (motion first).
3. A small network in a Vulkan compute pass, within a fixed per-frame time budget.
4. Public training code, training data we are allowed to share, and public weights.
5. A stable C API, documentation and the first tagged release.

Stages and their checks: [docs/plan.md](docs/plan.md). Design and open questions: [docs/design.md](docs/design.md).

### Versioning

Plain, whole-number releases (`v1`, `v2`, ...), the same scheme [MW32011NCP's own netcode-security
component](https://github.com/k8se10/MW32011NCP/blob/main/security/PATCHNOTES.md) uses — not semantic versioning,
and independent of any host project's own version number (no `-x64`-style suffix, no tie to a reference
integration's release). Each number is this SDK's own, standing on its own even though MW32011NCP is the first
real host to use it.

## 🔗 Relationship to MW32011NCP

[**MW32011NCP**](https://github.com/k8se10/MW32011NCP), the community patch layer for Call of Duty: Modern Warfare 3
(2011), is the **reference integration** and where this idea started. OpenNR itself depends on neither that project
nor that game: everything game specific stays on the host's side.

## 🤝 Contributing

Research, renderer experience and testing on AMD and Intel hardware are all welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## 📜 License

[MIT](LICENSE).
