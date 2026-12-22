# Telegram AI Booking Assistant

Three n8n workflows for appointment booking at Bloom Dental, a dental clinic in Quezon City, Philippines.

- **Project 6.1 - Telegram AI Booking Assistant** handles patient chat on Telegram. It checks each message with Guardrails, then an AI agent named Ava answers clinic FAQs, checks Google Calendar availability, and sends booking requests to Slack for staff approval.
- **Project 6.2 - Check And Set Booking** is called by the booking tool in 6.1. It validates the requested slot, checks the calendar, creates a Google Calendar event, upserts a row in the `create_booking` data table, and returns a result.
- **Project 6.3 - Reminder workflow** reads `create_booking` rows where `reminded` is false, sends a Telegram reminder, and marks those rows as reminded.

## Workflows

| Workflow | Trigger | Active in export |
| --- | --- | --- |
| Project 6.1 - Telegram AI Booking Assistant | Telegram message | Yes |
| Project 6.2 - Check And Set Booking | When Executed by Another Workflow (called by 6.1) | Yes |
| Project 6.3 - Reminder workflow | Schedule Trigger, interval set to hours | No |

## How the workflows fit together

```mermaid
flowchart LR
    P[Telegram patient] --> TG["6.1 Telegram Trigger"]
    TG --> G["Guardrails"]
    G --> AI["AI Agent: Ava"]
    AI --> P
    AI --> FAQ["clinic_faq"]
    AI --> CA["check_availability"]
    AI --> SL["Slack approval (HITL)"]
    SL -->|"approved"| CB["create_booking"]
    CB --> W62["6.2 Check And Set Booking"]
    W62 --> CAL[(Google Calendar)]
    W62 --> DB[(create_booking table)]
    W63["6.3 Reminder workflow"] --> DB
    W63 --> P
```

## Project 6.1 - Telegram AI Booking Assistant

```mermaid
flowchart TD
    TG["Telegram Trigger: message"] --> G["Guardrails"]
    G -->|"pass"| AI["AI Agent: Ava"]
    G -->|"fail"| GF["Guardrail Fail Message"]
    AI --> MR["Message Response (Telegram)"]
    AI --> FAQ["clinic_faq"]
    AI --> CA["check_availability"]
    AI --> SL["Slack (human review)"]
    SL -->|"runs after approval"| CB["create_booking"]
    CB --> W62["Project 6.2"]
```

### Trigger and Guardrails

1. **Telegram Trigger** listens for `message` updates and passes the message to the Guardrails node.
2. **Guardrails** reads `$json.message.text` and runs two checks with thresholds of 0.7:
   - `jailbreak`
   - `topicalAlignment`
3. The topical alignment prompt is the Bloom Dental AI receptionist policy. It covers the clinic in Quezon City, the booking flow, patient privacy, emergency handling, and the rule that all bookings need staff approval. It uses the current date and time in Asia/Manila.
4. The Guardrails node uses the model node `OpenAI Chat Model` (`gpt-4.1-mini`) for the checks.
5. On pass, the message goes to the `AI Agent` node. On fail, `Guardrail Fail Message` sends a fixed Telegram reply that says it cannot help with that request and can assist with Bloom Dental's services, appointment availability, booking requests, and general clinic inquiries.

### AI Agent (Ava)

The `AI Agent` node uses the prompt titled "Bloom Dental: Ava Booking Assistant". The prompt gives the model these details and rules:

- **Clinic:** Bloom Dental, Quezon City, Philippines. The assistant is named Ava and is told to say it is an automated assistant if asked.
- **Current time:** Set with an expression in Asia/Manila (UTC+8).
- **Clinic hours:** Monday to Saturday, 09:00 to 18:00. Appointments last 1 hour, and the latest start is 17:00.
- **Closed dates:** 2026-12-24, 2026-12-25, 2026-12-30, 2026-12-31, and 2027-01-01.
- **Booking rules:** At least 2 hours' notice, no more than 60 days ahead, and start times on :00 or :30.
- **Details to collect:** service, date and time, full name, mobile number, and email. The mobile number must be 11 digits starting with 09, and the email must contain `@` and a domain. `start_iso` uses ISO 8601 with `+08:00`.
- **Before submitting:** Check the requested time with `check_availability` for a 1-hour window, offer up to three free times if it is taken, repeat all five details in a summary, ask the patient to reply YES, and note that staff will check the request first.
- **On YES:** Call `create_booking` once with all five values. The prompt also accepts `oo`, `sige`, `confirm`, or `ok` as YES.
- **Result handling:** On `ok: true`, tell the patient the appointment is confirmed. On `ok: false`, give the reason from the tool message and offer another time. If staff deny the request, apologize, say a team member will follow up, and offer another preferred time. If the tool errors, say it could not be submitted and staff will follow up.
- **Tone:** Plain text, friendly, short replies under 70 words, one question at a time, no em dashes, en dashes, or semicolons, at most one emoji, and no stock openers or closers. Match the patient's language. Use "po" naturally in Taglish.
- **Safety:** No medical advice, diagnosis, or prescriptions. For facial swelling, trouble breathing, or heavy bleeding, tell the patient to call 911 or go to the nearest emergency room and stop booking.
- **Other rules:** Never invent services, prices, availability, or policies. Never skip staff approval. Never share another patient's details.

