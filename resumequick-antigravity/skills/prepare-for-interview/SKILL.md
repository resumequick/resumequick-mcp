---
name: prepare-for-interview
description: Use when someone has a job interview coming up, or wants to practise for one ("I have an interview at the hospital on Friday", "help me prepare for my interview", "what will they ask me?"). Builds preparation from the posting and their resume in ResumeQuick and records the interview so they get a reminder the evening before.
---

# Prepare the person for a real interview

Prepare from what is actually in the posting and the person's resume: the questions this employer is likely to ask, the one place where their resume is thin for this role, and a short practice round.

## Steps

1. **Find the job.** Call `get_recent_vacancies` with `status: "interview"`; if it is not there, `search_vacancies` with `query` set to the company or title they named.
   - Not tracked yet: ask for the posting (text or link) and follow the **check-job-fit** skill first, then come back here.
2. **Read it.** Call `get_vacancy_detail` with the `vacancy_id`. Use `key_strengths`, `key_gaps`, `skills_comparison` and `rounds` (interviews already recorded, with results and their notes).
3. **Record the interview, if they gave a date.** Call `record_interview_round` with `vacancy_id`, `type` (`recruiter_call`, `hiring_manager`, `technical`, `case_study`, `panel`, `final` or `other`), `date` (YYYY-MM-DD), and `time`, `place`, `note` when known. A dated interview gets a reminder at 19:00 the evening before. To change a recorded one, pass its `round_id` from `rounds`.
4. **Read the resume.** Call `list_resumes`, then `get_resume` with the `resume_id` of the active one. The examples in step 6 come from its experience and projects.
5. **Check past practice.** Call `get_interview_results`. If they did mock interviews in ResumeQuick, the weak topics there are worth one practice question.
6. **Prepare, in this order and briefly:**
   - Three to five questions this employer is likely to ask, each tied to a line of the posting.
   - For each, the example from their resume that answers it best (situation, what they did, the result they stated). Use only facts from their resume or that they tell you now.
   - The one gap from `key_gaps` most likely to come up, and an honest way to talk about it.
   - Two questions they can ask the employer.
7. **Practise, if they want.** Ask one question at a time, wait for their answer, then give one strength and one concrete fix. Stop when they say so.
8. **After the interview.** When they tell you how it went, call `record_interview_round` with the `round_id` and `result` (`waiting`, `passed`, `declined`, `cancelled`) and a `note`. A `declined` result moves the vacancy to Rejected; say that plainly and kindly, without pep talk.

## Rules

- Never promise the outcome or rate their chances. Prepare, do not predict.
- No made-up statistics about interviews or employers.
- A full voice mock interview lives in ResumeQuick; if they want one, give the vacancy's `app_url`.
