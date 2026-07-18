# Portfolio Update Plan: FDE Repositioning

Repo: the GitHub Pages repo behind https://mrnaishal.github.io/Portfolio/
Stack: single `index.html` (~950 lines), vanilla HTML/CSS/JS, no build step. Fonts: Bebas Neue (display), DM Sans (body), JetBrains Mono (mono). Tokens: bg `#07070d`, accent `#ff6a1a`, accent2 `#6c63ff`.

How to use this doc: drop it in the repo as `PLAN.md`, then run Claude Code phase by phase. Review the diff after each phase before moving on. Commit per phase.

---

## 1. Goal

Reposition the site for Forward Deployed Engineer roles while staying credible for DE/DS/MLE. Add five new items: GHI role refresh, NCAA win, MSLD research, Dove Recovery House, NSBE Agent-a-thon. Fix everything stale.

Decisions locked in: hero titles become Forward Deployed Engineer / Data Scientist / Data Engineer (ML Engineer removed); the redesign follows the Field Dossier direction (section 5.1); Phase 4 ships a Field Artifacts screenshot gallery and the agent (section 7).

## 2. The positioning concept

The FDE story is not a costume here. It is literally the career: LTIMindtree deployed Naishal into Citibank, TresVista into CPP Investments, EXL into Visa. Add the in-person deliveries (NCAA business judges in Indianapolis, Dove Recovery House leadership in Jasper) and the pattern is six years of being embedded with clients and shipping in their environments. The site should just say that plainly instead of hiding it behind staffing-firm names.

Four devices, cheapest first:

1. **Signature line.** Hero eyebrow becomes `FORWARD DEPLOYED SINCE 2020` next to the existing status dot. It describes the mode of work, so it works whether or not the job title in the cycling text says FDE.
2. **Hero metrics strip.** Replace the generic stats (5+ years, 10+ projects, 5+ companies, 2+ certs) with production numbers: `10M msgs/day` (Citi ISO 20022), `194 countries` (WHO data), `500K events/day` (CCC streaming), `$150K/yr saved` (Visa ETL). Generic counters say student portfolio. Production numbers say operator.
3. **Deployment Log.** Rename Experience to Deployments. Each panel gets a client-first header (`Deployed to: Citibank N.A. · via LTIMindtree`) and, where true, an `In the room:` line naming who consumed the work or sat across the table. Being in the room is the FDE skill; almost nobody's portfolio shows it.
4. **Route strip.** A thin JetBrains Mono breadcrumb under the hero or above Deployments: `Mumbai → Pune → Chicago → Bloomington → Indianapolis`, dots in the accent color, matching the existing dot grid canvas motif. This replaces the heavier idea of a full world map, which would fight the current design. (A full SVG map is listed in Phase 4 if wanted.)

Phase 4 adds proof of work (a Field Artifacts screenshot gallery and an "ask my portfolio" agent). Details in section 7.

## 3. Current state audit: fix before anything else

These are accuracy problems. The governing rule for this whole project: every claim on the site must match the current resume claims and survive interviewer cross-checking. Recruiters do compare portfolio against resume.

| # | Location on site | Site says | Resume / reality says | Action |
|---|---|---|---|---|
| 1 | GHIP panel | "Data Team Lead", Flask APIs, Jetstream2/GoDaddy, "Sep 2025 – Present" | Data & AI Engineer (Lead), Sep 2025 – May 2026, LangGraph agentic validation, XGBoost forecasting on Airflow | Rewrite panel (copy in section 4) |
| 2 | Certifications | DataCamp + Cloudera CCA175 only | Headline certs are DP-700 Fabric Data Engineer Associate and SnowPro Core (COF-C03) | Add both as primary cards, keep old two as secondary |
| 3 | About + Education | GPA 3.95 | 3.96 | Change both instances |
| 4 | TresVista panel | "Associate Data Engineer" | Confirmed: Sr. Data Engineer | Update the site title to Sr. Data Engineer |
| 5 | LTI panel meta | Pune, India | Confirmed: Mumbai | Change to Mumbai, India |
| 6 | CCC panel | Names "NGA Casualty Platform" | Confirmed: drop it | Remove the platform name; the rewritten bullets in 4.7 already omit it |
| 7 | AgentiveMed card metrics | 35% relevance, 40% curation time | Current claims: +60% groundedness vs vanilla RAG, 1.0 faithfulness, 42.8M triples | Replace metrics (copy in section 4) |
| 8 | Footer | "2025" | | Change to 2026 |
| 9 | `<title>` and footer role | "Data Scientist & ML Engineer" | New positioning | Update per section 4 |
| 10 | Resume button | `./Naishal_Shah_Resume.pdf` | Naishal will swap in the FDE PDF himself | Leave the link and filename untouched |
| 11 | Hero tag | "Available for new opportunities · open to relocation" | | Becomes the new eyebrow in 4.3: open to relocation anywhere in the USA |

