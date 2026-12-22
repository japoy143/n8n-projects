# Customer Feedback Intelligence

A set of n8n workflows that collect customer reviews, run sentiment and topic analysis, store the results in the `feedback` data table, and report on the feedback.

The project includes two ways to analyze feedback and a weekly report:

- **Project 2.1 - Customer Feedback Intelligence with Hugging Face** handles one review at a time from an n8n form.
- **Project 2.2 - Customer Feedback Intelligence with Hugging Face** processes a list of reviews from a Google Sheet with Hugging Face models.
- **Project 2.2 - Customer Feedback Intelligence with Jev** processes the same Google Sheet with the Jev API instead.
- **Project 2.3 - Weekly Report** reads the last 7 days of `feedback` rows, builds a report with an LLM, and posts it to Slack.

The two Project 2.2 workflows are variations of the same batch pipeline. Use one or the other.

## Workflows

| Workflow | Trigger | Input | Output | Active in export |
| --- | --- | --- | --- | --- |
| Project 2.1 - Customer Feedback Intelligence with Hugging Face | Form submission | One review from the `Reviews` form | Row in `feedback`; Slack alert for urgent negative reviews | No |
| Project 2.2 - Customer Feedback Intelligence with Hugging Face | Manual trigger | Rows from the `cafe_reviews_nanes` Google Sheet | Rows in `feedback`; Slack alerts | No |
| Project 2.2 - Customer Feedback Intelligence with Jev | Manual trigger | Rows from the `cafe_reviews_nanes` Google Sheet | Rows in `feedback`; Slack alerts | No |
| Project 2.3 - Weekly Report | Schedule: Monday at 09:00 | Recent rows from `feedback` | Slack report | No |

## How the pieces fit together

```mermaid
flowchart LR
    Form["2.1 Review form"] --> W1["2.1 Prepare + HF analysis"]
    W1 --> Feedback[(feedback data table)]
    Sheet["Google Sheet: cafe_reviews_nanes"] --> W2["2.2 Batch analysis: HF or Jev"]
    W2 --> Feedback
    W1 --> Alert["Slack alert"]
    W2 --> Alert
    Feedback --> W3["2.3 Weekly Report"]
    W3 --> Report["Slack report"]
```

## Shared data table: feedback

The `feedback` data table is used by 2.1, 2.2, and 2.3. The columns written by the upserts are:

| Column | Value |
| --- | --- |
| `review_id` | Execution ID in 2.1, or the `review_id` from the Google Sheet in 2.2 |
| `text` | The review text |
| `rating` | The review rating |
| `sentiment` | Lowercase sentiment label, such as `negative` or `positive` |
| `sentiment_score` | Sentiment confidence score, rounded to 3 decimals |
| `topic` | Top topic label |
| `topic_score` | Topic confidence score, rounded to 3 decimals |
| `user_name` | Reviewer name |

Both upserts match rows on `review_id`.

## Project 2.1 - Customer Feedback Intelligence with Hugging Face

```mermaid
flowchart LR
    Form["On form submission (review)"] --> Prepare["Prepare review"]
    Prepare --> Sent["HF sentiment"]
    Sent --> Topics["HF topics"]
    Topics --> Norm["Normalise"]
    Norm --> Upsert["Upsert row(s): feedback"]
    Upsert --> Check{"If: negative and score > 0.9 and rating <= 2"}
    Check -->|"true"| Slack["Send a message (Slack)"]
```

### Form

The `On form submission (review)` node creates an n8n form titled `Reviews`. It has three fields:

| Field | Type |
| --- | --- |
| Name (Optional) | text |
| Rating Description | textarea |
| Rating | dropdown with 1 to 5 |

`Prepare review` maps the form values into:

| Output field | Source |
| --- | --- |
| `name` | `Name (Optional)` |
| `rating` | `Rating` |
| `review_text` | `Rating Description` |
| `review_id` | `$execution.id.trim()` |

### Sentiment and topic requests

The workflow uses two HTTP Request nodes. Both use the `Authorization: Bearer <hf key>` header as a placeholder and return the full response.

- **HF sentiment**
  - POST `https://router.huggingface.co/hf-inference/models/distilbert/distilbert-base-uncased-finetuned-sst-2-english`
  - Body: `{"inputs":"<review_text>"}`
- **HF topics**
  - POST `https://router.huggingface.co/hf-inference/models/facebook/bart-large-mnli`
  - Body includes the `Rating Description` text as input and these candidate labels: `coffee quality`, `food`, `service speed`, `staff attitude`, `price`, `cleanliness`, `ambience`, `delivery`

### Normalise

