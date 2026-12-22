# n8n Projects

A collection of n8n workflow projects. The main projects cover AI email triage, customer feedback, lead qualification, invoice approval, handbook support, appointment booking, content repurposing, and competitor research. The `1. Mini Projects` folder holds 19 smaller standalone workflows.

Each main project folder has its own README with the workflow breakdown, setup steps, and export notes. The workflow files are n8n JSON exports.

## Project index

| # | Project | What it does | Workflows |
| --- | --- | --- | --- |
| 1 | [AI Email Triage & Draft Assistant](./AI%20Email%20Triage%20%26%20Draft%20Assistant/README.md) | Reads unread Gmail, classifies each message, labels it, drafts replies, logs to `triage_log`, and alerts Slack for urgent messages | 1 |
| 2 | [Customer Feedback Intelligence](./Customer%20Feedback%20Intelligence/README.md) | Runs sentiment and topic analysis on reviews from a form or Google Sheet, stores results in `feedback`, and posts a weekly report to Slack | 4 |
| 3 | [AI Lead Qualification & Enrichment Pipeline](./AI%20Lead%20Qualification%20%26%20Enrichment%20Pipeline/README.md) | Fetches a lead's website, extracts company details, scores the lead with rules and an LLM, then routes it as hot, warm, or cold | 1 |
| 4 | [Invoice Extraction with Human Approval](./Invoice%20Extraction%20with%20Human%20Approval/README.md) | Watches a Google Drive folder for invoices, runs OCR and extraction, validates totals, gets Slack approval, and updates the ledger | 2 |
| 5 | [Ask the Handbook RAG Support Bot](./Ask%20the%20Handbook%20RAG%20Support%20Bot/README.md) | Loads handbook files into a Postgres vector store and answers chat questions with Guardrails, a knowledge-base tool, and a support ticket path | 3 |
| 6 | [Telegram AI Booking Assistant](./Telegram%20AI%20Booking%20Assistant/README.md) | Runs a Telegram booking assistant with FAQs, Google Calendar checks, Slack approval, a booking table, and reminders | 3 |
| 7 | [Content Repurposing Engine](./Content%20Repurporsing%20Engine/README.md) | Turns a blog post into social copy, sends it through Slack review, stores it in `content_queue`, and hands due rows to the scheduled posting workflow | 2 |
| 8 | [Multi Agent Competitor Analysis](./Multi%20Agent%20Competitor%20Analysis/README.md) | A supervisor agent with Researcher, Analyst, and Writer agents produces a sourced competitor report and PDF | 1 |

## Main projects

### Project 1 - [AI Email Triage & Draft Assistant](./AI%20Email%20Triage%20%26%20Draft%20Assistant/README.md)

Watches unread Gmail messages, extracts the category, priority, summary, reply need, and deadline, then routes them. FYI messages get a label. Messages that need a reply get a Gmail draft, a label, a `triage_log` row, and a Slack alert when the priority is urgent.

**Stack:** Gmail, OpenAI, Slack, n8n Data Table

### Project 2 - [Customer Feedback Intelligence](./Customer%20Feedback%20Intelligence/README.md)

Handles customer feedback in four workflows. Project 2.1 analyzes one review at a time from an n8n form using Hugging Face. Project 2.2 processes reviews from a Google Sheet in batches, either with Hugging Face or with the Jev API. Project 2.3 builds a weekly report from the `feedback` table and sends it to Slack.

**Stack:** Hugging Face, Jev, OpenAI, Google Sheets, Slack, n8n Data Table

### Project 3 - [AI Lead Qualification & Enrichment Pipeline](./AI%20Lead%20Qualification%20%26%20Enrichment%20Pipeline/README.md)

Accepts a lead through a webhook, normalizes the contact, fetches the lead's website, and extracts company details. Rule points and an LLM fit score produce the final tier. Hot leads go to HubSpot, Slack, and a Gmail draft. Warm leads go to the Warm Leads Google Sheet and the `cold_leads` table. Cold leads go to `cold_leads`.

**Stack:** OpenAI, HubSpot, Slack, Gmail, Google Sheets, n8n Data Table

