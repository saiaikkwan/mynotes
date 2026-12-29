<div align="center">

<img src="assets/branding/mynotes-logo.png" alt="MyNotes Logo" width="128" />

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

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Development](#development) · [Roadmap](#roadmap)

</div>

---

## Overview

MyNotes is a Flutter-based editing application designed for everyday writing, personal notes and technical documentation. It combines the simplicity of a conventional text editor with Markdown editing and preview capabilities, targeting GitHub Flavored Markdown (GFM) compatibility.

MyNotes is designed around offline-first operation, minimal resource consumption and a content-focused editing experience.

The Android application focuses on mobile note-taking and Markdown editing, while the Windows application is being developed as a lightweight, Gedit-inspired alternative to conventional desktop text editors rather than a full integrated development environment (IDE).

## Platform status

| Platform | Development baseline | Status |
| --- | --- | --- |
| Android | v0.2.6+8 | Active development |
| Windows | Desktop Foundation 01 | Active development |
| Linux | - | - |
| macOS | - | - |
| iOS | - | - |

## Features

### Android

- Mobile-first note-taking interface.
- Plain-text and Markdown editing.
- Markdown document preview.
- Local note management.
- Light and dark appearance.
- Compact, touch-friendly navigation.
- Offline-first editing.

### Windows

The desktop application is designed around a minimal, Gedit-inspired editing experience.

- Compact menu bar and document-focused workspace.
- Full file-path display.
- Plain-text and Markdown editing.
- Markdown syntax highlighting.
- Configurable editor typography and font size.
- Optional line numbers and visual line guides.
- Optional document overview panel.
- Dedicated vertical scrolling.
- Editor and Markdown preview modes.
- Standard file operations and keyboard shortcuts.
- Search and replace.
- Document tabs and unsaved-change protection.
- Document recovery mechanisms.
- Centralized application settings.

Desktop capabilities remain subject to implementation, refinement and acceptance testing.

## Markdown support

GitHub Flavored Markdown is the compatibility target. Core editing is designed to remain usable offline, while remote resources are subject to network availability.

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

<!-- Add verified Android and Windows screenshots here. -->

Application screenshots will be added following interface verification.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Flutter | Cross-platform application framework |
| Dart | Application programming language |
| Markdown / GFM | Document syntax and formatting |
| Mermaid | Extended diagram rendering target |
| Android | Mobile application platform |
| Windows | Desktop application platform |
| Local storage | Offline document and preference persistence |

## Architecture

MyNotes follows an offline-first, cross-platform architectural direction. Platform-specific interfaces are separated from reusable editing, Markdown processing, document management and persistence responsibilities.

```mermaid
flowchart TD
    A[MyNotes]

    A --> B[Android]
    A --> C[Windows]

    subgraph Presentation["Presentation Layer"]
        B --> D[Mobile Interface]
        C --> E[Desktop Interface]
    end

    subgraph Application["Application Layer"]
        F[Document Management]
        G[Editor State]
        H[Application Settings]
    end

    D --> F
    D --> G
    D --> H

    E --> F
    E --> G
    E --> H

    subgraph Core["Core Services"]
        I[Plain-text Editing]
        J[Markdown Processing]
        K[Syntax Highlighting]
        L[Document Preview]
    end

    G --> I
    G --> J
    G --> K
    J --> L

    subgraph Persistence["Local Persistence"]
        M[Local Documents]
        N[Note Storage]
        O[User Preferences]
    end

    F --> M
    F --> N
    H --> O
```

### Architectural principles

- **Offline-first:** Core document editing does not require an internet connection.
- **Cross-platform:** Shared Flutter and Dart foundations with platform-specific interfaces.
- **Content-first:** Minimal interface complexity and emphasis on the editing workspace.
- **Separation of concerns:** Presentation, editing, document management and persistence responsibilities are logically separated.
- **Platform adaptation:** Mobile and desktop interfaces follow their respective interaction conventions.
- **Extensibility:** Markdown processing and preview capabilities can evolve independently of the platform interfaces.

This diagram represents the intended logical architecture rather than an audited source-code dependency graph.

## Installation

Public APK and Windows installer links will be provided when verified release artifacts become available.

Until then, use the development workflow below with an existing source checkout.

## Development

### Prerequisites

- Flutter SDK compatible with the project's `pubspec.yaml`.
- Android SDK and Android Studio for Android development.
- Visual Studio with Desktop development with C++ for Windows development.
- Git and PowerShell on Windows.

### Prepare the workspace

```powershell
Set-Location C:\Projects\mynotes
flutter doctor -v
flutter pub get
flutter devices
```

### Run on Android

Start an Android emulator or connect an Android device.

```powershell
flutter run -d <android-device-id>
```

Replace the placeholder with the device ID reported by `flutter devices`.

### Run on Windows

```powershell
flutter run -d windows
```

### Build

Android:

```powershell
flutter build apk --release
```

Windows:

```powershell
flutter build windows --release
```

Windows builds require a configured desktop target and compatible dependencies. Release builds and distribution packages require separate acceptance testing.

### Quality checks

```powershell
flutter analyze
flutter test
```

Development changes should preserve existing platform functionality, avoid regressions and include appropriate automated tests.

Native file handling, keyboard shortcuts, document persistence and Markdown rendering should also receive platform-specific manual testing.

## Roadmap

| Milestone | Scope | Status |
| --- | --- | --- |
| Android v0.2.6+8 | Mobile note-taking and Markdown baseline | Existing baseline |
| Desktop Foundation 01 | Windows support and desktop editor shell | In development |
| Desktop editing essentials | File operations, tabs, shortcuts and recovery | Ongoing |
| Desktop interface refinement | Menu behavior, scrolling and editor layout | Ongoing |
| Markdown compatibility | GFM rendering and syntax improvements | Ongoing |
| Extended Markdown | Mermaid and badge rendering | Verification required |
| Editor customization | Typography, line guides and overview panel | Ongoing |
| Branding | Application logo and platform icon integration | In development |
| Distribution | Verified APK and Windows release packages | Planned |

## Documentation

The recommended repository documentation structure is:

```text
mynotes/
├── assets/
│   └── branding/
│       └── mynotes-logo.png
├── docs/
│   ├── ARCHITECTURE.md
│   ├── ANDROID.md
│   ├── WINDOWS.md
│   ├── MARKDOWN.md
│   ├── DESIGN_SYSTEM.md
│   └── TESTING.md
├── README.md
├── AGENTS.md
├── CHANGELOG.md
├── ROADMAP.md
├── CONTRIBUTING.md
└── SECURITY.md
```

This is the proposed documentation structure. Individual files may not yet exist in the repository.

## Contributing

Changes should remain focused, preserve platform compatibility and include relevant verification.

New features should be documented separately from verified implementation. Follow repository-specific development instructions when available.

## Privacy and security

Offline-first operation is a core design objective. Remote Markdown resources, including images and badges, may require network requests.

Offline operation alone does not establish encryption, sandboxing or complete privacy guarantees.

## License

Licensing has not yet been confirmed. No open-source license or redistribution permission is asserted by this README.

## Author

**Sai Aik Kwan**

[saiaikkwan.com](https://saiaikkwan.com)

---

<div align="center">

**MyNotes** — A simpler workspace for writing and editing.

</div>
