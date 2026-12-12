<div align="center">

# ComfyOffice

**English** · [日本語](README.ja.md)

**A cozy little office suite that lives in a single HTML file.**

Documents, spreadsheets, presentations, and PDFs: right in your browser.
No install. No account. No server. Works offline.

[![Version](https://img.shields.io/badge/version-3.3-blue)](https://github.com/TheComfyProject/ComfyOffice/releases/tag/v3.3)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyOffice/)
[![Offline](https://img.shields.io/badge/works-offline-success)](#getting-started)

### [TRY IT ONLINE](https://thecomfyproject.github.io/ComfyOffice/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyOffice/releases/latest)

| Notes | Grids | Slides | PDF |
|:---:|:---:|:---:|:---:|
| Multiple documents with full `.docx` open/save, TOC, footnotes, and print preview | Spreadsheets with 244 functions, a real formula engine, and `.xlsx` I/O | Presentations with themes, transitions, animation timeline, and full `.pptx` open/save plus PDF export | PDF viewing, bookmarks, annotation and form editing, extraction, and encryption |
| [Open](https://thecomfyproject.github.io/ComfyOffice/ComfyOffice-Notes.html) | [Open](https://thecomfyproject.github.io/ComfyOffice/ComfyOffice-Grids.html) | [Open](https://thecomfyproject.github.io/ComfyOffice/ComfyOffice-Slides.html) | [Open](https://thecomfyproject.github.io/ComfyOffice/ComfyOffice-PDF.html) |

</div>

## Highlights

- **Four apps, in order:** Notes for documents, Grids for spreadsheets, Slides for presentations, and PDF for viewing and editing PDF files.
- **Zero installation**: each app is one HTML file. Double-click it or open it from a web page.
- **Self-contained**: all JavaScript libraries, styles, icons, and fonts are inlined. No CDN requests, no external dependencies, no tracking. The only optional network use is P2P co-editing (below), and only when you start it.
- **Offline-friendly**: works without a network connection once you have the file.
- **Private by design**: your documents never leave your device unless you explicitly start a P2P co-editing session with a peer. There is no backend, no analytics, and no telemetry.
- **Automatic saving**: work is saved automatically to your browser's IndexedDB storage and restored the next time you open the app.
- **Real Office and PDF files**: Notes opens/saves `.docx`, Grids opens/saves `.xlsx`, Slides opens/saves `.pptx`, and PDF opens/saves `.pdf`, with formatting preserved where the format allows it.
- **Familiar interface**: a ribbon-style toolbar modeled after the office software most people already know, so there is very little to learn.
- **P2P co-editing (new in v3.1):** all four apps can co-edit peer-to-peer over WebRTC with manual code exchange (no signaling server) and AES-GCM encryption. It is implemented but **not yet verified between real devices** — see the v3.1 notes and Known Limitations.
- **No AI features:** ComfyOffice does not include AI writing, AI generation, or AI analysis features, and it does not send your documents to an AI service.

## What is new in v3.3

- **PDF menu screen:** ComfyOffice PDF now opens with the same backstage menu as Notes, Grids and Slides, with a red sidebar, dark workspace, template-style cards and a drag and drop area. Press File or Esc to open and close it.
- **Unified design:** the PDF start screen now matches the rest of the suite.

## What was new in v3.1

### Notes

- **Multiple documents:** keep several documents side by side and switch between them, instead of a single open document.
- **Print preview:** check the paginated result before printing.
- **Heading styles H1-H6:** all six heading levels are available, not just the first few.
- **Table cell editing:** edit table cells in place with dedicated cell tools.
- **Image resizing:** resize inserted images directly in the document.
- **Reading time:** an estimated reading time is shown for the document.

### Grids

- **244 built-in functions:** the function catalog is completed and expanded to 244 functions, up from about 150.
- **Circular-reference detection:** formulas that refer back to themselves are detected and reported instead of looping or silently producing wrong values.
- **Chart editing:** edit existing charts (data, type, and options) after creating them, rather than deleting and recreating them.
- **Pivot "show as" display formats:** pivot values can be shown as percentages, differences, running totals, and other display formats, not only as raw totals.

### Slides

- **Rulers:** rulers around the slide canvas for positioning elements.
- **Zoom:** zoom the editing canvas in and out.
- **Icons:** insert icons onto slides.
- **Background images:** set an image as a slide background.
- **Animation timeline:** arrange element animations on a timeline instead of only picking an effect per element.
- **Laser pointer:** a laser pointer for presenting (also available in the slide show).
- **PDF export:** export the deck as a PDF file, in addition to `.pptx` and JSON.

### PDF

- **Bookmarks:** view and use the document outline / bookmarks to navigate.
- **Text and image extraction:** extract text and images out of a PDF.
- **Form-field editing:** edit form fields themselves (not only fill them in).
- **Annotation editing:** edit existing annotations, in addition to adding new ones.

### All four apps: P2P co-editing

- **Peer-to-peer co-editing in Notes, Grids, Slides, and PDF,** with no account and no ComfyOffice server. There is no signaling server either: the two sides exchange WebRTC connection codes by hand (copy and paste through chat, email, or any other channel), then connect directly.
- **Encrypted:** every co-editing message is encrypted with AES-GCM using a shared room password / passphrase that both sides enter, on top of WebRTC's own transport encryption. Connection codes contain network candidates, so only share them with the person you are connecting to.
- **Conflict handling:** edits sync with CRDT-style last-writer-wins registers and presence (who is connected), so simultaneous edits merge instead of one side overwriting the whole document. Last-writer-wins still means that if both sides change the exact same spot at the same time, one of the two changes wins.
- **STUN is optional:** on the same LAN/VPN, peers can connect with no external server at all. For peers on different networks, a public STUN server can optionally be enabled to help find a connection path; even then it is only used for connection setup, and document data stays peer-to-peer. In Grids, Slides, and PDF, STUN is off unless you explicitly enable it; in Notes the STUN checkbox is on by default and can be unchecked for same-network / LAN-only use. There is no TURN relay, so some strict NAT/firewall combinations may not connect at all.
- **Honest status: not yet verified on real devices.** P2P co-editing is implemented in all four apps, but it has **not** been tested end-to-end between two real devices on real networks yet. Treat it as experimental: try it, but do not rely on it for important work until it has been verified, and keep exporting file backups as usual.

## What was new in v3.0

### PDF (new in v3.0)

- **A fourth app, ComfyOffice PDF,** joins Notes, Grids, and Slides as a single self-contained HTML file: `ComfyOffice-PDF.html`.
- **Viewing:** open and read PDF files in the browser, with page navigation and zoom.
- **Annotations:** add and edit 10 kinds of annotations, and save them back into the PDF file.
- **Page management:** reorder, rotate, delete, and otherwise manage pages in a document.
- **Merge and split:** combine multiple PDF files into one document, or split a document into separate files.
- **Forms:** fill in PDF form fields and save the completed form.
- **Encryption:** protect a PDF with password encryption using AES, so the saved file requires the password to open.
- **Metadata:** view and edit document metadata such as title and author information stored in the file.
- **Compression:** reduce file size with structural compression of the PDF file structure. See Known Limitations for what this does and does not do.

### Notes

- **Markdown shortcuts** while typing, so common Markdown syntax turns into formatted content as you write.
- **Code blocks with syntax highlighting** for source code in documents.
- **Callout boxes** for notes, warnings, and other highlighted asides.
- **To-do lists** with checkable items inside a document.
- **Outline view** based on headings, for jumping around longer documents.
- **Improved comments,** with clearer handling of comment threads in the document.
- **Snapshot comparison:** compare a saved snapshot against the current document to see what changed.
- **Markdown import and export:** open `.md` files and save documents back out as Markdown, in addition to `.docx`, HTML, and plain text.

### Grids

- **Formula autocomplete** while typing formulas, with suggestions for function names.
- **Series autofill:** drag to extend number, date, and other recognizable series across cells.
- **TSV support:** paste and work with tab-separated values, alongside CSV.
- **Multi-column sort:** sort a range by several columns at once, in priority order.
- **Filter views:** save named filter configurations and switch between them without changing the underlying data.
- **Named ranges:** define names for cell ranges and use those names in formulas.
- **Trendlines** on charts, to show the direction of a data series.
- **Pivot tables with multiple fields:** pivot tables now support multiple row and column fields, beyond a single field on each axis.

### Slides

- **Multi-select and marquee selection:** select several elements at once by clicking or by dragging a selection rectangle.
- **Grouping:** group selected elements so they move and resize together, and ungroup them when needed.
- **Align and distribute:** line elements up against each other and spread them out evenly.
- **Snapping and smart guides:** elements snap to positions while dragging, with guides shown when they line up with other elements.
- **Rotation:** rotate elements on a slide.
- **Z-order controls:** bring elements forward or send them backward to control what overlaps what.
- **Presenter view:** a dedicated view for the presenter while the audience sees the slides.
- **Nine themes** to choose from, up from the previous set.
- **Six slide layouts** for arranging titles, text, and other content on a slide.

### Common to all four apps

- **IndexedDB storage:** each app saves its work automatically in the browser's IndexedDB and restores it on the next visit.
- **Snapshots and version history:** save snapshots of your work and look back at earlier versions.
- **JSON import and export:** back up or move app data as JSON files.
- **Storage usage display:** see how much browser storage the app is using, so saved work does not grow without you noticing.

## The Apps

### ComfyOffice Notes

![ComfyOffice Notes](docs/screenshots/notes.png)

A document editor for writing and formatting text documents.

- Rich text formatting: fonts, sizes, bold/italic/underline/strikethrough, superscript/subscript, and text color
- Multiple documents side by side, print preview, and an estimated reading time
- Paragraph styles (normal, headings H1-H6, quote), lists, and line spacing controls
- Table cell editing in place and direct image resizing
- Markdown shortcuts while typing, code blocks with syntax highlighting, callout boxes, and to-do lists with checkable items
- Outline view from headings, improved comments, and snapshot comparison against earlier saved states
- Insert tables (with a hover dimension picker), pictures, dividers, page breaks, cover pages, dates, and alert boxes
- Automatic table of contents generation from headings, with automatic updates as you edit
- Shapes with gradient, pattern, and picture fills, shadows, glow, arrowheads, connectors, and grouping
- Full change history: view revisions and accept or reject all
- Charts, SmartArt, and OLE objects preserved when saving back to `.docx`
- Footnotes with automatic numbering
- Find and replace that works on the text itself without damaging document structure
- Read-aloud using your browser's speech synthesis
- Four document templates, including a business report
- Page setup: margins, paper size (Letter/A4/Legal), orientation, and watermarks
- Word count and document statistics, including proper counting for Japanese and other CJK text
- Open and save Word (`.docx`) with formatting, headers/footers, footnotes, TOC, and tracked changes preserved; also Markdown (`.md`) import/export, HTML, plain text (`.txt`), and legacy `.doc` export
- Print layout, web layout, and read mode views, plus a dark mode

### ComfyOffice Grids

![ComfyOffice Grids](docs/screenshots/grids.png)

A spreadsheet application with a canvas-rendered grid and a real formula engine.

- 1,048,576 rows × 16,384 columns with smooth scrolling and range selection
- Formulas with arithmetic, comparison, and text concatenation operators, plus formula autocomplete while typing
- 244 built-in functions including `SUM`, `AVERAGE`, `XLOOKUP`, `SUMIFS`, `IF`, and `CONCAT`
- Series autofill for extending number, date, and other recognizable series by dragging
- Pivot tables with multiple row and column fields, "show as" display formats (percentages, differences, running totals, and more), refresh, and `GETPIVOTDATA`, plus slicers for click-to-filter
- Multi-column sort, filter views for switching between saved filter configurations, and named ranges usable in formulas
- Charts with trendlines, plus editing of existing charts after creation
- External links resolved from cached values; VBA in `.xlsm` files preserved on save (not executed)
- Cell ranges, nested functions, multiple arguments, and absolute references (`$A$1`)
- Correct recalculation order with circular-reference detection, and `#CIRCULAR!`, `#VALUE!`, and `#DIV/0!` error values where appropriate
- Multiple sheets per workbook: add, rename, delete, and switch between sheets
- Cell formatting: fonts, sizes, bold/italic/underline/strikethrough, colors, alignment, and number formats (general, currency, percent)
- Merge and unmerge cells, insert/delete rows and columns (formula references shift accordingly), and sort ranges
- Copy, cut, and paste ranges, with relative references adjusted to the paste position
- Find and replace across the sheet
- Three templates (financial statement, project tracker, monthly budget)
- Open and save Excel (`.xlsx`) with formatting, conditional formatting, data validation, filters, freeze panes, images, charts, and print settings preserved; also CSV, TSV, and HTML tables
- Grid statistics, zoom controls, dark theme, and undo/redo (up to 30 steps)

### ComfyOffice Slides

![ComfyOffice Slides](docs/screenshots/slides.png)

A presentation editor for building slide decks in the browser.

- Five built-in templates to start from, plus blank decks
- Add, duplicate, delete, and reorder slides; slide sorter view included
- Six slide layouts for arranging titles, text, and other content
- Place text boxes, shapes, tables, images, icons, and callout boxes anywhere on a slide, with rulers and canvas zoom for precise placement
- Slide background images
- Drag and resize elements directly with the mouse, with elements kept inside the slide bounds
- Multi-select and marquee selection, grouping and ungrouping, align and distribute, snapping with smart guides, rotation, and Z-order controls
- Rich text formatting: fonts, sizes, bold/italic/underline, alignment, and colors
- Nine visual themes, including Classic Light, Modern Slate, Emerald Executive, Dark Cyber, and Sunset Warmth
- Slide transitions and entrance element animations (fade, bounce, slide-up), arranged on an animation timeline, with click-step playback
- Charts (bar, line, area, pie, doughnut, scatter, radar, combo) with CSV editing
- SmartArt diagrams (process, cycle, hierarchy, and more)
- Insert and play video and audio, embedded in the PPTX on save
- Freehand pen drawing, with ink stored per slide
- Full-screen slide show mode with a laser pointer, plus a presenter view for the person presenting
- Export the deck as PDF, in addition to `.pptx` and JSON
- Open and save PowerPoint (`.pptx`) with shapes, tables, themes, notes, transitions, and animations preserved
- Save and load decks as JSON for backup or moving between devices
- Undo/redo history and a dark theme toggle

### ComfyOffice PDF

A PDF viewer and editor that runs entirely in the browser, in one HTML file.

- Open and view PDF files with page navigation, zoom, and bookmarks (document outline) for navigation
- Add and edit 10 kinds of annotations, saved back into the PDF file; existing annotations can be edited too
- Extract text and images from a PDF
- Manage pages: reorder, rotate, and delete pages
- Merge several PDF files into one, or split one document into separate files
- Fill in PDF form fields and save the completed form, and edit the form fields themselves
- Encrypt a PDF with AES password protection
- View and edit document metadata stored in the file
- Compress the PDF file structure to reduce file size
- Download it on its own as the single file `ComfyOffice-PDF.html`, or get it together with Notes, Grids, and Slides in the release zip

## Getting Started

### Option 1: Use it online

If this repository is published with GitHub Pages, just open the project page in your browser and pick an app from the start screen (`index.html`): Notes, Grids, Slides, or PDF. Everything runs locally in your browser tab.

### Option 2: Download and run locally

1. From the [latest release](https://github.com/TheComfyProject/ComfyOffice/releases/latest), download the single HTML file for the app you want: `ComfyOffice-Notes.html`, `ComfyOffice-Grids.html`, `ComfyOffice-Slides.html`, or `ComfyOffice-PDF.html`. If you only need the PDF app, `ComfyOffice-PDF.html` on its own is all you need. A zip containing all four apps (Notes, Grids, Slides, and PDF) is also available on the release page.
2. Open the file in any modern browser (Chrome, Edge, Firefox, Safari, and Chromium-based browsers should all work).
3. That's it. No build step, no dependencies, no network connection required. Use **File > Open** in each app to open `.docx` (Notes), `.xlsx` (Grids), `.pptx` (Slides), or `.pdf` (PDF) files.

Each file is fully self-contained, so a single file is all you need for that app.

## Data Storage and Privacy

ComfyOffice has no server component. Nothing you type is uploaded anywhere, and there are no AI features that send your documents anywhere for processing. The one exception is a P2P co-editing session that you start yourself: edits then go directly to the peer you connected to, encrypted with AES-GCM, with no server in between (an optional public STUN server, if enabled, only helps set up the connection and never receives document data).

- Your work is **automatically saved to IndexedDB** in your browser as you edit, and restored when you reopen the app. Snapshots and version history are kept in the same browser storage, and each app can show how much storage it is using.
- Each app keeps its own database, so Notes, Grids, Slides, and PDF never overwrite each other.
- If IndexedDB is unavailable (for example in some private-browsing modes), the apps fall back to `localStorage` and tell you so in the status bar.
- **Important:** because storage lives in your browser, clearing your browser data (or using a different browser/profile/device) will make your saved work inaccessible. For anything important, use each app's export feature to save a file copy (`.docx` or Markdown for Notes, `.xlsx`/CSV/TSV for Grids, `.pptx`/JSON for Slides, `.pdf` for PDF), or use JSON import/export to back up app data.
- The apps warn you before closing the tab if there are unsaved changes.

## Updates

On startup, the app checks `version.json` in this repository. If a newer version is available, a notice appears with a link to the release. When offline or the check fails, it shows that updates could not be checked. The app itself keeps working either way. Only the version file is fetched: no user data is sent.

## Known Limitations

ComfyOffice is a personal project, not a full replacement for a commercial office suite. Please be aware of the following:

- **File-format compatibility is extensive but not perfect.** `.docx`, `.xlsx`, `.pptx`, and `.pdf` files open and save with formatting preserved where possible, but some advanced features are approximated (see below).
- **Notes:** chart and SmartArt rendering is approximate. EMF/WMF images show as placeholders unless an SVG fallback is present (their data is kept when saving back to `.docx`). OLE objects are preserved but not executed. Some in-app decoration, such as code block styling, callouts, and to-do presentation, does not carry over into `.docx` export, because the DOCX format has no direct equivalent for it; the text itself is kept.
- **Grids:** dynamic array spill display is not supported. Filter views are an in-app convenience and are not saved into `.xlsx` files, so they do not reappear when the file is opened elsewhere or re-imported. VBA macros are preserved but never executed.
- **Slides:** SmartArt is exported as grouped shapes, so its layout cannot be changed in PowerPoint. Grouped elements are expanded into their individual shapes when exported to `.pptx`, so the grouping itself is not preserved in the PPTX file. Real PowerPoint rendering has not been verified. Master-slide decorations are not imported.
- **PDF:** Japanese text in FreeText annotations depends on the appearance stream (AP) generated for the annotation, and may not render as expected in every viewer. Fonts are not embedded for newly added CJK text, so other viewers substitute a font of their own and the result can look different. XFA forms and JavaScript embedded in a PDF are not supported: XFA form content may not display or fill correctly, and PDF JavaScript is never executed. Compression only restructures the PDF file structure; it does not recompress images or remove embedded fonts, so files dominated by large images may barely shrink.
- **P2P co-editing is experimental and not yet verified on real devices.** It is implemented in all four apps (WebRTC, manual code exchange with no signaling server, AES-GCM encryption, CRDT-style last-writer-wins sync), but it has not been tested end-to-end between two real devices on real networks. Connection setup is manual (copy/paste codes), there is no TURN relay so some NAT/firewall combinations may fail to connect, and simultaneous edits to the exact same spot resolve last-writer-wins, so one change can overwrite the other. There is still **no cloud sync**: outside a live P2P session, documents live in one browser on one device unless you export and move them yourself.
- **No AI features.** There is no AI writing assistance, generation, or analysis in any of the four apps.
- **Mobile support is minimal.** The layouts adapt to small screens and basic touch input works, but the apps are designed primarily for desktop use with a mouse and keyboard.
- **Very large documents** may become slow, since everything is rendered and stored locally in a single page.

## Development Notes

- Each app is a **single HTML file** containing its markup, styles, and application logic.
- Third-party libraries are **inlined into the files** rather than loaded from a CDN, so the apps keep working offline and never break because a CDN changed or went down. This makes the files larger (roughly 0.8 to 3.0 MB), which is an acceptable trade-off for portability.
- Styling is built with Tailwind CSS (compiled ahead of time and embedded), icons come from Font Awesome Free, and Office file handling uses JSZip with direct OOXML reading/writing, plus SheetJS and PptxGenJS. Drag-and-drop in Slides uses Interact.js. The PDF app uses PDF.js for rendering and @cantoo/pdf-lib for editing and saving PDF files.
- See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the full list of embedded libraries and their licenses.
- There is no build system to run: edit the HTML file, reload it in a browser, and you are done.

## License

ComfyOffice is released under the [MIT License](LICENSE).

Copyright (c) 2026 TheComfyProject

Embedded third-party libraries remain under their own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for details and attribution.

## Disclaimer

ComfyOffice is an independent personal project. It is **not affiliated with, endorsed by, or connected to Microsoft** in any way. Microsoft, Office, PowerPoint, Excel, and Word are trademarks of the Microsoft group of companies. The interface is inspired by common office-software conventions purely for familiarity.

The software is provided "as is", without warranty of any kind. Keep backups of important documents by exporting them to files.

## What is new in v3.3

- PDF icons unified to SVG, inline text annotation editing, Japanese FreeText and CJK form appearance, XFA dataset editing, image recompression.
- Notes icon skew fixed, chart and SmartArt rendering, EMF/WMF rendering, code/callout/to-do DOCX styling.
- Grids dynamic array spill display and filter views saved into XLSX.
- Slides SmartArt and group preservation in PPTX, master slide decoration import.
- Save message unified as Save locally (time) in all apps.
