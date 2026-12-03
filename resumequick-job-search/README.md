# ResumeQuick Job Search

Four skills that help with the hard parts of looking for a job, for any kind of work: nursing, retail, driving, trades, teaching, office or tech. Each skill works on your own ResumeQuick data (your resume, the jobs you track, the openings your job radar finds) through the ResumeQuick connector, so Claude answers from your real situation instead of a generic checklist.

## Skills

| Skill | Use it when | What happens |
|---|---|---|
| `find-jobs` | You want openings for a role, in a place | Sets up or adjusts your job radar, runs a search with your OK, and brings back one opening with the reason it fits you |
| `check-job-fit` | You have a job posting or a link | Analyzes the posting against your resume and gives one verdict: apply, consider or skip, with the reason and the one gap that matters |
| `prepare-for-interview` | An interview is coming | Likely questions from the posting, answers from your resume, the gap to prepare for, a practice round; records the interview so you get a reminder the evening before |
| `follow-up-after-silence` | An employer has not replied | A short follow-up note from the facts of your application, and your tracker kept up to date |

Example prompts:

- "Find me night-shift nurse jobs near Manchester."
- "Here is a job posting for a warehouse supervisor. Should I apply?"
- "I have a phone interview with the bakery on Friday at 10. Help me prepare."
- "I applied to the school two weeks ago and heard nothing. What should I write?"

## Install

In the Claude apps, add it from the plugin directory. In Claude Code:

```
/plugin install resumequick-job-search --marketplace resumequick/resumequick-mcp
```

## What it needs

A ResumeQuick account ([resumequick.app](https://resumequick.app/en?aq=src_claude_plugin)). The free plan works. Sign in once when Claude asks to connect ResumeQuick. Actions that cost something in ResumeQuick (a job radar scan, a job posting analysis, resume suggestions, a cover letter) use your plan, the same as on the site, and the skills ask before each one.

## What this plugin runs, sends and fetches

- **Runs:** nothing on your computer. The plugin is four instruction files (`skills/*/SKILL.md`) and one connector reference. No scripts, hooks or binaries.
- **Connects to:** one remote MCP server, `https://mcp.resumequick.app/mcp` (`.mcp.json`), the same server as the ResumeQuick connector in the Claude directory. Sign-in is OAuth with your ResumeQuick account; no API keys are stored in the plugin.
- **Sends:** what you ask Claude to work on (for example a job posting text or link, your interview date) to your ResumeQuick account, where it is saved in your job tracker.
- **Fetches:** your own ResumeQuick data: resume summary, career preferences you told before, tracked jobs and their analyses, job radar matches, mock interview results, reminders.

## What the server's tools can do

The four skills mostly read your data. The ResumeQuick server they connect to also has tools that change things in your ResumeQuick account. Claude calls them when you ask for that action. In plain words:

- **Delete:** a resume and its PDF files (`delete_resume`), an archived mock interview (`delete_interview`) and an archived job radar match (`delete_radar_match`) are deleted for good and cannot be undone. An archived tracked job (`delete_vacancy`) is erased a day later; until then Undo on the site brings it back. A career fact you told (`forget_career_fact`) stops being used.
- **Overwrite:** rewrite a resume (`request_resume_update`), edit one resume section (`update_resume_section`), go back to an older resume version (`restore_resume_revision`), replace your job radar filters (`set_radar_filters`), replace an interview round (`record_interview_round`). Older resume versions stay in the resume history.
- **Publish and change access:** open a public link to a resume PDF that anyone with the link can open and download (`share_resume_link`), and close that link so it stops working (`close_resume_link`). Nothing is published unless you ask for a link.
- **Send:** reminders you set are shown to you in ResumeQuick at the time you chose, and also sent to your Telegram or email when you connected one (`create_reminder`, `create_reminders`; cancel with `cancel_reminder`, `cancel_all_reminders`). When a long task finishes, a message is posted in your own ResumeQuick chat. No tool sends anything to an employer, a recruiter or anyone else: cover letters and follow-up notes are drafts that you send yourself.
- **Pay:** no tool takes a payment or charges a card. Some actions use your plan's limits, the same as on the site: a resume rewrite or new version, a job analysis, resume suggestions, a cover letter, a translation, a job radar scan. `get_usage` and `get_pricing` show what is left and the plan prices; buying a plan happens on resumequick.app.
- **Act on its own:** on Sprint and Career, `set_quick_autowork` turns on Quick, which then analyzes your saved jobs and prepares resume suggestions using your plan's limits. It never applies, never sends, never edits your resume. Off by default.
- **Reach the internet:** `start_radar_scan` and `search_vacancies` search job boards, `read_job_link` opens a job link you give, `web_search` looks up public pages. They only read.
- **Change other settings and records:** archive or save jobs and matches, set a job's status, set the active resume, rename it or change its style, pause the job radar or its auto search, set a weekly job-search plan, save career facts.

You can disconnect at any time in ResumeQuick settings or in Claude. Privacy policy: https://resumequick.app/en/privacy. Support: https://resumequick.app/en/contacts.

## License

MIT
