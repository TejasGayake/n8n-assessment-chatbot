
[[Version 2]]
**Version:** 2.0 (Finalized Design — Ready for Build)  
**Status:** Design Finalized / Implementation Phase Pending  
**Owner:** [Tejas.G]  
**Last Updated:** 11 August 2026

---

## 1. Overview

### 1.1 Purpose
This system enables candidates to take a structured, single‑choice (MCQ) assessment via a chat‑style web interface, accessed through a unique personal link (no login required). The system handles:

1. A conversational introduction to the test.
2. Collection of the candidate’s **Name** and **Email** (one field at a time).
3. Presentation of questions **one at a time** with a **15‑second timer** per question.
4. Automatic progression to the next question when time expires (even if unanswered).
5. Explicit **Skip** functionality, allowing candidates to voluntarily pass a question.
6. A final **Submit** action to complete and score the test.
7. **Server‑side scoring** with results stored securely.

### 1.2 Why a Chatbot Interface?
- **One‑question‑at‑a‑time** reduces cognitive overload and prevents candidates from seeing all questions upfront.
- The **conversational metaphor** lowers test anxiety compared to a plain static form.
- **Stateful sessions** allow candidates to close and reopen the link to resume exactly where they left off.
- The architecture is easily extensible later (adaptive questioning, AI follow‑ups) without altering the core delivery mechanism.

### 1.3 Architecture Constraint
n8n’s built‑in **Chat Trigger** only renders plain text bubbles and cannot display radio buttons or a Submit button.  
Therefore, this project uses:

- An n8n **Webhook** node as the backend.
- A **custom‑built HTML/JS chat page** as the frontend, which renders different UI elements (text, radio buttons, countdown timer, Skip button, Submit button) based on the message `type` returned by n8n.

This is a deliberate architectural choice, not a workaround.

---

## 2. High‑Level Architecture

```
┌─────────────────┐        ┌──────────────────────┐        ┌───────────────────┐
│  Candidate list  │───────▶│  Link Generation      │───────▶│  Email via n8n     │
│  (Google Sheet)  │        │  Workflow (n8n)        │        │  SMTP Node         │
└─────────────────┘        └──────────────────────┘        └───────────────────┘
                                                                       │
                                                                       ▼
                                                     https://[your-domain]/assessment?token=XYZ
                                                                       │
                                                                       ▼
                                                          ┌────────────────────────┐
                                                          │  Custom Chat Frontend   │
                                                          │  (HTML/JS page)         │
                                                          └────────────────────────┘
                                                                       │
                                                                       │ POST (token, answer/action)
                                                                       ▼
                                                          ┌────────────────────────┐
                                                          │  n8n Webhook Node        │
                                                          │  (Assessment Workflow)   │
                                                          └────────────────────────┘
                                                                       │
                        ┌──────────────────────────────────────────────┼────────────────────────────┐
                        ▼                                              ▼                             ▼
          ┌────────────────────────┐                    ┌────────────────────────┐    ┌────────────────────────┐
          │  Candidates Sheet       │                    │  Responses Sheet        │    │  Questions Sheet        │
          │  (master session data)  │                    │  (per‑question audit)   │    │  (question bank + key)  │
          └────────────────────────┘                    └────────────────────────┘    └────────────────────────┘
```

### 2.1 Two Separate Workflows
To avoid the known n8n bug where multiple triggers in one workflow break webhook registration, we split the system into two independent workflows:

| Workflow | Trigger | Responsibility |
|---|---|---|
| **1. Link Generation Workflow** | Manual or on new row added to Candidates sheet | Generates a unique UUID token, writes it to the Candidates sheet, builds the personal link, and emails it to the candidate via n8n’s built‑in SMTP node. |
| **2. Assessment Chat Workflow** | Webhook (POST) | Handles the entire conversational flow: intro → name → email → timed questions → skip handling → submit → scoring. |

---

## 3. Data Model

All data lives in a single Google Spreadsheet, containing **three tabs**.

### 3.1 Tab 1: `Candidates` (Master Session Record)
One row per candidate, keyed by their unique `Token`.

