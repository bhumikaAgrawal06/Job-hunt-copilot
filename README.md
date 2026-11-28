# Job Hunt Copilot · Fit Check

**Fit Check** compares your resume with a job description. It is a single HTML file, published as a **Claude artifact** and installed as a **desktop app**. Claude itself does the analysis, so there is no backend, no API key and no hosting bill.

![Fit Check report: match score, requirement map and tabs for resume edits and interview prep](docs/screenshot-report.png)

<sub>Screenshot uses fictional example data.</sub>

---

## Why this is interesting: artifacts as desktop apps

Most AI apps need a server that holds an API key, a database and a deployment pipeline. Fit Check needs none of these. It is one `.html` file that relies on capabilities built into Claude artifacts:

| Capability | What it gives the app | What it replaces |
|---|---|---|
| `sample` | Calls Claude from the page on the **user's own Claude account**. The app sends a prompt and gets structured JSON back. With `images: true`, Claude can also read page images, which helps with scanned resumes. | An LLM API key and a backend proxy |
| `db` + `user` | A per-user document store. Saved comparisons live under `data/users/<id>/` and are private to each person. | A database and an auth system |
| `desktop` | **"Install as app"** in the Claude desktop app. The page runs in its own window with its own icon (drawn on a canvas at runtime), like a native app. | Electron packaging, code signing and an installer |

The result works like a desktop app: it opens in its own window, keeps your history and is powered by a frontier model. It is still just a web page you can read in one sitting.

### Who pays for the AI?
Each person who opens the app runs Claude on **their own** Claude plan. The author pays nothing per use, and nobody manages API keys.

---

## What it does

1. **Input:** paste a job description, and paste your resume or upload it.
   - **Text PDFs** are parsed in the browser with [pdf.js](https://mozilla.github.io/pdf.js/).
   - **Design-tool or scanned PDFs**, whose text is stored as images, are rendered page by page and transcribed by Claude.
   - **PNG/JPG resumes** are transcribed by Claude as well.
2. **Compare:** one Claude call returns a strict JSON report:
   - **Match score** (0–100), with a plain-language verdict and summary.
   - **Requirement map:** each requirement is marked *must* or *nice*, then *matched*, *partial* or *missing*, with a verbatim quote from the resume as evidence. The prompt tells Claude never to invent experience.
   - **Resume edits:** honest rewrites of existing bullets, plus ATS keywords to add.
   - **Interview prep:** likely questions about your gaps, with talking points.
3. **Save:** keeps each comparison in your private history, so you can revisit every application.

![Animated reading state while Claude analyzes the documents](docs/screenshot-reading.png)

---

## Install it as a desktop app

1. Open the published artifact in the **Claude desktop app** (Mac or Windows).
2. Click **Install as app**, either the button in the page header or the option in the artifact's menu.
3. Launch **Fit Check** from your Dock, Start menu or launcher.
4. On your first comparison, allow the app to use Claude.

> "Install as app" only appears in the desktop app's main window, not in a browser or the phone app. In a browser, the same page works as a normal web app.

### Troubleshooting PDF uploads
If the app says your computer didn't let it read the file:
- Copy the PDF to a local folder such as **Downloads**. Cloud-only files in iCloud, OneDrive or Dropbox may not be on your computer yet.
- On macOS, go to **System Settings → Privacy & Security → Files & Folders → Claude** and allow Downloads or Documents. Then restart Claude.
- You can also drag the file straight onto the resume box.

---

## Build your own

You don't need a build step. The whole app is `job-fit.html` plus the pdf.js files.

1. Ask Claude to publish `job-fit.html` as an artifact with these capabilities:
   ```json
   { "sample": { "images": true }, "db": {}, "user": {}, "desktop": {} }
   ```
2. Publish these supporting files alongside it, at the same relative paths:
   - `vendor/pdfjs/pdf.min.js`
   - `vendor/pdfjs/pdf.worker.min.js`
3. Open the artifact link in the Claude desktop app and install it.

### How the code is organized (all in `job-fit.html`)
- **Prompt and parsing:** `buildPrompt()` writes the instructions and the JSON shape. `normalize()` validates whatever comes back.
- **Claude call:** `sample.json(prompt, { modelTier: "complex", signal })`. It has a Stop button and an error message for each failure code.
- **PDF reading:** two engines, a background Worker first and a main-thread parser as fallback. When a PDF has no text layer, it falls back to Claude transcribing the pages.
- **History:** `db.collection("data/users/" + uid)`, a live `onSnapshot` list, and a two-step delete.
- **Desktop:** `claude.use("desktop")` sets the window size and a canvas-drawn icon inside the app. In the desktop app's main window it shows an **Install as app** button instead.
- **Security:** all model output is inserted with `textContent`, never as HTML.

---

## Project structure

```
job-fit.html          # the whole app: HTML, CSS, JS
vendor/pdfjs/         # pdf.js 3.11.174 (Apache-2.0), published alongside the page
docs/                 # README screenshots (fictional example data)
```

## Credits
- PDF parsing: [pdf.js](https://github.com/mozilla/pdf.js) by Mozilla, Apache-2.0 (see `vendor/pdfjs/LICENSE`).
- Fonts: Fraunces, Inter and JetBrains Mono, via Google Fonts.
- Built with Claude. Analysis runs on Claude through the Claude artifacts runtime.
