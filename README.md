<div align="center">

# ComfyOffice

**English** · [日本語](README.ja.md)

**A cozy little office suite that lives in a single HTML file.**

Documents, spreadsheets, and presentations: right in your browser.
No install. No account. No server. Works offline.

[![Version](https://img.shields.io/badge/version-2.1-blue)](https://github.com/TheComfyProject/ComfyOffice/releases/tag/v2.1)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyOffice/)
[![Offline](https://img.shields.io/badge/works-offline-success)](#getting-started)

### [TRY IT ONLINE](https://thecomfyproject.github.io/ComfyOffice/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyOffice/releases/latest)

| Notes | Grids | Slides |
|:---:|:---:|:---:|
| Documents with full `.docx` open/save, TOC, and footnotes | Spreadsheets with a real formula engine and `.xlsx` I/O | Presentations with themes, transitions, and full `.pptx` open/save |
| [Open](https://thecomfyproject.github.io/ComfyOffice/ComfyOffice-Notes.html) | [Open](https://thecomfyproject.github.io/ComfyOffice/ComfyOffice-Grids.html) | [Open](https://thecomfyproject.github.io/ComfyOffice/ComfyOffice-Slides.html) |

</div>

## Highlights

- **Zero installation**: each app is one HTML file. Double-click it or open it from a web page.
- **Self-contained**: all JavaScript libraries, styles, icons, and fonts are inlined. No CDN requests, no external dependencies, no tracking.
- **Offline-friendly**: works without a network connection once you have the file.
- **Private by design**: your documents never leave your device. There is no backend, no analytics, and no telemetry.
- **Automatic saving**: work is saved automatically to your browser's IndexedDB storage and restored the next time you open the app.
- **Real Office files**: Notes opens/saves `.docx`, Grids opens/saves `.xlsx`, and Slides opens/saves `.pptx`, with formatting preserved.
- **Familiar interface**: a ribbon-style toolbar modeled after the office software most people already know, so there is very little to learn.

## What is new in Version 2.1

- **Notes:** DOCX round trips now preserve shape geometry, comments and replies, multiple sections with separate headers and footers, endnotes, fields, bookmarks, watermarks, and page background color. Pasted HTML is sanitized before it enters the document.
- **Grids:** XLSX support now includes data validation dropdowns, icon-set conditional formatting, tables, structured references, improved chart previews, and basic chart creation and editing. Inserting or deleting rows and columns also updates tables, filters, validation, and conditional formatting.
- **Slides:** PPTX support now includes image cropping, shape effects and picture fills, richer table borders and cell layout, more transitions, morph data, and broader entrance, emphasis, exit, and motion-path animation handling. A deck metadata XSS issue and several slide show bugs were fixed.

## The Apps

### ComfyOffice Notes

![ComfyOffice Notes](docs/screenshots/notes.png)

A document editor for writing and formatting text documents.

- Rich text formatting: fonts, sizes, bold/italic/underline/strikethrough, superscript/subscript, and text color
- Paragraph styles (normal, headings, quote), lists, and line spacing controls
- Insert tables (with a hover dimension picker), pictures, dividers, page breaks, cover pages, dates, and alert boxes
- Automatic table of contents generation from headings
- Footnotes with automatic numbering
- Find and replace that works on the text itself without damaging document structure
- Read-aloud using your browser's speech synthesis
- Four document templates, including a business report
- Page setup: margins, paper size (Letter/A4/Legal), orientation, and watermarks
- Word count and document statistics, including proper counting for Japanese and other CJK text
- Open and save Word (`.docx`) with formatting, headers/footers, footnotes, TOC, and tracked changes preserved; also HTML, plain text (`.txt`), and legacy `.doc` export
- Print layout, web layout, and read mode views, plus a dark mode

### ComfyOffice Grids

![ComfyOffice Grids](docs/screenshots/grids.png)

A spreadsheet application with a canvas-rendered grid and a real formula engine.

- 1,000 rows × 100 columns with smooth scrolling and range selection
- Formulas with arithmetic, comparison, and text concatenation operators
- Built-in functions including `SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN`, `IF`, `CONCAT`, `ROUND`, `ABS`, and `SQRT`
- Cell ranges, nested functions, multiple arguments, and absolute references (`$A$1`)
- Correct recalculation order, with `#CIRCULAR!`, `#VALUE!`, and `#DIV/0!` error values where appropriate
- Multiple sheets per workbook: add, rename, delete, and switch between sheets
- Cell formatting: fonts, sizes, bold/italic/underline/strikethrough, colors, alignment, and number formats (general, currency, percent)
- Merge and unmerge cells, insert/delete rows and columns (formula references shift accordingly), and sort ranges
- Copy, cut, and paste ranges, with relative references adjusted to the paste position
- Find and replace across the sheet
- Three templates (financial statement, project tracker, monthly budget)
- Open and save Excel (`.xlsx`) with formatting, conditional formatting, data validation, filters, freeze panes, images, charts, and print settings preserved; also CSV and HTML tables
- Grid statistics, zoom controls, dark theme, and undo/redo (up to 30 steps)

### ComfyOffice Slides

![ComfyOffice Slides](docs/screenshots/slides.png)

A presentation editor for building slide decks in the browser.

- Five built-in templates to start from, plus blank decks
- Add, duplicate, delete, and reorder slides; slide sorter view included
- Place text boxes, shapes, tables, images, and callout boxes anywhere on a slide
- Drag and resize elements directly with the mouse, with elements kept inside the slide bounds
- Rich text formatting: fonts, sizes, bold/italic/underline, alignment, and colors
- Five visual themes (Classic Light, Modern Slate, Emerald Executive, Dark Cyber, Sunset Warmth)
- Slide transitions and entrance element animations (fade, bounce, slide-up)
- Freehand pen drawing, with ink stored per slide
- Full-screen slide show mode with a laser pointer
- Open and save PowerPoint (`.pptx`) with shapes, tables, themes, notes, transitions, and animations preserved
- Save and load decks as JSON for backup or moving between devices
- Undo/redo history and a dark theme toggle

## Getting Started

### Option 1: Use it online

If this repository is published with GitHub Pages, just open the project page in your browser and pick an app from the start screen (`index.html`). Everything runs locally in your browser tab.

### Option 2: Download and run locally

1. Download `ComfyOffice-Notes.html`, `ComfyOffice-Grids.html`, and/or `ComfyOffice-Slides.html`.
2. Open the file in any modern browser (Chrome, Edge, Firefox, Safari, and Chromium-based browsers should all work).
3. That's it. No build step, no dependencies, no network connection required. Use **File > Open** in each app to open `.docx` (Notes), `.xlsx` (Grids), or `.pptx` (Slides) files.

Each file is fully self-contained, so a single file is all you need for that app.

## Data Storage and Privacy

ComfyOffice has no server component. Nothing you type is uploaded anywhere.

- Your work is **automatically saved to IndexedDB** in your browser as you edit, and restored when you reopen the app.
- Each app keeps its own database, so Slides, Grids, and Notes never overwrite each other.
- If IndexedDB is unavailable (for example in some private-browsing modes), the apps fall back to `localStorage` and tell you so in the status bar.
- **Important:** because storage lives in your browser, clearing your browser data (or using a different browser/profile/device) will make your saved work inaccessible. For anything important, use each app's export feature to save a file copy (`.pptx`/JSON for Slides, `.xlsx`/CSV for Grids, `.docx` for Notes).
- The apps warn you before closing the tab if there are unsaved changes.

## Updates

On startup, the app checks `version.json` in this repository. If a newer version is available, a notice appears with a link to the release. When offline or the check fails, it shows that updates could not be checked. The app itself keeps working either way. Only the version file is fetched: no user data is sent.

## Known Limitations

ComfyOffice is a personal project, not a full replacement for a commercial office suite. Please be aware of the following:

- **File-format compatibility is extensive but not perfect.** `.docx`, `.xlsx`, and `.pptx` files open and save with formatting preserved, but some advanced features are approximated (see below).
- **Notes:** shape gradients are approximated as solid colors, and shape shadows, patterns, and picture fills may be lost. EMF/WMF images show as placeholders (their data is kept when saving back to `.docx`).
- **Grids:** the grid is limited to 1,000 rows × 100 columns. Chart editing is basic, and editing a chart may drop detailed chart formatting. Pivot tables, slicers, macros, and external links are not supported.
- **Slides:** animation playback does not reproduce every click step from PowerPoint, and real PowerPoint rendering has not been verified. Charts become tables and SmartArt becomes text. Master-slide decorations are not imported.
- **No real-time collaboration or cloud sync.** Documents live in one browser on one device unless you export and move them yourself.
- **Mobile support is minimal.** The layouts adapt to small screens and basic touch input works, but the apps are designed primarily for desktop use with a mouse and keyboard.
- **Very large documents** may become slow, since everything is rendered and stored locally in a single page.

## Development Notes

- Each app is a **single HTML file** containing its markup, styles, and application logic.
- Third-party libraries are **inlined into the files** rather than loaded from a CDN, so the apps keep working offline and never break because a CDN changed or went down. This makes the files larger (roughly 0.5 to 2.5 MB), which is an acceptable trade-off for portability.
- Styling is built with Tailwind CSS (compiled ahead of time and embedded), icons come from Font Awesome Free, and Office file handling uses JSZip with direct OOXML reading/writing, plus SheetJS and PptxGenJS. Drag-and-drop in Slides uses Interact.js.
- See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the full list of embedded libraries and their licenses.
- There is no build system to run: edit the HTML file, reload it in a browser, and you are done.

## License

ComfyOffice is released under the [MIT License](LICENSE).

Copyright (c) 2026 TheComfyProject

Embedded third-party libraries remain under their own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for details and attribution.

## Disclaimer

ComfyOffice is an independent personal project. It is **not affiliated with, endorsed by, or connected to Microsoft** in any way. Microsoft, Office, PowerPoint, Excel, and Word are trademarks of the Microsoft group of companies. The interface is inspired by common office-software conventions purely for familiarity.

The software is provided "as is", without warranty of any kind. Keep backups of important documents by exporting them to files.
