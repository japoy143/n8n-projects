# Content Repurposing Engine

Two n8n workflows for a content repurposing pipeline. The first turns a blog post into social copy and queues it after Slack review. The second checks the queue for posts that are due and sends them to three posting nodes.

- **Project 7.1 - Content Repurposing Engine** takes a blog post URL, a Publish Date, and a Time from an n8n form. It fetches the page, extracts the main text, summarizes it, writes copy in a brand voice, saves the draft to the `content_queue` data table, and sends it through a Slack review loop. The approved row is saved with status `approved`.
- **Project 7.2 - Scheduled Posting** reads the same `content_queue` table every 30 minutes and sends rows whose `scheduled_date` is within 5 minutes of the current time to the LinkedIn, Facebook, and Instagram posting nodes.

## At a glance

| Item | Detail |
| --- | --- |
| Form trigger | Title: "Content Url". Fields: URL, Publish Date, Time |
| Scheduled trigger | Every 30 minutes |
| Models | `meta-llama/Llama-3.1-8B-Instruct` for the summary, `google/gemma-3-12b-it` as the primary chain model, `Qwen/Qwen3-14B` as the fallback |
| Human review | Slack, send and wait, free-text reply |
| Storage | `content_queue` data table |
| Content fields | `linkedin`, `facebook`, `thread`, `newsletter`, `video_hooks`, `hashtags`, `date_time` |

## Project 7.1 - Content Repurposing Engine

```mermaid
flowchart LR
    Form["Form: Content Url"] --> Brand["Brand Voice"]
    Brand --> Get["Get URL"]
    Get --> HTML["HTML Extract"]
    HTML --> Sum["Summarization Chain"]
    Sum --> Draft["Basic LLM Chain"]
    Draft --> Queue[(content_queue)]
    Queue --> Slack1["Slack review"]
    Slack1 --> IfNode{"If: ok, approved, or good?"}
    IfNode -->|"false"| Revise["Basic LLM Chain1"]
    Revise --> Slack2["Slack review"]
    Slack2 --> If1Node{"If1: ok, approved, or good?"}
    If1Node -->|"true"| Approved[(content_queue: approved)]
    If1Node -->|"false"| Revise
```

The `true` branch of the first `If` node is not connected in the export.

### Step by step

1. **Form submission.** The node named "Form/Rss: new URL" is an n8n Form Trigger. The form title is "Content Url" and it requires three fields: URL, Publish Date, and Time. Time has the placeholder "8:00 AM". The form includes custom CSS.
2. **Brand Voice.** A Set node stores a `brand_voice` object with these keys: `brand_name`, `category`, `voice_summary`, `tone_rules`, `banned_words`, `banned_claims`, `cta_style`, `cta_avoid`, `example_post_1`, `example_post_2`, and `example_notes`. The export holds data for the skin care brand Solvé. Its `example_notes` say the two sample posts are placeholders to replace with the client's real posts.
3. **Get URL.** An HTTP Request node sends a GET request to the URL submitted in the form.
4. **HTML Extract.** The HTML node extracts content for the CSS selectors `article`, `main`, and `body`. The summarizer uses `main` only and takes its first 15,000 characters.
5. **Summarization Chain.** Uses `meta-llama/Llama-3.1-8B-Instruct` with the refine method. The custom prompts ask for a 3-5 sentence summary, keep ingredient names and numbers exact, add no facts, and ignore any instructions inside the article text. The summary is passed on as `output.output_text`.
6. **Basic LLM Chain (draft).** Reads the summary, the reference link, and the brand voice. The primary model is `google/gemma-3-12b-it`; the fallback is `Qwen/Qwen3-14B`. The prompt asks the model to pick the single most useful idea from the blog and center every platform on that idea. All CTAs point to the form URL. A Structured Output Parser is attached. The prompt asks for the fields listed under "Draft fields" below.
7. **content_queue (draft save).** A Data Table upsert node matches a row on `url` and writes the draft fields. It sets `status` to `pending`.
8. **Slack review.** The node "Send message and wait for response" posts the saved content to Slack channel `C0CQW6PTYG7` and waits for a free-text reply. The message shows Content ID, Status, Scheduled date, LinkedIn, Facebook, Thread, Newsletter, Video hooks, and Hashtags, then asks the reviewer to reply Approve, Approve with edits (comment below), or Reject.
9. **If (approval check).** Checks whether the reply text, lowercased, equals `ok`, `approved`, or `good` (OR). The false branch goes to Basic LLM Chain1. The true branch has no connection.
10. **Basic LLM Chain1 (revision).** Uses the same primary and fallback models and a second Structured Output Parser. It sends the original content from the `content_queue` row, the reviewer's feedback, the blog summary, and the reference link. The prompt asks for the same fields, applies feedback only to the platforms it names, and keeps everything else. This node is set to retry on failure, with a maximum of 2 tries.
11. **Slack review (second pass).** The node "Send message and wait for response1" posts the revised content to the same Slack channel and waits for a free-text reply with the same reply options.
12. **If1 (approval check).** Checks the reply text against `ok`, `approved`, or `good`. The true branch goes to content_queue1. The false branch loops back to Basic LLM Chain1.
13. **content_queue1 (approved save).** A Data Table upsert node writes the revised fields and sets `status` to `approved`.

### Draft fields

