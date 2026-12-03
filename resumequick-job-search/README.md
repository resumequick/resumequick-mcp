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

You can disconnect at any time in ResumeQuick settings or in Claude. Privacy policy: https://resumequick.app/en/privacy. Support: https://resumequick.app/en/contacts.

## License

MIT
