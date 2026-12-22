# Invoice Extraction with Human Approval

Two n8n workflows for a simple invoice intake and approval flow.

- **Project 4 - Invoice Extraction with Human Approval** watches a Google Drive folder for new invoices. It runs OCR, extracts the invoice fields, validates the totals, checks the Approved sheet for duplicates, sends a Slack approval message, and writes the invoice to the Review sheet.
- **Project 4 - Approve and Reject** receives the Slack button click, updates the Google Sheets ledger, replies to the Slack message, and moves the approved file to the Approved folder.

## Workflows

| Workflow | Trigger | Active in export |
| --- | --- | --- |
| Project 4 - Invoice Extraction with Human Approval | Google Drive: file created in the `Invoices` folder | Yes |
| Project 4 - Approve and Reject | Webhook POST from Slack | Yes |

## How the workflows fit together

```mermaid
flowchart LR
    Drive[(Google Drive: Invoices folder)] --> W1["4 Invoice Extraction with Human Approval"]
    W1 --> OCR["Paddle OCR"]
    OCR --> W1
    W1 --> Slack["Slack approval message"]
    Slack -->|"button click"| W2["4 Approve and Reject"]
    W2 --> Sheets[(ledger spreadsheet)]
    W2 --> Reply["Slack response URL"]
    W2 --> Move["Google Drive: Approved folder"]
```

## Project 4 - Invoice Extraction with Human Approval

```mermaid
flowchart LR
    T["Google Drive Trigger: fileCreated"] --> D["Download file"]
    D --> O["Paddle OCR"]
    O --> E["Information Extractor"]
    E --> V["Validate"]
    V --> G["Get row(s) in sheet"]
    G --> I{"If invoice exist"}
    I -->|"true"| S["Send a message (Slack)"]
    S --> A["Append or update row in sheet1"]
    I -->|"false"| M["Move file"]
    M --> B["Append or update row in sheet"]
```

### Trigger and OCR

1. **Listen to the changes in Invoices.** Watches the Google Drive folder `Invoices` (ID `156wpcuBrgo8d2htM39tij1ZIWUcq4U6T`) for the `fileCreated` event and polls every minute.
2. **Download file.** Downloads the new file using the trigger's file ID.
3. **Paddle OCR.** Sends the downloaded file as multipart form data to `http://ocr:8000/ocr` in a form field named `file`. The binary input field is `data`. The request has no headers or authentication configured. The Information Extractor reads the OCR response from `$json.text`.

### Information extraction

The **Information Extractor** node runs on the OCR text with the OpenAI chat model `gpt-4.1-mini`. It uses a manual JSON schema:

| Field | Type | Description |
| --- | --- | --- |
| `vendor_name` | string | Required |
| `vendor_tin` | string or null | Tax ID if present |
| `invoice_number` | string | Required |
| `invoice_date` | string | Required, `YYYY-MM-DD` |
| `due_date` | string or null | `YYYY-MM-DD` or null |
| `currency` | string | Required, ISO code such as PHP or USD |
| `subtotal` | number | Subtotal |
| `tax` | number | Tax amount |
| `total` | number | Required |
| `line_items` | array of objects | Each item has `description`, `quantity`, `unit_price`, and `amount` |

The required fields in the schema are `vendor_name`, `invoice_number`, `invoice_date`, `total`, and `currency`. The system prompt is: "You are an expert extraction algorithm. Only extract relevant information from the text. If you do not know the value of an attribute asked to extract, you may omit the attribute's value."

### Validation

The **Validate** Code node reads the extractor output from `$("Information Extractor").first().json.output`, collects each error in an `errors` array, and adds `fileId` from `Download file`. It checks:

- `invoice_number` is present.
- `invoice_date` matches `YYYY-MM-DD`.
- When `subtotal` and `tax` are present, `subtotal + tax` is within 0.05 of `total`.
- When `line_items` is present and `subtotal` is not null, the sum of item amounts is within 0.05 of `subtotal`.

It returns the extracted fields plus `fileId`, `valid`, and `errors`. No downstream node branches on `valid` or `errors` in this export.

### Duplicate check and routing

**Get row(s) in sheet** looks up the Approved sheet of the `ledger` spreadsheet using `vendor_name` and `invoice_number`. The node has `alwaysOutputData` enabled.

**If invoice exist** checks whether `$('Get row(s) in sheet').item.json` is empty:

- **True (empty):** sends the Slack approval message, then adds the invoice to the Review sheet with status `On Review`.
- **False (a row exists):** moves the file to the `Review` Drive folder, then adds the invoice to the Review sheet with status `Duplicate`.

The node name says "If invoice exist", but the condition itself tests whether the returned object is empty.

### Slack approval message

**Send a message** sends a Slack block message to channel `C0CQW6PTYG7`. It uses the account name `rain` as `sendAsUser`. The message contains:

- `Invoice for approval`
- Vendor
- Invoice number
- Invoice date
- Due date
- Total
- A "View file in Drive" link

It also adds two buttons:

| Button | `action_id` | `value` |
| --- | --- | --- |
| Approve | `approve` | `invoice_number\|file_id` |
| Reject | `reject` | `invoice_number\|file_id` |

The message node's output goes to **Append or update row in sheet1**, which adds the invoice to the Review sheet with status `On Review`.

### Sheet updates in this workflow

| Node | Sheet | Match column | Status written | Other values |
| --- | --- | --- | --- | --- |
| Append or update row in sheet1 (new-invoice path) | Review | `invoice_number` | `On Review` | `vendor_name`, `invoice_number`, `invoice_date`, `due_date`, `currency`, `subtotal`, `tax`, `total`, `file_id` from the trigger ID, `file_url` from the trigger's `webViewLink` |
| Append or update row in sheet (duplicate path) | Review | `invoice_number` | `Duplicate` | Same fields, with `file_url` from the trigger's `webContentLink` |

