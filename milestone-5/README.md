# Milestone 5 — Groww Review Intelligence & Context Engineering

NextLeap Product Manager Fellowship, Milestone 5: RAGs & Context Engineering.
**Scope decision:** Milestone 4 was a Groww mutual-fund FAQ (Groww Fund Compass). Google Play reviews are app-level and cannot be reliably segmented to mutual funds only, so Milestone 5 explicitly widens scope to the **overall Groww investing app** (stocks, F&O and mutual funds). That is why the fee explainer covers stock/F&O brokerage — the fee the review evidence actually mentions — while clearly separating direct mutual-fund investing, where no brokerage applies.

## What this builds
An AI-assisted Product + Support workflow that turns raw public customer feedback into:
1. a structured internal **Weekly Product Pulse** (≤250 words), and
2. a ready-to-use customer **fee explainer** (≤6 bullets, neutral, sourced),
then, only after human approval, logs/shares both through MCP-style actions.

## How to run
- Open `index.html` in any browser (no build step, no server needed), or open the hosted prototype link submitted on NextLeap.
- The sample reviews load automatically. You can also upload your own reviews CSV with columns `date,stars,reviewer,review_excerpt,primary_theme,fee_signal,source`.
- Click **Generate pulse + explainer** — themes (maximum 5), top 3, quotes, fee evidence, pulse and explainer are all generated from the currently loaded CSV, not hardcoded. Uploading a new CSV (robust quoted-field parser) regenerates everything, including switching to a mutual-fund fee explainer if exit-load/expense-ratio mentions dominate, or stating insufficient evidence if no fee is mentioned.
- Review the outputs. Nothing is logged or drafted until you tick approval and click **Approve & run MCP actions**.

## Where MCP approval happens
In `index.html`, Step 4 is the approval gate. The two MCP actions are disabled until approval:
1. **Append to Notes/Doc** — appends `{date, top_themes, weekly_pulse, identified_fee_issue, explanation_bullets, source_links}` to the on-page Notes/Doc panel (simulated MCP tool call; downloadable as JSON/Markdown).
2. **Create email draft** — creates a draft (never auto-sends) with subject beginning “Weekly Product Pulse + Customer Clarification —”, containing the pulse and the fee explainer as a reusable support snippet.
In production these two simulated calls map to MCP tools for Google Docs/Notion append and Gmail draft creation, behind the same approval gate.

## Fee issue identified from reviews
**Brokerage charged per executed order — and deductions users cannot reconcile.**
In the sample, one user questioned brokerage of ₹20 on every order and paying ₹70–80 a day intraday; another reported a ₹15,000 deduction support could not explain from the contract note. Exit load was not mentioned in this sample, so the explainer follows the evidence rather than assuming exit load. See `fee-explainer.md`.

## Data & method
- `reviews.csv`: 37 public Google Play reviews, 6 Oct–19 Dec 2026 (last ~8–12 weeks), short verbatim excerpts with date/star/reviewer/source. Google Play “most relevant” ordering skews critical; this is a signal sample, not a prevalence estimate against Groww's overall rating.
- Themes are capped at 5; counts in this sample: Ease for beginners vs advanced gaps (10), Support resolution & trust (9), Trading reliability & execution (9), Money movement & account access (7), Charges & unexplained deductions (2).
- Quotes are short excerpts from the reviews in the CSV.

## Deliverables in this folder
- `index.html` — working prototype with approval-gated MCP actions
- `weekly-product-pulse.md` — internal pulse (≤250 words)
- `fee-explainer.md` — customer explainer (≤6 bullets, 2 official sources, last-checked date)
- `notes-doc-entry.md` / `notes-doc-entry.json` — appended Notes/Doc entry
- `email-draft.txt` — email draft text (not sent)
- `reviews.csv` — reviews sample
- `sources.md` — source list (6 URLs)

## Guardrails
Facts only, no personalised investment advice, no auto-send, human approval before any external action. A learning project, not affiliated with Groww.
