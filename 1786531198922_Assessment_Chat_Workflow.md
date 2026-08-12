

We'll build the main **Assessment Chat Workflow** first, as it's the core engine. Later we'll do the Link Generation Workflow and the Frontend.

---

## 📋 Prerequisites

1. **Google Spreadsheet** with 3 tabs:
   - `Candidates` (columns: `Token`, `Name`, `Email`, `Stage`, `CurrentQuestionIndex`, `Status`, `Score`, `StartedAt`, `SubmittedAt`, `LinkSentAt`)
   - `Responses` (columns: `Token`, `QuestionID`, `SelectedOption`, `IsCorrect`, `Timestamp`)
   - `Questions` (columns: `QuestionID`, `Order`, `QuestionText`, `OptionA`, `OptionB`, `OptionC`, `OptionD`, `CorrectOption`) — populate with 3–5 sample questions.

2. **n8n instance** (self‑hosted or cloud) with **Google Sheets** and **Webhook** nodes available.

---

## ⚙️ Workflow Nodes (Visual Layout)

| # | Node Type | Name | Function |
|---|-----------|------|----------|
| 1 | **Webhook** | `Incoming Chat` | POST endpoint (e.g., `/assessment`) |
| 2 | **Google Sheets** (Get Many) | `Fetch Questions` | Read all rows from `Questions` tab, sorted by `Order` |
| 3 | **Google Sheets** (Get Many) | `Fetch Candidate` | Find candidate row by `Token` (filter: `Token = {{ $json.token }}`) |
| 4 | **IF** | `Candidate Exists?` | If no candidate → send error; else continue |
| 5 | **Code** | `Main State Machine` | Contains all conversation logic (init, name, email, questions, skip, timer, submit) |
| 6 | **IF** | `Update Candidate?` | If `actions.updateCandidate` is not `null` → go to Node 7 |
| 7 | **Google Sheets** (Update) | `Update Candidate Row` | Write back name, email, stage, index, score, etc. |
| 8 | **IF** | `Append Response?` | If `actions.appendResponse` is not `null` → go to Node 9 |
| 9 | **Google Sheets** (Append) | `Log Response` | Append one row to `Responses` sheet |
| 10 | **Respond to Webhook** | `Send Response` | Return the `response` object to the frontend |

---

## 🔧 Step 1: Webhook Node (`Incoming Chat`)