Hard rule for Claude Code: no invented numbers anywhere. Every metric must come from this document. If a number is missing, leave a visible `<!-- TODO: Naishal -->` comment instead of guessing.

## 4. Section-by-section changes

### 4.1 Head and meta
- `<title>`: `Naishal Shah — Forward Deployed Data & AI Engineer`. Footer role text matches.
- Add a meta description: `Data and AI engineer with 5+ years embedded in client teams at Citi, Visa, and CPP Investments. Agentic AI, knowledge graphs, production pipelines. 1st place, NCAA Final Four Analytics Challenge 2026.`
- Add Open Graph tags (`og:title`, `og:description`, `og:image`, `og:url`, `twitter:card`). The site currently has none, so LinkedIn shares render with no preview. Use the about photo or a new banner as `og:image`.

### 4.2 Nav
- Links become: About · Wins · Projects · Deployments · Research · Stack · Vibes. (Education and Certifications stay on the page, reachable by scroll; the nav is getting crowded. Alternative: drop Vibes from nav, keep section.)
- Resume button: point at the confirmed PDF.

### 4.3 Hero
- Eyebrow: `● FORWARD DEPLOYED SINCE 2020 · open to relocation anywhere in the USA` (keep the pulse dot).
- Cycling titles (decided): `Forward Deployed Engineer` / `Data Scientist` / `Data Engineer`. ML Engineer comes out.
- Subline, replace current paragraph with one of:
  - Draft 1: "Five years embedded in client teams at Citibank, Visa, and CPP Investments. I scope with stakeholders, build the pipeline, ship the model, and stay until it runs in production."
  - Draft 2: "I ship data and AI systems inside other people's environments: banks, payment networks, a global health program. Lately that means agentic LLM systems that ground themselves in knowledge graphs."
- Stats strip replacement (pick 4): `10M` msgs/day migrated · `194` countries of WHO data · `500K+` events/day streamed · `$150K/yr` saved. Alternate fifth: `3hrs → 15min` ingestion cut.
- Route strip under the buttons (see section 2, device 4).

### 4.4 About
- Keep photo and layout. Rewrite paragraph 1 and 2, keep the sports paragraph as is:
  - P1: "Hey! I'm Naishal, a data and AI engineer with 5+ years of experience, most of it deployed inside client teams: Citibank for a cross-border payments migration, Visa for risk pipelines, CPP Investments for vendor data modernization. I just finished my M.S. in Data Science at Indiana University Bloomington (GPA 3.96/4)."
  - P2: "My sweet spot is the full stack from pipeline to model to the meeting where it gets adopted. Lately that means agentic AI: LangGraph workflows validating WHO data across 194 countries, and research on grounding LLMs in knowledge graphs so they stop making things up."
- GPA fix per audit item 3.

### 4.5 NEW section: Wins (between About and Projects)
Four compact cards in the existing card style, mono label `— Field Record`:
1. **1st Place · NCAA Final Four Analytics Challenge 2026** (Graduate Division). "200 teams, 23 universities, 800+ students. Presented live to NCAA business judges in Indianapolis." April 2026.
2. **2nd Place · Microsoft Agent-a-thon, NSBE 2026**. "Built CareRelay in a 1-hour sprint: clinical handovers cut from 45 minutes to under 30 seconds." 
3. **Speaker · MSLD 2026, UIUC**. "First-author poster: LLM OntologyRAG, extending a food agent with a description logic knowledge graph."
4. **Client Award · Citibank**. "SWIFT MT to ISO 20022 migration delivered in 6 weeks by a 4-engineer team I led."

No NCAA or Microsoft logos (trademark risk). Text badges in the accent color instead.

### 4.6 Projects
Keep the grid. Reorder and expand to seven cards: three featured wins first, then research, then fun.

