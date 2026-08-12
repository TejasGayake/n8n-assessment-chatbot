
**Version:** 3.0 (Multi‑Test Production Ready)  
**Status:** Completed / Ready for Deployment  
**Owner:** [Tejas.G]  
**Last Updated:** 11 August 2026

---

## 1. Overview

This system delivers **domain‑specific multiple‑choice assessments** through a chat‑style interface. Each candidate receives a unique link. The test is fully automated:

- Collects name and email.
- Presents one question at a time with a **15‑second timer**.
- Allows **skipping** questions.
- Auto‑advances on timeout.
- Computes a **percentage score** server‑side.
- Supports **three independent test banks** (MTBD, NVH, Crash) in a single spreadsheet.
- The frontend renders radio buttons, countdown timer, and a Submit button via a custom HTML/JS page.

---

## 2. Architecture

```
┌─────────────────────┐        ┌─────────────────────┐        ┌─────────────────┐
│  Google Sheets       │───────▶│  Link Generation     │───────▶│  Email (SMTP)    │
│  (Candidates,        │        │  Workflow (n8n)      │        │                  │
│   Questions,         │        └─────────────────────┘        └─────────────────┘
│   Responses)         │                                                      │
└─────────────────────┘                                                      │
         ▲                                                                    │
         │                                                                    ▼
         │                                                      https://[domain]/assessment?token=XYZ&test=MTBD
         │                                                                    │
         │                                                                    ▼
         │                                                      ┌─────────────────────────┐
         │                                                      │  Custom Chat Frontend     │
         │                                                      │  (HTML/JS)               │
         │                                                      └─────────────────────────┘
         │                                                                    │
         │                                                                    │ POST (token, answer, action)
         │                                                                    ▼
         │                                                      ┌─────────────────────────┐
         └─────────────────────────────────────────────────────▶│  n8n Webhook (POST)      │
                                                                │  Assessment Workflow     │
                                                                └─────────────────────────┘
                                                                            │
                              ┌─────────────────────────────────────────────┼─────────────────────────────┐
                              ▼                                             ▼                             ▼
                    ┌─────────────────────┐                   ┌─────────────────────┐   ┌─────────────────────┐
                    │  Candidates Sheet    │                   │  Responses Sheet    │   │  Question Bank      │
                    │  (session, stage,    │                   │  (per‑question log) │   │  (MTBD / NVH /      │
                    │   score, TestType)   │                   │                     │   │   CRASH)            │
                    └─────────────────────┘                   └─────────────────────┘   └─────────────────────┘
```

### 2.1 Two Separate Workflows
- **Link Generation Workflow** – manual trigger; creates tokens, writes to Candidates sheet, sends email.
- **Assessment Chat Workflow** – webhook‑driven; handles all conversation logic, scoring, and updates.

---

## 3. Data Model (Google Sheets)

All data resides in a single Google Spreadsheet with **six tabs**:

| Tab Name | Purpose |
|----------|---------|
| `Candidates` | Master record per candidate (session data, score, TestType). |
| `Responses` | Append‑only log of each answer (used for scoring). |
| `MTBD` | Question bank for Mechanical Technical Body of Knowledge. |
| `NVH` | Question bank for Noise, Vibration, Harshness. |
| `CRASH` | Question bank for Crashworthiness. |
| `CFD_Survey` | Self‑rating survey (not used in MCQ workflow, kept for reference). |

### 3.1 Candidates Sheet

| Column | Type | Description |
|--------|------|-------------|
| `Token` | string (UUID) | Unique session key. |
| `Name` | string | Candidate name (collected during chat). |
| `Email` | string | Candidate email (validated). |
| `Stage` | enum | `intro`, `name`, `email`, `q0`...`qN`, `awaiting_submit`, `done`. |
| `CurrentQuestionIndex` | integer | 0‑based index of current question. |
| `Status` | enum | `Not Started`, `In Progress`, `Completed`. |
| `Score` | number | Final percentage (0–100). |
| `StartedAt` | datetime | First interaction. |
| `SubmittedAt` | datetime | Final Submit timestamp. |
| `LinkSentAt` | datetime | When invitation was sent. |
| `TestType` | enum | `MTBD`, `NVH`, or `CRASH` – determines which question bank to use. |

### 3.2 Responses Sheet

| Column | Type | Description |
|--------|------|-------------|
| `Token` | string | References candidate. |
| `QuestionID` | string | e.g., `MTBD_1`, `NVH_5`, `CRASH_12`. |
| `SelectedOption` | string or `NULL` | `A`/`B`/`C`/`D` or `NULL` if skipped/ timeout. |
| `IsCorrect` | boolean | Set during scoring. |
| `Timestamp` | datetime | Time of answer. |

### 3.3 Question Bank Sheets (MTBD, NVH, CRASH)

Each sheet has identical columns:

| Column | Description |
|--------|-------------|
| `QuestionID` | Unique ID (e.g., `MTBD_1`, `NVH_5`). |
| `Order` | Question number (1..N). |
| `QuestionText` | The question. |
| `OptionA` | Choice A. |
| `OptionB` | Choice B. |
| `OptionC` | Choice C. |
| `OptionD` | Choice D. |
| `CorrectOption` | The correct answer (A, B, C, or D). **Must be filled in before use.** |

---

## 4. Conversation Flow

### Stage 0 – Link Open / Init
- Candidate opens `https://[domain]/assessment?token=XYZ&test=MTBD`.
- Frontend extracts `token` and `test`, sends `{ token, action: "init" }` to the webhook.
- Backend fetches candidate by `Token`; if not found → error.
- If `Status = Not Started` → set `Stage = intro`, `Status = In Progress`, `StartedAt = now()`.
- If `Status = In Progress` → resume from stored `Stage` and `CurrentQuestionIndex`.
- If `Status = Completed` → show "already submitted".

### Stage 1 – Collect Name
- Bot asks: *"Welcome to the [TestType] assessment. What is your name?"*
- Candidate replies → stored, `Stage = email`.

### Stage 2 – Collect Email
- Bot asks for email address.
- Basic validation (regex) – if invalid, re‑prompt.
- On valid email → stored, `Stage = q0`, `CurrentQuestionIndex = 0`.
- Bot sends format explanation with total question count (dynamically fetched).

### Stage 3 – Question Loop (q0 → qN)
- For each question, the bot sends a `type: "question"` payload.
- Frontend renders:
  - Question text
  - 4 radio buttons
  - 15‑second countdown timer
  - **Skip** button
- Candidate selects option and clicks **Next**, or clicks **Skip**, or timer expires.
- Selection (or `NULL`) is sent to the backend.
- Backend appends a row to `Responses` sheet.
- If more questions remain → send the next question.
- If last question → send `submit_prompt` and set `Stage = awaiting_submit`.

### Stage 4 – Final Submit
- Frontend shows a **Submit** button (hides text input).
- Candidate clicks Submit → backend triggers scoring:
  - Fetches all responses for this token.
  - Compares each `SelectedOption` against the `CorrectOption` from the question bank.
  - Updates `IsCorrect` for each response row.
  - Computes `Score = (correct / totalQuestions) * 100`.
  - Updates `Candidates` row: `Score`, `Status = Completed`, `SubmittedAt`, `Stage = done`.
- Sends final message with score.

### Stage 5 – Done
- Any further requests return "already submitted".

---

## 5. Scoring Logic

- **No negative marking** – score = percentage of correct answers.
- Scoring runs **entirely server‑side** (n8n Code node).
- Candidate never sees the answer key.
- After scoring, each response row in the `Responses` sheet gets `IsCorrect = TRUE/FALSE`.

---

## 6. n8n Workflow Details

### 6.1 Nodes (Assessment Chat Workflow)

| Node | Type | Purpose |
|------|------|---------|
| `Incoming Chat` | Webhook (POST) | Entry point (path: `/assessment`). |
| `Store Webhook Payload` | Code | Preserves original request. |
| `Fetch Candidate` | Google Sheets (Get Many) | Find candidate by `Token`. |
| `Fetch Questions (Dynamic)` | Google Sheets (Get Many) | Sheet name is `{{ TestType }}` from candidate row. |
| `Merge Data` | Merge | Combines candidate, questions, webhook. |
| `Candidate Exists?` | IF | If no candidate → error. |
| `Main State Machine` | Code | Handles all conversation logic (init, name, email, questions, skip, submit trigger). |
| `Needs Scoring?` | IF | Branch on `needsScoring` flag. |
| `Fetch All Responses` | Google Sheets (Get Many) | Get all responses for the token. |
| `Fetch Questions (Scoring)` | Google Sheets (Get Many) | Re‑fetch questions for scoring (using `TestType`). |
| `Merge Scoring Data` | Merge | Combine responses and questions. |
| `Scoring Engine` | Code | Computes score, builds updates for candidate and responses. |
| `Update Candidate Row (Score)` | Google Sheets (Update) | Writes score, status, timestamps. |
| `Split Responses (Batch 1)` | Split In Batches | Processes each response one by one. |
| `Update Response IsCorrect` | Google Sheets (Update) | Updates `IsCorrect` for each response row. |
| `Send Response` | Respond to Webhook | Returns JSON to frontend. |

### 6.2 Payload Contract

**Incoming (frontend → n8n):**
```json
{
  "token": "abc-123",
  "action": "init",          // optional: init, submit
  "message": "John Doe"      // optional: name, email, option letter, or "skip"
}
```

**Outgoing (n8n → frontend):**
```json
{ "type": "text", "content": "..." }
{ "type": "question", "questionId": "MTBD_1", "content": "...", "options": [ { "key": "A", "label": "..." }, ... ] }
{ "type": "submit_prompt", "content": "..." }
{ "type": "done", "content": "Your score: 80%" }
{ "type": "error", "content": "..." }
```

---

