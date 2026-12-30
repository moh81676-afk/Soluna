# Soluna ☀️🌙

**A Sun & Moon Toggle for Light and Dark Modes.**

Soluna is a small interactive UI experiment that brings day and night together in one elegant theme switch. It focuses on a clear visual transition between a warm daylight atmosphere and a calm night-time appearance.

<p align="center">
  <img src="docs/images/soluna-overview.svg" alt="Soluna visual overview showing light mode and dark mode" width="100%">
</p>

## ✨ Concept

The name **Soluna** combines:
- **Sol** — the sun, representing daylight and light mode.
- **Luna** — the moon, representing night and dark mode.

The toggle is designed to make switching between the two appearances feel natural, expressive, and enjoyable.

## 🌗 Highlights

- Sun-and-moon themed light/dark switch.
- Animated visual transition between day and night states.
- A focused, self-contained interface experiment.
- Lightweight static files that can be hosted on GitHub Pages or another static web host.

## 📜 License & Usage

Soluna is available for free use under the **Soluna Attribution License (SAL) 1.0**.

You may use, copy, modify, and redistribute this project, including for commercial purposes, as long as you clearly credit the original project and include a link to this repository.

**Required attribution:**

> Based on Soluna by Mohamed Ali — https://github.com/moh81676-afk/Soluna

Keep the license and existing copyright notices with copies or substantial portions of the project. If you modify it, make it clear that your version has been changed and do not imply that it is the original, unmodified Soluna project.

See the [LICENSE](LICENSE) file for the complete terms.

## 🧩 How it works

The repository keeps the recreated page in three compressed parts. The `index.html` loader:

1. Requests the three `.part` files.
2. Combines their bytes in the correct order.
3. Decompresses the combined gzip stream using the browser's `DecompressionStream` API.
4. Writes the resulting HTML into the page.

This keeps the source payload split across smaller text files while preserving a simple entry point.

## 🚀 Run locally

Because the loader fetches local files, run the project through a local web server instead of opening `index.html` directly with `file://`.

With Python installed, open a terminal in the project folder and run:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

Use a modern browser that supports the `DecompressionStream` API.

## 📁 Project structure

```text
Soluna/
├── index.html
├── toggle-recreation.part1
├── toggle-recreation.part2
├── toggle-recreation.part3
├── docs/
│   └── images/
│       └── soluna-overview.svg
├── LICENSE
└── README.md
```

## 🌐 Live demo

Once GitHub Pages is enabled for the `main` branch and the repository root, the project can be viewed at:

`https://moh81676-afk.github.io/Soluna/`

---

<p align="center">
  <b>Soluna — where daylight meets nightfall.</b>
</p>