**Card 1 (new): NCAA SEED PREDICTION** · badge `1st Place`
Copy: "Predicted 2025–26 NCAA tournament seeds by modeling how the selection committee actually behaves. 104 features across 3 stages, including Committee Logic features that encode conference reputation, auto-qualifier penalties, and bubble-zone sensitivity. Final model: a 7-model stacked ensemble with a tournament-only specialist. Presented live to NCAA business judges at the final in Indianapolis, with Tableau visuals built for business stakeholders."
Metrics: `3.48` seed RMSE (82% below NET baseline) · `53/68` tournament teams identified · `75.5%` within 4 seed positions on unseen data.
Tags: Python, XGBoost, Stacked Ensembles, Feature Engineering, Tableau.
Links: GitHub repo and LinkedIn post (Naishal to supply URLs). Photos available; add 1 to the card or the Wins section.

**Card 2 (new): CARERELAY** · badge `2nd Place`
Copy: "Copilot Studio multi-agent assistant that automates clinical handovers inside Microsoft Teams. A nurse asks for a handover; agents pull vitals, medications, and pending tasks and deliver a structured note to the incoming nurse. Built and deployed in a 1-hour hackathon sprint at NSBE 2026."
Metrics: `45min → 30sec` handover time · `2nd` place · `1hr` build sprint.
Tags: Copilot Studio, Multi-Agent, Microsoft Teams, Agentic AI.

**Card 3 (new): DOVE RECOVERY HOUSE SITE SELECTION** · badge `Data for Good`
Copy: "One question for an Indiana nonprofit: where to build the next women's recovery house to reach the most women in need. 7 Power BI dashboards over 25+ public health, economic, and justice data sources, 43+ custom measures, and 14 weight sliders so stakeholders could stress-test the ranking themselves. The top-3 county recommendation held under every re-weighting. Presented on-site in Jasper, Indiana; published on IU ScholarWorks."
Metrics: `25+` data sources · `43+` custom measures · `top 3` counties stable under stakeholder re-weighting.
Tags: Power BI, Public Health Data, DAX, Stakeholder Analytics.
Link: https://scholarworks.iu.edu/dspace/items/773b9a7e-6eb4-4e66-bde0-b0d925c1d697
Tone note: this touches substance use recovery. Keep the copy impact-focused and respectful, no cleverness.

**Card 4 (update): AGENTIVEMED + LLM ONTOLOGYRAG** · badge `Research`
Copy: "Multi-agent LLM assistant for Alzheimer's nutrition support, grounded in a 42.8M-triple RDF knowledge graph of ~454,000 USDA food products and 109 nutrients, served from a Virtuoso SPARQL endpoint. The follow-up research, LLM OntologyRAG (presented at MSLD 2026), benchmarks retrieval strategies over the graph: SPARQL-grounded answers reached 1.0 faithfulness with zero hallucination and unlocked category reasoning that flat text RAG can't do."
Metrics: `42.8M` RDF triples · `1.0` faithfulness (SPARQL-grounded) · `+60%` groundedness vs vanilla RAG.
Tags: keep current plus LangGraph, ChromaDB, Virtuoso.
Replaces the old 35%/40% metrics per audit item 7.

**Cards 5–7:** Is the Dog Happy, FPL Optimizer, Valorant stay as-is at the end.

### 4.7 Deployments (renamed Experience)
Section title `DEPLOYMENTS`, label `04 — Where I've Shipped`. Phases 1–2 keep the tab UI; Phase 3 replaces it with the Deployment Ledger (section 5.1). Each entry header gains client-first framing. Full replacement copy below; bullets track the FDE resume.

**GHI panel** (fixes audit item 1)
Role: Data & AI Engineer (Lead) · Global Health Impact Project · Indiana, USA · Sep 2025 – May 2026
- Built a greenfield agentic validation workflow in LangGraph: tool-calling agents that reconcile schema mappings and flag anomalies in WHO data spanning 194 countries and 7 disease programs, catching 70% more errors than manual QA.
- Shipped an XGBoost vaccine-efficacy forecasting pipeline to production with automated retraining on Airflow and CloudWatch monitoring, cutting manual intervention 30%.
- Standardized ingestion for disease burden, coverage, and efficacy datasets, reducing manual processing time 40%.

**CCC panel**
Role: Data Science Intern · CCC Intelligent Solutions · Chicago, USA · May – Aug 2025
- Led 0 to 1 development of a Prophet forecasting pipeline with tuned seasonality and changepoint detection for a 6,000+ location auto-repair network, cutting MAPE 25% vs a seasonal-naive baseline.
- Built batch and streaming pipelines on Flink, Kafka, and Airflow processing 500K+ daily events, with Hudi incremental upserts that eliminated full-table rewrites and lifted throughput 3X.
- Delivered Tableau dashboards and data-quality checks for self-serve, network-wide forecast visibility.
In the room: demand planners across the 6,000+ shop network.