### Drive move in this workflow

**Move file** on the duplicate path moves the file to the `Review` folder (ID `1Fqx3iJZbZ_OLsAqripIyq2Jx4ajHdYCv`) in `My Drive`. The file ID comes from the Google Drive trigger.

## Project 4 - Approve and Reject

```mermaid
flowchart LR
    W["Webhook POST"] --> E["Edit Fields"]
    E --> G["Get row(s) in sheet: Review"]
    G --> S{"Switch"}
    S -->|"approve"| A["Append or update row in sheet: Approved"]
    A --> R["Respond to Slack response URL"]
    R --> M["Move file: Approved folder"]
    S -->|"rejected"| U["Append or update row in sheet1: Review"]
```

### Webhook and field parsing

- **Webhook.** The node accepts a POST request at path `c58cbf92-f48e-4207-9217-a503263a0a45`. The export leaves the webhook with no authentication fields set.
- **Edit Fields.** Parses `body.payload` and creates:
  - `invoice_number` from `actions[0].value.split('|')[0]`
  - `status` from `actions[0].action_id`
  - `user` from `user.id`
  - `response_url` from `response_url`
- **Get row(s) in sheet.** Reads the Review sheet of `ledger` with a filter on `invoice_number`.

### Switch and approval path

**Switch** has two rules based on `$('Edit Fields').item.json.status`:

| Rule | Condition | Output | Next nodes |
| --- | --- | --- | --- |
| 1 | `status` equals `approve` | Approve | `Append or update row in sheet` -> `Respond to slack response url` -> `Move file` |
| 2 | `status` equals `rejected` | Reject | `Append or update row in sheet1` |

On the approve path:

1. **Append or update row in sheet** adds the row from the Review sheet to the Approved sheet, matching on `invoice_number`. The mapped fields are `vendor_name`, `invoice_number`, `invoice_date`, `due_date`, `currency`, `subtotal`, `tax`, and `total`.
2. **Respond to slack response url** sends a POST to `response_url` from the Slack payload. The JSON body sets `replace_original: true` and builds the text `Invoice {{ $('Edit Fields').item.json.invoice_number }} {{ $('Edit Fields').item.json.status === 'approve' ? 'approved' : 'rejected' }} by <@{{ $('Edit Fields').item.json.user }}>`
3. **Move file** moves the file to the `Approved` folder (ID `1Ht0-koXrtHkm84G73xvGJk64OYbqPSRi`) in `My Drive`. The file ID comes from the `file_id` column of the Review row.

On the reject path, **Append or update row in sheet1** updates the Review sheet with `invoice_number` and sets `status` to the title-cased value of `$('Edit Fields').item.json.status`. This node has no outgoing connection in the export.

## Google Sheets

Both workflows use the Google Sheets spreadsheet `ledger`.

| Sheet | Columns used by the workflows |
| --- | --- |
| Approved | `vendor_name`, `invoice_number`, `invoice_date`, `due_date`, `currency`, `subtotal`, `tax`, `total` |
| Review | `vendor_name`, `invoice_number`, `invoice_date`, `due_date`, `currency`, `subtotal`, `tax`, `total`, `status`, `file_id`, `file_url` |

The append/update nodes match rows on `invoice_number`.

## Setup

1. Import `invoice-extraction.json` and `approve-and-reject.json` into n8n.
2. Connect the credentials used by the exported nodes:
   - Google Drive OAuth2 for the trigger, `Download file`, and the two `Move file` nodes
   - Google Sheets OAuth2 for `Get row(s) in sheet` and the append/update nodes
   - OpenAI for `OpenAI Chat Model` (`gpt-4.1-mini`)
   - Slack for `Send a message`
3. Run a Paddle OCR service at `http://ocr:8000/ocr`. It must accept a multipart `file` field and return JSON with a `text` field. You can change the URL in the `Paddle OCR` node.
4. Prepare the `ledger` spreadsheet with `Approved` and `Review` sheets and the columns listed above.
5. Check the Google Drive folders in the export:
   - Trigger folder: `Invoices`
   - Duplicate/review folder in the extraction workflow: `Review`
   - Approved folder in the approval workflow: `Approved`
6. In the Slack app, set the interactivity request URL to the production Webhook URL of the Approve and Reject workflow. The sticky note in that workflow mentions turning off Socket Mode first.
7. Activate both workflows. Both are active in the export.

## Export notes

- **Unused node.** The extraction workflow contains a `Remove Duplicates` node that is not connected to any other node.
- **Inverted label.** `If invoice exist` checks whether the `Get row(s) in sheet` object is empty. The true branch is the new-invoice path, and the false branch is the duplicate path.
- **Unused validation result.** `Validate` returns `valid` and `errors`, but no downstream node branches on them.
- **Reject action mismatch.** The Slack buttons in the extraction workflow use `approve` and `reject` as `action_id` values. The approval workflow's Switch checks for `approve` and `rejected`. A Reject click sends `reject`, so it does not match the second rule in this export.
- **No Slack reply or file move on the reject branch.** `Respond to slack response url` and `Move file` are connected only after the approve path. The reject branch ends at `Append or update row in sheet1`.
- **Slack response status text.** The `Respond to slack response url` body has an `approved` or `rejected` ternary, but the node is only reached from the `approve` branch in this export.

## Files

- `invoice-extraction.json` - the Project 4 - Invoice Extraction with Human Approval workflow
- `approve-and-reject.json` - the Project 4 - Approve and Reject workflow
- `README.md` - this file
