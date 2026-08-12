# Wissen Baum Assessment System — Fix Notes

## What was broken

1. **No token was ever generated.** `v3a` (Bulk Email Broadcast) read the form-response
   sheet and emailed a bare chat link with no token, and never wrote anything to the
   `Candidates` sheet in the second spreadsheet. The assessment agent (`v3c`) asks for a
   token that never existed, so no candidate could actually get in.
2. **Answers were never recorded.** The `Record Answer` tool in `v3c` only mapped the
   `Token` column — `QuestionID` and `SelectedOption` were left blank on every call. That
   silently broke `Finalize Assessment`, which requires a non-empty `QuestionID` to count
   an answer, so scoring always failed with "no answers recorded."
3. **Duplicate `AnswerKeys` rows.** The workflow rebuilds the system prompt on *every*
   chat message (not just once), and `Store Answer Key` was set to plain `append`, so it
   inserted a fresh row into `AnswerKeys` on every single turn of every conversation.

## What's in this folder

| File | Status |
|---|---|
| `v4_Link_Generation_Workflow__NEW.json` | **New.** The missing piece — generates a token, writes the `Candidates` row (Token/Name/Email/TestType/Stage/Status), then emails the token to the candidate. |
| `v5_MCQ_Assessment_Agent__FIXED.json` | **Fixed copy of v3c.** `Record Answer` now writes `QuestionID`/`SelectedOption`/`Timestamp`; `Store Answer Key` now upserts (`appendOrUpdate` on Token) instead of appending duplicate rows every turn. |
| `b3v_Finalize_Assessment__Sub-workflow_.json` | Unchanged — this one was already correct. |
| `v3a__stage_1__Bulk_Email_Broadcast_...json` | Original, kept for reference. **Deactivate/retire this once `v4` is live** — don't run both, or candidates will get two emails and only one will actually work. |
| The four `.md` docs + `Versions.md` | Your original project documentation, archived as-is. |

## Setup steps in n8n

1. Import `v4_Link_Generation_Workflow__NEW.json`, reconnect the Google Sheets Trigger,
   Google Sheets (Candidates), and SMTP credentials (they carry over the same
   credential *names* from your instance, but you'll likely need to re-select them).
2. **Deactivate `v3a`** so the same form row doesn't fire two different emails.
3. Import `v5_MCQ_Assessment_Agent__FIXED.json` as a new workflow (or open your existing
   `v3c` and manually apply the same two node edits — see diffs below) and reconnect
   credentials the same way. If you import it as a new workflow, update the
   `Finalize_Assessment` tool node's `workflowId` if the sub-workflow ID differs on
   import.
4. Activate `v4` and the fixed agent workflow. Leave `b3v` as-is.
5. Test with one real form submission end-to-end: form → email arrives with a token →
   paste token into the chat → answer all questions → confirm a row appears in
   `Responses` with a real `QuestionID`/`SelectedOption` → confirm `Finalize Assessment`
   updates the `Candidates` row with a `Score` and `Status = Completed`.

### Exact node-level diffs (if you'd rather patch your live v3c by hand)

**`Record Answer` tool → `columns.value`:**
```
Token:          {{ $fromAI('token', 'The candidate token', 'string') }}
QuestionID:     {{ $fromAI('questionNumber', 'The question number just answered, e.g. 1, 2, 3', 'string') }}
SelectedOption: {{ $fromAI('answerGiven', 'The letter the candidate answered (A, B, C, D) or SKIP', 'string') }}
Timestamp:      {{ $now.toISO() }}
```

**`Store Answer Key (server-side)`:** change `operation` from `append` to
`appendOrUpdate`, and add `Token` to `matchingColumns`.

## Known remaining limitation (left as-is, documented rather than rewritten)

The agent workflow still re-runs candidate lookup + question fetch + system-prompt
build on every single chat message, relying on the conversation-memory buffer (keyed
by token) to keep the agent on the right question. This works but does more Google
Sheets API calls than strictly necessary. If you start hitting Sheets API rate limits
on live assessments, the next improvement would be to only run that rebuild on the
first message of a session (e.g. gate it behind a `Stage == "new"` check) and have
`Record Answer` also advance `Candidates.CurrentQuestionIndex`. I didn't make that
change now since it reshapes the trigger flow and I can't test it against your live
n8n instance — happy to do it if you want to go further.
