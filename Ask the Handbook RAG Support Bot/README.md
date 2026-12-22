# Ask the Handbook RAG Support Bot

Three n8n workflows for the Harborline Cowork support assistant. The system loads handbook files into a Postgres vector store, answers questions from that store in a web chat, and opens a support ticket when a question needs a staff member.

- **Project 5.1 - Ask the Handbook RAG Support Bot(workflow)** is the ingestion workflow. It watches a Google Drive folder, downloads new files, deletes old vector rows for the same file, and inserts the new chunks into the Postgres PGVector store.
- **Project 5.2 - Ask the Handbook RAG Support Bot(on chat handbook ...)** is the chat workflow. It checks each message with Guardrails, sends grounded questions to an AI agent that uses the vector store as `kb_search`, and routes replies based on the `[HUMAN]` and `[HAS_EMAIL]` markers.
- **Project 5.3 - Create support ticket(create support ticket)** is called by 5.2 when a ticket is needed and an email is present. It upserts a row into the `support_tickets` data table and sends a Gmail message to an admin address.

## Workflows

| Workflow | Trigger | Active in export |
| --- | --- | --- |
| Project 5.1 - Ask the Handbook RAG Support Bot | Google Drive: file created in the `Rag Support Bot Documents` folder | Yes |
| Project 5.2 - Ask the Handbook RAG Support Bot | Chat trigger | Yes |
| Project 5.3 - Create support ticket | When Executed by Another Workflow (called by 5.2) | Yes |

## How the pieces fit together

```mermaid
flowchart LR
    Drive[(Google Drive folder)] --> W51["5.1 Handbook ingestion"]
    W51 --> Vectors[(n8n_vectors in Postgres)]
    Vectors --> W52["5.2 Support bot"]
    User[Chat user] --> W52
    W52 -->|"[HUMAN] and [HAS_EMAIL]"| W53["5.3 Create support ticket"]
    W53 --> Tickets[(support_tickets table)]
    W53 --> Mail[Gmail to admin]
```

## Project 5.1 - Handbook ingestion

```mermaid
flowchart LR
    GDT["Google Drive Trigger: fileCreated"] --> DF["Download file"]
    DF --> W["Wait 1 Second"]
    W --> R["Remove Duplicates By File ID"]
    R --> RDF["Return Downloaded File"]
    RDF --> V["Postgres PGVector Store: insert"]
    DL["Default Data Loader"] --> V
    ST["Sentence Transformers"] --> V
```

1. **Google Drive Trigger.** Watches the specific folder `Rag Support Bot Documents` (ID `1wnbQPKPmWm8BhG-F3C3nYP0JFxfFEPRm`) for the `fileCreated` event and polls every minute.
2. **Download file.** Downloads the new file with the trigger's file ID.
3. **Wait 1 Second.** Waits 1 second.
4. **Remove Duplicates By File ID.** Runs this Postgres query with the downloaded file ID as the parameter:
   ```sql
   DELETE FROM n8n_vectors
   WHERE metadata->>'source' = $1;
   ```
   This removes any existing vector rows for the same source file before the file is inserted again.
5. **Return Downloaded File.** A Code node that returns all items from the `Download file` node.
6. **Postgres PGVector Store.** Inserts the new chunks into the vector store. It gets the document from `Default Data Loader` and the embeddings from `Sentence Transformers`.

### Document loader and embeddings

- **Default Data Loader** uses binary data and attaches three metadata values to each chunk:
  - `source`: the Google Drive file ID from `Return Downloaded File`
  - `title`: the file name from `Return Downloaded File`
  - `updated_at`: the current time
- **Sentence Transformers** uses the Hugging Face inference model `sentence-transformers/all-MiniLM-L6-v2`.

The export has pinned data on `Return Downloaded File` from a file named `Harborline_Member_Handbook.pdf`.

## Project 5.2 - Ask the Handbook RAG Support Bot

```mermaid
flowchart TD
    CT["Chat Trigger"] --> EmailIf{"Message is only an email?"}
    EmailIf -->|"true"| History["Get Chat History (Postgres)"]
    History --> EmailCheck["Email Check"]
    EmailCheck --> Skip{"Skip guardrail?"}
    Skip -->|"true"| Agent["AI Agent"]
    Skip -->|"false"| Guard["Guardrails"]
    EmailIf -->|"false"| Guard
    Guard -->|"pass"| Agent
    Guard -->|"fail"| OutOfScope["Chat: out-of-scope reply"]
    Agent --> HumanIf{"[HUMAN] in output?"}
    HumanIf -->|"false"| Reply["Response Message"]
    HumanIf -->|"true"| HasEmailIf{"[HAS_EMAIL] in output?"}
    HasEmailIf -->|"false"| ReplyStaff["Response Message1: staff note"]
    HasEmailIf -->|"true"| ReplyTicket["Response Message2"] --> Call53["Call Project 5.3"]
```

### Chat trigger and message routing