### Tools

| Tool | Node type | What it does |
| --- | --- | --- |
| `clinic_faq` | Data Table tool | Reads rows from the `bloom dental faq` data table. No filter is set in the node |
| `check_availability` | Google Calendar tool | Checks whether the time window is free on the calendar `bagguard21@gmail.com`. The model passes `Start_Time` and `End_Time` |
| `create_booking` | Workflow tool, gated by Slack | Calls Project 6.2 - Check And Set Booking. It takes six inputs: `chat_id`, `name`, `phone`, `service`, `start_iso`, and `email` |

The `create_booking` tool description tells the model to call it only after the patient replied YES and all five values are present, and to pass each field as a non-empty string. The `chat_id` comes from the Telegram chat ID.

### Slack approval

- The human review step is a Slack Human-in-the-Loop node (`n8n-nodes-base.slackHitlTool`, named `Slack`). It wraps `create_booking`, which means the AI agent calls `create_booking` and the Slack node intercepts it for approval before the tool runs.
- The node is configured with the Slack ID `C0CQW6PTYG7`.
- The Slack message is a "New Appointment Request" and shows these fields:
  - Client
  - Service
  - Start time
  - Mobile
  - Email
- The message ends with: "Approve to add this to the calendar, or deny to decline."
- After approval, `create_booking` runs and calls Project 6.2. The result comes back to the AI Agent, which replies to the patient through the `Message Response` Telegram node.

### Memory and models

- **Memory:** `Postgres Chat Memory` is connected to the AI Agent. The session key is the Telegram chat ID, and the context window length is 10. `Simple Memory` is in the workflow but is not connected.
- **Replies:** `Message Response` sends the AI Agent's output to the Telegram chat ID and removes the default n8n attribution line.

| Node | Model | Role | Connected |
| --- | --- | --- | --- |
| `OpenAI Chat Model` | `gpt-4.1-mini` | Guardrails | Yes |
| `Qwen AI Model` | `Qwen/Qwen3.5-9B` | AI Agent primary model | Yes |
| `OpenAI Chat Model1` | `openai/gpt-oss-20b` | AI Agent fallback model | Yes |
| `Qwen AI Model1` | `Qwen/Qwen3-Next-80B-A3B-Instruct` | None | No |
| `OpenAI Chat Model2` | `openai/gpt-oss-120b` | None | No |

The AI Agent has fallback enabled.

## Project 6.2 - Check And Set Booking

This workflow is called through the `create_booking` tool. It starts with the `When Executed by Another Workflow` trigger and accepts six inputs: `chat_id`, `name`, `phone`, `service`, `start_iso`, and `email`.

```mermaid
flowchart LR
    T["When Executed by Another Workflow"] --> CT["Check the time1"]
    CT --> V{"Is Time Valid"}
    V -->|"false"| INV["Invalid Time Response"]
    V -->|"true"| GA["Get availability in a calendar1"]
    GA --> AV{"If1: available"}
    AV -->|"false"| NB["Not Booked Response"]
    AV -->|"true"| RD["Remove Duplicates1"]
    RD --> CE["Create an event1"]
    CE --> UP["Upsert row(s)1"]
    UP --> BR["Booked Response1"]
```

### Time validation

`Check the time1` is a Code node that runs in the `Asia/Manila` time zone. It uses these values:

| Rule | Value |
| --- | --- |
| Minimum notice | 2 hours |
| Maximum advance | 60 days |
| Open days | Monday to Saturday (Luxon weekdays 1 to 6) |
| Open hours | 09:00 to 18:00 |
| Appointment duration | 60 minutes |
| Slot start | Every 30 minutes, on :00 or :30 |
| Closed dates | 2026-12-24, 2026-12-25, 2026-12-30, 2026-12-31, 2027-01-01 |
| Error values | `invalid_format`, `too_soon_or_past`, `too_far_ahead`, `closed_day`, `closed_date`, `outside_hours`, `bad_slot_alignment` |

The node returns the original fields plus `valid`, `error`, `start_iso`, `end_iso`, and `display_time`. The checks run in this order: format, notice period, maximum advance, open day, closed date, open hours, and slot alignment.

### Booking steps

1. **Is Time Valid.** An If node checks whether `$json.valid` is true. If false, `Invalid Time Response` returns an error. If true, the flow continues to the calendar check.
2. **Get availability in a calendar1.** A Google Calendar availability check runs on `bagguard21@gmail.com` from `start_iso` to one hour later. Its result contains an `available` boolean.
3. **If1.** If `$json.available` is true, the flow continues to `Remove Duplicates1`. If false, `Not Booked Response` returns an error.
4. **Remove Duplicates1.** The node uses `removeItemsSeenInPreviousExecutions`. The dedupe value is `BD-` plus the `chat_id`, a hyphen, and the validated `start_iso`. Rows already seen with the same value are removed.
5. **Create an event1.** A Google Calendar event is created with:
   - Start: the validated `start_iso`
   - End: one hour later
   - Summary: `name:service`
   - Description: the requested service
   - Attendee: the email input, trimmed and lowercased
   - Send updates: all
