# Security policy

## Reporting a vulnerability

Report it privately with GitHub's **[Report a vulnerability](https://github.com/Soflutionltd/Slate/security/advisories/new)** form (Security tab of this repository). Please do not open a public issue for a vulnerability.

Say what you found, how to reproduce it, and which version and system you used (the version is shown in Slate's settings). A PDF file that triggers the problem helps most. The maintainer answers on the report itself, fixes confirmed vulnerabilities in a new release, and credits you in its notes unless you prefer otherwise.

## Supported versions

Only the latest macOS release is supported. Slate proposes each new version by itself while it runs.

The Windows and Linux builds stopped at 0.3.130 and receive no fixes. Treat them as unsupported.

## What Slate does on your computer

Slate is a desktop application that runs with the rights of your user account. This describes version 0.3.155 as read in its source.

- **It is not sandboxed.** The macOS build uses the hardened runtime, but not the App Sandbox. The main process can read and write any file your account can.
- **It parses files you give it with several engines, all in the main process or the web view:**
  - PDFium (prebuilt C++ library from [bblanchon/pdfium-binaries](https://github.com/bblanchon/pdfium-binaries), tag `chromium/7891`) draws pages and extracts text;
  - lopdf (Rust) reads and rewrites the file structure;
  - MuPDF (C, compiled in) repairs damaged files at opening;
  - PDF.js (JavaScript, in the web view) builds the text layer, the search index, the outline and form fields;
  - the `image` crate decodes PNG and JPEG, and Apple Vision reads page images for OCR.
- **JavaScript inside a PDF is not executed** by the interface (`enableScripting: false` in PDF.js). Links inside a PDF are not opened.
- **It makes network requests** for updates, for fonts, and for the AI features you turn on. The README lists each one under "Your data".
- **It can start other programs:** the bundled `slate-ocr` and `alto-mcp` helpers, `open` to hand a link to your browser or mail app, `lp` for printing, and, if you use local agents, `npx` to download and run an agent adapter from npm.

## What it protects, and what it does not

- **A hostile PDF is the main risk, and nothing isolates the parsers.** A memory-safety bug in PDFium or MuPDF, reached through a crafted file, would run with your account's rights. Slate does not render in a separate, restricted process the way a browser does. Version 0.3.155 added a limit against files built to exhaust memory. If you handle files from unknown senders, open them in a sandboxed reader first.
- **The web view has no Content-Security-Policy** (`"csp": null` in `tauri.conf.json`), and the interface can call every command of the app, including commands that read or write a file at any path. If text taken from a PDF were ever inserted in the page as HTML, it could use those commands. A review of the places where the interface builds HTML found none that insert document text without escaping it, but there is no second barrier behind that.
- **The updater trusts GitHub and one signing key.** The update file is fetched over HTTPS from the releases of this repository. The downloaded archive is verified against a minisign public key built into the app, and is not installed if the check fails. Someone who took over the repository alone could not push an update; someone holding the private key could. The macOS app is also signed with the publisher's Apple Developer ID.
- **An AI you connect can read and change your documents.** Through the assistant, a local agent or "Connect an AI", a model can read any open document, open any `.pdf` file of your computer by path, and edit text, forms, comments and page order without asking. Slate asks you only before six actions: delete pages, add page numbers, add a header or footer, add a watermark, replace bookmarks, save. A model that reads a PDF containing instructions written by someone else can be led to use those tools. Keep connections short-lived and revoke them in Settings.
- **"Connect an AI" goes through a server of the publisher.** Tool calls and results (document text, page images) pass through a Cloudflare Worker at `slate-mcp.antoinep-templates.workers.dev`. It is not end-to-end encrypted: the relay sees the content in transit, and so does the AI provider. Access is tied to a device secret created by Slate (stored hashed on the relay) and to an OAuth grant you approve with a 6-digit code valid 10 minutes; wrong codes are limited to 8 per 15 minutes per network address. Whoever sees the code during those 10 minutes and is in an authorization flow can connect to your Slate. An authorized AI keeps a refresh token valid 180 days, until you revoke it in Settings.
- **The local server for agents is reachable only from your computer.** It listens on `127.0.0.1` on a random port, requires a random 40-character bearer token created at each launch, and refuses any request with an `Origin` header. The token is passed to the agent Slate started. Another program running under your account could read it from that process; such a program can already read your files.
- **`alto-mcp` has no confirmation step.** An MCP client that starts it can read and rewrite any PDF your account can reach. The client's own permission prompt is the only gate.
- **API keys are in the system keychain.** Versions up to 0.3.153 kept the key in a plain file (`llm.json`); 0.3.154 moves it to the keychain and deletes the file.
- **Local traces are not protected.** Recovery copies, undo history, recent-file thumbnails and saved signature images are stored unencrypted in your Library folder. `/tmp/alto_debug.log` is readable by other users of the computer and can contain a short excerpt of text you edited.
- **Redaction and encryption are not certified.** Redaction removes text objects and should be checked with another tool. "Protect" uses AES-256 with the password you give; its strength is the strength of that password.

## State of review

Slate has one maintainer. No audit report by an outside security firm has been published, and the PDF handling has not been fuzzed in a systematic way. The source is public to read, and reports from outside are welcome.
