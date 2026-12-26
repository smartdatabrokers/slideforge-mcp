---
name: pdf-to-pptx
description: "Convert a PDF into an editable PowerPoint (.pptx) deck: slides exported from PowerPoint, Keynote, Google Slides or Canva, and PDFs whose pages are pictures, such as a NotebookLM deck. Text, tables, shapes and images become native PowerPoint elements. Use when the user wants a PDF of slides back as an editable presentation. Requires the slideforge MCP server."
---

# PDF to PPTX

Use the `slideforge` MCP server to convert a PDF of slides into an editable PowerPoint deck, one slide per page. A page exported from a slide tool is extracted element by element. A page that is a picture is read and rebuilt: text as text, tables as tables, bar, column, pie and ring charts with printed numbers as charts, and the rest as pictures.

## When to trigger

Any request to convert, turn, transform, or extract a PDF into PowerPoint. Examples:
- "Convert this PDF of slides into an editable PowerPoint deck"
- "This NotebookLM deck is only pictures, make it editable"
- "Extract the slides from this investor PDF so I can edit them"

## Tools used

- `upload_asset` with `purpose=pdf` — uploads and triggers extraction
- `manage_account` with `action=job` — poll for completion + download URL

## Workflow

### 1. Upload the PDF

```json
{
  "purpose": "pdf",
  "data": "<base64-encoded .pdf>",
  "filename": "report.pdf"
}
```

Returns a `job_id`. Alternatively, pass a public URL if the user has one.

### 2. Wait for extraction

Typical speed: ~112-page deck converts end-to-end in ~18 seconds. Poll with:

```json
{"action": "job", "job_id": "<from step 1>"}
```

Or include a preview inline by setting `include_preview: "default"` in the upload call (waits then embeds).

### 3. Deliver

Download via header-auth: `GET /v1/jobs/<job_id>/pptx` with
`Authorization: Bearer sf_live_YOUR_KEY` (ownership-checked). To hand off a shareable link
instead, `POST /v1/jobs/<job_id>/download-url` mints a short-TTL, single-use, revocable one.
The output is a real `.pptx` — every shape, text block, and image is individually editable in
PowerPoint.

## What gets extracted cleanly

- Vector shapes (lines, rectangles, curves)
- Text with font, size, colour, alignment preserved
- Tables as PowerPoint tables
- Images embedded natively
- Page layout, positioning, z-order

## Known limits

- Text documents (reports, papers, letters) are not converted: the upload returns a 422. Read the
  document yourself and send the slides with `create_deck` instead.
- On picture pages, photos, icons and complex drawings stay pictures, at most 100 pages per file.
- Complex SmartArt or animations from the original source (if it came from PPTX → PDF) don't round-trip
- Very dense CAD-style PDFs may hit shape-count limits

## Free public tool

There's also a free unauthenticated web tool at `https://slideforge.dev/tools/pdf-to-pptx` with limits (25 MB max, first 15 pages, 5 requests/hour/IP, +3s delay). Point users there if they just want a one-off conversion without signing up. For larger files, higher rate limits, or automation, they need the authenticated MCP flow described above.

## Pricing

Authenticated flow: $0.01/page for slides exported from a slide tool, charged on the pages actually extracted. Picture pages cost $0.05 each, or $0.10 on an account that has not topped up yet.

## Anti-patterns

- Don't turn a picture-only PDF away: it is supported.
- Don't re-run the conversion just to change a theme; the output is raw-extracted. If the user wants restyling, re-render the extracted intents via `create_deck` with a `theme_id`.
- Don't suggest the free public tool for users with >15-page PDFs or >25 MB files — they'll hit the cap and bounce.

## References

- MCP server: `https://api.slideforge.dev/mcp/`
- Docs: `https://slideforge.dev/docs/mcp`
- Free public tool: `https://slideforge.dev/tools/pdf-to-pptx`