6. **Upsert row(s)1.** A Data Table upsert on `create_booking` matches rows on `start_iso` and writes the columns listed below.
7. **Booked Response1.** Returns the success response with the booking ID.

### Responses

| Path | Response |
| --- | --- |
| Invalid time | `{"ok": false, "status": "invalid_time", "message": "That schedule cannot be booked (<error>)."}` |
| Time not available | `{"ok": false, "status": "unavailable", "message": "That time slot is already taken."}` |
| Booked | `{"ok": true, "status": "approved", "booking_id": "<calendar event id>", "message": "Appointment approved by staff and added to the calendar."}` |

### `create_booking` data table

The `create_booking` data table is shared by 6.2 and 6.3. Its columns are `name`, `phone`, `service`, `start_iso`, `booking_id`, `message`, `status`, `reminded`, and `chat_id`.

| Column | Value written by 6.2 |
| --- | --- |
| `booking_id` | `$json.id` from the Google Calendar event |
| `start_iso` | `$json.start.dateTime` from the Google Calendar event |
| `name` | From the workflow input |
| `phone` | From the workflow input |
| `service` | From the workflow input |
| `status` | `confirmed` |
| `chat_id` | From the workflow input |
| `message` | Not set by the upsert |
| `reminded` | Not set by the upsert |

The `email` input is used for the Google Calendar attendee and is not written to this data table.

## Project 6.3 - Reminder workflow

```mermaid
flowchart LR
    ST["Schedule Trigger"] --> B["bookings (create_booking)"]
    B --> RD["Remove Duplicates"]
    RD --> R["Reminder (Telegram)"]
    R --> UP["bookings_update_status"]
```

1. **Schedule Trigger.** The interval field is `hours`. The sticky note says "Trigger Every Hour".
2. **bookings.** A Data Table get node reads rows from `create_booking` where `reminded` is false.
3. **Remove Duplicates.** Removes repeated items within the current input by comparing the `chat_id` field. Only one row per `chat_id` continues in a run.
4. **Reminder.** Sends a Telegram message to `$json.chat_id`:
   "This is a friendly reminder that your appointment is scheduled for {start_iso in Asia/Manila, formatted as weekday, day month year at hh:mm am/pm}. We look forward to seeing you!"
   The message has the n8n attribution disabled.
5. **bookings_update_status.** A Data Table update node sets `reminded` to `true` on `create_booking`.

The workflow is inactive in the export.

## Setup

1. Import `telegram-ai-booking-assistant.json`, `check-and-set-booking.json`, and `reminder-workflow.json` into n8n.
2. Connect the credentials used by the exported nodes:
   - Telegram (Telegram Trigger, Message Response, Guardrail Fail Message, Reminder)
   - OpenAI account for `OpenAI Chat Model` (`gpt-4.1-mini`)
   - HF Model for the Qwen and GPT-OSS chat model nodes
   - Slack for the approval node
   - Postgres for `Postgres Chat Memory`
   - Google Calendar for `check_availability`, `Get availability in a calendar1`, and `Create an event1`
3. Create or point these data tables:
   - `bloom dental faq`, read by `clinic_faq`
   - `create_booking`, with the columns listed above
4. The Google Calendar nodes in this export use the calendar `bagguard21@gmail.com`. Change it in the nodes if needed.
5. The Slack approval node uses the ID `C0CQW6PTYG7`. Change it in the node if needed.
6. In the `create_booking` workflow tool, confirm the target is the imported Project 6.2 workflow.
7. Activate the workflows you need. Project 6.1 and 6.2 are active in the export. Project 6.3 is inactive.

## Export notes

- **Unused nodes in 6.1.** `Qwen AI Model1`, `OpenAI Chat Model2`, and `Simple Memory` are in the workflow but have no connections.
- **No default in 6.2's upsert.** `Upsert row(s)1` does not write the `message` or `reminded` columns. 6.3 only reads rows where `reminded` is false.
- **6.3 update filter.** In `bookings_update_status`, the exported filter condition has a `keyValue` for the row id but no `keyName`.
- **6.3 dedupe scope.** `Remove Duplicates` in 6.3 compares only the `chat_id` field within the current input. It is not the previous-execution variant. 6.2's `Remove Duplicates1` does use previous executions.
- **Active flags.** 6.1 and 6.2 are active in the export, and 6.3 is inactive.

## Files

- `telegram-ai-booking-assistant.json` - the Project 6.1 workflow export
- `check-and-set-booking.json` - the Project 6.2 workflow export
- `reminder-workflow.json` - the Project 6.3 workflow export
- `README.md` - this file
