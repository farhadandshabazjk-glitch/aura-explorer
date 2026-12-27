# AURA Explorer

Independent, native **Windows 11 ARM64** file manager built with **Tauri 2, React, TypeScript, Rust, and SQLite**.

## Features
- **Liquid Glass UI** — Frameless Windows 11 Mica/Acrylic shell, obsidian dark & frosted light themes, adjustable transparency/blur, silver/platinum accents, custom layered SVG folder & file icons, and WebP/PNG image thumbnails.
- **File Management** — Browse accessible drives and folders, tabs, dual-panel browsing, drag-and-drop move/copy, editable breadcrumbs, List/Grid/Columns views, sorting, filtering, create/copy/cut/paste/rename/move, Recycle Bin integration & restore, favorites, and recent files.
- **Quick Look Previews** — Native streaming previews for images, video, audio, PDF (visual + extracted text via pure-Rust `lopdf`), DOCX/ODT text extraction, text/code, binary hex header, and folder summaries.
- **Advanced Search** — Async, cancellable recursive search by filename, extensions, minimum size, and text content.
- **Storage Analytics** — Drive capacity bars, SVG file-type distribution donut chart, largest files/folders, duplicate/temp metrics, and SQLite storage trend history.
- **Deep Scan & Cleanup Center** — `SMART SCAN` and `DEEP SCAN` modes, two-phase BLAKE3 duplicate detection, duplicate group inspector, AI explanation/reason/consequences for every item, and explicit confirmation (`Keep`, `Review Later`, `Move...`, `Move to Recycle Bin`). Critical Windows system, driver, and boot paths are strictly protected.
- **Local-First AI Assistant** — Built-in offline natural-language commands (`Find my largest files`, `Find duplicate photos`, `Analyze my Downloads folder`, `Show hidden personal folders`, `Find old documents`, `Explain what's consuming my storage`), extractive PDF/DOCX/text summarization, and optional local **Ollama** integration (including local vision models). Zero cloud uploads.
- **Privacy & Audit Log** — Read-only scanning by default, explicit confirmation for destructive actions, inaccessible path reporting, and local SQLite action log.

## Build Outputs (ARM64)
- **Installer:** `src-tauri/target/aarch64-pc-windows-msvc/release/bundle/nsis/AURA-Explorer_0.1.0_arm64-setup.exe`
- **Portable Binary:** `src-tauri/target/aarch64-pc-windows-msvc/release/aura-explorer.exe`

## Development Commands
```powershell
npm.cmd install
npm.cmd run build
cargo test --lib --manifest-path src-tauri/Cargo.toml
npm.cmd run tauri -- dev
```