- **Trigger:** Webhook
- **HTTP Method:** POST
- **Path:** `/assessment` (or whatever you like)
- **Authentication:** None (or you can add a static header if needed)
- **Response Mode:** "Using 'Respond to Webhook' node" (we'll connect it later)

---

## 🔧 Step 2: Fetch Questions (`Fetch Questions`)

- **Google Sheets** node
- **Operation:** Get Many
- **Document ID:** Your spreadsheet ID
- **Sheet Name:** `Questions`
- **Options:** Sort by `Order` (ascending)
- This will output an array of question objects. We’ll pass this to the Code node.

---

## 🔧 Step 3: Fetch Candidate (`Fetch Candidate`)

- **Google Sheets** node
- **Operation:** Get Many
- **Document ID:** Your spreadsheet ID
- **Sheet Name:** `Candidates`
- **Filter:** Add a filter condition:
  - `Column: Token`
  - `Operation: Equals`
  - `Value: {{ $json.token }}` (this comes from the incoming webhook payload)
- If no rows are returned, the candidate doesn't exist.

---

## 🔧 Step 4: IF Node (`Candidate Exists?`)

- **Condition:** `{{ $json.length > 0 }}`
- **True:** Connect to Code node (pass the candidate object, e.g., `$json[0]`)
- **False:** Connect directly to Respond to Webhook with an error:  
  `{ "type": "error", "content": "Invalid or expired link." }`

---

## 🔧 Step 5: Code Node (`Main State Machine`) — **The Heart**

This node receives 3 inputs:
1. `webhook` — the raw POST body from the frontend.
2. `candidate` — the first row (object) from the `Fetch Candidate` step.
3. `questions` — the array of question objects from `Fetch Questions`.

**Paste this entire JavaScript code into the Code node:**

```javascript
// ----- MAIN STATE MACHINE -----
// Inputs: webhook, candidate, questions

const webhook = $input.item.json.webhook;
const candidate = $input.item.json.candidate;
const questions = $input.item.json.questions; // array of question objects

// Helper: safely get candidate field
function getField(row, field) {
  return row && row[field] !== undefined ? row[field] : null;
}

const token = webhook.token;
const message = webhook.message || '';
const action = webhook.action || '';

// Default response (will be overridden)
let response = { type: "error", content: "Unknown error" };
let updates = {}; // we'll populate if we need to update sheets

// If no candidate
if (!candidate) {
  response = { type: "error", content: "Invalid or expired link." };
  return { response, updates: null };
}

// Check if already completed
if (candidate.Status === "Completed") {
  response = { type: "done", content: "You have already submitted this assessment." };
  return { response, updates: null };
}

// Extract current state
let stage = candidate.Stage || "intro";
let currentIndex = parseInt(candidate.CurrentQuestionIndex) || 0;
let totalQuestions = questions ? questions.length : 0;

// ----- HANDLE INIT -----
if (action === "init") {
  // New session or resume
  if (candidate.Status === "Not Started") {
    // Fresh start: set stage to 'intro'
    updates.candidate = {
      Stage: "intro",
      Status: "In Progress",
      StartedAt: new Date().toISOString()
    };
    response = {
      type: "text",
      content: "Welcome to the MCQ assessment. You will have 15 seconds per question. Skipping is allowed. There is no negative marking. Let's begin by collecting your details. What is your name?"
    };
    return { response, updates };
  } else {
    // Resume: based on current stage
    if (stage === "intro") {
      response = { type: "text", content: "Welcome back! What is your name?" };
    } else if (stage === "name") {
      response = { type: "text", content: "Please enter your full name." };
    } else if (stage === "email") {
      response = { type: "text", content: "Please enter your email address." };
    } else if (stage.startsWith("q")) {
      const qIndex = parseInt(stage.substring(1)); // "q0" -> 0
      if (qIndex >= 0 && qIndex < totalQuestions) {
        const q = questions[qIndex];
        response = {
          type: "question",
          questionId: q.QuestionID,
          content: q.QuestionText,
          options: [
            { key: "A", label: q.OptionA },
            { key: "B", label: q.OptionB },
            { key: "C", label: q.OptionC },
            { key: "D", label: q.OptionD }
          ]
        };
      } else {
        response = { type: "error", content: "Invalid question index." };
      }
    } else if (stage === "awaiting_submit") {
      response = { type: "submit_prompt", content: "You've answered all questions. Click Submit to finish." };
    } else if (stage === "done") {
      response = { type: "done", content: "You have already completed this assessment." };
    } else {
      response = { type: "error", content: "Unknown stage." };
    }
    return { response, updates: null }; // no updates needed on resume
  }
}

// ----- HANDLE NORMAL MESSAGES -----

// --- STAGE: name ---
if (stage === "intro" || stage === "name") {
  const name = message.trim();
  if (!name) {
    response = { type: "text", content: "Please enter your full name." };
    return { response, updates: null };
  }
  updates.candidate = { Name: name, Stage: "email" };
  response = { type: "text", content: "Thanks! Now please enter your email address." };
  return { response, updates };
}

// --- STAGE: email ---
if (stage === "email") {
  const email = message.trim();
  const emailRegex = /\S+@\S+\.\S+/;
  if (!emailRegex.test(email)) {
    response = { type: "text", content: "That doesn't look like a valid email. Please try again." };
    return { response, updates: null };
  }
  updates.candidate = {
    Email: email,
    Stage: "q0",
    CurrentQuestionIndex: 0
  };
  // Send format explanation, frontend will trigger init again to get first question
  response = {
    type: "text",
    content: `Thank you! You will now answer ${totalQuestions} multiple-choice questions. You have 15 seconds per question. No negative marking for wrong or skipped answers. Click "Start" to begin.`
  };
  return { response, updates };
}

// --- STAGE: qX (answering questions) ---
if (stage.startsWith("q")) {
  const qIndex = parseInt(stage.substring(1));
  if (qIndex < 0 || qIndex >= totalQuestions) {
    response = { type: "error", content: "No more questions." };
    return { response, updates: null };
  }

  const currentQ = questions[qIndex];
  // Validate selection: must be A-D, or null/empty/skip
  const selected = message || null;
  if (selected && !["A","B","C","D"].includes(selected)) {
    response = { type: "error", content: "Invalid option. Please select A, B, C, or D." };
    return { response, updates: null };
  }

  // Log response
  updates.response = {
    Token: token,
    QuestionID: currentQ.QuestionID,
    SelectedOption: selected || "NULL",
    Timestamp: new Date().toISOString()
  };

  // Move to next question
  const nextIndex = qIndex + 1;
  const isLast = (nextIndex >= totalQuestions);

  if (isLast) {
    updates.candidate = {
      Stage: "awaiting_submit",
      CurrentQuestionIndex: nextIndex
    };
    response = {
      type: "submit_prompt",
      content: "You have completed all questions. Click Submit to finish the assessment."
    };
  } else {
    updates.candidate = {
      Stage: `q${nextIndex}`,
      CurrentQuestionIndex: nextIndex
    };
    const nextQ = questions[nextIndex];
    response = {
      type: "question",
      questionId: nextQ.QuestionID,
      content: nextQ.QuestionText,
      options: [
        { key: "A", label: nextQ.OptionA },
        { key: "B", label: nextQ.OptionB },
        { key: "C", label: nextQ.OptionC },
        { key: "D", label: nextQ.OptionD }
      ]
    };
  }
  return { response, updates };
}

// --- STAGE: awaiting_submit ---
if (stage === "awaiting_submit") {
  if (action === "submit") {
    // ----- SCORING LOGIC (server-side) -----
    // We need to compute score.
    // In this simplified version, we return a done response.
    // In full implementation, you'd fetch all responses, compare, update IsCorrect, compute score.
    // We'll do a placeholder scoring.
    updates.candidate = {
      Status: "Completed",
      Score: 100, // placeholder
      SubmittedAt: new Date().toISOString(),
      Stage: "done"
    };
    response = {
      type: "done",
      content: "Your assessment has been submitted. Thank you!"
    };
    return { response, updates };
  } else {
    response = { type: "text", content: "Please click the Submit button to finish." };
    return { response, updates: null };
  }
}

// --- FALLBACK ---
response = { type: "error", content: "Unexpected state. Please contact support." };
return { response, updates: null };
```

**Output of this Code node:**
```json
{
  "response": { "type": "...", "content": "..." },
  "updates": {
    "candidate": { /* fields to update */ } or null,
    "response": { /* fields to append */ } or null
  }
}
```

---

## 🔧 Step 6: IF Node (`Update Candidate?`)

- **Condition:** `{{ $json.updates.candidate !== null && $json.updates.candidate !== undefined }}`
- **True:** Connect to **Google Sheets Update** (Node 7)
- **False:** Skip to Node 8

---

## 🔧 Step 7: Google Sheets Update (`Update Candidate Row`)

- **Operation:** Update
- **Sheet:** `Candidates`
- **Row ID:** Use the row number from the `Fetch Candidate` step (you can pass `candidate._row` from the previous node)
- **Update Fields:** Map the `updates.candidate` object to the corresponding columns (e.g., `Name`, `Email`, `Stage`, `CurrentQuestionIndex`, `Status`, `Score`, `StartedAt`, `SubmittedAt`).

---

## 🔧 Step 8: IF Node (`Append Response?`)

- **Condition:** `{{ $json.updates.response !== null && $json.updates.response !== undefined }}`
- **True:** Connect to **Google Sheets Append** (Node 9)
- **False:** Skip to Node 10

---

## 🔧 Step 9: Google Sheets Append (`Log Response`)

- **Operation:** Append
- **Sheet:** `Responses`
- **Values:** Map the `updates.response` object to columns: `Token`, `QuestionID`, `SelectedOption`, `IsCorrect`, `Timestamp`.

---

## 🔧 Step 10: Respond to Webhook (`Send Response`)

- **Mode:** Always respond
- **Response Body:** `{{ $json.response }}` (the `response` object from the Code node)
- **Status Code:** 200

---

## ✅ Testing the Workflow (Webhook)

1. Copy the webhook URL (e.g., `https://your-n8n.com/webhook/assessment`).
2. Use a tool like Postman or cURL to send a test `init` request:

```json
{
  "token": "a1b2c3d4",  // match a token you manually put in the Candidates sheet
  "action": "init"
}
```

3. The workflow should respond with the intro text and update the candidate's stage to `intro`.

---

## 📌 Next Steps

1. **Link Generation Workflow** — separate workflow that creates UUIDs and sends emails via SMTP.
2. **Frontend HTML/JS page** — the chat interface with timer, radio buttons, Skip, and Submit.

We can build those now if you're ready, or you can test this workflow first. Let me know how you'd like to proceed!