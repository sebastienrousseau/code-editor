<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<h1 align="center">@sebastienrousseau/code-editor</h1>

<p align="center">
  A lightweight, zero-dependency browser-based code and diff editor powered by Monaco Editor.
</p>

<p align="center">
  <a href="https://github.com/sebastienrousseau/code-editor/actions"><img src="https://img.shields.io/github/actions/workflow/status/sebastienrousseau/code-editor/deploy.yml?branch=master&style=for-the-badge&logo=github" alt="Build Status" /></a>
  <a href="https://sebastienrousseau.com/code-editor/"><img src="https://img.shields.io/badge/demo-sebastienrousseau.com-brightgreen.svg?style=for-the-badge&logo=googlechrome" alt="Live Demo" /></a>
  <a href="LICENSE-APACHE"><img src="https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg?style=for-the-badge" alt="License: Apache-2.0 OR MIT" /></a>
  <a href="#requirements"><img src="https://img.shields.io/badge/node->=%2018.0.0-93450a.svg?style=for-the-badge&logo=node.js" alt="Node >= 18.0.0" /></a>
</p>

---

## Contents

- [Overview](#overview) — What is this project?
- [Quick Start](#quick-start) — Run locally in seconds
- [Features](#features) — Code editing, diffing, and themes
- [Requirements](#requirements) — Runtime and browser compatibility
- [Security & Governance](#security--governance) — Security policy and vulnerability reporting
- [Author & License](#author--license) — Open source dual license

---

## Overview

`@sebastienrousseau/code-editor` is a client-side code and diff editor built on top of the Microsoft Monaco Editor engine (the core powering Visual Studio Code). It requires zero backend infrastructure, runs completely in the browser, and supports syntax highlighting across dozens of languages with side-by-side diffing and persistent theme selection.

---

## Quick Start

### Running Locally

```bash
# Clone repository
git clone https://github.com/sebastienrousseau/code-editor.git
cd code-editor

# Serve using any static server or npx serve
npx serve .
```

Open [http://localhost:3000](http://localhost:3000) in your web browser.

---

## Features

- **Dual Modes**: Seamlessly toggle between full-screen single-file editing and side-by-side diff comparison.
- **Multi-Language Highlighting**: Built-in support for JavaScript, TypeScript, Python, HTML, CSS, JSON, Rust, Go, Markdown, and more.
- **Theme Switcher**: Switch on the fly between `vs` (Light), `vs-dark` (Dark), and `hc-black` (High Contrast).
- **Persistent State**: Automatic cookie-based session persistence preserves your language choice, theme, and input across reloads.
- **Zero Build Step**: Runs directly from vanilla HTML/JS/CSS with bundled Monaco distribution.

---

## Requirements

- **Modern Web Browser**: Chrome, Safari, Firefox, or Edge supporting modern ECMAScript standards.
- **Node.js**: `>= 18.0.0` (for local development server or npm tooling).

---

## Security & Governance

- **Reporting**: For vulnerability reports, please refer to [SECURITY.md](SECURITY.md) or use [GitHub private reporting](https://github.com/sebastienrousseau/code-editor/security/advisories/new).
- **Static Delivery**: Zero server-side attack surface; code executes entirely within the client's browser sandbox.
- **Commit Signatures**: All commits and tags are cryptographically signed with SSH/GPG.

---

## Author & License

Developed and maintained by **[Sebastien Rousseau](https://sebastienrousseau.com/)**.

Released under the dual grant of either:
- **[Apache License, Version 2.0](LICENSE-APACHE)**
- **[MIT License](LICENSE-MIT)**

at your option.