## 7. Frontend (Custom HTML/JS)

- Single static page hosted at `https://[domain]/assessment`.
- Reads `token` and `test` from URL.
- On load, sends `{ action: "init" }`.
- Renders messages based on `type`:
  - `text`: plain bubble.
  - `question`: question + radio buttons + timer (15s) + Skip button.
  - `submit_prompt`: Submit button (no text input).
  - `done` / `error`: disable input, show final message.
- Timer auto‑submits on expiry.
- All state is server‑side – refresh is safe.

---

## 8. Link Generation Workflow (Separate)

**Trigger:** Manual (or can be automated via Google Sheets “on new row”).

**Nodes:**
1. **Manual Trigger** (or Webhook).
2. **Google Sheets – Get Candidates** (or read from input).
3. **Code** – generate UUID for each new candidate (if not present).
4. **Google Sheets – Update** – write `Token` and `LinkSentAt`.
5. **SMTP Email** – send personalised link with `?token=XYZ&test=MTBD` (test type must be provided).

**Email template:**
```
Subject: Your MCQ Assessment Invitation

Dear [Name],

You have been invited to take the [TestType] assessment.
Click the link below to begin:
[link]

This assessment contains [X] multiple‑choice questions. You will have 15 seconds per question.
Skipping is allowed, and there is no negative marking.

Best regards,
[Your Team]
```

---

## 9. Security Considerations

| Concern | Mitigation |
|---------|------------|
| Token guessability | Use UUID v4 (random, 128‑bit). |
| Score tampering | All scoring server‑side; frontend never sees correct answers. |
| Answer key exposure | `CorrectOption` never sent to frontend. |
| Resubmission | Once `Status = Completed`, reject further changes. |
| Link expiry | Not implemented in v1; can be added later. |
| Email validation | Basic regex on server side before storing. |

---

## 10. AI Integration (Optional Enhancements)

The current system is fully deterministic. However, AI can be added in the following places:

| Integration | Description | Implementation |
|-------------|-------------|----------------|
| **Post‑test Feedback** | After scoring, call an LLM (e.g., GPT‑4) to generate personalised strengths/weaknesses summary. | Add an HTTP Request node to OpenAI API in the scoring branch, then include its response in the final message. |
| **Smart Answer Interpretation** | Allow free‑text answers (e.g., "Paris") – use NLP to map to the closest option. | Replace radio buttons with text input; call an AI classifier before validation. |
| **Adaptive Question Selection** | Choose next question based on previous answers (e.g., difficulty). | Replace sequential order with a recommendation model. |
| **Anomaly Detection** | Flag suspicious response patterns (too fast, too uniform). | Add statistical analysis or a lightweight ML model in a Code node. |

These are **not** part of the core build but can be added as separate modules.

---

## 11. Deployment Checklist

- [ ] Fill in `CorrectOption` for all questions in MTBD, NVH, and CRASH sheets.
- [ ] Upload final spreadsheet to Google Drive and convert to Google Sheets.
- [ ] Copy the spreadsheet ID.
- [ ] Import the n8n workflow JSON (multi‑test version).
- [ ] Replace `YOUR_SPREADSHEET_ID` in all Google Sheets nodes.
- [ ] Configure n8n SMTP credential for email sending.
- [ ] Host the frontend HTML/JS page (e.g., on GitHub Pages, Netlify, or your server).
- [ ] Update the link generation workflow with the correct frontend URL.
- [ ] Activate both workflows.
- [ ] Test with a sample candidate (use the tokens from the Candidates sheet).

---

## 12. Troubleshooting

| Issue | Likely Cause | Solution |
|-------|--------------|----------|
| "Invalid or expired link" | Token not found in Candidates sheet. | Check token spelling; ensure row exists. |
| Questions not loading | `TestType` missing or sheet name mismatch. | Verify `TestType` column and sheet names match exactly. |
| Score always 0 | `CorrectOption` column is blank. | Fill in correct answers for all questions. |
| Timer not working | Frontend JavaScript error. | Check browser console; ensure timer logic is included. |
| Email not sent | SMTP credentials misconfigured. | Test SMTP node with a simple email first. |

---

## 13. Future Roadmap

- **CFD Survey** – build a separate workflow to handle self‑rating (form with dropdowns).
- **Admin Dashboard** – view candidate scores and responses in a web UI.
- **Advanced Analytics** – question‑level performance metrics.
- **AI Feedback** – integrate LLM summary as described above.

---

## 14. Appendices

### A. Sample Candidate Tokens (from the transformed spreadsheet)
- MTBD: `8f8ce00c-d1bd-4cff-931d-cd3018244983`
- NVH: `b82e3bde-a746-4e48-8781-2568e91c3f05`
- CRASH: `fd5225ef-a44a-4e34-ba59-d934cf6c9edb`

### B. n8n Workflow JSON
See the separate JSON file provided alongside this documentation.

### C. Frontend HTML/JS Code
Available separately (to be hosted).

---

*End of Documentation*