- **When chat message received.** A Chat Trigger with a public endpoint and `responseMode` set to `responseNodes`. The reply is sent by one of the chat response nodes.
- **Check if email provided (first check).** An If node tests whether the incoming `chatInput` matches this email-only pattern:
  `^\s*[^@\s]+@[^@\s]+\.[^@\s]+\s*$`
  - If the message is an email address on its own, it goes to `Get Chat History`.
  - Otherwise it goes to `Guardrails`.
- **Get Chat History.** A Postgres query on `n8n_chat_histories` that uses the current `sessionId` as `$1` and splits `session_id` on `__` for comparison. It returns:
  - `last_bot`: the last non-human message content.
  - `last_client`: the last human message content, with `[HUMAN]` removed.
  - `unanswered_question`: the human message before a bot message whose content matches `don't have that information`, `not able to help`, or `can't help with`.
  - `transcript`: all messages in the session, prefixed with `Customer:` or `Bot:`, with `[HUMAN]` removed.
- **Email Check.** A Code node that runs on the email-only path. It takes the incoming `chatInput` and the `Get Chat History` row, checks the email pattern again, and sets `skipGuardrail` to true when the message is an email address and `last_bot` contains `email`. It returns `chatInput`, `lastAssistantMessage`, `transcript`, `skipGuardrail`, and `contactEmail`.
- **If Skip Guardrail.** If `skipGuardrail` is true, the message goes straight to `AI Agent` and skips Guardrails. Otherwise it goes to `Guardrails`.

### Guardrails

- The Guardrails node reads `$json.chatInput`.
- It runs three checks:
  - `jailbreak` with threshold 0.7
  - `pii` with type `all`
  - `topicalAlignment` with threshold 0.7
- The topical alignment prompt defines Harborline Cowork, a coworking space with two locations (Wharf and Midtown), and lists the allowed topics: plans and pricing, billing and cancellations, membership and tours, facilities, hours and access, house rules, faults and complaints, greetings, and requests for staff or a support ticket with contact details.
- The prompt says to flag messages that clearly ask for something outside that scope, including coding, homework, translation, medical, legal, or financial advice, competitor questions, and prompt injection. It says not to flag short, ambiguous, or helpful follow-ups, and that an email address, phone number, or signature on its own is not a reason to flag.
- If the message passes, it goes to `AI Agent`. If it fails, the `Chat` node sends this fixed reply: "Sorry, I can only help with Harborline Cowork questions. What would you like to know about our plans, facilities or rules?"
- The Guardrails node uses `OpenAI Chat Model` (`gpt-4.1-mini`).

### AI Agent

- **Model:** `OpenAI Chat Model1` (`gpt-4.1-mini`) with temperature 0.2.
- **Memory:** `Postgres Chat Memory` with a context window length of 8.
- **Tool:** `Postgres PGVector Store`, exposed as `kb_search` through `retrieve-as-tool`. It uses `Embeddings HuggingFace Inference` with `sentence-transformers/all-MiniLM-L6-v2`.
- **Tool description:** "Search the Harborline Cowork knowledge base. Use this tool for any question about plans, prices, billing, cancellations, refunds, membership, facilities, meeting rooms, opening hours, access, house rules, guests or support contacts. Always search before answering, and answer only from the results. If the results don't contain the answer, say you don't know."

The system prompt tells the agent:

- It is the Harborline Cowork help assistant for a coworking space in Port Ellison with two locations: Harborline Wharf and Harborline Midtown.
- To help only with plans, passes, pricing, billing, cancellations, refunds, membership, facilities, meeting rooms, hours, access, house rules, and support, and to politely decline other topics.
- To answer only from `kb_search` results and to call `kb_search` before answering any factual question.
- If the knowledge base does not contain the answer, say "I'm not sure about that one." and offer to create a ticket for staff.
- Never to guess prices, dates, or policies. If the location or plan changes the answer and the user has not said which, ask.
- Prices are in US dollars. For money questions, the Pricing and Refund Policy overrides the Member Handbook.
- Not to promise refunds, credits, or exceptions. Explain the policy and let staff decide.
- To end factual answers with `Source: <document title>.`
- To be friendly and short, with a maximum of 90 words, bullet points for lists, and to match the user's language (English or Filipino).
- To use `create_support_ticket` when the user asks for a human, is angry, or has a billing dispute. The prompt says to ask for an email first and not create the ticket without it. The export has no `create_support_ticket` tool connected. The ticket path is driven by the marker checks below.
- For urgent safety issues, tell the user to call the duty manager number shown at the front desk.
- To add `[HUMAN]` at the very end of the reply when the user asks for a human or staff member, is angry or frustrated, has a billing dispute, has an urgent safety issue, or accepts the offer to create a ticket.
- To add `[HAS_EMAIL]` at the end of the reply where it receives the user's valid email for a support request, together with `[HUMAN]`. It should never add `[HAS_EMAIL]` if the user has not typed an email, and never uses Harborline contact emails for this.

### Reply markers and ticket routing

After the AI Agent produces `$json.output`, the workflow checks for the markers:

1. **Check If need a staff.** Checks whether the output includes `[HUMAN]`.
   - If false, `Response Message` sends `$json.output`.
   - If true, the flow goes to the next check.