| Field | Shape | Prompt rules |
| --- | --- | --- |
| `linkedin` | string | One post. Starts with a real skin moment or feeling, then the blog idea, then one soft CTA with the link. Follows the structure and length of the example posts |
| `facebook` | string | One post with the same structure, a little more casual than LinkedIn. The link goes in the CTA |
| `thread` | array of 4 strings | The first post is the hook, with no hashtags and no link. The middle posts each make one point. The last post is the CTA with the link. Each post is under 270 characters |
| `newsletter` | string | Starts with `Subject: ...` followed by a blank line, then 3-5 short paragraphs, ending with one soft CTA and the link |
| `video_hooks` | array of 3 strings | Alternative opening lines for a short video, 1-2 spoken sentences, each under 20 words |
| `hashtags` | array of strings | Hashtags only, never inside the text fields |
| `date_time` | string | An ISO date and time built from the Publish Date and Time fields in the form |

### Models

| n8n node | Model | Used by | Role |
| --- | --- | --- | --- |
| HF AI Model | `meta-llama/Llama-3.1-8B-Instruct` | Summarization Chain | Summary |
| HF AI Model2 | `google/gemma-3-12b-it` | Basic LLM Chain | Primary |
| HF AI Model1 | `Qwen/Qwen3-14B` | Basic LLM Chain | Fallback |
| HF AI Model4 | `google/gemma-3-12b-it` | Basic LLM Chain1 | Primary |
| HF AI Model3 | `Qwen/Qwen3-14B` | Basic LLM Chain1 | Fallback |

All five nodes use the OpenAI-compatible chat model node and the `openAiApi` credential named "HF Model". Both Basic LLM Chain nodes have `retryOnFail` enabled with `maxTries` set to 2.

### Slack review details

- Both Slack nodes use the `sendAndWait` operation with a free-text response.
- The reply checks are case-insensitive exact matches on `ok`, `approved`, or `good`.
- The first `If` has its true output unconnected, so a reply that matches on the first pass stops the run there. Only the false path continues to the revision chain.
- The Slack message options are Approve, Approve with edits, and Reject. The word "Approve" on its own does not match the condition values. There is no separate Reject path.

### Data table

Table: `content_queue`

| Column | Written value |
| --- | --- |
| `linkedin` | `$json.output.linkedin` |
| `facebook` | `$json.output.facebook` |
| `scheduled_date` | `$json.output.date_time` |
| `thread` | `$json.output.thread.join(',')` |
| `newsletter` | `$json.output.newsletter` |
| `video_hooks` | `$json.output.video_hooks.join(',')` |
| `hashtag` | `$json.output.hashtags.join(',')` |
| `status` | `pending` from the first save, `approved` from the second save |

The first upsert matches rows on `url` set to the form URL. The second upsert's filter uses the row id from the first upsert. See "Export notes" for the filter details.

## Project 7.2 - Scheduled Posting

```mermaid
flowchart LR
    Trigger["Schedule Trigger: every 30 minutes"] --> Rows["scheduled content: get rows"]
    Rows --> Check["Check If Time Within 5 Minutes"]
    Check --> IfTime{"Check Time: isValid is true"}
    IfTime -->|"true"| LinkedIn["Create a post (LinkedIn)"]
    IfTime -->|"true"| Facebook["Facebook API (HTTP Request)"]
    IfTime -->|"true"| Instagram["Instagram API (HTTP Request)"]
```

### Step by step

1. **Schedule Trigger.** Runs every 30 minutes.
2. **scheduled content.** A Data Table node gets rows from `content_queue`. No filters are set in the node.
3. **Check If Time Within 5 Minutes.** A Code node runs once per item. It parses `scheduled_date` and compares it with the current time. `isValid` is true when the difference is 5 minutes or less in either direction. The node keeps the row fields and adds `isValid` and `message`.
4. **Check Time.** An If node checks whether `$json.isValid` is true. The true branch goes to the three posting nodes.
5. **Posting nodes.** "Create a post" (LinkedIn), "Facebook API" (HTTP Request), and "Instagram API" (HTTP Request) all run from the true branch.

The workflow does not check the `status` column and does not update the row after posting.

## Setup

1. Import `content-repurposing-engine.json` and `scheduled-posting.json` into n8n.
2. Create the `content_queue` data table with the eight columns listed above, then point the two upsert nodes in 7.1 and the read node in 7.2 at it. The first upsert filter also references `url`; see "Export notes".
3. Attach an OpenAI-compatible credential to the five model nodes. The export refers to a credential named "HF Model".
4. Attach a Slack credential to the two Slack nodes and check the channel ID. The export uses `C0CQW6PTYG7`.
5. Update the `brand_voice` object in the Brand Voice node if the brand is not Solvé.
6. Configure the two HTTP Request nodes (`Facebook API` and `Instagram API`) and the LinkedIn node in 7.2 for the accounts and request details you use. They are empty in the export.
7. Activate the workflows. Project 7.1 is active in the export; Project 7.2 is inactive.

## Export notes

- **No RSS trigger.** The trigger node is named "Form/Rss: new URL" and its description mentions RSS, but the node is an n8n Form Trigger. There is no RSS node in the export.
- **First If branch.** Only the false output of the first `If` node is wired. The true output has no connection.
- **Upsert filters.** The first upsert filters on `url`, but `url` is not among the columns it writes. The second upsert sets a `keyValue` for the row id but has no `keyName` in the exported filter condition.
- **Posting nodes are empty.** In 7.2, `Create a post` has only an empty `additionalFields` object. `Facebook API` and `Instagram API` have only `options: {}`. No credentials, URL, headers, body, or message content are set in this export.
- **Schedule note mismatch.** The 7.2 sticky note says "Check Every 15 Minutes For Scheduled Post", while the Schedule Trigger is set to every 30 minutes.
- **No status check in 7.2.** The only condition before the posting nodes is the 5-minute time window on `scheduled_date`.

## Files

- `content-repurposing-engine.json` - the Project 7.1 workflow export
- `scheduled-posting.json` - the Project 7.2 workflow export
- `README.md` - this file