The `Normalise` Code node reads the top result from each Hugging Face response. It handles common Hugging Face response shapes (`[[{label,score}]]`, `[{label,score}]`, and `{labels,scores}`), lowercases the sentiment label, rounds both scores to 3 decimals, and sets `created_at` to the current time.

It returns:

`name`, `rating`, `review_text`, `review_id`, `sentiment`, `sentiment_score`, `topic`, `topic_score`, and `created_at`.

### Save and alert

1. **Upsert row(s).** Writes the values listed in the shared data table section to `feedback`, matching on `review_id`.
2. **If.** Checks all three conditions together:
   - `sentiment` equals `negative`
   - `sentiment_score` is greater than `0.9`
   - `rating` is less than or equal to `2`
3. **Send a message.** When all conditions pass, sends a Slack message to channel `C0CQW6PTYG7`. The text uses the saved row's `topic` and `text`:

   ```text
   ⚠️ Unhappy customer about
   {{ topic }}:{{ text }}".
   ```

   The message is sent as user `rain`.

## Project 2.2 - Customer Feedback Intelligence (batch)

There are two exports of this workflow:

- **with Hugging Face** uses `HF sentiment` and `HF topics` HTTP nodes.
- **with Jev** uses `Jev Sentiment` and `Jev Topics` HTTP nodes.

Both share the same trigger, Google Sheet input, loop, upsert, alert, and output structure.

```mermaid
flowchart LR
    Manual["Manual Trigger"] --> GetRows["Get row(s) in sheet: cafe_reviews_nanes"]
    GetRows --> Prepare["Prepare review"]
    Prepare --> Loop{"Loop Over Items: batch size 5"}
    Loop -->|"done"| Check{"If: negative and score > 0.9 and rating <= 2"}
    Check -->|"true"| Slack["Send a message (Slack)"]
    Loop -->|"loop"| Sent["HF Sentiment / Jev Sentiment"]
    Sent --> Topics["HF Topics / Jev Topics"]
    Topics --> Wait["Wait"]
    Wait --> Norm["Normalise"]
    Norm --> Upsert["Upsert row(s): feedback"]
    Upsert --> Loop
```

### Shared steps

1. **When clicking 'Execute workflow'.** Manual trigger starts the batch run.
2. **Get row(s) in sheet.** Reads the Google Sheet `cafe_reviews_nanes` with no filters.
3. **Prepare review.** Expects the sheet to have these fields and maps them:

   | Output field | Sheet field |
   | --- | --- |
   | `name` | `name` |
   | `rating` | `rating` |
   | `review_text` | `review` |
   | `review_id` | `review_id` |

4. **Loop Over Items.** Uses a batch size of 5. The `loop` output goes to the Sentiment node. The `done` output goes to the `If` node after all batches are processed.
5. **Upsert row(s).** Writes each processed review to `feedback`, matching on `review_id`.
6. **If.** Uses the same three checks as Project 2.1: `sentiment` is `negative`, `sentiment_score` is greater than `0.9`, and `rating` is less than or equal to `2`. The true branch sends the Slack alert to channel `C0CQW6PTYG7`.

### Hugging Face variant

- **HF sentiment** posts the review text to the DistilBERT sentiment endpoint. It uses the `Loop Over Items` item's `review_text` through `$json.review_text`.
- **HF topics** posts the review text to the BART zero-shot topic endpoint with the same eight candidate labels as Project 2.1. It reads `$('Loop Over Items').item.json.review_text`.
- Both nodes use `Authorization: Bearer <hf key>` as a placeholder and return the full response.
- **Wait** adds 10 seconds before Normalise.
- **Normalise** uses the same `top()` parsing logic as Project 2.1 and returns the same fields.

### Jev variant

- **Jev Sentiment** posts to `https://api.typesafe.ai/v1/systemone` with:
  - `model`: `jev-latest`
  - `state`: the loop item's `review_text`
  - A score question named `reviews` with criteria `Positive` and `Negative`
- **Jev Topics** uses the same endpoint and model with the loop item's `review_text` and the criteria `coffee quality`, `food`, `service speed`, `staff attitude`, `price`, `cleanliness`, `ambience`, and `delivery`.
- Both nodes use `Authorization: Bearer <jev api key>` as a placeholder and return the full response.
- **Wait** adds 2 seconds before Normalise.
- **Normalise** reads `body.answers.reviews`, finds the highest probability, and maps it to the label from `body.answers.reviews.legend`. It accepts a result when `confidence >= 0.6` or the top probability is above `0.5`. Otherwise it returns `label: "invalid"` and `score: 0`.
- The output is stored with the same `review_id`, `text`, `rating`, `sentiment`, `sentiment_score`, `topic`, `topic_score`, and `user_name` columns as the Hugging Face variant.