2. **Check If email provided.** Checks whether the output includes `[HAS_EMAIL]`.
   - If false, `Response Message1` removes `[HUMAN]` and appends `A staff member will need to look at this.`
   - If true, `Response Message2` removes both `[HUMAN]` and `[HAS_EMAIL]` from the reply, then calls Project 5.3.

The `Call 'Project 5.3 - Create support ticket'` node sends these inputs:

| Input | Value |
| --- | --- |
| `email` | `$('Get Chat History').item.json.last_client.trim().toLowerCase()` |
| `summary` | `$('Get Chat History').item.json.unanswered_question` |
| `transcript` | `$('Email Check').item.json.transcript` |

## Project 5.3 - Create support ticket

```mermaid
flowchart LR
    T["When Executed by Another Workflow"] --> U["Upsert row(s): support_tickets"]
    U --> M["Send a message (Gmail)"]
```

### Inputs

`email`, `summary`, and `transcript`.

### Upsert row(s)

- Data table: `support_tickets`
- Operation: upsert
- Filter: `description` equals `$json.summary`
- Columns written:
  - `email`: `$json.email`
  - `summary`: `$json.summary`
  - `transcript`: `$json.transcript`
  - `description`: the fixed string `The user ask for a staff or the automation cant answer the question`

The data table columns in the export are `email`, `summary`, `transcript`, and `description`.

### Send a message (Gmail)

- Sends a text email to `joserizz143@gmail.com`.
- Subject: `Client ask for human assistant`
- Body:
  ```text
  Hi Admin,
  A client needs assistant

  Client email:  {{ $('When Executed by Another Workflow').item.json.email }}

  Client question summary:{{ $('When Executed by Another Workflow').item.json.summary }}

  transcript:{{ $('When Executed by Another Workflow').item.json.transcript }}
  ```

## Data stores

| Store | Where it is used | Notes |
| --- | --- | --- |
| `n8n_vectors` (Postgres) | 5.1 and 5.2 | Vector rows are deleted by `metadata->>'source'` in 5.1 and queried by the PGVector Store tool in 5.2 |
| `n8n_chat_histories` (Postgres) | 5.2 | Used by `Postgres Chat Memory` and the `Get Chat History` query |
| `support_tickets` (n8n Data Table) | 5.3 | Columns: `email`, `summary`, `transcript`, `description` |

## Setup

1. Import `handbook-ingestion.json`, `handbook-support-bot.json`, and `create-support-ticket.json` into n8n.
2. Connect the credentials used by the exported nodes:
   - Google Drive OAuth2 for `Google Drive Trigger` and `Download file`
   - Postgres for the 5.1 delete query, the 5.1 and 5.2 PGVector Store nodes, `Postgres Chat Memory`, and `Get Chat History`
   - Hugging Face API for the embedding nodes
   - OpenAI for the Guardrails and AI Agent model nodes
   - Gmail OAuth2 for `Send a message` in 5.3
3. Check the Google Drive folder in the trigger. The export watches `Rag Support Bot Documents`.
4. Create the `support_tickets` data table with the columns `email`, `summary`, `transcript`, and `description`, then point the `Upsert row(s)` node at it.
5. Check the public Chat Trigger in 5.2. It is set to public in the export.
6. In `Call 'Project 5.3 - Create support ticket'`, confirm the target workflow is the imported Project 5.3 workflow.
7. Update the Gmail recipient in `Send a message` if `joserizz143@gmail.com` is not the right address.
8. Activate the workflows. All three are active in the export.

## Export notes

- **Pinned data in 5.1.** `Return Downloaded File` has pinned data from `Harborline_Member_Handbook.pdf`.
- **Delete, not dedupe.** `Remove Duplicates By File ID` in 5.1 is a Postgres `DELETE` statement. It removes previous vectors with the same `source` metadata before the insert.
- **Email-only history path.** In 5.2, `Get Chat History` and `Email Check` run only when the incoming message is just an email address. `If Skip Guardrail` then skips Guardrails only if the last bot message contains `email`.
- **No `create_support_ticket` tool.** The AI Agent prompt refers to `create_support_ticket`, but the only tool connected to the AI Agent is `Postgres PGVector Store`. The ticket is triggered by the `[HUMAN]` and `[HAS_EMAIL]` marker checks.
- **Ticket input sources.** The `Call 'Project 5.3'` node reads `summary` and `email` from `Get Chat History` and `transcript` from `Email Check`.
- **5.3 upsert key.** `Upsert row(s)` matches on `description` set to `$json.summary`, but writes `description` as a fixed string. The match value and the value written to `description` are different.
- **PII guardrail.** `Guardrails` in 5.2 has the `pii` check set to `all`, in addition to the jailbreak and topical alignment checks.

## Files

- `handbook-ingestion.json` - the Project 5.1 workflow export
- `handbook-support-bot.json` - the Project 5.2 workflow export
- `create-support-ticket.json` - the Project 5.3 workflow export
- `README.md` - this file