### Project 4 - [Invoice Extraction with Human Approval](./Invoice%20Extraction%20with%20Human%20Approval/README.md)

Watches a Google Drive folder for new invoices, runs Paddle OCR, extracts the invoice fields, validates totals, and checks the Approved sheet for duplicates. New invoices go to a Slack approval message and the Review sheet. The approval workflow updates the Google Sheets ledger, responds to Slack, and moves the approved file to the Approved folder.

**Stack:** Google Drive, Paddle OCR, OpenAI, Google Sheets, Slack

### Project 5 - [Ask the Handbook RAG Support Bot](./Ask%20the%20Handbook%20RAG%20Support%20Bot/README.md)

Ingests handbook files from Google Drive into a Postgres PGVector store. A public chat workflow uses Guardrails and an AI agent with a `kb_search` tool to answer questions from the store. When a reply needs a staff member, the workflow marks the response with `[HUMAN]` and `[HAS_EMAIL]`, then calls the support ticket workflow to write to `support_tickets` and send a Gmail notification.

**Stack:** Google Drive, Postgres PGVector, Hugging Face embeddings, OpenAI, Gmail

### Project 6 - [Telegram AI Booking Assistant](./Telegram%20AI%20Booking%20Assistant/README.md)

A Telegram booking assistant for Bloom Dental. It checks messages with Guardrails, answers FAQs from a data table, checks Google Calendar availability, and sends bookings to Slack for staff approval. The booking workflow validates the time, creates a calendar event, and writes to the `create_booking` table. The reminder workflow sends a Telegram reminder for rows where `reminded` is false.

**Stack:** Telegram, Google Calendar, Slack, Postgres, OpenAI, n8n Data Table

### Project 7 - [Content Repurposing Engine](./Content%20Repurporsing%20Engine/README.md)

Takes a blog post URL, publish date, and time from an n8n form. It fetches the page, extracts the main text, summarizes it, and uses a brand voice to draft a LinkedIn post, a Facebook post, a thread, a newsletter, video hooks, and hashtags. The draft goes through a Slack review and revision loop, then is stored in `content_queue`. A scheduled workflow reads that table and sends due rows to the LinkedIn, Facebook, and Instagram posting nodes.

**Stack:** n8n Form, HTTP Request, LLM chains, Slack, n8n Data Table

### Project 8 - [Multi Agent Competitor Analysis](./Multi%20Agent%20Competitor%20Analysis/README.md)

A supervisor agent plans the run and calls a Researcher, an Analyst, and a Writer. The workflow gathers sourced facts, builds a comparison matrix, SWOT, positioning map, five forces, and recommendations, writes an HTML report, converts it to PDF, and stores the results in the `competitor_analysis` data table. A sample report is included in the project folder.

**Stack:** n8n AI agents, web search, n8n Data Table, pdf.co

## Mini projects

The `1. Mini Projects` folder holds the smaller standalone workflows. They cover basic data handling, API calls, LLM chains, classifiers, agents, and error handling.