**Visa panel**
Header: Deployed to Visa Inc. · via EXL Service · Pune, India · Feb – Aug 2024 · Data Engineer II
- Owned 5 monthly risk-reporting pipelines across NAM and EMEA, delivering risk signals consumed by 7+ fraud-detection and compliance teams.
- Optimized fraud and settlement ETL in production through query tuning, partitioning, and data-quality restructuring: report generation time down 70%, downstream fraud-detection recall up 30%.
- Consolidated per-region ETL into one monitored Python/Airflow framework on Delta Lake, saving $150K/year in duplicated maintenance and manual reruns.
In the room: 7+ fraud-detection and compliance teams.

**CPP Investments panel**
Header: Deployed to CPP Investments · via TresVista Analytics · Pune, India · Oct 2023 – Feb 2024 · Sr. Data Engineer
- Led ETL modernization for 7 vendor feeds: event-driven ingestion (AWS SQS/SNS to S3), 20+ Airflow/PySpark pipelines over ~1 TB, ingestion time down 20%.
- Enforced data contracts via dbt models on Databricks, cutting data errors 35% for downstream analytics and modeling teams.

**Citibank panel**
Header: Deployed to Citibank N.A. · via LTIMindtree · Mumbai, India · Jul 2020 – Oct 2023
Sr. Data Engineer (Jan 2022 – Oct 2023):
- Led a 4-engineer team through the SWIFT MT to ISO 20022 (CBPR+) migration in 6 weeks, re-architecting parsing and schemas to cut ingestion of 10M daily messages from 3 hrs to 15 mins. Earned a client award.
- Created an XGBoost alert-scoring model on AML detection scenarios, A/B tested against existing scenario logic: false positives down 18%, detection rate up 25%.
- Translated client BRDs/FRDs into technical specs and data models for cash, wire, and MI pipelines, aligning schemas with regulatory requirements and reporting SLAs.
Data Engineer (Jul 2020 – Jan 2022):
- Re-platformed Citi's LATAM compliance warehouse from legacy mainframe to Hadoop/PySpark across 15 countries, absorbing 6X data growth and halving report retrieval times, with a zero-discrepancy production cutover.
In the room: Citi compliance and AML stakeholders across NAM and LATAM.

Only include `In the room:` where listed above. Do not fabricate it for GHI or CPP.

### 4.8 NEW section: Research & Talks (after Deployments, before Stack)
Two entries, simple list layout in the existing card style:
1. **LLM OntologyRAG: Extending a Food-Agent with a Description Logic Knowledge Graph.** Poster, Midwest Speech and Language Days (MSLD) 2026, University of Illinois Urbana-Champaign. AI and NLP Lab, IU Bloomington, advised by Prof. Damir Cavar. Two-line summary: "Standard text RAG retrieves flat text that can't support logical reasoning. We stream 3.4 GB of USDA data into a 42.8M-triple knowledge graph and benchmark three grounding strategies; executed SPARQL drives hallucination to zero, and the real finding is the speed vs grounding vs reasoning tradeoff a production router should exploit." Links: poster PDF, LinkedIn post (Naishal to supply).
2. **Dove Recovery House Site Selection Analysis.** Rural Engagement Project, AI and NLP Lab, IU Bloomington. Published on IU ScholarWorks (link above). One line: "Statewide analysis of substance use, treatment access, and economic stress to recommend where a women's recovery nonprofit should build next."

### 4.9 Stack tickers
Add chips (Phase 2 keeps the current chip style; Phase 3 restyles all chips per section 5): Delta Lake, dbt, Kafka, Snowflake Tasks/Snowpark (row 3), ChromaDB, Virtuoso, Copilot Studio, Claude Code, LLM Evaluation (row 2), Power BI, FastAPI, Kubernetes, Neo4j, Microsoft Fabric (row 3). Trim any chip Naishal no longer wants to defend in interviews.

### 4.10 Certifications
Reorder: DP-700 Microsoft Fabric Data Engineer Associate and SnowPro Core (COF-C03) first with credential links, then DataCamp AI Engineer, then Cloudera CCA175.