| Column | Type | Description |
|---|---|---|
| `Token` | string (UUID) | Unique, unguessable session identifier. |
| `Name` | string | Candidate’s full name (collected during chat). |
| `Email` | string | Candidate’s email address (collected during chat, basic format validation applied). |
| `Stage` | enum | Current conversation state: `intro`, `name`, `email`, `q1`...`qN`, `awaiting_submit`, `done`. |
| `CurrentQuestionIndex` | integer | 0‑based index of the next question to present. |
| `Status` | enum | `Not Started` / `In Progress` / `Completed`. |
| `Score` | number | Final percentage score (0–100), computed server‑side on submission. |
| `StartedAt` | datetime | Timestamp of first interaction. |
| `SubmittedAt` | datetime | Timestamp of final Submit action. |
| `LinkSentAt` | datetime | Timestamp when the invite email was sent. |

### 3.2 Tab 2: `Responses` (Audit Log — Append‑Only)
One row per `(Token, QuestionID)` pair. This provides a granular, tamper‑evident record of every answer.

| Column | Type | Description |
|---|---|---|
| `Token` | string | References the candidate (links to `Candidates` sheet). |
| `QuestionID` | string | e.g., `Q1`, `Q2` (references `Questions` sheet). |
| `SelectedOption` | string or `NULL` | `A` / `B` / `C` / `D` if answered; `NULL` if skipped or timed out. |
| `IsCorrect` | boolean | Computed at scoring time by comparing `SelectedOption` to the answer key. |
| `Timestamp` | datetime | Exact moment the answer was recorded (or timer expired). |

### 3.3 Tab 3: `Questions` (Question Bank + Answer Key)
Defines the test content. This sheet is **never modified** during a candidate’s session.

| Column | Description |
|---|---|
| `QuestionID` | Stable identifier, e.g., `Q1`, `Q2`. |
| `Order` | Sequence number (1..N). Used to present questions in a fixed order. |
| `QuestionText` | The question text displayed to the candidate. |
| `OptionA` | Choice A. |
| `OptionB` | Choice B. |
| `OptionC` | Choice C. |
| `OptionD` | Choice D. |
| `CorrectOption` | The correct answer (e.g., `A`). **Never sent to the frontend**; used only for server‑side scoring. |

---

## 4. Conversation Flow (Stage by Stage)

This section details the exact behaviour of the system at each step, **including the new 15‑second timer and skip logic**.

### Stage 0 — Link Open / Initialisation
- Candidate opens their unique link (e.g., `https://[domain]/assessment?token=XYZ`).
- The frontend loads, extracts `token` from the URL, and immediately sends an init request:
  ```json
  { "token": "XYZ", "action": "init" }
  ```
- Backend looks up the token in the `Candidates` sheet:
  - If **not found** → respond with `{ "type": "error", "content": "Invalid or expired link." }` and halt.
  - If **Status = `Completed`** → respond with `{ "type": "done", "content": "You have already completed this assessment." }` and disable further input.
  - If **Status = `In Progress`** → resume from the stored `Stage` and `CurrentQuestionIndex` (see Section 4.6).
  - If **Status = `Not Started`** → proceed to Stage 1.

### Stage 1 — Introduction
- Backend sends a welcome message (type: `text`):  
  *“Welcome to the MCQ assessment. You will have 15 seconds per question. Skipping is allowed. There is no negative marking. Let’s begin by collecting your details.”*
- Sets `Stage = name`, `Status = In Progress`, `StartedAt = now()`.
- Immediately asks for the candidate’s **Name** (type: `text` prompt).

### Stage 2 — Credential Collection (Name → Email)
- Candidate replies with their **Name** → stored in the `Candidates` sheet.
- Backend sets `Stage = email` and asks: *“Thanks! Now please enter your email address.”*
- Candidate replies with their **Email** → basic format validation (regex: `/\S+@\S+\.\S+/`).
  - If invalid → respond with error and re‑prompt (stay in `email` stage).
  - If valid → store `Email`, set `Stage = q0` (first question), `CurrentQuestionIndex = 0`.
