# Orbit Browser

Orbit is a Windows desktop browser built around a clean, sidebar-first browsing experience.

It combines everyday browser functionality with private tabs, downloads, bookmarks, history, PDF viewing, browser utilities, and local assistant features.

## Download

Prebuilt Windows releases are available from the repository's **Releases** section.

Available builds:

* Windows installer
* Portable Windows executable

## Features

* Sidebar-based tab management
* Regular and private tabs
* Address and search omnibar
* Back, forward, reload, and navigation controls
* Bookmarks
* Browsing history
* Downloads manager
* Built-in PDF viewing
* Page translation tools
* Basic ad-blocking and browser security controls
* Browser settings
* Local AI / assistant sidebar features

## Architecture

Orbit is implemented as a desktop browser rather than a web page that imitates a browser.

```text
┌───────────────────────────┐
│      React Renderer       │
│   Browser UI / Features   │
└─────────────┬─────────────┘
              │
           Preload
              │
              ▼
┌───────────────────────────┐
│      Electron Main        │
│ Browser / IPC / Storage   │
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│   Rust Native Services    │
└───────────────────────────┘
```

The React renderer owns Orbit's application interface while Electron manages desktop/browser capabilities and native services are handled separately.

## Tech Stack

* Electron
* React
* TypeScript
* Vite
* Rust
* Chromium
* electron-builder

## Windows Releases

Orbit is packaged for 64-bit Windows as:

```text
Orbit-<version>-setup.exe
Orbit-<version>-portable.exe
```

The installer provides a normal Windows installation, while the portable build can run without a traditional install.

## Release Validation

The development codebase includes validation for areas such as:

* TypeScript type checking
* Source linting
* Browser isolation
* Secret handling
* Browser security
* AI isolation
* Native Rust services
* Integration testing
* Packaged release smoke testing

## Project Status

Orbit is under active development.

Core browser workflows are implemented, while compatibility, performance, security controls, assistant integration, and UI polish continue to evolve.

Orbit should currently be treated as an experimental personal browser rather than a replacement for a mature security-critical browser.

## Source Code

Orbit's main application source code is currently private.

This public repository is used for:

* Project information
* Windows releases
* Installer downloads
* Portable builds
* Release verification information

## Security

Only download Orbit builds published through this repository's official **Releases** section.

## License

Copyright © Mohamed Ruzaik.
