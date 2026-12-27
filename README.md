<div align="center">

  <img src="assets/ekobrowser.png" width="112" alt="EkoBrowser logo">

  # EkoBrowser

  **Welcome to the lighter web.**

  A lightweight, open-source browser for Windows.

  [![Windows](https://img.shields.io/badge/platform-Windows-555555?style=flat-square)](https://github.com/sishlol/ekobrowser)
  [![Rust](https://img.shields.io/badge/built%20with-Rust-orange?style=flat-square&logo=rust)](https://www.rust-lang.org/)
  [![WebView2](https://img.shields.io/badge/engine-WebView2-0078D4?style=flat-square)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
  [![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](LICENSE)

  [Repository](https://github.com/sishlol/ekobrowser) · [Issues](https://github.com/sishlol/ekobrowser/issues)

</div>

---

## Overview

EkoBrowser is an independent Windows browser built around simplicity, performance, and thoughtful design.

Powered by Rust and Microsoft Edge WebView2, EkoBrowser aims to provide a modern browsing experience without unnecessary complexity.

A carefully designed interface and practical browsing tools keep the experience centred on what matters: the web.

## Features

### Browsing
- **Tab Management** — Create, close, and switch between tabs.
- **Navigation** — Browse websites with familiar browser controls.
- **Session Restoration** — Pick up where you left off.
- **Keyboard Navigation** — Access common browser actions through familiar shortcuts.

### Organisation
- **Favourites** — Keep frequently visited websites close at hand.
- **Library** — A central place for bookmarks, history, and Read Later.
- **Recent Pages** — Quickly return to recently visited websites.
- **Read Later** — Save pages to revisit.

### Experience
- **Minimal Interface** — A clean browsing environment that gives websites room to breathe.
- **Light and Dark Themes** — Choose your preferred appearance or follow the system.
- **Custom Identity** — A distinctive visual language designed for EkoBrowser.
- **Windows Integration** — Desktop-focused window interactions and behaviour.

### In Development
- **Unified Command Bar** — Navigate, search, switch tabs, and execute browser commands from one place.
- **New Tab Experience** — A redesigned starting point for browsing.
- **Customisation** — More control over the browser's appearance and behaviour.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + T` | New tab |
| `Ctrl + W` | Close tab |
| `Ctrl + Shift + T` | Reopen closed tab |
| `Ctrl + R` | Reload |
| `Ctrl + F` | Find on page |
| `Ctrl + P` | Print page |
| `Ctrl + S` | Save page |

*Verify all shortcuts against the actual implementation before release.*

## Technology

| Component | Technology |
|---|---|
| Core | Rust |
| Window management | Tao |
| Browser framework | Wry |
| Rendering engine | Microsoft Edge WebView2 |
| Interface | HTML, CSS, JavaScript |
| Platform | Windows 10 / 11 |

## Development

EkoBrowser is developed with a focus on modularity, maintainability, and a lightweight browser foundation.

### Requirements
- Windows 10 or Windows 11
- Rust toolchain
- Microsoft Edge WebView2 Runtime
- Git

### Build

```bash
git clone https://github.com/sishlol/ekobrowser.git
cd ekobrowser
cargo build --release
```

Run the development version:

```bash
cargo run
```

## Roadmap

- [x] Rust and WebView2 foundation
- [x] Redesigned browser frame
- [ ] Unified Command Bar
- [ ] New Tab experience
- [ ] Sidebar and tab management polish
- [ ] Library and Favourites
- [ ] Read Later
- [ ] Redesigned Settings
- [ ] Session restoration and data migration
- [ ] Windows integration and polish
- [ ] Initial public release

## Design Philosophy

A browser should make the web feel simpler, not more complicated.

EkoBrowser is built around three ideas:

- **Simplicity** — Every element should have a purpose.
- **Performance** — Keep the browser practical and responsive.
- **Thoughtfulness** — Small interactions make a meaningful difference.

## Licence

EkoBrowser is licensed under the **GNU General Public License v3.0**.

See the [LICENSE](LICENSE) file for details.

---

<div align="center">

**EkoBrowser**

*Welcome to the lighter web.*

[GitHub](https://github.com/sishlol/ekobrowser)

</div>
