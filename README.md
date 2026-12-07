# 🎼 Musique
> **Modern Client-Side ABC Notation Studio & Audio Playback Workspace**  
> *100% Client-Side Pure Web Architecture • Live Vector Sheet Music (`abcjs`) • Web Audio MIDI Synth & Note Sync • Zero-Backend Compressed Sharing (`#abc/...`)*

[![Deploy to GitHub Pages](https://github.com/a-chhiong/Musique/actions/workflows/deploy.yml/badge.svg)](https://github.com/a-chhiong/Musique/actions/workflows/deploy.yml)
[![Version: v1.0.0](https://img.shields.io/badge/version-v1.0.0-emerald.svg)](./package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

---

## 🌟 What is Musique?

**Musique** is a lightweight, fully client-side ABC notation editor, sheet music engraver, and interactive MIDI synthesizer built with Lit 3 Web Components. It lets musicians and composers write ABC notation, inspect vector sheet music, hear real-time synthesized playback with synchronized note highlighting, export print-ready scores, and share compositions via compressed URLs—entirely in the browser with zero backend servers.

* 🎼 **Live ABC Engraving & Interactive Note Selection**: Powered by [`abcjs`](https://www.abcjs.net/) (`^6.6.3`), edits debounce smoothly (`250ms`) into responsive vector SVG sheet music (`staffwidth: 700`) with line/column syntax warnings, an *Ode to Joy* starter score, and click-to-toggle multi-note highlighting.
* 🎹 **Integrated Web Audio Synth & Real-Time Note Sync**: `<playback-component>` combines `ABCJS.synth.CreateSynth` (using the `FluidR3_GM` SoundFont) with `ABCJS.TimingCallbacks` for play/pause/stop controls, scrubbable progress seeking, persisted playback speed (`0.5x`–`2.0x`), and glowing active noteheads (`.abcjs-note-playing`) synchronized to the beat.
* ✏️ **ABC Editor with Slide-Up Symbol Drawer & File I/O**: `<editor-component>` features a toggleable synchronized line-number gutter, a quick-insert symbol drawer (barlines, repeats, accidentals, rhythm modifiers, rests, chords, slurs, and two-voice `V: 1 clef=treble` / `V: 2 clef=bass` scaffolding), local `.abc`/`.txt` file loading, `.abc` downloads named from the `T:` tune title, and clear confirmation.
* 🖐️ **Interactive Canvas & Frosted-Glass Lightbox**: Pan the score by dragging, zoom with `Ctrl` + wheel / trackpad pinch (`40%`–`500%`), or double-click the paper (or click the eye icon) to open `<lightbox-modal>`—a fullscreen frosted-glass inspector with `10%`–`1000%` zoom, `1:1` actual size, `Fit to Screen`, two-finger touch pinch-to-zoom, and a floating playback toolbar that mirrors live note highlighting via `MutationObserver`.
* 🔗 **Zero-Backend Compressed Sharing (`#abc/...`)**: Compositions continuously persist to `localStorage` (`abcNotation`) and sync into the URL hash using `lz-string` URL-safe compression. Copy and share entire scores in a single link (also accepts `?abc=` query parameters).
* 📤 **Multi-Format Print & Vector Exports**: Export orientation-aware (portrait or landscape) **PDF** documents (`3x` canvas rasterization via `jsPDF`), download clean **SVG** sheet music named from the `T:` header field, or copy raw SVG XML directly to the clipboard.
* 🌗 **Responsive Glassmorphism Workspace & Themes**: Synced **Light / Dark** theme (`musiqueTheme`) pairing translucent glass panels with warm sheet-music paper (`#ffffff` / `#fcfbfa`), a draggable split pane (`15%`–`85%`) adapting between desktop side-by-side and mobile stacked layouts, independent Editor/Preview visibility toggles, native/faux fullscreen, and iOS standalone web-app support.

---

## 🏛️ Frontend Architecture & Data Flow

Musique is structured around modular **Lit 3 Web Components** registered in [`src/main.js`](./src/main.js), communicating via reactive properties and composed custom events (`abc-changed`, `render-completed`, `status-changed`, `toggle-panel`, `show-alert`):

```mermaid
flowchart TB
    subgraph Shell ["1. Workspace Shell & Chrome (Lit 3 + Shadow DOM)"]
        App["abc-app<br/>Split Layout • URL #abc/ & localStorage Sync • Status Bar"]
        Header["header-component<br/>panel-toggles • Share • Fullscreen • Light/Dark Theme"]
        Alert["alert-dialog<br/>Modal Notifications (show-alert)"]
    end

    subgraph Workspace ["2. Authoring, Engraving & Playback Components"]
        Editor["editor-component<br/>ABC Input • Line Gutter • Quick Symbol Drawer • .abc I/O"]
        Preview["preview-component<br/>abcjs SVG Engraving • Warnings • Pan & Zoom • PDF/SVG Export"]
        Playback["playback-component<br/>CreateSynth + TimingCallbacks • Scrub • Tempo • Note Glow"]
        Lightbox["lightbox-modal<br/>Fullscreen Pan/Zoom/Pinch • MutationObserver Sync • Playback Bar"]
    end

    subgraph Runtime ["3. Bundled Engines & Browser APIs"]
        Abcjs["abcjs (^6.6.3)<br/>SVG Renderer • Web Audio Synth • FluidR3_GM SoundFont"]
        Tools["Utilities<br/>lz-string (#abc/...) • jsPDF + svg2pdf.js • Web Audio API"]
    end

    App --> Header
    App --> Editor
    App --> Preview
    App --> Alert
    Preview --> Playback
    Preview -->|"Clone SVG & Link Playback"| Lightbox
    Editor -->|"abc-changed"| App
    Preview -->|"render-completed (visualObj)"| Playback
    Preview -->|"status-changed / show-alert"| App
    Preview -->|"Render SVG"| Abcjs
    Playback -->|"Synthesize & Track Beats"| Abcjs
    App -->|"Compress / Decompress"| Tools
    Preview -->|"Export PDF"| Tools
```

---

## ⌨️ Workspace Controls, Gestures & Persistence

### Score Canvas, Lightbox & Playback

| Control / Gesture | Context | Action & Notes |
| :--- | :--- | :--- |
| **Drag** (Left-Click / Touch) | Preview / Lightbox | Smooth drag-to-pan across the sheet music canvas |
| **Mouse Wheel / Trackpad Scroll** | Preview / Lightbox | Scrolls preview canvas (`overflow: auto`) or pans lightbox (`deltaX` / `deltaY`) |
| <kbd>Ctrl</kbd> + **Wheel** / **Trackpad Pinch** | Preview / Lightbox | Zooms preview (`40%`–`500%`) or cursor-anchored lightbox (`10%`–`1000%`) |
| **Two-Finger Pinch** (Touch) | Lightbox | Multi-touch pinch-to-zoom anchored to the pinch midpoint |
| **Double-Click Score** | Preview | Opens the fullscreen `<lightbox-modal>` score & playback inspector |
| **Double-Click** / **Fit Button** | Lightbox | Fits and centers the score within the viewport (capped at `3.5x`) |
| **1:1 Button** / **Reset `↺`** | Lightbox / Preview | Resets zoom to `100%` (`1.0` scale; centers score in Lightbox) |
| **Click Notehead** | Preview | Toggles multi-note visual selection (`.user-selected-note`) without disrupting drag |
| <kbd>Space</kbd> | Lightbox | Toggles audio Play / Pause (when not focused inside form controls) |
| <kbd>Esc</kbd> | Lightbox | Closes the fullscreen `<lightbox-modal>` overlay |

### Workspace Persistence & Toolbar Actions

| Feature | Details |
| :--- | :--- |
| **Panel Toggles & Splitter** | Toggle Editor (`editorVisible`) and Preview (`previewVisible`) independently via `<panel-toggles>`; drag the splitter between `15%` and `85%`. Layout switches automatically between desktop horizontal (`(w >= 1366 && h >= 768) \|\| w / h >= 1.2`) and mobile stacked (`column-reverse`) views. |
| **Quick Symbol Drawer & File I/O** | Insert ABC barlines (`\|`, `\|:`, `:\|`, `::`, `[\|`, `\|]`), accidentals & rhythms (`^`, `_`, `=`, `/`, `>`, `<`), rests (`z`), chords (`[]`), slurs (`()`), and two-voice clefs (`V: 1 clef=treble` / `V: 2 clef=bass`); toggle line numbers (`musiqueShowLineNumbers`); load `.abc`/`.txt` files or download `.abc` named from the `T:` field. |
| **Web Audio Synth & Tempo** | Plays tunes using `ABCJS.synth.CreateSynth` (fetching instruments from `FluidR3_GM`), supports scrub-seeking, syncs live `.abcjs-note-playing` highlights across both Preview and Lightbox, and persists speed (`0.5x`, `0.75x`, `1.0x`, `1.25x`, `1.5x`, `2.0x`) in `localStorage` (`musiqueTempo`). |
| **URL & Storage Sync** | On load, resolves `#abc/<lz>` → `?abc=<lz>` → `localStorage` (`abcNotation`) → default *Ode to Joy* score. Edits update both `localStorage` and `#abc/<lz>` via `history.replaceState`. |
| **Theme Sync** | Persists `musiqueTheme` (`light` / `dark`, with legacy `staveEditorTheme` fallback) on `html[data-theme]`, updating glassmorphism UI tokens and sheet-music paper styling. |
| **Exports** | **PDF** (`3x` JPEG canvas via `jsPDF` with automatic `portrait` / `landscape` orientation), **Download SVG** (`<title>.svg`), and **Copy SVG** XML to clipboard. |
| **Fullscreen** | Uses native `requestFullscreen` / `webkitRequestFullscreen` with an automatic `faux-fullscreen` CSS fallback for iOS Safari / WebKit. |

---

## 📂 Repository Structure

```text
Musique/
├── .github/workflows/
│   └── deploy.yml                     # Automated GitHub Pages CI/CD pipeline
├── public/
│   └── unknown_song.md                # Sample ABC notation reference document
├── src/
│   ├── main.js                        # App entry, theme hydration & custom element registration
│   ├── style.css                      # Global reset, abcjs audio overrides, Light/Dark tokens & faux-fullscreen
│   └── components/
│       ├── app-component.js           # <abc-app> shell, splitter, URL/localStorage sync & status bar
│       ├── header-component.js        # <header-component> share link, fullscreen & theme switcher
│       ├── panel-toggles.js           # <panel-toggles> Editor / Preview visibility toggle pills
│       ├── editor-component.js        # <editor-component> ABC editor, line gutter, symbol drawer & file I/O
│       ├── preview-component.js       # <preview-component> abcjs SVG renderer, warnings, zoom/pan & PDF/SVG export
│       ├── playback-component.js      # <playback-component> Web Audio synth, progress bar, tempo & note sync
│       ├── lightbox-modal.js          # <lightbox-modal> fullscreen pan/zoom/pinch score & playback overlay
│       └── alert-dialog.js            # <alert-dialog> modal notification dialog
├── index.html                         # HTML entry & iOS standalone web-app metadata
├── package.json                       # Dependencies & Vite scripts
├── vite.config.js                     # Base path (/Musique/) & dev server port (3000)
└── LICENSE                            # MIT License
```

---

## 🛠️ Quick Start & Local Development

### Prerequisites
* **Node.js** (GitHub Actions CI uses **Node.js 22**)
* **npm**

### Setup & Run
```bash
# Install dependencies
npm install

# Start Vite development server (opens http://localhost:3000/Musique/)
npm run dev

# Build optimized production static bundle into dist/
npm run build

# Preview the production build locally
npm run preview
```

> **Build Notes**: [`vite.config.js`](./vite.config.js) sets `base: '/Musique/'` for GitHub Pages hosting and configures the development server on `port: 3000` with `open: true`.

---

## 🧰 Tech Stack

| Layer | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **UI Framework** | [Lit](https://lit.dev/) | `^3.1.2` | Custom Web Components & reactive Shadow DOM rendering |
| **Notation & Audio** | [abcjs](https://www.abcjs.net/) | `^6.6.3` | ABC parsing, SVG sheet music engraving, Web Audio synth & `TimingCallbacks` |
| **URL Compression** | [`lz-string`](https://pieroxy.net/blog/pages/lz-string/index.html) | `^1.5.0` | Zero-backend `#abc/...` compressed URL sharing |
| **PDF Export** | [jsPDF](https://parall.ax/products/jspdf) | `^4.2.1` | High-resolution (`3x`) orientation-aware client-side PDF export |
| **SVG-to-PDF** | [`svg2pdf.js`](https://github.com/yWorks/svg2pdf.js) | `^2.7.0` | SVG-to-PDF dependency imported in `preview-component.js` |
| **Build & Bundler** | [Vite](https://vite.dev/) | `^5.4.14` | Fast HMR dev server & optimized production static bundling |

---

## 🚀 Automated CI/CD & Deployment

This repository includes a GitHub Actions workflow ([`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml)) that automatically:
1. Checks out the repository and sets up **Node.js 22** with npm caching on pushes to `main` (or manual `workflow_dispatch`).
2. Installs dependencies via `npm ci` and runs `npm run build` (targeting the `/Musique/` base path).
3. Uploads `./dist` and deploys directly to **GitHub Pages**.

---

## 📄 License

MIT License © 2026 [T.C. Lee (a-chhiong)](https://github.com/a-chhiong)
