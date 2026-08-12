
**Version:** 1.0 (Planning Draft)
**Status:** Design / Planning Phase — no build started
**Owner:** [Tejas.G]
**Last updated:** 11 August 2026

---

## 1. Overview

### 1.1 Purpose
This system allows candidates to take a structured, single-choice (MCQ) assessment through a chat-style interface, delivered via a personal link. Each candidate receives a unique URL (no login/password required). Opening the link starts an automated conversation that:

1. Introduces the test
2. Collects the candidate's identifying details
3. Explains the test rules and format
4. Presents questions one at a time as single-select (radio button) choices
5. Lets the candidate submit the completed test via an explicit **Submit** action
6. Scores the test and records the result

### 1.2 Why a chatbot interface instead of a plain form
A chat-style presentation:
- Feels conversational and lower-pressure than a long static form
- Naturally enforces **one question at a time**, reducing candidates skipping ahead or seeing all questions upfront
- Allows a **stateful, resumable session** — closing and reopening the link picks up where the candidate left off
- Is easy to extend later (e.g. AI-generated follow-ups, adaptive difficulty) without changing the delivery mechanism

### 1.3 Key constraint driving the architecture
n8n's built-in **Chat Trigger** node only renders **plain text bubbles**. It does **not** natively render radio-button question options or a Submit button. Because this project requires structured UI elements (single-select options, a submit button), the recommended architecture uses:
- An n8n **Webhook** node (not Chat Trigger) as the backend entry point
- A small **custom-built HTML/JS chat page** as the frontend, which renders different UI elements depending on the type of message returned by n8n

This is a deliberate architectural decision, not a limitation to work around later — it should be treated as the baseline design.

---

## 2. High-Level Architecture

```
┌─────────────────┐        ┌──────────────────────┐        ┌───────────────────┐
│  Candidate list  │───────▶│  Link Generation      │───────▶│  Email to           │
│  (Google Sheet)  │        │  Workflow (n8n)        │        │  candidates         │
└─────────────────┘        └──────────────────────┘        └───────────────────┘
                                                                       │
                                                                       ▼
                                                     https://yourdomain/assessment?token=XYZ
                                                                       │
                                                                       ▼
                                                          ┌────────────────────────┐
                                                          │  Custom Chat Frontend   │
                                                          │  (HTML/JS page)         │
                                                          └────────────────────────┘
                                                                       │  POST (token, message/action)
                                                                       ▼
                                                          ┌────────────────────────┐
                                                          │  n8n Webhook Node        │
                                                          │  (Assessment Workflow)   │
                                                          └────────────────────────┘
                                                                       │
                                     ┌─────────────────────────────────┼──────────────────────────────┐
                                     ▼                                 ▼                                ▼
                          ┌──────────────────┐            ┌─────────────────────┐          ┌─────────────────────┐
                          │ Candidate Sheet    │            │ Questions/Answer Key │          │ Responses Sheet      │
                          │ (session, stage,   │            │ Sheet                │          │ (per-question log,   │
                          │ info, status, score)│           │                      │          │ optional)            │
                          └──────────────────┘            └─────────────────────┘          └─────────────────────┘
```

### 2.1 Two separate workflows
Following the same pattern as your HR chatbot project, this should be split into **two separate n8n workflows** to avoid the known n8n bug where multiple active triggers in one workflow can break webhook registration:

| Workflow | Trigger | Responsibility |
|---|---|---|
| **1. Link Generation Workflow** | Manual trigger, or triggered on new row added to Candidates sheet | Generates a unique token per candidate, writes it to the sheet, builds the personal link, emails it |
| **2. Assessment Chat Workflow** | Webhook (POST) | Handles the entire conversational flow: intro → info collection → format explanation → questions → submit → scoring |

---

## 3. Data Model

### 3.1 Candidates Sheet
This is the master record — one row per candidate, keyed by their unique token.

| Column | Type | Description |
|---|---|---|
| `Token` | string (UUID) | Unique, unguessable session identifier. Used as the session key throughout. |
| `Name` | string | Collected during the chat, not pre-filled (per your stated flow) |
| `Email` | string | Collected during the chat |
| `CandidateID` | string | Collected during the chat (e.g. employee ID, application ID — whatever "ID" refers to in your process) |
| `Stage` | enum | Current position in the conversation state machine (see Section 5) |
| `CurrentQuestionIndex` | integer | Which question number the candidate is on |
| `Answers` | JSON string or one column per question | Candidate's selected options |
| `Score` | number | Computed after submission |
| `Status` | enum | `Not Started` / `In Progress` / `Completed` |
| `LinkSentAt` | datetime | When the invite email was sent |
| `StartedAt` | datetime | When they first opened the link / sent their first message |
| `SubmittedAt` | datetime | When they clicked Submit |

