# Changelog

What changed for users, newest first. Dates are those of the GitHub release (UTC). This file was rebuilt from the notes of the 166 GitHub releases and from the git history; it was not kept at the time. Versions published on the same subject within a few days are grouped. Version 0.3.128 was never published.

Platforms: unless a line says otherwise, a release is for macOS. Windows and Linux builds exist for 0.3.123, 0.3.124, 0.3.127, 0.3.129 and 0.3.130 only.

Source: `main` holds the source up to 0.3.130. Later versions were built from work that is on the branch `wip/rattrapage-0.3.155`.

## 0.3.155 (2026-10-15)

- PDFs open again on older macOS versions, by drag and drop as well as with Open.
- Before replacing your file, Save checks that the new PDF can be reopened, also on USB sticks and network disks.
- Security: a PDF built to exhaust memory no longer can.
- Scrolling no longer bounces at the bottom of a document.

## 0.3.154 (2026-10-13)

- **Built-in assistant that acts on the open document**: reads, searches, edits, reorders pages. Providers: Anthropic, OpenAI, Google Gemini, Mistral, xAI, OpenRouter, and local Ollama and LM Studio.
- **API keys move to the system keychain.** Earlier versions kept the key in a plain file.
- 16 more tools for connected AIs (forms, comments, bookmarks, pages, page numbers, header and footer, watermark, page preview, search, redo). The release note named three actions that wait for your approval in Slate (deleting pages, saving, adding a watermark). The code of 0.3.155 asks before six: those three, plus page numbers, header or footer, and replacing bookmarks.
- Local agents: Claude Code, Codex and Gemini CLI can be started from Slate.
- Save writes to a temporary file and renames it, so a file is never half written.
- Thumbnails and pages of large files are drawn by the native engine.
- Deleting text no longer leaves a white rectangle.
- **First universal build: Slate runs on Intel Macs.** A `Slate.dmg` is published again.

## 0.3.140 to 0.3.153 (2026-10-02 to 2026-10-05)

- **0.3.140: the original file changes only when you save (Cmd+S).** Automatic saving on tab close is removed. New "Save a copy". Closing with unsaved changes always asks.
- 0.3.146: "Connect an AI" connector for web AI clients, off by default. Paste replaces the text of a block.
- 0.3.147: typing a character that the PDF's font does not contain is refused, where it used to be inserted invisibly.
- 0.3.149: Undo after a text edit no longer makes the page unreadable.
- Other text-editing fixes: white masks left by deletions, selection frame, emptied blocks, deleting the last digits of an amount, reopening a document after an unsaved session.

## 0.3.131 to 0.3.139 (2026-09-18 to 2026-09-30)

- Right-click menu on blocks (cut, copy, paste, delete, select all, duplicate).
- After an update, documents reopen with their unsaved changes.
- Home screen at launch. Recent-file thumbnails show the whole page and your edits.
- 0.3.139: large PDFs open sooner (the visible page is drawn first); closing a tab is immediate.

## 0.3.123 to 0.3.130 (2026-09-10 to 2026-09-18)

- **Windows and Linux builds**, with updates (0.3.124) and native OCR on Windows. 0.3.130 is the last version published for them.
- Automatic saving becomes silent: closing a tab saves without a dialog (0.3.123, 0.3.130). Removed in 0.3.140.
- Edit history is kept when a file is reopened.
- Tabs are restored after an update.
- Dates in forms are always shown as dd/mm/yyyy.

## 0.3.105 to 0.3.122 (2026-09-05 to 2026-09-09)

- Forms can be filled on screen, with date pickers, image buttons and signature fields.
- Automatic saving per document, with a switch (removed in 0.3.140).
- The update prompt is driven by a native timer, so it appears while the window is in the background.
- "Organize pages": drag and drop, rotation by quarter turns, delete, straighten.

## 0.3.90 to 0.3.104 (2026-08-03 to 2026-09-02)

- Tabs can be dragged out to a new window, onto another Slate window, or out of Slate as a file (0.3.100, 0.3.101, 0.3.104).
- Saved signatures and initials: draw, type or import (0.3.103).
- Print panel with preview, scaling and duplex; CUPS panel with paper size and tray; label cropping for 4x6 thermal printers (0.3.94 to 0.3.102).
- FOGRA39 color conversion for print (0.3.94).
- Pages fit the window width by default (0.3.91).
- Fix: scanned pages with layered images render correctly (0.3.90).

## 0.3.49 to 0.3.89 (2026-07-07 to 2026-07-24)

- **Text is edited inside the PDF itself** (0.3.49, then at content-stream level in 0.3.52), keeping the original font, kerning and table columns. Each edit is checked, and Slate falls back to an overlay when the check fails (0.3.50, 0.3.51).
- Characters missing from a font are written with a bundled fallback font (0.3.60). Later changed: see 0.3.147.
- Unlimited undo, with a history panel (0.3.58).
- Editing works line by line; Enter is refused inside existing text (0.3.78, 0.3.84).
- Quick share to WhatsApp, Gmail, Outlook, Teams and mail (0.3.64).
- Save overwrites the open file; Export makes a copy (0.3.82, 0.3.83).
- Add text, image or signature from the Edit bar; header, footer, watermark and page numbers (0.3.86 to 0.3.89).
- The update retries by itself when a download fails (0.3.56).

## 0.3.0 to 0.3.48 (2026-06-23 to 2026-07-07)

- Bulleted and numbered lists in added text (0.3.0).
- The update prompt appears while the app is in use (0.3.1). The updater always fetches the newest version and checks again when you click (0.3.40).
- Blocks move with the arrow keys (0.3.5).
- Export keeps untouched pages as they were; only edited pages are flattened (0.3.9).
- OCR text can be edited like other text (0.3.11).
- Many fixes to how text looks while it is selected, moved and edited: size, blur, position, fonts (0.3.2 to 0.3.48).

## 0.2.0 to 0.2.9 (2026-06-18 to 2026-06-23)

- 0.2.0: built-in updates, with a prompt, a signed download and a restart.
- 0.2.4: updates no longer open an installer window.
- 0.2.6: the update check repeats while the app runs.
- 0.2.7, 0.2.8: printing a PDF from the Finder opens the print panel in Slate.
- 0.2.9: resize and rotate handles on text blocks.

## 0.1.0 (2026-06-18)

- First public build, for Apple Silicon Macs.
