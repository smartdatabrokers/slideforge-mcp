# Changelog

All notable changes to the SlideForge MCP server.

## 5.10.2 — 2026-12-26 (skills only, the PyPI package stays at 5.10.1)

- New folder `plugins/slideforge/`: the plugin for Claude's directory, one skill that turns a picture
  or a picture-only PDF of slides into editable PowerPoint, with the hosted connector.
- `pdf-to-pptx` skill: picture-only PDFs (NotebookLM exports, scanned slides) are supported; it still said
  they were not.

## 5.10.1 — 2026-12-26

- Texts only: the README, `AGENTS.md`, `llms-install.md` and the examples say "free slides to
  start" without a number. New accounts start with 20 free slides since today; the texts still
  said 60. No tool, parameter or behaviour changed.

## 5.10.0 — 2026-12-09

- **Contract refresh for API `v5.389.1` — 7 tools become 11.** New: `edit_slide` and
  `edit_deck` (change a rendered slide or deck in place, free, no model; `edit_deck` with
  `theme_id` re-draws a whole deck), `inspect_deck` (the free Deck Quality Report, now a tool
  rather than REST-only) and `draw_deck` (any .pptx as PNGs and a PDF without Office,
  $0.01/page).
- `upload_asset` gains `purpose=recreate`: a picture of a slide becomes the same slide, text as
  text boxes and the rest as pictures ($0.10 per file). Also new: `theme_id` (ignored for
  recreate, and the answer says so) and `job_id` (save a recreate's own kit as a brand kit).
- `create_slide` gains `notes` (speaker notes). `translate_deck` covers 35 languages, adding
  Chinese, Japanese and Korean. Description updates on `create_deck`, `plan_slide` and
  `manage_account` annotations.
- **Fixed the refresh script and the live parity test.** Both read `/mcp/`, which since API
  `v5.327.0` serves a keyless caller the ChatGPT view (fewer tools, no prices). They now read
  `/mcp/canonical`; refreshing from `/mcp/` would have published the wrong surface.
- README, AGENTS.md, llms-install.md, the examples and the `translate-pptx` and
  `inspect-repair` skills now say 11 tools and 35 languages and describe the new tools. The
  Smithery badge and link are gone: the listing no longer exists (reported in #2 by
  @nils-friedrichs). The Links section points at the official MCP Registry entry and the new
  Discussions. Plugin manifests catch up from 5.1.0 to the package version.
- Snapshot captured from `/mcp/canonical` on 2026-12-09. Additive only, no tools or parameters
  removed or renamed.

## 5.9.0 — 2026-08-30

- **Contract refresh for API `v5.226.0` — brand kits reach the tool surface.**
  `upload_asset`'s `purpose` gains `brand` (the forward spelling of `theme` — one
  upload path, two names; `theme` still works) for uploading a `.pptx`/`.potx`/
  `.thmx` corporate template as a brand kit. `browse_catalog`'s `type` gains
  `brands`, listing a caller's kits with their versions (`theme_id=<slug>` renders
  the default version, `<slug>@<n>` pins one). `manage_account` gains
  `action=brand_report` (a kit's per-token fidelity report) and
  `action=feedback_list` (read your own filed reports back, with `status` and any
  `resolution`).
- README, llms-install.md, AGENTS.md and the `create-slide`/`pdf-to-pptx` skills
  now document brand kits and prefer `purpose=brand` in examples. Full brand-kit
  CRUD, DTCG export and URL import stay REST-only (`/v1/brands`) — not yet
  mirrored as MCP tools.
- Fixed a real pricing error in `skills/pdf-to-pptx/SKILL.md`: it claimed PDF
  extraction was free; it has always billed $0.01/page. Also corrected its
  claim that scanned/image-only PDFs extract as background images — they
  don't, the upload is rejected (422); only slide-tool-exported PDFs
  (PowerPoint, Keynote, Google Slides, Beamer, …) are supported today.
- Snapshot captured from the served surface on 2026-08-30 — additive only, no
  tools or parameters removed or renamed.

## 5.8.0 — 2026-08-24

- **Contract refresh for API `v5.212.0` — right-to-left decks and a larger menu.**
  `create_deck` gains the `direction` parameter (`rtl` typesets every slide
  right-to-left for Arabic/Hebrew decks — never inferred, pass it explicitly),
  matching the parameter `create_slide` already had; `create_slide`'s `direction`
  description is aligned with it.
- `create_slide`'s form menu picks up the families shipped since 5.7.0, including
  `exercise_prompt` (classroom exercises with a task prompt, definitions and rules).
- Snapshot captured from the served surface on 2026-08-24; the weekly published-
  surface parity sweep is what flagged the drift.

## 5.7.0 — 2026-08-10

- **Contract refresh for API `v5.165.0` — content finds its home.** Two new
  `hero_statement` variants: `visual_statement` (a key-message CONTENT slide — one
  decisive statement + a supporting image panel + up to 4 topic blocks) and
  `references_list` (the deck-closing bibliography: up to 8 sources with venue/year
  and DOI/URL). A `hero_statement` pin that carries real content may now return a
  non-blocking `better_home` warning naming the content form that lays it out
  properly (`suggested_form` + remedy) — the pin still renders; the choice stays
  with the caller.
- `create_deck` guidance now maps each deck slide job to its right form (case →
  `case_story`, definition → `editorial_split`, conclusion → `takeaway_stack`,
  metric targets → `kpi_metrics`, key message → `visual_statement`, references →
  `references_list`). Content packed onto a plain cover renders as furniture.
- Rolls up served-schema deltas since 5.6.0: `create_deck` `allow_partial` /
  `force_render` description clarifications, `manage_account` `_meta` note.

## 5.6.0 — 2026-08-07

- **Contract refresh for API `v5.154.0` — in-chat top-up.** `manage_account` gains
  `action=topup` (+ optional `amount`): mints a Stripe checkout link the user pays at
  directly; the wallet credits automatically on completion. Use it when a render is
  refused for balance — the 402 envelope also carries a ready `checkout_url` now.
- Rolls up the accumulated additive surface since 5.5.4: `create_slide` gains
  `direction` (RTL rendering), `create_deck` gains `imagery`/`imagery_tag`,
  `manage_account` gains `severity` on feedback, plus description refreshes across
  `plan_slide`, `translate_deck`, and `upload_asset`. **Additive throughout** —
  nothing built on 5.5.x breaks.

## 5.5.4 — 2026-07-28

- **Contract refresh.** `create_deck`'s description moved by one character upstream (deck children
  now inherit the deck's theme). No parameter, tool or shape changed — nothing built on 5.5.3
  breaks. Caught by the pre-tag parity sweep, which is exactly when it should be.

## 5.5.3 — 2026-07-25

- **Contract refresh for API `v5.116.0`.** `browse_catalog` gained a `theme_id` parameter (pass an
  uploaded theme's id with `type=themes` to get its branded furniture layouts + fill schemas), and
  `create_slide`'s `verify` description now matches what actually ships. **Additive** — nothing built
  on 5.5.2 breaks; the wrapper simply advertises the new parameter now.
- Caught within minutes by the new weekly published-surface sweep rather than by someone noticing
  months later: the API shipped a release, and the published wrapper was immediately behind.

## 5.5.2 — 2026-07-25

- **Contract refresh — the wrapper matches the production tool surface again.** The live parity
  detector (`tests/test_contract_parity.py`) had gone red: `create_slide`'s snapshot was behind prod
  on three parameter descriptions (`dry_run`, `min_font_pt`, `quality_profile`) and its tool
  description by 9 characters. **No tool was added or removed and no parameter changed** — the
  surface is identical, so nothing built against 5.5.1 breaks. What was wrong is that the package
  described the API slightly less well than the API describes itself, and those descriptions are
  what an agent reads to decide how to call us.
- **New: `scripts/refresh_contract.py`** — regenerates the snapshot from prod and prints exactly what
  drifted (`--check` reports without writing). This was a manual copy before, which is how the
  earlier cp1252 mojibake got in; the script writes UTF-8 explicitly with `ensure_ascii=False`.

## 5.5.1 — 2026-07-23

- Dockerfile `CMD` is now `["python", "-m", "slideforge_mcp"]` (command + args) instead of the
  bare console script, so container launchers that require a non-empty argument list — e.g.
  Glama's deploy config ("At least one command argument is required") — accept it. Adds
  `slideforge_mcp/__main__.py` so `python -m slideforge_mcp` runs the stdio server. Behaviour
  is identical to `slideforge-mcp`.

## 5.5.0 — 2026-07-23

Adds a **local stdio MCP server** alongside the hosted remote endpoint. It's a thin REST
client over `api.slideforge.dev` (holds no engine logic): the 7 tool schemas are baked in
locally — so `tools/list` works with no network and no key — and each call forwards to the
REST tool-dispatch endpoint (`POST /v1/tools/{name}`) authenticated with `SLIDEFORGE_API_KEY`.

- For clients that boot MCP servers from a container/stdio, and for offline schema discovery.
- Most agents should keep using the hosted remote server (`https://api.slideforge.dev/mcp/`,
  OAuth 2.1 or API key) — no install. See the README "Run it locally" section.
- Ships `pyproject.toml` (console entry `slideforge-mcp`), a Python package under
  `src/slideforge_mcp/`, a contract snapshot (`contract/tools_list.prod.json`) captured
  verbatim from prod, and a contract-parity test that fails if the wrapper drifts from the
  served surface.
- Replaces the previous `mcp-remote`-based Dockerfile (which registries reject as a proxy)
  with one that builds and runs the local server.

## 5.4.0 — 2026-07-21

Syncs the repo to the served surface (service v5.104.0).

### Payload grammar
- Stat prominence: list/workflow block items accept `metric: {value, label}` — renders as a
  stat column. Numeric fields want finite bare numbers (no % signs, units, currency symbols).
- Layer stacks: `orientation: "horizontal"` (left-to-right pipeline, crossing control rails)
  and per-component `state: current|target|gap` capability-heat tinting.
- `quality_profile` (executive/technical/appendix) answers on any form; measurement only.

### Contract honesty
- `dry_run` validated responses carry explicit next-step text; unknown intent fields warn
  (`field_ignored`) instead of vanishing; Gantt validates period + dependency references;
  matrix rows validate cell cardinality; a `display_shrink` warning fires when a
  display-scale design renders far below its intended size.
- Brief-routed fills may switch to a sibling variant when the fill's structure check
  disagrees with retrieval (`ai_completed` provenance, disclosed in the response meta).

### Rendering
- Consultant-grade structural upgrades across architecture diagrams: contained numbered
  layer stacks with solid control rails, continuous funnels, true staircase climbs with
  tinted maturity bands, nested-ring qualifiers, typed flow-node icons.
- Uploaded brand templates: native emit now clears the template's own footer chrome and
  header zones (per-template regression harness behind it).

## 5.3.0 — 2026-07-18

Syncs the repo to the served surface (service v5.90.1).

- **`min_font_pt`** on `create_slide` (and per-slide in `create_deck`): a BINDING minimum type
  size, 6–40pt. Text is never shrunk below the floor — it GROWS to meet it where the box allows;
  most catalog forms adapt to a 12pt ask dynamically. Content that cannot fit at the floor is a
  $0 `min_font_not_met` error naming the size it actually needs; `allow_truncation: true`
  renders the fitting subset (`fidelity: verbatim_truncated`, item-granular — never chopped
  words). Chart/axis furniture is judged on its own floor, so dense exhibits stay expressible.
- **Per-variant payload contracts**: `browse_catalog type=schema` + `variant=` returns that
  variant's exact machine-readable contract (JSON Schema, capacity, field mapping, worked
  example) — and every advertised example is now guaranteed to bind with nothing silently
  dropped (contract tests anchor examples against the render, not against themselves).
- **Fidelity forecast honesty**: `dry_run` no longer labels a `blocks` payload ignored when the
  binder's compatibility fallback binds it; `input_shape_hint` warnings steer toward each
  form's canonical `data.*` shape.

## 5.2.0 — 2026-07-15

Syncs the repo to the served surface (service v5.81.0). Three engineering arcs landed since 5.1.0,
each validated by an external retest (5.5 → 8.2/10):

- **`mode=safe`**: validate-then-render in ONE call — renders and bills only if faithful, otherwise
  a $0 invalid report with the fix. The recommended default over the dry_run round-trip.
- **Code-mode trust contract**: intent fields (`headline`/`context`/`takeaway`/`source_note`) render
  as deterministic chrome around your `build(prs, slide)`; `verify` tiers (`lint` default,
  `lint+vlm` visual second-look); helper geometry contracts reject impossible dimensions with exact
  numbers; code renders carry the same `status`/`warnings[]`/`errors[]` vocabulary and a measured
  `layout` readiness block. Code-mode slides are first-class deck children.
- **Quality profiles**: `quality_profile` (executive | technical | appendix) sets the readiness bar
  `layout.presentation_ready` is judged against — measurement only, never blocks or re-prices.
- **Complex-diagram robustness**: connector-routing/label solver kernel for flows, org charts,
  swimlanes; capacity contracts on relationship-heavy forms (over-dense content is refused honestly
  with a decomposition plan rather than rendered unreadable); six decomposition strategies.
- **Routing controls**: `variant_policy` (production_safe), literal `candidate_margin`, calibrated
  `route.confidence` with honest labels; decisive routes never read as ambiguity.
- **Honest-by-default flags**: `allow_fabrication` / `allow_truncation` / `allow_low_confidence` —
  the server rejects at $0 rather than guessing, unless you opt in.

## 5.1.0 — 2026-07-08

- **Native brand-template rendering**: `upload_asset(purpose="theme", data=<base64 .pptx>)`
  renders NATIVE by default — the output deck is built ON the client's own template file
  (master, layouts, fonts intact), not a color-matched imitation. Responses carry
  `brand_fidelity_level: "native"`.
- **Drag/drop theme upload**: omit `data` on a large theme file and the result card shows a
  drop zone — bytes never pass through the agent.
- **Branded furniture layouts**: `create_slide(form="template_layout", theme_id=..., data=...)`
  fills the template's own designed cover/agenda/section-divider/closing slides verbatim,
  deterministic and LLM-free. Discoverable via `browse_catalog(type="themes", theme_id=...)`.
- **Translation: 8 → 32 languages** (Latin, Cyrillic, and Greek scripts; no CJK/RTL yet), both
  REST and MCP.
- **Security hardening**: tool result bodies are now credential-free (no signed URLs); the
  .pptx downloads via header-auth (`Authorization: Bearer` + ownership check);
  `POST /v1/jobs/<job_id>/download-url` mints a short-TTL single-use handoff link; artifacts
  auto-delete after 30 days; every download is audit-logged;
  `manage_account(action=security_status)` discloses the full posture in-band.
- **New fidelity grade `partial`**: some supplied content did not make it onto the slide; the
  manifest names what was dropped.

## 5.0.0 — 2026-07-03

The v5 surface (the engine consolidation shipped on the service earlier this year, now
reflected here):

- **7 served tools** (+2 enterprise-gated) — `browse_catalog` replaces `search_catalog`; `create_slide` is intent-first
  (form + typed fields bind verbatim; `mode=code` remains); the creative/iterate/template
  modes and per-mode pricing are gone. One price: $0.05/slide, usable-or-free.
- **Fidelity manifest** on every response (verbatim | mixed | ai_completed) — the honesty layer.
- **Deck Doctor**: free `POST /v1/inspect` (Deck Quality Report for any pptx) +
  `POST /v1/repair` ($0.02/repaired slide, never alters words). New `inspect-repair` skill.
- **Plugin marketplace**: `/plugin marketplace add smartdatabrokers/slideforge-mcp` installs
  skills + the MCP server config (`.claude-plugin/`, `.mcp.json`).
- **AGENTS.md** (portable, agents.md standard) + **CLAUDE.md** for agent-native onboarding.
- Skills rewritten for the current surface; README/llms-install/examples refreshed.

## [4.0.1] — 2026-04-22

### Fixed
- Tool annotation semantics corrected for Claude Connectors Directory
  compliance: `destructiveHint=false` on create/translate/generate tools
  (they create content, they don't destroy), `readOnlyHint=false` on
  `manage_account` (feedback submission writes), `idempotentHint=true`
  on `upload_asset` (safe to retry).
- Response size cap added to every inline preview embed (2 MB raw bytes
  / 1920px longest dim in "full" mode) so tool results stay under
  Anthropic's 25K-token MCP limit.

### Added
- Three Claude Agent Skills in `skills/` — create-slide, translate-pptx,
  pdf-to-pptx — mirroring the core MCP tools.

## [4.0.0] — 2026-04-22

### Added
- Component Library v4: flagship primitives (CapabilityMap, ScatterBubble,
  DecisionLog), composition as first-class path (Strategy on a Page,
  Portfolio steering), chart semantics overhaul.

### Changed
- Component catalog rationalized: Tracker.scorecard removed (dup with
  RAGScorecard), StakeholderMap alias removed (now aliased to OrgTree),
  fabricated `quality_score` / `usage_count` stripped from catalog API.
- Feature Grid template merged into Icon Grid (**breaking**: callers
  using `feature_grid` should migrate to `icon_grid`).

## [3.3.0] — 2026-04-21

### Added
- `ArchitectureStack` flagship primitive for enterprise architecture
  decks — semantic zones (layers, externals, cross-cutting), three
  opinionated styles (enterprise/data_ai/application), 10-code soft
  validation via `architecture_warnings` envelope.
- Three flagship templates (Architecture Overview, Data & AI Platform,
  Application Integration Architecture).

## [3.2.0] — 2026-04-20

### Added
- Public unauthenticated free-tier endpoint `POST /v1/tools/pdf-to-pptx`
  — 25 MB / 15-page caps, 5 req/hour/IP rate limit, Tier-1 abuse
  defense. Web UI at `/tools/pdf-to-pptx` with measured benchmark
  (112-page deck → 18 s).

## [2.0.0] — 2026-04-19

### Changed

- **Tool consolidation: 28 → 8 tools.** Fewer tools = faster agent discovery, less context overhead.
- `create_slide` replaces render_slide, generate_slide, iterate_slide, render_spec, render_code, get_slide_status, suggest_layout, render_preflight. Uses `mode` param (auto/creative/spec/code/iterate/status).
- `create_deck` replaces generate_deck, assemble_deck, fork_deck. Uses `mode` param (generate/assemble/fork).
- `search_catalog` replaces list_templates, search_templates, suggest_template, list_components, search_components, list_themes. Uses `type` param (templates/components/themes).
- `manage_account` replaces get_me, get_usage, list_jobs, submit_feedback, get_agent_onboarding, get_capabilities. Uses `action` param.
- `upload_asset` replaces upload_file. Cleaner schema with `purpose` param (logo/theme/image).
- `generate_report` now supports discovery mode (omit slug to list available report types).
- Default `include_preview` changed from "none" to "default" — agents get inline previews automatically.

### Added

- Spec iteration: `create_slide(mode=iterate)` now works on spec-rendered slides (was broken pre-v2.6.3).
- `_to_emu()` helper: shape helpers accept both `Inches()` and float values — no more double-wrapping bugs.
- `_segment_color()`: chart segments (stacked bars, donuts) use distinct primary/accent colors.
- Template enrichment: auto-routed templates enrich sparse briefs before param extraction.

### Fixed

- 12 quality bugs from v2.6.3-v2.6.5 test report (metric delta, tracker value, donut labels, etc.)

## [1.0.0] — 2026-03-31

### Available

- 13 MCP tools (later expanded to 28 before consolidation)
- 2 MCP prompts: `create_presentation`, `quick_slide`
- OAuth 2.1 authentication (Claude Desktop native)
- API key authentication (all MCP clients)
- 39 built-in consulting templates
- Custom brand themes
- Inline PNG preview
- Free trial on signup (today: 60 free slides)