**Design note:** whether `Answers` is a single JSON-blob column or one column per question is a trade-off:
- **Single JSON column** — simpler to add/remove questions later, but harder to read/audit directly in the sheet UI.
- **One column per question** — easier to read and manually verify in Sheets, but requires the sheet structure to change if the question set changes.

Given the HR project's existing pattern of readable, HR-reviewable sheets, **one column per question** is likely the better fit here, mirroring your existing per-role candidate sheets.

### 3.2 Questions & Answer Key Sheet
A separate sheet, independent of any single candidate, defining the test itself.

| Column | Description |
|---|---|
| `QuestionID` | e.g. `Q1`, `Q2`... — stable identifier |
| `QuestionText` | The question shown to the candidate |
| `OptionA` / `OptionB` / `OptionC` / `OptionD` | The four (or however many) choices |
| `CorrectOption` | The correct option letter — **never sent to the frontend** |
| `Order` | Sequence number, so questions are always presented in a fixed, predictable order |

**Security principle:** the correct answer must **never** appear in any payload sent to the frontend. Scoring is always computed server-side (in the n8n workflow), by comparing the candidate's stored selection against this sheet — never trust a score computed or sent by the client.

### 3.3 Responses Sheet (optional but recommended)
A secondary, append-only audit log — one row per (candidate, question) pair.

| Column | Description |
|---|---|
| `Token` | Links back to the candidate |
| `QuestionID` | Which question |
| `SelectedOption` | What they chose |
| `IsCorrect` | Boolean, computed at answer time or at scoring time |
| `Timestamp` | When they answered |

This gives you a durable, granular record independent of the summary row in the Candidates sheet — useful for auditing disputes, analyzing which questions are commonly missed, and debugging.

---

## 4. Conversation Flow (Detailed, Stage by Stage)

This is the exact sequence you described, expanded with the specific system behavior at each step.

### Stage 0 — Link Open / Self-Trigger
- Candidate opens their unique link.
- The frontend page loads, extracts `token` from the URL query string.
- **Immediately, without waiting for candidate input**, the frontend sends an initialization request to the webhook (e.g. `{ token, message: "__init__" }`).
- Backend looks up the token:
  - If **not found** → reject with an error message ("Invalid or expired link") and stop.
  - If found and `Status = Not Started` → this is a fresh session. Proceed to Stage 1.
  - If found and `Status = In Progress` → **resume** at the candidate's stored `Stage` (do not restart from the intro). See Section 4.6.
  - If found and `Status = Completed` → reply "You have already completed this assessment" and stop; no further input accepted.

### Stage 1 — Introduction
- Backend sends a welcome/introduction message: who the assessment is for, roughly what to expect, and reassurance about the process (e.g. "This will take about 15 minutes").
- Sets `Stage = collecting_info`, `Status = In Progress`, `StartedAt = now()`.
- Immediately follows with a prompt asking for the candidate's **name**.

### Stage 2 — Candidate Credential Collection
- Candidate replies with their name → stored, backend asks for **email**.
- Candidate replies with email → stored, backend asks for **ID**.
- Candidate replies with ID → all three stored, backend writes them to the Candidates sheet row (matched by token).
- **Design decision needed:** collect one field at a time (as above — safer, avoids parsing ambiguity) vs. all three in a single message (faster, but requires reliable text parsing/regex and is more error-prone). One-at-a-time is recommended for reliability.
- **Validation consideration:** basic email format validation should be applied before accepting it (e.g. simple regex check) so malformed emails don't get recorded. If invalid, re-prompt rather than silently storing bad data.
- Once complete, transitions to Stage 3.