| Mini project | What it covers |
| --- | --- |
| [Mini Project 1 - Hello, Items](./1.%20Mini%20Projects/Mini%20Project%201%20%E2%80%94%20Hello%2C%20Items.json) | Merge sample sign-up items and set a segment status based on the sign-up date |
| [Mini Project 2 - Morning Weather Bot](./1.%20Mini%20Projects/Mini%20Project%202%20-%20Morning%20Weather%20Bot.json) | Scheduled weather check with Open-Meteo and a Slack message |
| [Mini Project 3 - Filter, Route, Count](./1.%20Mini%20Projects/Mini%20Project%203%20%E2%80%94%20Filter%2C%20Route%2C%20Count.json) | Fetch 200 todos, filter incomplete items, and summarize by user |
| [Mini Project 4 - A Mini API with Validation](./1.%20Mini%20Projects/Mini%20Project%204%20%E2%80%94%20A%20Mini%20API%20with%20Validation.json) | POST webhook with basic auth, request validation, idempotency, and JSON responses |
| [Mini Project 5 - Form to Database, No Duplicates](./1.%20Mini%20Projects/Mini%20Project%205%20%E2%80%94%20Form%20to%20Database%2C%20No%20Duplicates.json) | Sign-up form with a normalized email, Google Sheets dedupe, and a confirmation email |
| [Mini Project 6 - Pagination](./1.%20Mini%20Projects/Mini%20Project%206%20%E2%80%94%20Pagination.json) | Collect all Rick and Morty characters with two pagination approaches |
| [Mini Project 7 - Join Two Sources](./1.%20Mini%20Projects/Mini%20Project%207%20%E2%80%94%20Join%20Two%20Sources.json) | Join JSONPlaceholder users and posts, then combine post titles per user |
| [Mini Project 9 - Global Error Handler](./1.%20Mini%20Projects/Mini%20Project%209%20%E2%80%94%20Global%20Error%20Handler.json) | Error Trigger that logs failures to a data table and sends a Slack alert |
| [Mini Project 9 - Global Error Handler Alerts](./1.%20Mini%20Projects/Mini%20Project%209%20%E2%80%94%20Global%20Error%20Handler%20Alerts.json) | Alert follow-up workflow that waits 10 minutes, checks whether the error was resolved, and sends Slack |
| [Mini Project 9 - Resolve Workflows](./1.%20Mini%20Projects/Mini%20Project%209%20Resolve%20Workflows.json) | Webhook that marks an error alert as resolved by workflow ID |
| [Mini Project 10 - Reusable Sub-workflow](./1.%20Mini%20Projects/Mini%20Project%2010%20%E2%80%94%20Reusable%20Sub-workflow.json) | Reusable sub-workflow that normalizes contact details |
| [Mini Project 11 - Respect the Rate Limit](./1.%20Mini%20Projects/Mini%20Project%2011%20%E2%80%94%20Respect%20the%20Rate%20Limit.json) | Send 50 items in batches of 5 to an API with a wait and retries |
| [Mini Project 14 - Files In, Files Out](./1.%20Mini%20Projects/Mini%20Project%2014%20%E2%80%94%20Files%20In%2C%20Files%20Out.json) | Download a public CSV, filter rows, convert the result to Excel, and email it |
| [Mini Project 15 - First LLM Chain](./1.%20Mini%20Projects/Mini%20Project%2015%20%E2%80%94%20First%20LLM%20Chain.json) | Summarize an article into three bullets plus a one-line takeaway |
| [Mini Project 16 - Structured Extraction from Job Posts](./1.%20Mini%20Projects/Mini%20Project%2016%20%E2%80%94%20Structured%20Extraction%20from%20Job%20Posts.json) | Extract title, company, skills, salary, remote status, and seniority from job posts |
| [Mini Project 17 - Classify and Route Support Messages](./1.%20Mini%20Projects/Mini%20Project%2017%20%E2%80%94%20Classify%20and%20Route%20Support%20Messages.json) | Classify sample support messages into billing, technical, sales, or other and log the results |
| [Mini Project 19 - Agent with Tools and Memory with Guardrails](./1.%20Mini%20Projects/Mini%20Project%2019%20%E2%80%94%20Agent%20with%20Tools%20and%20Memory%20with%20Guardrails.json) | Chat agent with weather and calculator tools, memory, and Guardrails |
| [Mini Project 20 - Mini-RAG with Citations](./1.%20Mini%20Projects/Mini%20Project%2020%20%E2%80%94%20Mini-RAG%20with%20Citations.json) | Download Google Drive files and insert them into an in-memory vector store |
| [Mini Project 22 - Support Classifier Evaluation](./1.%20Mini%20Projects/Mini%20Project%2022%20Support%20Classifier%20Evaluation.json) | Run a support-message classifier against a dataset and record accuracy in the Evaluations tab |

## Using this repo

1. Open the project folder you want to use.
2. Read its `README.md` for the required data tables, credentials, and setup notes.
3. Import the workflow JSON into n8n and connect your own accounts and credentials.
4. Review the export notes in that README for any nodes or branches that are disconnected or need extra setup.