- After email is saved, the backend sends a **format explanation** (type: `text`):  
  *“Thank you! You will now answer X multiple‑choice questions. You have 15 seconds per question. No negative marking for wrong or skipped answers. Click ‘Start’ to begin.”*  
  (The total number of questions `X` is fetched dynamically from the `Questions` sheet.)

### Stage 3 — Question Presentation (Repeats for Each Question)
- After the format explanation, the frontend automatically sends another `init` request to fetch the first question.
- The backend responds with a **question payload** (type: `question`):
  ```json
  {
    "type": "question",
    "questionId": "Q1",
    "content": "What is the capital of France?",
    "options": [
      { "key": "A", "label": "London" },
      { "key": "B", "label": "Paris" },
      { "key": "C", "label": "Berlin" },
      { "key": "D", "label": "Madrid" }
    ]
  }
  ```
- The frontend renders:
  - The question text
  - Four radio buttons (one for each option)
  - A **Skip** button
  - A **15‑second countdown timer**
- **Timer behaviour:**
  - The timer starts as soon as the question is displayed.
  - If the candidate selects an option and clicks **Next** (or the Send button repurposed as Next), the selection is sent to the backend.
  - If the candidate clicks **Skip**, a `null` (or `skip`) answer is sent immediately.
  - If the timer reaches 0, the frontend automatically sends whatever is selected (or `null` if nothing was selected) — the question is considered **unanswered**.
- The backend receives the answer (option letter or `null`), validates it, and:
  - Appends a row to the `Responses` sheet with `Token`, `QuestionID`, `SelectedOption` (or `NULL`), and `Timestamp`.
  - Increments `CurrentQuestionIndex` by 1.
  - If this was not the last question → responds with the **next question** payload (type: `question`).
  - If this was the **last question** → responds with a `submit_prompt` (type: `submit_prompt`) containing:  
    *“You have completed all questions. Click Submit to finish the assessment.”*  
    and sets `Stage = awaiting_submit`.

### Stage 4 — Final Submit
- The frontend hides the text input and shows a prominent **Submit** button.
- Any text input or stray messages are ignored (the frontend only allows clicking Submit).
- Candidate clicks Submit → frontend sends:
  ```json
  { "token": "XYZ", "action": "submit" }
  ```
- Backend triggers the **scoring logic** (see Section 5):
  - Fetches all responses for this token from the `Responses` sheet.
  - Compares each `SelectedOption` with the `CorrectOption` from the `Questions` sheet.
  - Updates the `IsCorrect` flag for each response row.
  - Computes `Score = (Number of Correct Answers / Total Questions) × 100`.
  - Updates the `Candidates` row: sets `Score`, `Status = Completed`, `SubmittedAt = now()`, `Stage = done`.
- Backend responds with a final confirmation (type: `done`):  
  *“Your assessment has been submitted. Thank you!”*
- Frontend disables all input and shows the final message.

### Stage 5 — Post‑Submission
- Any subsequent request with the same token receives `{ "type": "error", "content": "This assessment has already been submitted." }` and no state changes occur.

### 4.6 Resume Behaviour (Mid‑Test Reopen)
- If a candidate closes the tab and reopens the link while `Status = In Progress`:
  - The `init` request triggers a resume.
  - The backend checks the stored `Stage` and `CurrentQuestionIndex`.
  - It does **not** replay the entire history; it simply sends:
    - A short “Welcome back” message (type: `text`), then
    - If the stage is a question (`qX`), it sends that question again (including the timer).
    - If the stage is `awaiting_submit`, it sends the Submit prompt.
- No additional data is needed beyond what’s already in the `Candidates` sheet.

---

## 5. Scoring Logic

