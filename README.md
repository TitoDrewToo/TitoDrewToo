# Andrew Vincent

Data analytics, application development, and automation systems builder.

I design production platforms that turn unstructured inputs into structured data, reports, and decisions — across finance, game-economy analysis, and marketplace operations.

## Current Focus

### AVIntelligence — flagship
AI-powered document operations platform for financial workflows.

Smart Storage ingests receipts, invoices, payslips, contracts, spreadsheets, and related records, then applies defensive screening, structured extraction, normalization, and account-isolated storage.

Reports turn those records into usable outputs — expense and income summaries, profit & loss views, business expense reports, contract and key-term summaries, user-defined report definitions, and QuickBooks/Xero-compatible exports. Source documents, extracted fields, processing status, review context, and provenance are preserved so outputs can be inspected rather than treated as opaque AI answers. Smart Dashboard adds an AI-contextualized view of the user’s own records.

The platform is also proof-of-work for configurable document-to-output systems: secure ingestion, structured processing, reporting, and workflow automation adapted to a specific domain.

Claude connects through the AVIntelligence Smart Storage MCP connector, so users ask Claude for reports over saved, reviewed records instead of re-uploading files.

**Engineering:** Multi-tenant workflows · RLS-backed data isolation · server-side document processing · AI provider fallback · file safety screening · structured report generation · accounting exports · Claude/MCP connectivity

**Tech:** Next.js · React · TypeScript · Supabase · PostgreSQL · AI extraction pipelines · analytics dashboards

Live: https://www.avintph.com · Source is private (production SaaS); CI runs 84 test suites plus a golden end-to-end account on every change. Code walkthrough on request.

### Chroma Fairy
Commissioned digital gallery and artist-business platform. Chroma Fairy combines an immersive, motion-led public gallery with an original-art shop, artwork inquiries, commissions, a studio journal, and a role-gated Smart Studio where the artist can manage catalogue content, images, blog entries, customers, sales, scheduling, and insights without developer intervention.

**Engineering:** Public storefront · role-based studio access · catalogue and content management · image storage · inquiry and sales workflows · analytics dashboard

**Tech:** Next.js · React · TypeScript · Supabase · PostgreSQL · WebGL and motion design · responsive media systems

Live build: https://www.chromafairy.com

### Tamriel Coach Claude (TCC) — Elder Scrolls Online addon + Claude skill
A free ESO addon that turns Claude conversations into an in-game plan. Claude reads the player's own trading data (Tamriel Trade Centre prices, guild sales, inventory) and writes a short, tabbed checklist the addon shows in game: what to craft, what to buy and where, what to list and at what price, which listings sit above market. Ticks flow back to Claude on the next check.

Beyond the checklist, TCC is a strategy and analysis loop: sales history with time-to-sell, flip leads judged against real sale averages, stock targets, crafting-writ material gaps, and per-item intel cards. Approved buys can be made at the guild store inside rules the player sets (dry run by default).

**Engineering:** Lua addon on the ESO API · SavedVariables round-trip between game and Claude · Python market analysis and plan generation · rule-bounded store automation · works on EU/NA, any language and time zone

Repo: https://github.com/TitoDrewToo/tamriel-coach-claude · ESOUI: https://www.esoui.com/downloads/info5130-TamrielCoachClaude.html

### Quick Guild Invite (QGI)
A small ESO addon for guild officers: aim at a player and press a key to send a guild invite, with an invite snapshot Claude can read for guild management.

### How they connect
TCC's optional analyzer exports market and sales views that Smart Storage ingests through the AVIntelligence MCP connector for Claude, turning a game economy into saved, reviewable records, reports and Smart Dashboard visuals. The same pipeline that reads bank statements and invoices reads a trading ledger: one document-to-decision system across very different domains.

## Strengths

- PostgreSQL and Supabase: schema design, row-level data isolation, realtime
- Next.js, React, React Native, TypeScript
- Google Cloud: Cloud Run, Artifact Registry, Secret Manager, IAM, and container deployment for backend services
- Analytics dashboards and reporting systems
- Payment and subscription workflow integrations
- MCP connectors and Claude skills
- Game addons (Lua) with AI-planned workflows
- Automation and AI-assisted data pipelines

## Contact

Open to collaboration, product development, and technical consulting.

LinkedIn: https://www.linkedin.com/in/andrew-vincent-nilooban-24118a39/
