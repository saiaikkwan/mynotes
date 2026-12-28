<div align="center">

# MyNotes

**Lightweight. Offline-first. Markdown-ready.**

![Android version](https://img.shields.io/badge/Android-v0.2.6%2B8-3DDC84?style=plastic&logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-in_development-0078D4?style=plastic)
![Flutter](https://img.shields.io/badge/Framework-Flutter-02569B?style=plastic&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Language-Dart-0175C2?style=plastic&logo=dart&logoColor=white)

![Markdown](https://img.shields.io/badge/Markdown-GFM_target-8250DF?style=plastic&logo=markdown&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-offline--first-4c1?style=plastic)
![Status](https://img.shields.io/badge/Status-active_development-orange?style=plastic)

A lightweight note-taking, plain-text and Markdown editor for Android and Windows.

[Overview](#overview) · [Features](#features) · [Development](#development) · [Roadmap](#roadmap)

</div>

---

## Overview

MyNotes is a Flutter-based editing application designed for everyday writing, personal notes and technical documentation. Its objective is to combine the simplicity of a conventional text editor with GitHub Flavored Markdown (GFM) editing and preview capabilities, without requiring an internet connection for core editing.

The Android application focuses on mobile note-taking and Markdown editing. The Windows application is being developed as a compact, Gedit-inspired alternative to conventional desktop text editors rather than a full integrated development environment (IDE).

## Platform status

| Platform | Development baseline | Status |
| --- | --- | --- |
| Android | v0.2.6+8 | Existing mobile development baseline |
| Windows | Desktop Foundation 01 | In development; acceptance pending |
| Linux | — | Not currently committed |
| macOS | — | Not currently committed |
| iOS | — | Not currently committed |

## Features

### Android

The mobile development baseline includes note-taking and Markdown editing work. The project aims to provide a compact touch-friendly interface, readable document previews and reliable local document management.

### Windows

The desktop design targets a minimal Gedit-inspired editing experience:

- Compact toolbar and document-focused workspace.
- Full file-path display and plain-text editing.
- Markdown syntax highlighting and configurable editor typography.
- Optional line numbers and visual line guides.
- Optional document overview panel alongside the scrollbar.
- Standard file operations, keyboard shortcuts, search and replace.
- Document tabs, unsaved-change protection and recovery mechanisms.

These desktop capabilities are design targets, not a declaration of completed implementation.

## Markdown support

GitHub Flavored Markdown is the compatibility target. Core editing should remain usable offline; remote resources are subject to network availability.

| Capability | Target |
| --- | --- |
| Headings and paragraphs | Standard Markdown formatting |
| Emphasis and strikethrough | GFM-compatible rendering |
| Lists and task lists | Nested lists and checkboxes |
| Tables | GFM table syntax and rendering |
| Code blocks | Fenced blocks and syntax highlighting |
| Links and images | Local and remote resource handling |
| Blockquotes and dividers | Consistent document formatting |
| Mermaid | Diagram rendering extension |
| Shields.io badges | SVG/image rendering and linked badges |
| Offline badge support | Local assets and optional caching |

Mermaid and Shields.io are extensions or external resources rather than core GFM syntax. Full compatibility and offline behavior require feature-level verification.

## Screenshots

<!-- Add verified Android and Windows screenshots here when available. -->

Application screenshots will be added after the corresponding interfaces are verified.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Flutter | Cross-platform application framework |
| Dart | Application programming language |
| Markdown / GFM | Document syntax and formatting target |
| Android | Mobile application platform |
| Windows | Desktop application platform |

## Architecture

MyNotes follows an offline-first design direction. The intended architecture separates platform-specific presentation from reusable document editing, Markdown processing and persistence logic.

```mermaid
flowchart TD
    A[Android interface] --> C[Shared application logic]
    B[Windows interface] --> C
    C --> D[Document editing]
    C --> E[Markdown processing]
    C --> F[Local persistence]
```

This diagram represents the intended logical architecture, not an audited source-code dependency graph.

## Installation

Public APK and Windows installer links are not yet documented. Until verified release artifacts are available, use the development workflow below with an existing source checkout.

## Development

### Prerequisites

- Flutter SDK compatible with the project's `pubspec.yaml`.
- Android SDK and Android Studio for Android development.
- Visual Studio with Desktop development with C++ for Windows development.
- Git and PowerShell on Windows.

### Prepare the workspace

From an existing project checkout:

```powershell
Set-Location C:\Projects\mynotes
flutter doctor -v
flutter pub get
flutter devices
```

### Run on Android

Start an Android emulator or connect an Android device, then run:

```powershell
flutter run -d <android-device-id>
```

Replace the placeholder with the device ID reported by `flutter devices`.

### Run on Windows

Once Windows platform support is present in the checkout:

```powershell
flutter run -d windows
```

### Build

```powershell
flutter build apk --release
flutter build windows --release
```

The Windows build requires a configured desktop target and compatible dependencies. Release builds and distribution packages require separate acceptance testing.

### Quality checks

```powershell
flutter analyze
flutter test
```

Development changes should preserve existing Android functionality, avoid platform regressions and include appropriate automated tests. Native file handling, keyboard shortcuts, document persistence and Markdown rendering should also receive platform-specific manual testing.

## Roadmap

| Milestone | Scope | Status |
| --- | --- | --- |
| Android v0.2.6+8 | Mobile note-taking and Markdown baseline | Existing baseline |
| Desktop Foundation 01 | Windows support, adaptive startup and editor shell | In development |
| Desktop editing essentials | File operations, tabs, shortcuts and recovery | Planned |
| Markdown compatibility | GFM rendering and syntax improvements | Ongoing |
| Extended Markdown | Mermaid and badge rendering | Verification and refinement required |
| Editor customization | Typography, line guides and overview panel | Planned |
| Distribution | Verified APK and Windows release packages | Planned |

## Documentation

The recommended repository documentation structure is:

```text
README.md
AGENTS.md
CHANGELOG.md
ROADMAP.md
CONTRIBUTING.md
SECURITY.md
docs/
    ARCHITECTURE.md
    ANDROID.md
    WINDOWS.md
    MARKDOWN.md
    DESIGN_SYSTEM.md
    TESTING.md
```

This is a proposed documentation structure; individual files may not yet exist in the repository.

## Contributing

Changes should remain focused, preserve platform compatibility and include relevant verification. New features should be documented separately from verified implementation. Follow repository-specific development instructions when available.

## Privacy and security

Offline-first operation is a design objective. Remote Markdown resources, including images and badges, may require network requests. Offline operation alone does not establish encryption, sandboxing or complete privacy guarantees.

## License

Licensing has not yet been confirmed in this documentation. No open-source license or redistribution permission is asserted by this README.

## Author

**Sai Aik Kwan**

[saiaikkwan.com](https://saiaikkwan.com)

---

<div align="center">

**MyNotes** — A simpler workspace for writing and editing.

</div>