- Triggered **only** on the `action = "submit"` request.
- No negative marking — score is a simple percentage of correct answers.
- Steps:
  1. Retrieve all rows from `Responses` for this `Token`.
  2. Retrieve the entire `Questions` sheet (to get `CorrectOption` for each `QuestionID`).
  3. For each response, compare `SelectedOption` with the corresponding `CorrectOption`; set `IsCorrect` to `TRUE` or `FALSE`.
  4. Update the `Responses` sheet with the `IsCorrect` values (using a batch update or individual updates).
  5. Count the number of `TRUE` rows.
  6. `Score = (correctCount / totalQuestions) * 100` (rounded to 2 decimal places).
  7. Write the `Score` to the `Candidates` row, set `Status = Completed`, `SubmittedAt = now()`.
- **Important:** All scoring happens **server‑side** in an n8n Code node — the frontend never sees the answer key or the score until it is finalised.

---

## 6. Technical Implementation Details

### 6.1 n8n Nodes Required (Assessment Chat Workflow)

| Node | Purpose |
|---|---|
| **Webhook** (POST) | Entry point for every candidate interaction. |
| **Google Sheets — Get Many** | Look up candidate row by `Token` from `Candidates` sheet. |
| **Google Sheets — Get Many** | Read all questions from `Questions` sheet (sorted by `Order`). |
| **IF / Switch** | Branch on `Stage` (and handle `init`, `submit`, etc.). |
| **Code node (Main Logic)** | Parse incoming answers, validate, determine next stage, build response payload. |
| **Google Sheets — Update** | Update candidate row (name, email, stage, index, status, score, timestamps). |
| **Google Sheets — Append** | Append response to `Responses` sheet. |
| **Google Sheets — Update (Batch)** | Update `IsCorrect` for all responses during scoring. |
| **Respond to Webhook** | Return the typed JSON response to the frontend. |

### 6.2 Webhook Request/Response Contract

**Incoming request (frontend → n8n):**
```json
{
  "token": "a1b2c3d4-...",
  "action": "init",          // on first load / resume
  "message": "John Doe",     // for name/email input, or option letter ("A", "B", "C", "D", or "skip")
  "action": "submit"         // only present on the final Submit click
}
```

**Outgoing response (n8n → frontend), typed by `type`:**

| Type | Purpose | Payload Example |
|------|---------|-----------------|
| `text` | Plain text bubble (intro, prompts, explanations) | `{ "type": "text", "content": "What is your name?" }` |
| `question` | Render a question with radio buttons and timer | `{ "type": "question", "questionId": "Q1", "content": "...", "options": [ { "key": "A", "label": "..." }, ... ] }` |
| `submit_prompt` | Show the Submit button (no text input) | `{ "type": "submit_prompt", "content": "You've answered all questions. Click Submit." }` |
| `done` | Final confirmation, disable input | `{ "type": "done", "content": "Submitted. Thank you!" }` |
| `error` | Error message, stop further interaction | `{ "type": "error", "content": "Invalid token." }` |

### 6.3 Frontend Requirements (Custom Chat Page)

The single HTML/JS page must:

1. Read `token` from the URL query string (`?token=XYZ`).
2. On load, send an `action: "init"` request to the webhook.
3. Render responses differently based on `type`:
   - `text` → a plain chat bubble; after a short delay, auto‑send another `init` (to fetch next step) or show a "Continue" button (to avoid loops, we’ll auto‑send after 1.5s).
   - `question` → display the question text, four radio buttons, a **Skip** button, and a **countdown timer** (15 seconds). The "Send" button becomes "Next". When the user selects an option and clicks Next, or clicks Skip, or the timer expires, the selection is sent to the backend.
   - `submit_prompt` → show a **Submit** button (hide text input and Skip).
   - `done` / `error` → show the message and disable all input.
4. Maintain no sensitive state itself beyond the token — all state lives server‑side.

**Timer implementation details:**
- Start countdown from 15 seconds when a `question` is received.
- Update the display every second.
- If the timer hits 0, automatically send the current selection (or `null` if none) and clear the timer.
- The "Skip" button also sends `null` and clears the timer.

**User flow for a question:**
- Candidate sees the question and timer.
- Selects an option (radio button).
- Either clicks **Next** (which submits the selected option) or **Skip** (submits null) or waits for the timer to expire.
- Once submitted, the question locks and the next question (or Submit prompt) appears.

