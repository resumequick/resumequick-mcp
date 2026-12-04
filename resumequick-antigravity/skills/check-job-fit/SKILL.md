---
name: check-job-fit
description: Use when someone pastes a job posting or a link to one and asks whether it suits them, whether to apply, how well they match, or what is missing ("is this job right for me?", "should I apply?", "how do I fit this posting?"). Compares the posting with their resume through the ResumeQuick MCP server and gives one clear verdict.
---

# Check how a posting fits the person

Give a firm verdict with a reason from the person's resume, not a menu of options. The analysis runs in ResumeQuick against their resume and is saved in their job tracker.

## Steps

1. **Get the posting text.**
   - A link: call `read_job_link` with `url`. If it returns `existing_analysis_id`, this posting was already analyzed for them: go to step 4 with that id, nothing is spent. If it returns `unavailable`, or `partial` is true, ask them to paste the full posting text.
   - Pasted text: use it as is.
2. **Check it is not already tracked.** If they mention a company or title, `search_vacancies` with `query` finds it. A tracked vacancy is analyzed in place with `analyze_tracked_vacancy` (`vacancy_id`, and `description` if the tracker has no text); do not create a duplicate.
3. **Run the analysis, after a yes.** It uses one vacancy analysis from their plan; ask first in one sentence, unless they already asked you to analyze it. Then call `analyze_vacancy` with `description` (the full posting text) and, when known, `title`, `company`, `location`, `url` (all from `read_job_link`).
   - `no_resume`: they have no resume yet. Offer to make one from their resume file or a few answers (`create_profile`), then come back.
   - `limit_exceeded`: give the day it frees up, from the error, and stop.
4. **Read the result.** Call `get_vacancy_detail` with `vacancy_id` set to the `analysis_id`. If the analysis is still running, wait a few seconds and call it again (or poll `get_task_status` with the `task_id`).
5. **Give the verdict.** Use `verdict_category`:
   - `apply`: "I'd apply: [one strength from `key_strengths`]."
   - `consider`: name the one gap from `key_gaps` that decides it, and whether it can be closed honestly from their experience.
   - `skip`: say so and why, in one sentence.
   - `not_eligible`: the posting has a hard requirement they do not meet; quote it from `eligibility_blockers`.
   - An `eligibility_blockers` item with `severity` `unconfirmed` carries a `question` (for example about a work permit). Ask it, then record the answer with `answer_vacancy_status`: `vacancy_id` and `holds` (true when they have what the posting requires, false when not).
   Quote `match_percentage` only from this result. Never mention the radar's own score for a match, not even to compare: it is an internal ordering, not a fit. Do not add numbers of your own.
6. **One next step**, only the one that moves this application forward:
   - Strong fit: "Want resume changes for this posting?" → `request_vacancy_resume_suggestions` with `vacancy_id` (uses one suggestions action; at a very high match none are generated and nothing is spent). Read them back from `get_vacancy_detail.resume_suggestions` and go through them with the person; they decide what goes in. Rows of `skills_comparison` with `actual_level` "none" are things the posting asks for and the resume does not show: ask whether they have them.
   - Ready to apply: offer a cover letter → `generate_cover_letter` with `vacancy_id` (optional `tone`, `length`, `emphasis`, `note`). It is saved on the vacancy's Cover Letter tab; give the `app_url` from `get_vacancy_detail` so they can read and send it.
   - After they apply: `update_vacancy_status` with `vacancy_id` and `status: "applied"` (`occurred_at` if they applied on an earlier day).

## Rules

- Never invent experience, skills or dates for the resume. Suggestions only reframe what is true; a missing fact is a question to the person.
- Never promise an interview or an offer. A good fit is a reason to apply, not a forecast.
- Spend nothing without a yes. Never push an upgrade.
- When a result carries `app_url`, give that link.
