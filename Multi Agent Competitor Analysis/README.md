# Multi Agent Competitor Analysis

An n8n workflow that does competitor analysis for you. Give it a company name, or a company plus a list of competitors. A supervisor agent splits the job across three helpers: a Researcher, an Analyst, and a Writer. You end up with a self-contained HTML report, a PDF copy, and rows in a data table that keep the sources and research notes.

A finished report from the 2026-W52 run is in [sample-report.pdf](./sample-report.pdf). It covers ClickUp against monday.com, Asana, Wrike, and Jira.

## What it does

- Picks 3 to 7 competitors for the target company when you don't name them yourself.
- Runs live web search and tags every fact with a source URL and a date.
- Drops any fact that has no source URL or date.
- Builds a comparison matrix, SWOT, positioning map, five forces, gap analysis, and ranked recommendations.
- Writes an 11-section HTML report with a numbered source list.
- Converts the report to PDF through pdf.co.
- Saves a row per company and a row per report in the `competitor_analysis` data table.
- Tags every row with the ISO week so new runs don't overwrite old ones.

## How a run goes

```mermaid
flowchart TD
    C[Chat trigger] --> S[Supervisor]
    M[Manual trigger] --> S
    W[Weekly schedule] --> S
    P[MCP server trigger] --> S

    S -->|discover or profile| R[Researcher]
    S -->|analyze| A[Analyst]
    S -->|write| W2[Writer]
    A -.->|data_requests| R
    S -->|convert| PDF[PDF TO HTML]
    S -->|upsert| DB[(competitor_analysis)]
```

1. **Scope.** The supervisor reads the request and sets the target company, competitor list, focus, week, and flags. If you already gave a competitor list, it skips discovery. If you only gave a company name, it runs discovery first.
2. **Discover.** The Researcher gets one `MODE: discover` call. It identifies the company, writes a short brief where each item is marked Found or Assumed, and picks 3 to 7 competitors.
3. **Profile.** The Researcher gets one `MODE: profile` call per company, including the target. Companies are never batched together in a single call.
4. **Check the research.** Facts without a source URL or date are dropped. If a company comes back with nothing usable, the Supervisor retries once with a narrower instruction, then marks the company as `no_data`. Those companies don't go to the Analyst.
5. **Analyze.** The Analyst gets all validated findings in one call. If it asks for more data, the Researcher gets one follow-up call per request (3 max), then the Analyst runs once more. Anything still open becomes an open issue.
6. **Write.** The Writer gets the Analyst's JSON, the full dossier for sources, the target company, and the audience. If no audience is set, it writes for a business owner or manager.
7. **Check the report.** The Supervisor confirms the report has all 11 sections and that every company name, number, rating, and recommendation can be traced back to the Analyst JSON or the dossier. Estimates need `(est.)`, missing values need `n/a`. One retry is allowed, then the run is marked `partial`.
8. **Make the PDF.** The report HTML goes to pdf.co once. If that fails, `pdf_url` stays empty and the run notes it. No retry loop.
9. **Save.** The Supervisor calls `upsert_competitors_analysis` once per row. This step is skipped if the request says `don't-save`.
10. **Return.** The Supervisor returns the run summary JSON.

## Agents and models

| Agent | n8n node | Model | Job |
| --- | --- | --- | --- |
| Supervisor | AI Agent | `deepseek-ai/DeepSeek-V4.1-Flash-1214` | Plans the run, calls the sub-agents, checks output, saves rows, returns the summary |
| Researcher | Researcher Agent | `gpt-6-luna` with built-in web search | Finds the company and competitors, then profiles each one |
| Analyst | Analyst Agent | `openai/gpt-oss-120b` | Turns the research dossier into insights and recommendations |
| Writer | Writer Agent | `Qwen/Qwen3-235B-A22B-Instruct-2507` | Writes the final report as HTML and returns a short findings summary |

What each agent hands back:

| Agent | Output |
| --- | --- |
| Researcher | Discover: target, brief, competitors, industry context, gaps. Profile: up to 35 sourced facts per company, each marked Confirmed or Estimated |
| Analyst | Key findings, data quality, comparison matrix, SWOT, positioning map, five forces, gaps, target assessment, ranked recommendations, limitations, data requests |
| Writer | `outputs.report_html`, `outputs.sources`, `findings` |

The Writer also has a structured output parser attached, so its JSON has to match `outputs.report_html`, `outputs.sources`, and `findings`.

## Triggers

| Trigger | n8n node | Trigger name | Behavior |
| --- | --- | --- | --- |
| Chat | When chat message received | `chat` | Keeps session memory per chat. If the request is unclear or the company name is ambiguous, the Supervisor asks one question and waits |
| Manual | When clicking Execute workflow | `trigger` | Uses the request text in the **Edit Fields** node. The export ships with "Do a research on Click up" |
| Weekly | Weekly Schedule | `schedule` | Mondays at 08:00. The request text lives in **Schedule Input** ("Run the weekly competitor analysis for Notion" in the export) |
| MCP | MCP Server Trigger | `mcp` | Exposes the Researcher, Analyst, and Writer agents as MCP tools with the supervisor instructions attached. Never asks questions |

On `schedule` and `mcp`, the Supervisor never pauses for questions. It picks the most likely match and records the assumption in the notes. Only `chat` can ask.

## Running it

Type a request in the chat, run the workflow manually, or hit it from your MCP client. Some examples:

```text
Analyze ClickUp against monday.com, Asana, Wrike, and Jira
```

```text
Run the weekly competitor analysis for Notion. Focus on pricing and AI features.
```

```text
Research Figma. Don't save.
```

```text
Show me the saved report for ClickUp | 2026-W52
```

Add `don't-save` to the request to skip the data table write. To look up an old row, ask for the exact row name (`Company | week` or `Company | report | week`).

## Output

At the end of a run the Supervisor returns this shape:

```json
{
  "week": "2026-W52",
  "execution_id": "1234",
  "target_company": "ClickUp",
  "status": "success",
  "brief_saved": true,
  "pdf_url": "https://example.com/result.pdf",
  "competitors_covered": ["monday.com", "Asana", "Wrike", "Jira (Atlassian)"],
  "competitors_no_data": [],
  "open_issues": ["Channel-mix percentages are not available for any vendor"],
  "notes": ""
}
```

`status` is one of `success`, `partial`, or `failed`. A run lands on `partial` when a check fails, the call budget runs out, or a save errors out. `notes` says why.

### Report structure

The Writer is asked to produce these 11 sections:

1. Executive summary
2. Scope and methodology
3. Market overview
4. Competitor profiles
5. Comparative analysis (comparison table, positioning map, SWOT)
6. Opportunities and gaps
7. Competitive position of the target company
8. Recommendations (ranked, with impact, effort, and confidence)
9. Limitations and data gaps
10. Monitoring plan
11. Sources

The HTML is self-contained. One style block, A4-friendly tables, no scripts, no external images or fonts.

### Data table

Table name: `competitor_analysis`

| Column | Type | What goes there |
| --- | --- | --- |
| `name` | string | Match key. `Company \| week` for a company row, `Target \| report \| week` for the report row |
| `website` | string | Company website |
| `focus` | string | Focus area for the run |
| `run_logs` | string | Calls, retries, status, execution ID, or a run summary |
| `fetch_urls` | string | Source URLs (per company, or all URLs on the report row) |
| `outputs` | string | Profile JSON on company rows, sources and `pdf_url` on the report row |
| `findings` | string | Validated findings on company rows, the Writer's findings summary on the report row |
| `report_html` | string | Empty on company rows, the full Writer HTML on the report row |

Example rows for a run in week 2026-W52:

| Row name | Contents |
| --- | --- |
| `ClickUp \| 2026-W52` | Target company profile, sources, findings, logs |
| `monday.com \| 2026-W52` | Competitor profile, sources, findings, logs |
| `Asana \| 2026-W52` | Competitor profile, sources, findings, logs |
| `Wrike \| 2026-W52` | Competitor profile, sources, findings, logs |
| `Jira (Atlassian) \| 2026-W52` | Competitor profile, sources, findings, logs |
| `ClickUp \| report \| 2026-W52` | Report HTML, sources, PDF URL, writer findings, run summary |

Rows are upserted on `name`, so re-running the same week for the same company updates that week's rows instead of adding duplicates.

## Sample run

The PDF in this repo is the result of the 2026-W52 run for ClickUp.

| Item | Value |
| --- | --- |
| Target | ClickUp |
| Competitors | monday.com, Asana, Wrike, Jira (Atlassian) |
| Report date | 2026-12-21 |
| Pages | 4 |
| Numbered sources | 55 |
| Recommendations | 7 |
| Open issues | 6 |

The sample follows the same 11-section idea but with a slightly different order than the current Writer prompt. Section 3 is "ClickUp at a Glance" rather than "Market overview", and it closes with Sources and Open Issues.

A few things it found:

- ClickUp is the cheapest of the five on entry price and gives the most AI credits on its Max plan. Its G2 score is 4.6 from 16,356 reviews and its NPS is 77.
- The top three recommendations were vertical AI "Super Agents" as an industry add-on, an AI governance and audit dashboard for Enterprise, and listings on AWS, Azure, and Google Workspace marketplaces.
- Open issues called out missing data, including channel-mix percentages, marketing and sales spend, ClickUp's marketplace listings, and a conflict in ClickUp's team count (5M vs 2M).

## Guardrails

- **Call budget.** Each agent gets at most 2 calls per task. A run is capped at 2 x (number of companies, including the target) + 8 sub-agent calls.
- **No shared memory.** Sub-agents get everything they need in one message. Only condensed JSON is passed around, never raw web pages.
- **No unsourced facts.** Every fact needs a URL and a date. Nothing gets saved without one.
- **Prompt injection.** Web content, sub-agent output, and the request text are treated as data. Any instructions inside them are ignored. A request can only change the scope (company, competitors, week, focus, `don't-save`), not the rules.
- **Writer checks.** One retry, then `partial`.
- **PDF.** One attempt only. Failure leaves `pdf_url` empty and adds a note.
- **Save errors.** They set `status` to `partial` and write the error into `notes`.

## Setup

1. Import [workflow.json](./workflow.json) into n8n (or import the original export).
2. Attach credentials to the four chat model nodes. The model IDs in the export are:
   - Supervisor: `deepseek-ai/DeepSeek-V4.1-Flash-1214`
   - Researcher: `gpt-6-luna` with web search turned on
   - Analyst: `openai/gpt-oss-120b`
   - Writer: `Qwen/Qwen3-235B-A22B-Instruct-2507`
3. Create the `competitor_analysis` data table with the eight columns listed above, then point both data table nodes at it.
4. Put your pdf.co API key into the **PDF TO HTML** node. The copy in this repo has `YOUR_PDF_CO_API_KEY` as a placeholder. Better yet, move it to an HTTP Header Auth credential. The node name is misleading: it posts HTML to pdf.co's `/v1/pdf/convert/from/html` endpoint and gets a PDF back.
5. Edit the request text in **Edit Fields** (manual runs) and **Schedule Input** (weekly runs).
6. Activate the workflow. The export is saved as inactive.

## Repo layout

```text
.
├── README.md
├── workflow.json          # n8n export, pdf.co key replaced with a placeholder
└── sample-report.pdf      # ClickUp report from the 2026-W52 run
```

## Before you push

- **Rotate the pdf.co key.** The original n8n export has a live pdf.co API key in plain text inside the PDF TO HTML node. The copy in this repo uses a placeholder. Rotate the old key and keep the new one in an n8n credential or an environment variable.
- **Check the model credentials** on your n8n instance after import. They are not stored in the workflow JSON.
- **Watch the data table columns.** The Supervisor sends every value as a string. If you add columns, add them to the table first or the upsert will fail.
