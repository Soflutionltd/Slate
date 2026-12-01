# Slate

**A desktop PDF reader and editor for macOS, written in Rust with a Tauri shell. Free software under the AGPL-3.0.**

Slate opens PDF files, lets you change text line by line, move and add text, images and signatures, fill forms, reorder pages, run OCR and compress or protect a file. It is published by Soflution and maintained by one person.

[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0--or--later-blue)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/Soflutionltd/Slate?label=release)](https://github.com/Soflutionltd/Slate/releases/latest)

![The Slate window with a one-page demo quote open, the tool list on the left](docs/assets/slate-app.png)

<sub>Slate 0.3.x with a demo document (fictitious data). The interface exists in French and English.</sub>

This page describes **Slate 0.3.155**, the latest release (2026-10-15). Where a statement comes from reading the source and not from a test, it says so. See [Source and releases](#source-and-releases) for which source tree was read.

---

## Is it for you?

- **Yes, if you use a Mac** (macOS 11 or later, Apple Silicon or Intel) and want to read PDFs, fix a word or an amount in one, add text, a signature or an image, fill a form, reorder or delete pages, make a scan searchable, or shrink a file, without an account.
- **Yes, if you want an AI model to work on the document that is open**, with your own API key, a local model, or an AI client connected through MCP. All of that is off until you set it up. Read [AI features](#ai-features) first: some of it sends document content to third parties.
- **Probably not, if you need what a full PDF suite does.** Slate does not have:
  - real PDF annotations. Highlights and comments are notes kept by the app, not written in the PDF. Another reader will not show them;
  - paragraph reflow. Text is edited one line at a time;
  - conversion to Word, Excel or text;
  - creation of form fields, and XFA forms;
  - verification of digital signatures, timestamps or long-term validation;
  - PDF/A or PDF/X output, preflight, Bates numbering;
  - a prompt for password-protected files (opening a file that needs a password to open is, from reading the code, not supported).
- **Not on Windows or Linux today.** The last Windows and Linux builds are 0.3.130 (2026-09-18). They receive no updates and are not part of the latest release. See [Known limits](#known-limits).
- **Not for documents where an edit must be exact and verifiable** (legal, regulated, signed files) without checking the result yourself. See what happens to edited pages under [Edit text](#edit-text).

## Before you install

- **License.** GNU AGPL-3.0-or-later ([LICENSE](LICENSE)). You may use, study, modify and share Slate. If you distribute a modified version, or let others use one over a network, you must offer them its source under the same license. This is a summary, not the terms: read the license.
- **What gets installed.** One application, downloaded as `Slate.dmg` (43.6 MB for 0.3.155, from the release page; the archive used by the updater is 40.5 MB). It contains the main program, the PDFium library (`libpdfium.dylib`), and two helper programs: `alto-mcp` (an MCP server for AI clients, started only by such a client) and `slate-ocr` (Apple Vision OCR, started only when you run OCR).
- **Signature.** The macOS build is signed with the Apple Developer ID `Soflution ltd (TB8CC687M3)`. The release script builds a universal app (Apple Silicon and Intel), submits the app and the disk image to Apple notarization, and stops if Gatekeeper does not report them as notarized. Both points were read in the script; they were not re-checked on the published files for this page. You can check yours: `spctl -a -vv /Applications/Slate.app`.
- **It checks for updates on its own.** While Slate is running, it requests a small file from GitHub **every 15 seconds**: a native loop starts 4 seconds after launch, and the interface runs its own check 3.5 seconds after launch, every 15 seconds, and each time the window comes back to the foreground. There is no setting to turn the check off. When a newer version exists, Slate shows a prompt. It downloads and installs only if you accept, or without asking once "Automatic updates" is on. That option is off by default; it is switched on from Settings, and also by the "update automatically" button of the prompt itself. The download is verified against a minisign public key built into the app before it is installed.
- **Nothing runs when Slate is closed.** No login item, no daemon, no scheduled job.
- **It can load fonts from Google.** When you edit text, Slate may request the font from `fonts.googleapis.com` by family name. There is no setting to turn that off. Details under [Your data](#your-data).
- **One maintainer, no outside audit.** No security firm has reviewed Slate, and no performance measurement has been published. Releases are frequent (166 between June and October 2026) and each one is checked by the maintainer alone. See [SECURITY.md](SECURITY.md).

## Install

### Download (macOS 11 or later, Apple Silicon and Intel)

1. Download [`Slate.dmg`](https://github.com/Soflutionltd/Slate/releases/latest/download/Slate.dmg) from the [latest release](https://github.com/Soflutionltd/Slate/releases/latest).
2. Optional: compare its SHA-256 with the digest GitHub shows next to the file on the release page.

   ```bash
   shasum -a 256 ~/Downloads/Slate.dmg
   ```

3. Open the disk image and drag **Slate** to *Applications*.

The other files of a release (`Slate.app.tar.gz`, `Slate.app.tar.gz.sig`, `latest.json`) are used by the updater. You do not need them.

### Build from source

The `main` branch holds the source of 0.3.130, not of the latest release ([Source and releases](#source-and-releases)). The steps below follow the CI workflow (`.github/workflows/build-desktop.yml`) and the project scripts. They were not re-run for this page.

Requirements:

- [Rust](https://rustup.rs/) stable and the Tauri CLI: `cargo install tauri-cli --version "^2"`.
- A C toolchain and Perl. The build compiles MuPDF and OpenSSL from source, which takes several minutes.
- macOS: Xcode command line tools. Linux (Ubuntu 22.04 in CI): `libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev patchelf libfontconfig1-dev libfreetype6-dev libssl-dev pkg-config build-essential`. Windows: WebView2, Strawberry Perl and NASM.
- The PDFium library, which is not in the repository. CI takes it from [bblanchon/pdfium-binaries](https://github.com/bblanchon/pdfium-binaries/releases), tag `chromium/7891`. Put `libpdfium.dylib` (macOS), `libpdfium.so` (Linux) or `pdfium.dll` (Windows) in `src-tauri/`.

```bash
git clone https://github.com/Soflutionltd/Slate.git
cd Slate
# place the PDFium library in src-tauri/ first
cargo tauri build
```

On macOS, `src-tauri/tauri.conf.json` names the publisher's signing identity. Without that certificate the bundle step fails: remove `bundle.macOS.signingIdentity` from the file, or set it to `"-"` for an ad hoc signature. A build you make yourself is not notarized, and its updater would replace it with the official release.

## What it does

Everything in this section was read in the source of 0.3.155. Limits are listed with each function.

### Read

- Pages are drawn by PDFium. PDF.js runs next to it for the text layer, search, the outline and form fields.
- Tabs and several windows, continuous or single-page layout, zoom, fit to width, thumbnails, outline, text search that ignores accents.
- Slate remembers the page and zoom of the last 200 documents, and a list of 20 recent files with a thumbnail.
- JavaScript inside a PDF is not executed. Links inside a PDF are not clickable.
- Printing: native print panel on macOS, plus a CUPS panel with paper and tray options.

### Edit text

- Click a line to edit it. Slate first tries to change the text inside the page's content stream, keeping the original font and spacing. If that fails it tries PDFium, then falls back to drawing new text over the old one.
- **The unit is one line.** There is no paragraph reflow. A new line cannot be inserted inside existing text.
- Some edits are refused: a character that the PDF's embedded font does not contain, text in an encoding Slate does not handle, an encrypted document, text that spans several objects or columns.
- You can add new text blocks, with font, size, color, bold, italic, underline and alignment, and move, resize, duplicate or delete blocks.
- **Edited pages can lose their text, and Slate does not warn you when it happens.** When you save, an edited page is rewritten as vector content only if every change on it qualifies and no signature was placed on it. Otherwise the whole page is replaced by an image of itself, rendered at scale 3 (216 dpi). On such a page text is no longer selectable or searchable, and the file gets larger. Cases read in the code (`canVectorEditBlock` and `exportStrategyForPage` in `app.js`), not a complete list:
  - an image was moved, resized, hidden or added;
  - a signature was placed on the page;
  - a block is rotated, or has mixed formatting inside it;
  - an existing block was moved or resized without its text being changed;
  - a block uses a font loaded from Google Fonts that is not available to the native engine;
  - an added block is empty or smaller than 4 points;
  - an OCR block was changed and its confidence is under 70 %;
  - the code's own classification also lists resized blocks and blocks where original glyphs are kept next to changed ones.

  Two fallbacks go further. If the vector step fails, every edited page is flattened. If the combined step fails as well, **every page of the document** is flattened, including pages you did not touch. Otherwise untouched pages are kept as they were. Compare the saved file with the original when selectable text matters.
- Undo and redo, with a history panel. The history of a file is kept for 30 days.

### Images and signatures

- Move, resize or delete an image of a page, or add a PNG or JPEG. Replacing an image in place is not available in the app.
- Draw, type or import a signature and place it on a page. Up to 12 signatures are stored by the app. This is a picture of a signature, not a digital signature.
- Digital signature: Slate can sign a PDF with a certificate file (`.p12` or `.pfx`), as an invisible PAdES B-B signature. No timestamp and no long-term validation data are requested. Slate does not verify signatures, and does not warn you before changing a file that is already signed. Saving such a file after an edit will most likely invalidate its signature.

### Forms

- Fill existing AcroForm fields: text, checkboxes, radio buttons, lists, date fields, image buttons and signature fields.
- Slate cannot create form fields. XFA forms are not supported.

### Pages and documents

- Reorder, rotate, delete and extract pages; merge files; crop; remove blank pages; straighten scanned pages.
- Add page numbers, a header or footer, a watermark.
- Edit document properties. Edit bookmarks, as a flat list: nested bookmarks are flattened when you save them.
- Remove or flatten the annotations a PDF already contains.
- Splitting a file into several files, and inserting a blank page into a document, are not available in the app.

### OCR, compression, protection, redaction

- **OCR** adds a text layer to scanned pages. On macOS it uses Apple Vision on the device. The recognized text is not sent anywhere.
- **Compress** resamples images and re-encodes them as JPEG, at one of three levels (longest side 1000, 1600 or 2400 pixels). This is lossy. Images in CMYK, with a color profile or a mask are left alone.
- **Protect** encrypts a file with a password (AES-256). **Remove password** needs the current password.
- **Redact** searches for a word or phrase, deletes the text objects that contain it from the page, and draws a black rectangle. A whole text object is removed, which can be more than the phrase. Text inside reusable page elements (form XObjects) is probably not removed, and whether earlier versions of the content can remain in the saved file has not been tested. Check a redacted file with another tool before you send it.
- **Images to PDF**, export of a page as PNG or JPEG, extraction of the images of a file.
- Conversion of colors to FOGRA39 for print, which needs Ghostscript and an ICC profile installed on the computer.
- **Share** makes a temporary copy and opens WhatsApp, Gmail, Outlook, Teams or your mail app with a prepared message. The file itself is not uploaded by Slate. The prepared message contains the file name and its full path on your disk, which includes your user name.

### Saving

- The file you opened changes only when you save (Cmd+S). Slate writes to a temporary file, checks that the result opens, then replaces the original. It keeps no backup copy of the original.
- "Save a copy" and "Export" write a new file.

## AI features

All of these are off until you turn them on. Each one is a different path for your document.

| Feature | How you turn it on | Where document content goes |
| --- | --- | --- |
| Built-in assistant, cloud model | Choose Anthropic, OpenAI, Google Gemini, Mistral, xAI or OpenRouter in Settings and enter an API key | To that provider, from your computer |
| Built-in assistant, local model | Choose Ollama, LM Studio or a custom address on your computer | Nowhere outside the computer |
| Local agents (Claude Code, Codex, Gemini CLI) | Pick one in the assistant. Needs Node.js | To the provider of that agent |
| "Connect an AI" (ChatGPT, Claude, Le Chat and other MCP clients on the web) | Settings > Connectors, then give the AI a 6-digit code | Through a relay server run by the publisher, then to the AI's provider |
| `alto-mcp` for desktop MCP clients | "Connect Claude Desktop" in Slate, or add the binary to a client by hand | To the provider of that client |

What an AI can do once connected, through the 27 tools shared by the assistant, the local agents and "Connect an AI":

- read the text of any open document, find text, get the layout of a page, **receive a page as an image**, list form fields, comments and bookmarks;
- **open any `.pdf` file of your computer by its path**, without a confirmation in Slate, and then read it;
- change text, add text, move or delete blocks, fill forms, add or delete comments, rotate and move pages, undo and redo, without a confirmation;
- delete pages, add page numbers, a header or footer or a watermark, replace bookmarks, and save the file: for these six, Slate asks you first.

There is no setting that makes every tool ask first. A model can be misled by text inside a PDF it reads (prompt injection). Connect an AI only while you need it, and prefer documents you trust.

Details of each path:

- **Built-in assistant.** Requests go from Slate to the provider you chose. The model is told the file name, the page count and the current page; document content is sent when the model calls a tool. API keys are stored in the system keychain (service `com.soflution.slate.ai`). For OpenRouter, "Connect" opens `openrouter.ai/auth` in your browser, waits for the answer on a temporary listener at `127.0.0.1` (random port, path `/callback`), then exchanges the code for a key with a request to `openrouter.ai/api/v1/auth/keys` and stores that key in the keychain. When the assistant panel opens, Slate looks for Ollama and LM Studio on `127.0.0.1`.
- **Local agents.** Slate starts the agent's adapter with `npx`, which downloads it from the npm registry at a pinned version on first use (`@agentclientprotocol/claude-agent-acp@0.88.0`, `@agentclientprotocol/codex-acp@2.1.1`, `@google/gemini-cli@0.63.0`). To give the agent its tools, Slate opens an HTTP server on `127.0.0.1`, on a random port, which stays open until the app quits. It requires a random 40-character token created at each launch, and refuses requests that carry an `Origin` header (web pages).
- **"Connect an AI".** Slate opens a WebSocket to `https://slate-mcp.antoinep-templates.workers.dev`, a Cloudflare Worker operated by the publisher, and keeps it open while the option is on. The AI client talks to that server over OAuth; you authorize it by typing a 6-digit code that Slate shows for 10 minutes. Every tool call and every result, including document text and page images, passes through this server. From reading its source, the relay stores a hash of the device secret, OAuth grants and the tool list, and does not store tool calls or results; Cloudflare request logging is enabled on it. The relay's source is in this repository only on the branch `wip/undo-delete-page` (folder `mcp-relay`), not on `main`. An authorized AI receives an access token valid 1 hour and a refresh token valid 180 days, so it stays connected for up to 180 days after its last refresh unless you revoke it. You can list and revoke connected AIs in the same settings panel.
- **`alto-mcp`.** A separate program inside the app bundle, started by the MCP client over stdio. It does not talk to the Slate window. It works on files by path, with the rights of your user account: read text, merge, split, rotate, delete and extract pages, replace text, edit a region, replace, insert or delete images, redact, set metadata, stamp, compress, protect, straighten and OCR. It has no confirmation step of its own: the permission prompt of your MCP client is the only gate. "Connect Claude Desktop" adds an entry named `alto-pdf` to `~/Library/Application Support/Claude/claude_desktop_config.json`.

## Your data

**Documents.** A PDF you open is read from your disk and processed on your computer. Slate has no account and no cloud storage, and contains no telemetry, analytics or crash reporting (none found in the source). A document leaves the computer only through an AI feature you turned on, or when you share or send it yourself.

**Network requests Slate makes**

| When | To | What is sent |
| --- | --- | --- |
| From 3.5 s after launch, then every 15 s while running, and when the window returns to the foreground | `github.com` (release file `latest.json`) | An HTTP request. GitHub sees your IP address and that Slate is running. Nothing about your documents |
| You accept an update, or automatic updates are on | `github.com` | Download of the new version |
| You click "Connect" for OpenRouter | `openrouter.ai` (in your browser, then from Slate) | An OAuth authorization code and its verifier; OpenRouter returns an API key |
| You select or edit a text block, pick a web font, export, or run OCR font matching | `fonts.googleapis.com`, then `fonts.gstatic.com` | The **name of a font family**, which can be the name of the font used in your PDF. Google sees your IP address. Only eight common families are never requested; a font installed on your computer can still be requested |
| The assistant panel opens | `127.0.0.1:11434` and `127.0.0.1:1234` | A probe for Ollama and LM Studio, on your computer only |
| You use an AI feature | The provider you chose, npm, or the relay | See [AI features](#ai-features) |
| You click Share, or a help link | Your browser or mail app opens the address | See Share above |

**Files Slate writes on macOS**

| Path | Content |
| --- | --- |
| `~/Library/Application Support/com.soflution.slate/edit-history/` | Undo history per file, up to 8 MB each. Ignored after 30 days but not deleted |
| `~/Library/Application Support/com.soflution.slate/autosave/` | Copies of open documents with unsaved changes, written before an update restarts the app. Not deleted afterwards |
| `~/Library/Application Support/com.soflution.slate/open-session.json` | The tabs to reopen after an update |
| `~/Library/WebKit/com.soflution.slate/` | Settings, recent files with thumbnails, page and zoom per document, your notes and highlights, saved signature images, the relay device identifier and secret if you used "Connect an AI" |
| `~/Library/Caches/com.soflution.slate/` | Web view cache, including downloaded fonts |
| `~/Library/Application Support/AltoPDF/` | Assistant settings (`ai.json`) and the configuration folders of local agents |
| System keychain, service `com.soflution.slate.ai` | API keys |
| Temporary folder: `slate-share/`, `slate-tab-drag/` | Copies of documents made for sharing or for dragging a tab out. Not deleted by Slate |
| `/tmp/alto_debug.log` | A diagnostic log, readable by other users of the computer: rendering timings and, when a text edit is refused, the first 80 characters of that text |

Notes and highlights live only in the app's storage. Export them (as a JSON file) if you need to keep them: removing the app's data removes them.

## Uninstall

1. Quit Slate and move `/Applications/Slate.app` to the Trash.
2. Remove its data:

   ```bash
   rm -rf ~/Library/Application\ Support/com.soflution.slate \
          ~/Library/Application\ Support/AltoPDF \
          ~/Library/WebKit/com.soflution.slate \
          ~/Library/Caches/com.soflution.slate \
          /tmp/alto_debug.log
   ```

3. In Keychain Access, delete the entries of service `com.soflution.slate.ai`, if you stored API keys.
4. If you used "Connect Claude Desktop", remove the `alto-pdf` entry from `~/Library/Application Support/Claude/claude_desktop_config.json`.
5. If you used "Connect an AI", revoke the connected AIs in Slate before uninstalling, and remove the connector on the AI's side. The relay keeps a device record that Slate cannot delete.
6. If Slate was your default PDF reader, choose another one in the Finder (Get Info > Open with).

## Known limits

- **Nothing has been measured or audited by a third party.** There is no published benchmark of opening or rendering speed, and no outside security review.
- **Windows and Linux are behind.** Their last builds are 0.3.130. The update file of later releases lists macOS only, so those builds stay at 0.3.130. The Windows installer and the Linux AppImage are not code-signed. On Linux, OCR needs `tesseract` installed; on Windows, "Print" only opens the file in the default PDF application.
- **The release pages of 0.3.131 to 0.3.155 show a Windows download link that does not work.** The release script writes that link into every release; no Windows file exists for those versions.
- **Edited pages may become images, without a warning** (see [Edit text](#edit-text)).
- **Notes and highlights are not PDF annotations.**
- **No backup of the original file** is made when you save, and Slate keeps no versions.
- **Existing digital signatures are not checked or protected.**
- **Redaction is not verified** against recovery from the saved file.
- **The update check cannot be switched off**, and neither can font requests to Google.
- **Temporary copies and recovery files are never cleaned up** by the app.
- **The interface is in French and English only.** Release notes are written in French.
- **The web view has no Content-Security-Policy**, and the app is not sandboxed. See [SECURITY.md](SECURITY.md).
- **Six prepress tools shown in the menu are disabled** ("Bientôt"), PDF/X among them.

## Source and releases

- `main` contains the source of **0.3.130**. The source of 0.3.131 to 0.3.155 is on the branch [`wip/rattrapage-0.3.155`](https://github.com/Soflutionltd/Slate/tree/wip/rattrapage-0.3.155), which has not been merged. This page describes 0.3.155 from that branch. That branch has no `LICENSE` or `NOTICE` file, and its own README is an older text that does not describe Slate: the license that applies is the one on `main` (AGPL-3.0-or-later, also declared in the `Cargo.toml` files of the branch).
- Git tags from `v0.3.131` to `v0.3.155` point to commits of `main` that do not contain the source of those versions. Do not use them to rebuild a release.
- macOS releases are built on the maintainer's computer with `scripts/release.sh`. The Windows and Linux builds were made by GitHub Actions.
- Version history: [CHANGELOG.md](CHANGELOG.md).

## How it is built

| Part | Technology | License |
| --- | --- | --- |
| Shell | [Tauri 2](https://v2.tauri.app/), Rust, the system web view (WebKit on macOS) | MIT or Apache-2.0 |
| Rendering, text extraction | [PDFium](https://pdfium.googlesource.com/pdfium/), prebuilt library | BSD-3-Clause and Apache-2.0 |
| Structure edits, save | [lopdf](https://github.com/J-F-Liu/lopdf) (a patched copy on the 0.3.155 branch) | MIT |
| Repair of damaged files | [MuPDF](https://mupdf.com/), compiled in. Its page renderer is in the code but only called from tests; thumbnails are drawn by PDFium | AGPL-3.0 |
| Text layer, search, forms | [PDF.js](https://mozilla.github.io/pdf.js/) 5.x, bundled | Apache-2.0 |
| Digital signature | underskrift, OpenSSL (static) | BSD-2-Clause, Apache-2.0 |
| OCR | Apple Vision (macOS), Windows.Media.Ocr or Tesseract (Windows), Tesseract (Linux) | System components |
| Image decoders and color management used by PDF.js | OpenJPEG, JBIG2 and qcms, as WebAssembly files shipped with PDF.js | Their license files are in `src-tauri/frontend-dist/vendor/wasm/` |
| PDF.js script sandbox | QuickJS as WebAssembly, shipped with PDF.js. Present in the bundle; Slate turns PDF scripting off | MIT upstream; no license file for it in the bundle |
| Bundled fonts | Liberation, Arimo, Tinos, Cousine; the Foxit standard fonts shipped with PDF.js | OFL-1.1, Apache-2.0; Foxit: see `vendor/standard_fonts/LICENSE_FOXIT` |
| Icons | [Lucide](https://lucide.dev) glyphs, copied into the interface | ISC |
| Interface | HTML, CSS and JavaScript without a framework | AGPL-3.0-or-later |

The PDF code Slate adds on top of these libraries is in `crates/pdf-engine`. All the licenses above allow distribution inside an AGPL-3.0 program. The [NOTICE](NOTICE) file currently names PDFium and lopdf only.

## Contributing

Issues and pull requests are welcome. Contributions are accepted under the AGPL-3.0-or-later. Report a vulnerability privately: see [SECURITY.md](SECURITY.md).

## License

GNU Affero General Public License v3.0 or later. See [LICENSE](LICENSE).

© 2026 Soflution.
