---
name: follow-up-after-silence
description: Use when someone applied or interviewed and has not heard back ("they never replied", "should I follow up?", "it's been two weeks since my interview"). Writes a short, polite follow-up from the facts of their application in ResumeQuick and keeps their job tracker up to date.
---

# Follow up after an employer goes quiet

A short, specific note to the employer is the one useful move after silence. Help the person send one, and keep their tracker honest about where things stand.

## Steps

1. **Find the application.** Call `search_vacancies` with `query` set to the company or title they named; if they did not name one, `get_recent_vacancies` with `status: "applied"` or `status: "interview"` and ask which one they mean. Pick one; do not review all of them.
2. **Read it.** Call `get_vacancy_detail` with `vacancy_id`. Use `status_history` (when they applied, when they interviewed), `rounds` and `key_strengths`.
   - `has_followup_note` true: a follow-up note for this vacancy is already written and waiting on its Cover Letter tab in ResumeQuick. Give the `app_url` and offer to adjust it with them instead of writing a second one.
3. **Write the note** (if there is none): three to five sentences, in the language of the posting. Name the role and the date of their application or interview, restate one strength from `key_strengths` in their words, ask one clear question about next steps, thank them. No pressure, no guilt, no invented deadlines. The person sends it themselves.
4. **Keep the tracker right.**
   - If they applied but the tracker still says `new`: `update_vacancy_status` with `vacancy_id`, `status: "applied"` and `occurred_at` (the date they applied, YYYY-MM-DD).
   - If they want to check again later: `create_reminder` with `fire_at_local` (their local time, ISO 8601 without zone, e.g. `2026-12-10T09:00:00`), `text` (what to check, in their words) and `vacancy_id`. Confirm the time with them first.
5. **When an answer comes.** An interview invite: `record_interview_round`, then the **prepare-for-interview** skill. A rejection: `update_vacancy_status` with `status: "rejected"`; one warm sentence, then, only if they want, the **find-jobs** skill for one new opening.

## Rules

- Never say how many applications are unanswered, and never frame silence as their failure.
- Never promise that a follow-up gets a reply.
- Every date in the note comes from the tracker or from the person.