### Stage 3 — Format Explanation
- Backend sends a single, clear message covering:
  - **Total number of questions** (pulled dynamically from the count of rows in the Questions sheet, not hardcoded — so adding/removing questions doesn't require editing this message)
  - **No negative marking** — explicitly stated, so candidates know guessing carries no penalty
  - **Single-selection format** — candidates select exactly one option per question, presented as radio buttons
  - Optionally: whether there's a time limit, whether they can go back to change an earlier answer (recommend: **no**, to keep scoring unambiguous and the state machine simple), and what happens after the last question (a Submit step)
- Sets `Stage = q1`.
- Immediately sends the first question.

### Stage 4 — Question Presentation (repeats for each question)
- Backend sends the current question's text plus its options, tagged so the frontend renders them as radio buttons rather than a plain text bubble (see Section 6.2 for the payload format).
- Candidate selects one option and confirms (e.g. taps the option, then a small "Next" action — or selecting immediately advances, depending on UX preference).
- Backend receives the selection:
  - Validates it's one of the valid options for that question (reject/ignore anything else — defends against a malformed or tampered request)
  - Writes it to the candidate's row (and optionally the Responses sheet) for that `QuestionID`
  - Increments `CurrentQuestionIndex`
  - If more questions remain → send the next question, stay in the `qN` pattern
  - If this was the **last** question → do **not** send another question. Instead, send a "you've completed all questions" message plus a **Submit** action, and set `Stage = awaiting_submit`

### Stage 5 — Submit
- The frontend renders a **Submit** button (not a text input) once `Stage = awaiting_submit`.
- Any stray text input at this stage should be ignored or gently redirected ("Please click Submit to finish").
- Candidate clicks Submit → frontend sends `{ token, action: "submit" }`.
- Backend:
  1. Locks the session against any further answer changes.
  2. Runs scoring (Section 5).
  3. Writes `Score`, `Status = Completed`, `SubmittedAt = now()` to the Candidates sheet.
  4. Sends a final confirmation message ("Your assessment has been submitted. Thank you!").
  5. Sets `Stage = submitted`.

### Stage 6 — Post-Submission
- Any further requests with this token should be met with "This assessment has already been submitted" and no state changes should occur — this prevents resubmission or answer tampering after the fact.

### 4.6 Resume Behavior (Mid-Test Reopen)
If a candidate closes the tab or loses connection partway through:
- On reopening the link, Stage 0 logic detects `Status = In Progress` and looks up their stored `Stage`.
- The backend should **not** replay the entire conversation history, but instead send a short "Welcome back — continuing from where you left off" message, followed by whatever the current stage requires (e.g. the next unanswered question).
- This requires no additional data beyond what's already in the Candidates sheet — `Stage` and `CurrentQuestionIndex` are sufficient to reconstruct where to resume.

---

## 5. Scoring Logic

- Triggered only on the Submit action, never earlier.
- For each question the candidate answered, compare their stored `SelectedOption` against `CorrectOption` from the Questions & Answer Key sheet.
- **No negative marking**, as stated in the format explanation — so scoring is a simple count:
  - `Score = (Number of Correct Answers / Total Questions) × 100` (percentage), or a raw correct-count, depending on how you want it reported.
- Since there is no negative marking, unanswered questions (if that's ever possible) simply don't contribute to the score rather than subtracting from it — but note the current design doesn't allow skipping, since Stage 4 requires an answer to advance. This should be a deliberate decision: **is skipping allowed or not?** (Open decision — see Section 8.)
- Scoring must happen **server-side, inside the n8n workflow**, using a Code node or equivalent — never computed on the frontend and sent in, since that would be trivially tamperable by an inspecting candidate.

---

## 6. Technical Implementation Details

### 6.1 n8n Nodes Required (Assessment Chat Workflow)

| Node | Purpose |
|---|---|
| **Webhook** (POST) | Entry point for every candidate interaction |
| **Google Sheets — Lookup** | Find candidate row by `Token` |
| **IF / Switch** | Branch on `Stage` (and on `Status` for the completed/invalid guards) |
| **Code node** | Parse incoming answers, validate option selections, build the next question payload, track index |
| **Google Sheets — Update** | Write name/email/ID, stage, answers, status, timestamps |
| **Code node (Scoring)** | Compare answers to the answer key, compute final score |
| **Respond to Webhook** | Return the typed JSON response to the frontend |

### 6.2 Webhook Request/Response Contract

**Incoming request (frontend → n8n):**
```json
{
  "token": "a1b2c3d4-...",
  "message": "free text reply, or an option letter",
  "action": "submit"   // only present on the final Submit click
}
```

**Outgoing response (n8n → frontend), typed by `type` so the frontend knows how to render it:**
```json
// Plain text bubble (intro, format explanation, confirmations)
{ "type": "text", "content": "Welcome to the assessment! Let's start with your name." }

// A question with single-select options
{
  "type": "question",
  "questionId": "Q3",
  "content": "What does REST stand for?",
  "options": [
    { "key": "A", "label": "Representational State Transfer" },
    { "key": "B", "label": "Remote Execution Service Transfer" },
    { "key": "C", "label": "Reliable State Transport" },
    { "key": "D", "label": "Regulated State Transfer" }
  ]
}

// End of questions, prompting the Submit button
{ "type": "submit_prompt", "content": "You've answered all questions. Click Submit when ready." }

// Terminal confirmation after submission
{ "type": "done", "content": "Your assessment has been submitted. Thank you!" }

// Error / guard states
{ "type": "error", "content": "This assessment has already been completed." }
```

### 6.3 Frontend Requirements (Custom Chat Page)
A single lightweight HTML/JS page needs to:
1. Read `token` from the URL query string on load.
2. Immediately send the `__init__` request (this is what makes the bot "self-trigger" with the intro).
3. Render responses differently based on `type`:
   - `text` → a chat bubble
   - `question` → the question text plus a set of radio-button options and a way to confirm the selection
   - `submit_prompt` → a visible **Submit** button instead of a text input
   - `done` / `error` → a terminal message, with the input area disabled/hidden afterward
4. Maintain no sensitive state itself beyond the token — all real state lives server-side in the Candidates sheet, so a page refresh is always safe (it just re-fetches via `__init__` and resumes).

---

## 7. Security & Integrity Considerations

| Concern | Mitigation |
|---|---|
| Guessable/enumerable links | Use long, random UUIDs (not sequential IDs) as tokens |
| Score tampering | Compute and store score entirely server-side; never accept a score value from the frontend |
| Answer key exposure | Never include `CorrectOption` in any payload sent to the frontend |
| Resubmission / replay | Once `Status = Completed`, reject all further state-changing requests for that token |
| Link sharing (candidate forwards their link to someone else) | Out of scope for basic version; if needed later, could bind the session to first-IP-seen or add a short expiry window |
| Data validation | Validate email format and option selections server-side before writing to the sheet |
| Link expiry | Not in the base design — worth adding a `LinkSentAt` + N-day expiry check if the assessment shouldn't be open indefinitely |

---

## 8. Open Decisions (To Resolve Before Build)

These were identified during planning and should be confirmed before implementation begins:

1. **Credential collection style** — one field at a time vs. all three (name/email/ID) in one message.
2. **Can candidates skip a question?** — current design assumes no; if skipping should be allowed, the state machine and scoring logic both need adjustment.
3. **Can candidates go back and change a previous answer?** — current design assumes no (forward-only), to keep the flow and scoring simple.
4. **Answers storage shape** — one sheet column per question vs. a single JSON blob column.
5. **Time limit** — is there an overall time limit for the assessment? Not currently in scope, but affects the format-explanation message and would need a timestamp-based enforcement check.
6. **Link expiry** — should links expire after N days or after first use is completed?
7. **Number/type of options per question** — assumed 4 options (A–D) in this document; confirm if it varies per question.
8. **What "ID" refers to** — candidate ID, application ID, employee ID, or something else — affects labeling in the chat prompt and the sheet column.

---

## 9. Relationship to the Existing HR Chatbot Project

This Assessment Chatbot is architecturally distinct from the existing conversational HR Screening Bot (which uses free-form AI-driven interview questions and an AI Agent with dynamic JD-based question generation). Key differences:

| | HR Screening Bot | Assessment Chatbot |
|---|---|---|
| Question style | Open-ended, AI-generated, conversational | Fixed MCQ, single-select |
| Trigger | n8n Chat Trigger (hosted chat page) | Custom Webhook + custom frontend |
| AI involvement | Heavy — AI Agent drives the whole conversation and scores subjectively | Minimal/none — deterministic state machine, objective scoring |
| Scoring | LLM-based judgment (technical/communication scores, recommendation) | Simple correct/total calculation, no LLM needed |

Both could eventually share the same Candidates data source or be run as separate, purpose-specific workflows depending on which stage of hiring they serve (e.g. Assessment first, then Screening Bot for shortlisted candidates) — but this is a future integration decision, not part of the current design.

---

## 10. Suggested Build Order

1. **Data layer** — set up the Candidates sheet and Questions/Answer Key sheet with sample data.
2. **Webhook + stage machine skeleton** — get the Webhook node responding with the correct `type` for each stage, using hardcoded test data.
3. **Google Sheets integration** — wire up real lookups/writes for candidate info and answers.
4. **Scoring logic** — implement and test the Code node against known answer combinations.
5. **Frontend chat page** — build the HTML/JS page, test end-to-end with a real token.
6. **Link generation workflow** — build the separate workflow to create tokens and send emails.
7. **Guards and edge cases** — invalid token, already-completed, resume-mid-test, malformed input.
8. **Polish** — styling, loading states, mobile responsiveness of the frontend page.

---

*End of document.*