### 4.11 Education, Contact, Footer
- Education: GPA 3.96. Optionally add one line to the M.S. card: "1st Place, NCAA Final Four Analytics Challenge 2026 · Speaker, MSLD 2026."
- Contact copy: "Actively looking for Forward Deployed Engineer, Data, and AI roles. If you need someone who can sit with your stakeholders on Monday and ship into your environment by Friday, let's talk." (Or softer variant on request.)
- Footer: year 2026, role text matches the chosen title framing.

## 5. Redesign direction

Phase 3 runs through a design gate either way: Claude Code first builds a standalone preview (the hero plus one Deployment Ledger entry) in the chosen direction, screenshots it at 375px and 1440px, and stops for approval before converting the rest of the site.

### 5.1 Recommended: Field Dossier (light)

Why: near-black with one bright accent is the default look of engineer portfolios, and of AI-generated sites. Going light is the bolder move here, and a technical-document aesthetic is grounded in what forward deployed work actually produces: specs, runbooks, cutover plans, signed-off migration docs. The site should read like the deployment record of someone who ships.

Tokens:
- Paper `#EDEEE9` (cool gray-green, deliberately not warm cream), raised panel `#F6F7F3`, rule lines `#C9CDC3`
- Ink `#171A1E`, secondary ink `#50555C`
- Accent: safety orange `#FF5A1F`, continuous with the current `#ff6a1a`. Used for stamps, route nodes, the pulse dot, and links.
- Support: spec blue `#23425F` for secondary labels and citations
- Type: Big Shoulders (condensed industrial display, Google Fonts) for headings, IBM Plex Sans for body, JetBrains Mono stays for all data, labels, and coordinates

Motifs and layout:
- Faint ruled or blueprint grid on the paper instead of the dot canvas. If the mouse-reactive dots should survive, re-ink them for light mode at low opacity.
- Section labels styled as spec fields: `SEC 04 / DEPLOYMENTS / 2020–2026`
- Signature element, spend the boldness here: the Deployment Ledger. One vertical route spine runs down the experience section. Each client is a stop: an orange node on the line, mono date and location, client-first header, bullets, and an angled outcome stamp (`SHIPPED`, `CLIENT AWARD`, `$150K/YR SAVED`) in safety orange. Reads top to bottom like a log. Collapses to one column on mobile.
- Wins as stamped record cards. Metrics as spec-sheet rows: mono label left, big value right.
- Replace emoji tech chips with plain mono chips. Emojis undercut the seniority the rest of the site is claiming. Keep the ticker motion if wanted, slower.
- Photos get thin ink frames and mono figure captions: `FIG 01 / LUCAS OIL STADIUM / APR 2026`
- Restraint rules: the ledger is the one loud element and everything else stays quiet. No scanlines, no classified-document cosplay, no terminal gimmicks. WCAG AA contrast, `prefers-reduced-motion` respected.

### 5.2 Alternate: Ops Console (evolved dark)

Keep near-black plus orange but rebuild the layout as a monitoring console: panel chrome, telemetry-style metric readouts, a status header, and the same ledger structure inside dark panels. Lower risk, keeps continuity, less distinctive. All content specs in section 4 apply unchanged. Choose this only if the light preview does not land at the design gate.

## 6. Assets Naishal must provide

Drop these in the repo before or during Phase 2. Suggested layout: `images/ncaa/`, `images/msld/`, `docs/`.
- [ ] NCAA photos (2 to 4, compressed to webp, under ~300 KB each), pick one hero shot
- [ ] NCAA Tableau dashboard screenshots (2 to 4) for the Field Artifacts gallery
- [ ] Dove Power BI dashboard screenshots (2 to 4) for the Field Artifacts gallery
- [ ] MSLD poster PDF (goes in `docs/`, linked from Research)
- [ ] LinkedIn post URLs: NCAA, MSLD, Dove, NSBE (for card links)
- [ ] NCAA project GitHub repo URL, if public
- [ ] Credential verification links for DP-700 and SnowPro Core
- [x] Resume PDF: Naishal places the FDE variant himself, same filename
- [x] Audit items 4, 5, 6, 10: resolved, see the table in section 3

## 7. Execution phases for Claude Code

**Phase 0: setup.** Clone, create branch `fde-update`, serve locally (`python3 -m http.server`), screenshot baseline at 375px and 1440px.

**Phase 1: accuracy pass (low risk).** Audit table items 1, 2, 3, 7, 8, plus title tag, meta description, OG tags. Acceptance: no stale claims remain; every number matches this doc.

