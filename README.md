# Job Hunt Copilot

## Fit Check (`job-fit.html`)

Fit Check is a Claude-powered artifact. It is an app that runs inside claude.ai and uses Claude itself to compare a job description with a resume.

- **Input:** paste a job description. For the resume, paste the text or upload a PDF (the text is pulled out in the browser with pdf.js).
- **Output:**
  - A match score (0–100) with a short summary.
  - A table of each requirement marked matched, partial or missing, quoting the resume as evidence.
  - Suggested rewrites for resume bullets, plus ATS keywords to add.
  - Likely interview questions with talking points.
- **History:** each user can save comparisons, and only that user can see them.
- **Cost:** every user runs Claude on their own Claude account. There is no API key and no server.

### How it works

| Piece | Artifact capability |
|---|---|
| Comparison | `sample` asks Claude (`sample.json`, `modelTier: "complex"`) for a single JSON report. |
| Saved history | `db` + `user` save each comparison at `data/users/<viewer id>/<doc id>`, which is private to each viewer. |

### Republishing

The page is a plain HTML fragment. Publish it with Claude's Artifact tool and these capabilities:
`{ "sample": {}, "db": {}, "user": {} }`.
