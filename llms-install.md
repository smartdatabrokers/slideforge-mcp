# SlideForge MCP Server Installation

This is a remote MCP server. No local installation required.

## Setup

1. Add to your MCP config with URL: `https://api.slideforge.dev/mcp/`
2. Authentication is handled via OAuth 2.1 (Claude Desktop) or API key (other clients)
3. For API key auth, sign up at [slideforge.dev](https://slideforge.dev) and get a key from Console
4. No npm install, no Docker, no local dependencies needed

## Claude Desktop

```json
{
  "mcpServers": {
    "slideforge": {
      "url": "https://api.slideforge.dev/mcp/"
    }
  }
}
```

## Other Clients (API Key)

```json
{
  "mcpServers": {
    "slideforge": {
      "command": "npx",
      "args": [
        "mcp-remote@latest",
        "https://api.slideforge.dev/mcp/",
        "--header",
        "Authorization: Bearer sf_live_YOUR_KEY"
      ]
    }
  }
}
```

## Capabilities

- 11 tools + guided workflow prompts (2 more enterprise-gated: generate_report, manage_connections)
- `create_slide` — structured intent (form + typed fields, binds verbatim) or brief; `mode=code` for sandboxed python-pptx; every response carries a fidelity manifest
- `create_deck` — multi-slide parallel render into one merged .pptx (failed slides isolated + free)
- `plan_slide` — brief → ranked form/variant candidates (free)
- `browse_catalog` — 200+ patterns with JSON Schemas + example intents, themes, code-mode widgets, `type=brands` for your brand kits (free)
- `edit_slide` / `edit_deck` — change a rendered slide or deck in place, no model, same job id (free)
- `translate_deck` — PPTX translation, 35 languages, formatting preserved ($0.02/slide)
- `inspect_deck` — Deck Quality Report for any pptx: overflow, hidden content, contrast, tiny type (free)
- `draw_deck` — any pptx drawn as PNGs and a PDF, without Office ($0.01/page)
- `upload_asset` — logos, brand template PPTX, images; `purpose=recreate` turns a picture of a slide into the same slide ($0.10 per file); `purpose=pdf` extracts PDFs into editable intents ($0.01/page — PowerPoint/Keynote/Google-Slides/Beamer-exported PDFs only today); `purpose=brand` uploads a brand kit template (`purpose=theme` is the same thing under its old name, still accepted)
- `manage_account` — balance, usage, jobs, feedback (`action=feedback_list` reads your filed reports back), security status, `action=brand_report` for a brand kit's fidelity report (free)
- REST-only: `POST /v1/repair`; brand-kit export/import (`/v1/brands`)

Pricing: creating a slide $0.05 · transforming $0.02 (translate, repair) · checking free
(dry_run, plan, inspect). 60 free slides on signup. Machine-readable: GET /v1/pricing