**Phase 2: new content in existing style.** Wins section, 3 new project cards, AgentiveMed card update, Research & Talks section, stack chips, certifications reorder, education and contact copy. Acceptance: mobile layout holds at 375px; all images have alt text and width/height attributes; tab switching still works; every metric traceable to this doc.

**Phase 3: FDE reframe and redesign.** Step 1, design gate: build the hero plus one Deployment Ledger entry as a standalone preview in the Field Dossier direction (5.1), screenshot at 375px and 1440px, stop for approval. Fall back to Ops Console (5.2) if it does not land. Step 2, on approval: swap the `:root` token block and type stack, convert every section, replace the experience tabs with the ledger, restyle chips, rebuild the hero per 4.3 (eyebrow, cycling titles, subline, metrics strip, route strip), rename Experience to Deployments with the `Deployed to / via / In the room` headers, update nav. Acceptance: all Phase 1–2 content intact, AA contrast, reduced motion respected, and a recruiter skimming for 30 seconds sees the FDE positioning, a production metric, and a win.

**Phase 4: proof of work (approved, both tracks; run 4a first, 4b as its own session).**

4a, Field Artifacts gallery (decided: no live embeds):
- A new section after Projects, or an expanding detail row inside the NCAA and Dove cards (builder's choice at the design gate): framed static screenshots of the NCAA Tableau dashboards and the Dove Power BI dashboards, styled per 5.1 with mono figure captions, e.g. `FIG 02 / COMMITTEE LOGIC FEATURES / TABLEAU`.
- Compress to webp, lazy-load, alt text on every image, no iframes anywhere.
- Naishal exports the screenshots (checklist in section 6).

4b, "ask my portfolio" agent:
- Architecture: a small chat widget on the site calling a Cloudflare Worker (free tier), which holds the Anthropic API key as a Worker secret and proxies to the Messages API. Haiku model for cost, `max_tokens` around 512.
- System prompt lives in the Worker: built from the FDE resume plus the numbers in this doc, with rules to only discuss Naishal's work, decline everything else, and never state a metric not in the prompt.
- Abuse controls: CORS locked to `mrnaishal.github.io`, per-IP rate limits (roughly 10 messages/min and 100/day via KV or Cloudflare rules), optional Turnstile, and a hard monthly spend cap in the Anthropic console. Graceful failure state pointing to email.
- Ship the Worker as a public repo and link it from the widget, so the agent itself becomes a portfolio piece.
- Prereqs: Cloudflare account (Naishal is setting one up) and his Anthropic API key (ready). Set a hard monthly spend cap in the console before going live. Expected cost at portfolio traffic: cents per conversation.
- Optional extra if the route strip feels too small after Phase 3: a full SVG deployment map.

**Global guardrails for Claude Code:**
- Single file stays single file. No frameworks, no build tooling.
- All colors and fonts flow from the `:root` token block; no hardcoded hexes or font names outside it. Phases 1–2 use the existing tokens unchanged; Phase 3 swaps the block per section 5.
- The contact form and its web3forms key stay untouched. The dot-grid canvas and tab switcher scripts are only removed or replaced in Phase 3, never earlier.
- No NCAA, Microsoft, Visa, or Citi logo files added; text treatment only for new orgs. Existing employer logos stay.
- Compress any new image to webp, lazy-load below the fold.
- Test at 375, 768, 1440. Respect `prefers-reduced-motion` for any new animation.
- No invented numbers. Missing detail becomes a `<!-- TODO: Naishal -->` comment.
- Commit at the end of each phase with a descriptive message. Do not push to the default branch until Naishal reviews.

## 8. Decision log (all questions resolved)

1. Design direction: Field Dossier (5.1). The gate preview still runs before full conversion.
2. TresVista title: Sr. Data Engineer. Citi city: Mumbai. NGA platform name: dropped. Resume PDF: Naishal swaps in the FDE variant manually, link untouched.
3. AgentiveMed and OntologyRAG: one combined card, as drafted.
4. Hero eyebrow: open to relocation anywhere in the USA.
5. Poster title confirmed: "LLM OntologyRAG: Extending a Food-Agent with a Description Logic Knowledge Graph".
6. No live dashboard embeds. Phase 4a is the Field Artifacts screenshot gallery.
7. Agent is a go: Cloudflare account being set up, API key ready. Spend cap required before launch.