### 6.4 Link Generation Workflow

This is a separate n8n workflow:

- **Trigger:** Manual (or Google Sheets “New Row” trigger).
- **Nodes:**
  1. **Manual Trigger** (or Webhook).
  2. **Google Sheets — Get Many** (or just use the input data if a new row is added).
  3. **Code node** — generate a UUID for each row that lacks a `Token` (or use n8n’s built‑in UUID node).
  4. **Google Sheets — Update** — write the generated `Token` and set `LinkSentAt = now()`.
  5. **SMTP Email** — send an email to the candidate’s address with the personalised link:
     - `https://[your-domain]/assessment?token={{Token}}`
     - Email body: *“You have been invited to take an MCQ assessment. Click the link below to begin: [link]”*
- The `[your-domain]` placeholder will be replaced with the actual domain where the frontend page is hosted (to be decided later).

---

## 7. Security & Integrity Considerations

| Concern | Mitigation |
|---|---|
| Guessable/enumerable links | Use long, random UUIDs (v4) as tokens. |
| Score tampering | Compute and store score entirely server‑side; never accept a score from the frontend. |
| Answer key exposure | Never include `CorrectOption` in any payload sent to the frontend. |
| Resubmission / replay | Once `Status = Completed`, reject all further state‑changing requests for that token. |
| Link sharing (candidate forwards link) | Out of scope for v1; could be mitigated by IP‑binding or short expiry later. |
| Data validation | Validate email format and option selections server‑side before writing to the sheet. |
| Timer / client‑side tampering | The timer is a UX aid; the backend does not enforce the 15‑second limit (candidates could theoretically delay sending). If strict timing is required, we would add a server‑side timestamp check — not in v1. |

---

## 8. Open Decisions (Already Resolved, for Reference)

| # | Decision | Resolution |
|---|----------|------------|
| 1 | Credential collection style | One field at a time: Name → Email. |
| 2 | Can candidates skip a question? | **Yes** – Skip button is available. |
| 3 | Can candidates go back to change a previous answer? | **No** – forward‑only. |
| 4 | Answers storage shape | Separate `Responses` sheet (append‑only log). |
| 5 | Time limit per question | **15 seconds** per question; auto‑advance on timeout. |
| 6 | Link expiry | Not in v1 – will be added later if needed. |
| 7 | Options per question | Always 4 options (A–D). |
| 8 | What “ID” refers to | Removed – only Name and Email are collected. |
| 9 | Frontend hosting | To be determined in a later phase. |
| 10 | Email sending | n8n’s built‑in SMTP node. |

---

## 9. Relationship to the Existing HR Chatbot Project

This Assessment Chatbot is architecturally distinct from the existing conversational HR Screening Bot:

| Aspect | HR Screening Bot | Assessment Chatbot |
|---|---|---|
| Question style | Open‑ended, AI‑generated | Fixed MCQ, single‑select |
| Trigger | n8n Chat Trigger | Custom Webhook + custom frontend |
| AI involvement | Heavy (AI Agent) | None (deterministic state machine) |
| Scoring | LLM‑based judgment | Simple correct/total calculation |

Both could eventually share the same Candidates data source or serve different hiring stages, but they remain independent workflows for now.

---

## 10. Suggested Build Order

1. **Set up Google Sheets** – create the three tabs with sample data.
2. **Build the Assessment Chat Workflow (skeleton)** – Webhook + state machine with hardcoded test responses.
3. **Integrate Google Sheets** – read/write candidate data, questions, and responses.
4. **Implement scoring logic** – Code node to compute score and update sheets.
5. **Build the frontend chat page** – HTML/JS with timer, radio buttons, Skip/Submit.
6. **Build the Link Generation Workflow** – manual trigger → UUID → email via SMTP.
7. **Test end‑to‑end** – with a real token, simulate a full assessment.
8. **Edge cases** – invalid token, already completed, resume mid‑test, malformed input.
9. **Polish** – styling, responsiveness, loading states.

---

*End of document*