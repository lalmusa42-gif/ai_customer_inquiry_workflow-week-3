# 🤖 Complete Customer Inquiry Workflow: AI Categorization, Human Approval, Automatic Reply & Status Tracking (n8n + Gemini + Gmail + Google Sheets)

> **Task 26 (Intermediate) – Week 3 Submission | CODIORA HOUSE (PRIVATE) LIMITED**
> The final, end-to-end version of the Customer Inquiry Automation workflow. A customer submits a form, **Google Gemini** categorizes the message and drafts a reply, the inquiry is logged in **Google Sheets**, a human reviewer approves or rejects the draft by **Gmail**, and the workflow then **sends the reply to the customer** (if approved) and **updates the sheet status** (Approved and Sent / Rejected) automatically.

---

## 📑 Table of Contents

1. [Project Overview](#1--project-overview)
2. [Evolution: Week 1 → Week 2 → Week 3](#2--evolution-week-1--week-2--week-3)
3. [Tech Stack](#3--tech-stack)
4. [Workflow Architecture](#4--workflow-architecture)
5. [Node-by-Node Explanation](#5--node-by-node-explanation)
6. [How Data Flows Between Nodes](#6--how-data-flows-between-nodes)
7. [Google Sheet Structure & Status Lifecycle](#7--google-sheet-structure--status-lifecycle)
8. [Test Results](#8--test-results)
9. [Screenshots Walkthrough](#9--screenshots-walkthrough)
10. [Setup Guide (A to Z)](#10--setup-guide-a-to-z)
11. [Known Issues & Recommended Fixes](#11--known-issues--recommended-fixes)
12. [Troubleshooting & Lessons Learned](#12--troubleshooting--lessons-learned)
13. [Security Notes](#13--security-notes)
14. [Possible Future Improvements](#14--possible-future-improvements)
15. [Repository Structure](#15--repository-structure)
16. [Author](#16--author)

---

## 1. 📌 Project Overview

Businesses receive questions about prices, services, problems and general feedback every day. Answering all of them by hand is slow, but sending **unchecked AI text** to customers is risky.

This workflow combines both worlds: **AI does the heavy work, a human keeps control.**

**How it works, step by step:**

1. A customer fills the **Contact Us** form (Name, Email, Message).
2. **Google Gemini** classifies the message into **Pricing, Services, Support or General**.
3. A second Gemini step **drafts a reply** following business rules (greet by name, no invented prices, sign off as *Customer Care Team*).
4. The inquiry, category and draft are saved in **Google Sheets** with the status **Pending Review**.
5. A **Gmail "Send and Wait" email** goes to the reviewer with two buttons: **Approve and Send** and **Reject**. The workflow **pauses** until one is clicked.
6. An **If** node reads the decision:
   - ✅ **Approved** → `Send Reply to Customer` (Gmail) emails the draft to the customer → `Mark Approved` updates the sheet row to **"Approved and Sent"** with a review time.
   - ❌ **Rejected** → `Mark Rejected` updates the sheet row to **"Rejected"** with a review time. Nothing is sent to the customer.

**Workflow name in n8n:** `Customer Inquiry Automation`
**Exported file:** [`workflow/customer-inquiry-automation-week3.json`](workflow/customer-inquiry-automation-week3.json)

---

## 2. 🔄 Evolution: Week 1 → Week 2 → Week 3

| Area | Week 1 | Week 2 | **Week 3 (this repo)** |
|------|--------|--------|------------------------|
| Trigger | Form | Form | Form |
| Categories | Sales, Support, General | Pricing, Services, Support, General | Pricing, Services, Support, General |
| AI reply drafting | ✅ | ✅ | ✅ (with business rules) |
| Google Sheets log | ✅ | ✅ (+ Inquiry ID, Status) | ✅ (+ **Reviewed At**) |
| Human review (Gmail) | ❌ | ✅ | ✅ (dynamic subject line per inquiry) |
| Action after decision | ❌ | ❌ (branches unconnected) | ✅ **Reply emailed to customer** |
| Status update after decision | ❌ | ❌ | ✅ **Approved and Sent / Rejected** |
| Nodes (main + AI models) | 4 + 2 | 6 + 2 | **9 + 2** |

**New in Week 3:** the `If` node's `true` and `false` outputs are now fully connected, so the workflow is complete from the customer's submission to the final status in the sheet.

---

## 3. 🧰 Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n Cloud** | Workflow automation platform |
| **n8n Form Trigger** | Hosts the "Contact Us" form and starts the workflow |
| **Basic LLM Chain** (LangChain nodes) | Sends prompts to the AI and returns text |
| **Google Gemini** (`models/gemini-2.5-flash`) | AI model for classification and reply drafting |
| **Google Sheets** | Inquiry log and status tracker (append + update) |
| **Gmail** | Human approval email (*Send and Wait*) and the final reply to the customer |
| **If node** | Splits the flow into approved / rejected paths |

---

## 4. 🏗️ Workflow Architecture

```mermaid
flowchart LR
    A["📝 On form submission"] --> B["🧠 Classify Inquiry"]
    B --> C["✉️ Generate Reply"]
    C --> D["📊 Append row in sheet<br/>Status: Pending Review"]
    D --> E["👤 Human Review<br/>(Gmail Send and Wait)"]
    E --> F{"If<br/>approved = true?"}
    F -->|true| G["📧 Send Reply to Customer<br/>(Gmail)"]
    G --> H["✅ Mark Approved<br/>(Sheets update)"]
    F -->|false| I["❌ Mark Rejected<br/>(Sheets update)"]
    M1["Gemini Chat Model"] -.-> B
    M2["Gemini Chat Model1"] -.-> C
```

```
Customer submits form
        │
        ▼
 [On form submission] ─► [Classify Inquiry] ─► [Generate Reply] ─► [Append row in sheet]
                              ▲                      ▲                       │
                      Gemini Chat Model     Gemini Chat Model1               ▼
                                                                      [Human Review]  ◄── waits for reviewer
                                                                              │
                                                                              ▼
                                                                            [If]
                                                                   true ──┘     └── false
                                                                    │                 │
                                                                    ▼                 ▼
                                                        [Send Reply to Customer]  [Mark Rejected]
                                                                    │
                                                                    ▼
                                                            [Mark Approved]
```

Solid arrows = main data flow. Dotted lines = AI model connections. The complete canvas is shown in [`screenshots/08-complete-workflow.png`](screenshots/08-complete-workflow.png).

---

## 5. 🔍 Node-by-Node Explanation

The workflow has **11 nodes**: 9 in the main flow and 2 AI model sub-nodes. All details below are taken from the exported workflow JSON.

### Node 1 – `On form submission` (Form Trigger)

| | |
|---|---|
| **Node type** | n8n Form Trigger |
| **Role** | The **starting point**: hosts the web form and starts the workflow on every submission. |
| **Screenshots** | [`01`](screenshots/01-contact-form-filled.png), [`02`](screenshots/02-form-submitted.png) |

**Why this node:** It gives a ready-made, hosted form (no website needed) and instantly triggers the automation.

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Form Title** | `Contact Us` | Heading of the form |
| **Form Description** | *Have a question? Send us a message and our team will get back to you shortly.* | Helper text for the customer |
| **Field 1: Name** | Text, **required**, placeholder *Enter your full name* | Customer's name (used in the greeting) |
| **Field 2: Email** | Type **Email**, **required**, placeholder *example@email.com* | Customer's address (validated), used to send the final reply |
| **Field 3: Message** | Type **Textarea**, **required**, placeholder *Write your question or concern here* | The inquiry text |
| **Form submitted text** | *Thank you! We have received your message and will reply to you soon.* | Message shown after submitting |

**Output (one item per submission):**

| Field | Example (from screenshot 01) |
|-------|------------------------------|
| `Name` | `Zohaib` |
| `Email` | `zohaib@gmail.com` |
| `Message` | `What is the difference between your Basic and Pro plans? I'm not sure which one fits my needs.` |
| `submittedAt` | date-time added automatically by n8n |
| `formMode` | `test` (test URL) or `production` (published URL) |

> The orange banner *"This is a test version of your form"* (screenshot 02) appears because the **test URL** (`/form-test/...`) is used. After the workflow is **Published**, the production URL works 24/7.

---

### Node 2 – `Classify Inquiry` (Basic LLM Chain)

| | |
|---|---|
| **Node type** | Basic LLM Chain |
| **Role** | Reads the customer message and returns **exactly one category word**. |
| **Model** | `Google Gemini Chat Model` |

**Why this node:** Categorizing is one question with one short answer, so a simple LLM Chain is faster and cheaper than a full AI Agent.

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Source for Prompt** | `Define below` | Prompt is typed in the node |
| **Prompt** | see below | Instruction + customer message |

**Prompt (exact, from the workflow):**

```text
You are a customer inquiry classifier for a business.
Read the customer message and reply with ONLY ONE word from this list: Pricing, Services, Support, General.

Pricing = questions about prices, cost, quotes, discounts or payment plans.
Services = questions about what we offer, features, how a service works, or the difference between plans.
Support = problems, complaints, or help with an existing order, booking, account or payment.
General = everything else, like greetings, thank you messages, feedback, office timings or location.

Customer message: {{ $('On form submission').item.json.Message }}

Reply with one word only.
```

- **`{{ $('On form submission').item.json.Message }}`** is an n8n expression: *go to the node "On form submission", take the matching item, read its `Message` field.* At run time the real customer text is inserted.
- Each category has a **clear definition**, so the AI knows the boundaries (for example "difference between plans" = *Services*, not *Pricing*).
- **"Reply with one word only"** keeps the output clean.

**Output:** `{ "text": "Services" }`. The AI answer is always in a field named **`text`**.

---

### Node 3 – `Google Gemini Chat Model` (for Classify Inquiry)

| | |
|---|---|
| **Node type** | Google Gemini Chat Model (AI sub-node) |
| **Role** | Supplies the language model for `Classify Inquiry` |

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Credential** | Google Gemini (PaLM) API | API key from Google AI Studio |
| **Model** | `models/gemini-2.5-flash` | Fast and efficient model, ideal for short classification |

LLM Chain nodes contain no AI themselves; the model sub-node plugs into the chain's **Model** socket (the red `*` shows this connection is mandatory).

---

### Node 4 – `Generate Reply` (Basic LLM Chain)

| | |
|---|---|
| **Node type** | Basic LLM Chain |
| **Role** | Drafts the customer reply following fixed business rules. |
| **Model** | `Google Gemini Chat Model1` |

**Why this node:** Reply-writing is kept in its own chain so each AI step has one job (classify / write).

**Prompt as stored in the exported workflow:**

```text
Rules:
1. Greet the customer by name.
2. If the category is Pricing, thank them and say our team will send exact pricing or a quote shortly.
3. If the category is Services, briefly explain that we will share full service details and invite them to ask anything else.
4. If the category is Support, apologise for the trouble and say our support team will contact them within 24 hours.
5. If the category is General, answer helpfully and politely.
6. Never invent prices, dates or policies.
7. End with: Best regards, Customer Care Team
```

**What each rule does:**

| Rule | Purpose |
|------|---------|
| 1 | Personal greeting with the customer's name |
| 2–5 | Different reply style for each of the four categories |
| 6 | Safety rule: the AI must not make up prices, dates or policies |
| 7 | Consistent signature on every reply |

> ⚠️ **Important:** In the exported JSON this prompt contains **only the rules**. The customer's name, category and message are **not inserted** into it. Because of this, the AI often answers with sentences like *"Please provide the customer's name, category and question…"* instead of a real reply (visible in screenshots 03, 05 and 07). The fix is a one-minute change, explained in [Section 11](#11--known-issues--recommended-fixes).

**Output:** `{ "text": "<the drafted reply>" }`

---

### Node 5 – `Google Gemini Chat Model1` (for Generate Reply)

Same type as Node 3 (`models/gemini-2.5-flash`, same Gemini credential), attached to the **Model** socket of `Generate Reply`. It is a separate node so the two AI steps could use different models later. The `1` is added by n8n to avoid duplicate names.

---

### Node 6 – `Append row in sheet` (Google Sheets)

| | |
|---|---|
| **Node type** | Google Sheets |
| **Role** | Saves each inquiry as a **new row** with the status **Pending Review**. |
| **Screenshot** | [`03-sheet-pending-review.png`](screenshots/03-sheet-pending-review.png) |

**Why this node:** It is the log and database of the project. The inquiry is recorded **before** the human review, so nothing is lost even if the reviewer is slow.

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Credential** | `Google Sheets account` | OAuth2 connection |
| **Operation** | `Append` | Adds a new row at the bottom; never overwrites |
| **Document** | `Customer Inquirtes` (chosen from list) | The spreadsheet file |
| **Sheet** | `Sheet1` | The tab |
| **Mapping mode** | `Map Each Column Manually` (define below) | Each column gets a specific value |

**Column mapping (exact):**

| Sheet column | Value / expression | Source |
|--------------|--------------------|--------|
| `Timestamp` | `{{ $now }}` | Current date-time |
| `Name ` | `{{ $('On form submission').item.json.Name }}` | Form |
| `Email` | `{{ $('On form submission').item.json.Email }}` | Form |
| `Message` | `{{ $('On form submission').item.json.Message }}` | Form |
| `Category` | `{{ $('Classify Inquiry').item.json.text }}` | Classify Inquiry |
| `AI Response` | `{{ $json.text }}` | Direct input (Generate Reply) |
| `Inquiry ID` | `{{ $execution.id }}` | The unique ID of this workflow run |
| `Status` | `Pending Review` | Fixed text |

> **Inquiry ID = `$execution.id`** is the key idea of this workflow. Every run has its own unique number; it is stored here and used later to find the same row again.

---

### Node 7 – `Human Review` (Gmail – Send and Wait for Response)

| | |
|---|---|
| **Node type** | Gmail, operation **Send and Wait for Response** (`sendAndWait`) |
| **Role** | Emails the reviewer and **pauses the workflow** until a button is clicked. |
| **Screenshots** | [`04`](screenshots/04-gmail-review-inbox.png), [`05`](screenshots/05-review-email-approve-reject.png), [`06`](screenshots/06-review-confirmation.png) |

**Why this node:** It is the **human-in-the-loop** control. No AI draft can reach a customer unless a person approves it.

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Credential** | `Gmail account` | OAuth2 connection used to send the email |
| **Send To** | the reviewer's Gmail address | Person who approves or rejects |
| **Subject** | `Review needed: {{ category }} inquiry from {{ name }}` | Dynamic, e.g. *Review needed: Services inquiry from Zohaib* |
| **Approval type** | `double` (two buttons) | Approve and Disapprove |
| **Approve button label** | `Approve and Send` | Red button |
| **Disapprove button label** | `Reject` | White button |

**Subject expression:**

```text
Review needed: {{ $('Classify Inquiry').item.json.text.trim() }} inquiry from {{ $('On form submission').item.json.Name }}
```

`.trim()` removes any extra space or line break the AI might add around the category word, so the subject stays clean.

**Email body:**

```text
New customer inquiry needs your review.

Name: {{ $('On form submission').item.json.Name }}
Email: {{ $('On form submission').item.json.Email }}
Category: {{ $('Classify Inquiry').item.json.text.trim() }}

Customer message:
{{ $('On form submission').item.json.Message }}

AI draft reply:
{{ $('Generate Reply').item.json.text }}
```

The email combines data from **three earlier nodes** (form, classifier, reply generator). The inbox in screenshot 04 shows one such email per inquiry, each with its own category and customer name in the subject.

**After the click:** n8n shows *"Got it, thanks. This page can be closed now"* (screenshot 06) and the workflow **resumes**.
**Output:** `{ "data": { "approved": true } }` for Approve, `{ "data": { "approved": false } }` for Reject.

---

### Node 8 – `If` (decision node)

| | |
|---|---|
| **Node type** | If |
| **Role** | Reads the reviewer's decision and chooses the path. |

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Condition** | `{{ $json.data.approved }}` → Boolean **is true** | `approved` comes from the Human Review node |
| **Type validation** | Loose | Tolerates small type differences |
| **`true` output** | → `Send Reply to Customer` | Reviewer clicked **Approve and Send** |
| **`false` output** | → `Mark Rejected` | Reviewer clicked **Reject** |

In screenshot 08 the `true` path is green (Send Reply → Mark Approved executed) and `Mark Rejected` is grey (not executed) because Zohaib's inquiry was approved.

---

### Node 9 – `Send Reply to Customer` (Gmail – Send a message)

| | |
|---|---|
| **Node type** | Gmail, operation **Send** |
| **Role** | Sends the **approved** AI reply to the customer. Runs only on the `true` path. |

**Why this node:** This is the actual customer-facing action, and it happens **only after human approval**.

| Setting | Value | Explanation |
|---------|-------|-------------|
| **To** | `{{ $('On form submission').item.json.Email }}` | The email the customer typed in the form |
| **Subject** | `Re: Your inquiry` | Fixed subject |
| **Email type** | `Text` | Plain text email |
| **Message** | `{{ $('Generate Reply').item.json.text }}` | The AI draft that the reviewer approved |
| **Append attribution** | OFF | Removes the "sent automatically with n8n" footer, so the email looks professional |

---

### Node 10 – `Mark Approved` (Google Sheets – Update row)

| | |
|---|---|
| **Node type** | Google Sheets, operation **Update** |
| **Role** | Changes the row's status to **Approved and Sent** and records the review time. |

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Operation** | `Update` | Edits an existing row instead of adding a new one |
| **Column to match on** | `Inquiry ID` | Finds the row whose Inquiry ID equals this run's ID |
| `Inquiry ID` | `{{ $execution.id }}` | Same number that was saved by `Append row in sheet` |
| `Status` | `Approved and Sent` | New status |
| `Reviewed At` | `{{ $now.format('yyyy LLL dd, HH:mm') }}` | Review time, e.g. *2026 Dec 07, 19:xx* |

All other columns (Name, Email, Message, Category, AI Response, Timestamp) are marked as removed from the mapping, so they **stay untouched**.

---

### Node 11 – `Mark Rejected` (Google Sheets – Update row)

Identical to `Mark Approved`, but runs on the `false` path and sets:

| Column | Value |
|--------|-------|
| `Inquiry ID` | `{{ $execution.id }}` (used to find the row) |
| `Status` | `Rejected` |
| `Reviewed At` | `{{ $now.format('yyyy LLL dd, HH:mm') }}` |

No email is sent to the customer on this path.

---

## 6. 🔄 How Data Flows Between Nodes

Each node receives **items** (JSON) from the previous node and passes new items on. The label **"1 item"** on a connection means one inquiry is travelling through it.

### Example journey: Zohaib's inquiry (screenshots 01 to 08)

**① Form → `On form submission`**

```json
{
  "Name": "Zohaib",
  "Email": "zohaib@gmail.com",
  "Message": "What is the difference between your Basic and Pro plans? I'm not sure which one fits my needs.",
  "submittedAt": "2026-12-07T19:..",
  "formMode": "test"
}
```

**② → `Classify Inquiry`**: reads `Message` via `$('On form submission')`, Gemini answers → `{ "text": "Services" }`

**③ → `Generate Reply`**: receives `{ "text": "Services" }` and drafts a reply → `{ "text": "<AI draft>" }`

**④ → `Append row in sheet`**: receives only the draft (`$json.text`) and gathers the rest from earlier nodes:

| Needed value | Taken from |
|--------------|-----------|
| AI Response | direct input `$json.text` |
| Category | `$('Classify Inquiry')` |
| Name, Email, Message | `$('On form submission')` |
| Timestamp / Inquiry ID | `$now` / `$execution.id` |
| Status | fixed text `Pending Review` |

New row created: **Inquiry ID 82, Services, Pending Review** (screenshot 03, last row).

**⑤ → `Human Review`**: builds the email from the form, classifier and reply nodes, sends it to the reviewer and **waits**.

**⑥ Reviewer clicks "Approve and Send" → `If`**: receives `{ "data": { "approved": true } }` → item leaves through the **`true`** output.

**⑦ → `Send Reply to Customer`**: sends the draft (`$('Generate Reply')`) to `$('On form submission').Email`.

**⑧ → `Mark Approved`**: finds the row where **Inquiry ID = `$execution.id`** (82) and updates **Status = Approved and Sent**, **Reviewed At = 2026 Dec 07, 19:xx** (screenshot 07, last row).

### Key concepts

- **Referencing earlier nodes:** `$('Node Name').item.json.field` lets any node read data from any earlier node. Node **names must not be changed** carelessly, or expressions break.
- **Paired items:** n8n always matches the correct customer's data to the correct run, even when many submissions arrive.
- **Why the same Inquiry ID works after the pause:** `Human Review` pauses the *same* execution. When the reviewer clicks, the run **continues** with the **same `$execution.id`**, so `Mark Approved` / `Mark Rejected` can find the row created earlier.
- **AI model connections (dotted lines):** each chain sends its prompt through the Model socket to Gemini and receives the answer back. The green ticks on both Gemini nodes in screenshot 08 show both were used.

---

## 7. 📊 Google Sheet Structure & Status Lifecycle

**Spreadsheet:** `Customer Inquirtes` **Tab:** `Sheet1`

| Column | Header | Content | Written by |
|--------|--------|---------|-----------|
| A | `Inquiry ID` | Unique run ID | Append row |
| B | `Timestamp` | When the inquiry was processed | Append row |
| C | `Name ` | Customer's name (header has a trailing space, see [Section 11](#11--known-issues--recommended-fixes)) | Append row |
| D | `Email` | Customer's email | Append row |
| E | `Message` | Original inquiry | Append row |
| F | `Category` | Pricing / Services / Support / General | Append row |
| G | `AI Response` | The AI draft reply | Append row |
| H | `Status` | Current state of the inquiry | Append row, then Mark Approved / Mark Rejected |
| I | `Reviewed At` | When the reviewer decided | Mark Approved / Mark Rejected |

**Status lifecycle:**

```
 Pending Review ──► Approved and Sent   (reply emailed to the customer)
        │
        └────────► Rejected             (nothing sent)
```

Screenshots: before review → [`03`](screenshots/03-sheet-pending-review.png) (last row *Pending Review*), after review → [`07`](screenshots/07-sheet-after-review.png) (same row *Approved and Sent* with a Reviewed At time).

---

## 8. 🧪 Test Results

Inquiries processed with the Week 3 workflow (as visible in the sheet, IDs 53 to 82). Long texts are cut off in the sheet screenshot.

| Inquiry ID | Name | Message (start) | Category | Final Status |
|-----------|------|-----------------|----------|--------------|
| 53 | Sohaib | "I placed an order…" | **Support** | ✅ Approved and Sent |
| 54 | Musa | "Just wanted to s…" | **General** | ❌ Rejected |
| 56 | Farhan | "How much does…" | **Pricing** | ✅ Approved and Sent |
| 57 | Musa | "What is the differ…" | **Services** | ❌ Rejected |
| 73 | Asim | "I was charged tw…" | **Support** | ❌ Rejected |
| 74 | Ali Shan | "I was charged tw…" | **Support** | ✅ Approved and Sent |
| 81 | Owais | "What are your of…" | **General** | ❌ Rejected |
| 82 | Zohaib | "What is the difference between your Basic and Pro plans? I'm not sure which one fits my needs." | **Services** | ✅ Approved and Sent |

**Results:**
- ✅ **Categorization:** all four categories (Pricing, Services, Support, General) were assigned correctly to the test messages.
- ✅ **Human approval:** both paths were tested: **4 approved** and **4 rejected** inquiries.
- ✅ **Status tracking:** the sheet status changed from *Pending Review* to *Approved and Sent* / *Rejected* correctly through the Inquiry ID match.
- ✅ **Review emails:** every inquiry produced a "Review needed: … inquiry from …" email in the reviewer's inbox (screenshot 04).
- ⚠️ **AI reply text:** quality needs the prompt fix described in [Section 11](#11--known-issues--recommended-fixes).

---

## 9. 🖼️ Screenshots Walkthrough

### Step 1: Customer fills the form
Fictional customer *Zohaib* asks about the difference between the Basic and Pro plans.

![Form filled](screenshots/01-contact-form-filled.png)

### Step 2: Form submitted
Confirmation shown to the customer (test version banner).

![Form submitted](screenshots/02-form-submitted.png)

### Step 3: Google Sheet, inquiry logged as "Pending Review"
The new row (ID 82, *Services*) is saved with status **Pending Review**. The new column **Reviewed At** is still empty.

![Sheet pending review](screenshots/03-sheet-pending-review.png)

### Step 4: Reviewer's Gmail inbox
One "Review needed: <Category> inquiry from <Name>" email per inquiry. The "Re: Your inquiry" items with *Address not found* are bounce messages from fictional customer addresses that do not exist (this shows that the reply email really was sent).

![Gmail inbox](screenshots/04-gmail-review-inbox.png)

### Step 5: Review email with Approve / Reject buttons
Shows name, email, category (**Services**), customer message, AI draft, and the buttons **Reject** and **Approve and Send**.

![Review email](screenshots/05-review-email-approve-reject.png)

### Step 6: Decision recorded
After clicking, n8n confirms: *"Got it, thanks. This page can be closed now."*

![Confirmation](screenshots/06-review-confirmation.png)

### Step 7: Sheet updated after the decision
The row of ID 82 now shows **Approved and Sent** with a **Reviewed At** timestamp (2026 Dec 07). Older rows show **Rejected** or **Approved and Sent** from earlier tests.

![Sheet after review](screenshots/07-sheet-after-review.png)

### Step 8: Complete workflow
All nodes on the **true path** (`If` → `Send Reply to Customer` → `Mark Approved`) show green ticks; `Mark Rejected` is grey because that path was not taken.

![Complete workflow](screenshots/08-complete-workflow.png)

---

## 10. 🛠️ Setup Guide (A to Z)

### Prerequisites
- n8n account (Cloud or self-hosted)
- Google account (Sheets + Gmail)
- Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Option A: Import the ready-made workflow (fastest)
1. In n8n click **Workflows** → **⋯** → **Import from file** and choose [`workflow/customer-inquiry-automation-week3.json`](workflow/customer-inquiry-automation-week3.json).
2. Create and attach **your own credentials** (credentials are never included in exports):
   - **Google Gemini (PaLM) API** → on both Gemini nodes
   - **Google Sheets account** (OAuth2) → on all three Sheets nodes
   - **Gmail account** (OAuth2) → on `Human Review` and `Send Reply to Customer`
3. In the three Google Sheets nodes, select **your own spreadsheet** and `Sheet1`.
4. In `Human Review`, set **Send To** to **your reviewer's email**.
5. Apply the prompt fix from [Section 11](#11--known-issues--recommended-fixes) in `Generate Reply`.

### Option B: Build manually
1. **Sheet:** in row 1 of `Sheet1` type the headers exactly: `Inquiry ID`, `Timestamp`, `Name`, `Email`, `Message`, `Category`, `AI Response`, `Status`, `Reviewed At`.
2. **On form submission:** title `Contact Us`, required fields `Name` (text), `Email` (email), `Message` (textarea).
3. **Classify Inquiry** + Gemini model: use the prompt in [Node 2](#node-2--classify-inquiry-basic-llm-chain).
4. **Generate Reply** + second Gemini model: use the fixed prompt from Section 11.
5. **Append row in sheet:** operation *Append*, map the 8 columns as in [Node 6](#node-6--append-row-in-sheet-google-sheets).
6. **Human Review** (Gmail → *Send and Wait for Response*): subject, body and two-button approval as in [Node 7](#node-7--human-review-gmail--send-and-wait-for-response).
7. **If:** `{{ $json.data.approved }}` → Boolean *is true*.
8. **True output** → **Send Reply to Customer** (Gmail *Send*) → **Mark Approved** (Sheets *Update*, match on `Inquiry ID`).
9. **False output** → **Mark Rejected** (Sheets *Update*, match on `Inquiry ID`).

### Testing
1. Click **Execute workflow**, open the test form URL and submit an inquiry. Use a **real test email address that you own** as the customer email.
2. Open the review email and click **Approve and Send** or **Reject**.
3. Check: the sheet row status, the `Reviewed At` time, and (if approved) the reply in the customer's inbox.

### Going live
Click **Publish** and use the **production form URL** (`/form/...`) so the form works 24/7 without opening the editor.

---

## 11. 🐞 Known Issues & Recommended Fixes

Transparent notes about the current state of the project:

### 1. `Generate Reply` does not receive the customer's data (important)
The prompt stored in the workflow contains only the **rules**. The customer's name, category and message are never inserted, so Gemini often replies *"Please provide the customer's name, the category…"* (see AI Response column in screenshots 03 and 07, and the AI draft in screenshot 05). Because *Approve and Send* sends this draft as it is, approved inquiries received that text.

**Fix:** open `Generate Reply`, switch the **Prompt** field to **Expression** mode, and use this prompt (rules + data together):

```text
You are a friendly customer service assistant for a business.
Write the final email reply to the customer below. Output only the email text.

Customer name: {{ $('On form submission').item.json.Name }}
Category: {{ $('Classify Inquiry').item.json.text.trim() }}
Customer message: {{ $('On form submission').item.json.Message }}

Rules:
1. Greet the customer by name.
2. If the category is Pricing, thank them and say our team will send exact pricing or a quote shortly.
3. If the category is Services, briefly explain that we will share full service details and invite them to ask anything else.
4. If the category is Support, apologise for the trouble and say our support team will contact them within 24 hours.
5. If the category is General, answer helpfully and politely.
6. Never invent prices, dates or policies.
7. End with: Best regards, Customer Care Team
```

Then press **Execute step** on `Generate Reply` and check that the output is a real, personal reply before running the full workflow again.

### 2. Bounce emails for fictional addresses
Test customers used invented addresses (for example `usman1@…`, `sheroz@…`). Gmail returns **"Address not found"** messages for these (screenshot 04). This is expected in testing. Use **your own second email address** as the customer email when testing.

### 3. Trailing space in the `Name ` column header
In the workflow mapping and in the sheet, the header is `Name ` (with a space at the end). It works because both match exactly, but it is easy to break. It is cleaner to remove the space in the sheet header **and** in the Sheets node mapping.

### 4. Workflow not published
The exported workflow has `active: false` and the form runs on the **test URL**. Publish it for production use.

### 5. `Reviewed At` is empty for some older rows
Some older *Rejected* rows (for example IDs 54, 57, 73) have no `Reviewed At` value. They were most likely processed before this field was added to the `Mark Rejected` node. New runs fill it correctly (for example ID 81 and 82).

### 6. No timeout on the review step
If the reviewer never clicks, the run simply stays in *waiting*. A timeout or reminder can be added (see future improvements).

---

## 12. 🩺 Troubleshooting & Lessons Learned

| Problem | Cause | Solution |
|---------|-------|----------|
| AI reply asks for name / message | Customer data missing in the prompt | Add `{{ }}` expressions to the prompt (Section 11) |
| Workflow seems stuck at `Human Review` | It is waiting for the reviewer (intended) | Click Approve or Reject in the email |
| Sheet row not updated after decision | Inquiry ID did not match | Make sure `Append row` stores `{{ $execution.id }}` and the update nodes match on `Inquiry ID` |
| Update node writes to wrong column | Header mismatch (extra space / spelling) | Make headers identical in sheet and node |
| "Address not found" email appears | Fake customer email | Use a real test address |
| Form URL not responding | Test URL works only while *Execute workflow* is waiting | Execute first, or publish and use production URL |
| Gemini 429 / quota error | Free-tier rate limit | Wait or use a lighter model |

**Lessons learned**
- **Human-in-the-loop** is essential when AI text goes to real customers.
- A **unique ID** (`$execution.id`) written at the start lets later steps update the exact same row.
- A prompt must contain **both rules and data**. Rules alone make the AI ask questions instead of answering.
- Always run **Execute step** on each node and read its output before trusting the whole workflow.
- Test emails should go to addresses you control.

---

## 13. 🔒 Security Notes

- **No API keys or OAuth tokens** are stored in this repository. n8n exports contain only credential *names*, not secrets.
- The exported JSON contains the **reviewer's email address** and the **Google Sheet ID**. These are not passwords, and the sheet itself stays private unless you share it, but remove or replace them if you want to publish a fully anonymous template.
- Never commit Gemini API keys or OAuth client secrets.

---

## 14. 🚀 Possible Future Improvements

- Fix the reply prompt and re-test (Section 11).
- Let the reviewer **edit the draft** before sending (Send and Wait with a form / free-text response).
- Add a **timeout and reminder** to `Human Review` for unanswered drafts.
- Add **Slack / Telegram alerts** for urgent Support inquiries.
- Add sentiment and **priority** columns.
- Send an **automatic acknowledgement email** to the customer immediately after submission.
- Build a **dashboard** (Looker Studio) on the sheet to track categories and approval rates.

---

## 15. 📁 Repository Structure

```
n8n-week3-task/
├── README.md
├── workflow/
│   └── customer-inquiry-automation-week3.json
└── screenshots/
    ├── 01-contact-form-filled.png
    ├── 02-form-submitted.png
    ├── 03-sheet-pending-review.png
    ├── 04-gmail-review-inbox.png
    ├── 05-review-email-approve-reject.png
    ├── 06-review-confirmation.png
    ├── 07-sheet-after-review.png
    └── 08-complete-workflow.png
```

---

## 16. 👤 Author
**Email:** lalmusa42@gmail.com
**Name:** Muhammad Musa
**Role:** Intern, CODIORA HOUSE (PRIVATE) LIMITED
**Task:** Task 26 (Intermediate) – Customer Inquiry Automation, Week 3: Complete Workflow

*CODIORA HOUSE | Our Code Builds Your Vision*