## Project 2.3 - Weekly Report

```mermaid
flowchart LR
    Schedule["Schedule Trigger: 09:00 Monday"] --> GetRows["Get row(s): feedback"]
    GetRows --> Filter["Filter"]
    Filter --> Limit["Limit: 15"]
    Limit --> Aggregate["Aggregate"]
    Aggregate --> Chain["Basic LLM Chain"]
    Chain --> Slack["Send a message (Slack)"]
```

### Steps

1. **Schedule Trigger.** Runs on the cron expression `0 9 * * 1` (Monday at 09:00).
2. **Get row(s).** Reads all rows from the `feedback` data table where `createdAt` is greater than the ISO time 7 days ago. `returnAll` is enabled.
3. **Filter.** The condition compares `$json.sentiment` with `$json.sentiment` using the `equals` operator and has `loose` type validation.
4. **Limit.** Keeps at most 15 items.
5. **Aggregate.** Aggregates the `text` field. The chain prompt reads the result as `$('Aggregate').item.json.text`.
6. **Basic LLM Chain.** Uses `OpenAI Chat Model` (`gpt-4.1-mini`) with this prompt:

   ```text
   You are a customer-experience analyst for a cafe chain.

   Data (last 7 days)
   Total reviews: {{ $('Get row(s)').all().length }}
   Negative reviews: {{ $('Get row(s)').all().filter(i => i.json.sentiment === 'negative').length }}
   Sample of negative reviews:
   - {{ $('Aggregate').item.json.text.join('\n- ') }}

   Write a short report:
   1) Overall mood in one sentence with numbers.
   2) Top 3 problems, each with a real quote (max 15 words) from the reviews.
   3) 3 concrete actions for next week, ordered by impact.
   Use only the data provided. Do not invent numbers.
   ```

   The prompt ends with a repeat of the opening line: `You are a customer-experience analyst for a cafe chain.`

7. **Send a message.** Posts `$json.text` from the chain to Slack channel `C0CQW6PTYG7` as user `rain`.

## Setup

1. Import the workflow files you need:
   - `feedback-form-hf.json`
   - `feedback-batch-hf.json`
   - `feedback-batch-jev.json`
   - `weekly-report.json`
2. Create or point the `feedback` data table to the columns listed under "Shared data table: feedback".
3. Connect the credentials used by the nodes:
   - Slack for all `Send a message` nodes
   - Google Sheets for the `Get row(s) in sheet` node in both Project 2.2 variants
   - OpenAI for the `Basic LLM Chain` node in Project 2.3
4. Replace the API key placeholders:
   - `<hf key>` in the two Hugging Face nodes of Project 2.1 and the two Hugging Face nodes of Project 2.2
   - `<jev api key>` in the two Jev nodes of Project 2.2
5. Prepare the Google Sheet `cafe_reviews_nanes` with the fields `name`, `rating`, `review`, and `review_id` for Project 2.2.
6. Check the Slack channel ID `C0CQW6PTYG7` in the Slack nodes.
7. Activate the workflows. All four are inactive in the export.

## Export notes

- **Filter compares the same field.** In Project 2.3, the `Filter` node compares `$json.sentiment` with `$json.sentiment`. It does not filter to `negative`. The node name and sticky note say to keep only negative reviews, but the condition in the export is always equal.
- **Sample source after the filter.** Because the Project 2.3 filter passes all rows, the `Aggregate` and chain prompt's "Sample of negative reviews" is built from up to 15 rows of any sentiment. The `Negative reviews` count in the prompt is computed separately from all rows returned by `Get row(s)`.
- **No separate `created_at` mapping.** The normalise nodes include `created_at` in their output, but the `Upsert row(s)` mappings do not write a `created_at` column. Project 2.3 filters on `createdAt`.
- **Two Project 2.2 options.** The Hugging Face and Jev files are alternative implementations of the same batch flow. They write to the same `feedback` table and use the same `review_id` match.
- **Loop wiring.** In Project 2.2, the `loop` output runs the AI requests and returns to `Loop Over Items` through the upsert. The `done` output runs the `If` and Slack alert once after all batches finish.
- **Template keys.** The Hugging Face and Jev nodes contain placeholder API keys. Replace them before running.
- **Inactive exports.** All four workflows are inactive in the provided files.

## Files

- `feedback-form-hf.json` - Project 2.1 - Customer Feedback Intelligence with Hugging Face
- `feedback-batch-hf.json` - Project 2.2 - Customer Feedback Intelligence with Hugging Face
- `feedback-batch-jev.json` - Project 2.2 - Customer Feedback Intelligence with Jev
- `weekly-report.json` - Project 2.3 - Weekly Report
- `README.md` - this file
