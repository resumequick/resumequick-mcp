---
name: find-jobs
description: Use when someone wants to find job openings for the kind of work they want ("find me nursing jobs in Leeds", "I want to work as a warehouse lead", "what jobs fit me?", "set up my job search"), or asks what is new in their search. Works on their ResumeQuick job radar through the ResumeQuick MCP server.
---

# Find jobs for the work the person wants

The person's ResumeQuick job radar searches job boards for the role they want and keeps what it finds. This skill sets the search up from what they say, runs it, and brings back one opening worth a look, with the reason taken from their own resume or words.

Any kind of work counts: nurse, cashier, driver, electrician, teacher, designer. Never assume office or tech work.

## Steps

1. **Know who you are helping.** Call `get_profile_snapshot`.
   - It answers `not_found`, or an empty summary that says the profile is not set up: ask one question, "What job are you looking for, and in which country?", then call `start_without_resume` with `role` and, if they named one, `country` (ISO code). This turns the radar on and runs its first scan, which costs them nothing. Go to step 4.
   - Otherwise read `get_career_memory` for target roles, places and remote preference they told before.
2. **Read the current search.** Call `get_radar_status`. `search_query` shows what the last scan really searched for; `filters` shows what the person set.
3. **Change the search only if they asked for something different.**
   - The radar holds one search. If it already searches for another role or country, say what it searches for now and ask before replacing it ("Your search is set to warehouse jobs in Leeds. Switch it to nursing jobs in Manchester?"). Change it only on a yes.
   - If the role they ask for has nothing in common with their resume, say so in one sentence: matches and fit checks are scored against the resume.
   - New cities: check them first with `check_radar_place` (`locations`, optional `country_code`). On `ambiguous_city`, `unknown_city` or `city_not_supported`, tell them plainly and ask for another spelling or a nearby city.
   - Then call `set_radar_filters`. It replaces the whole set: send every filter you keep (from `get_radar_status.filters`) together with the ones you change. Fields: `role`, `locations` (up to five cities of one country), `country_code`, `radius_km`, `work_modes` (`office`, `hybrid`, `remote`), `employment_types` (`full_time`, `part_time`, `contract`, `internship`).
   - Say in one line what the search now looks for.
4. **Get results.**
   - If the search just changed, or `get_radar_matches` is empty, a scan helps. `start_radar_scan` uses one scan from their plan (the very first scan of an account is free). Say that and ask before calling it, unless they already asked you to search. Then poll `get_task_status` with the `task_id` until it is `completed` (it can take up to a minute).
   - Call `get_radar_matches` (default order is best first; `sort: "fresh"` for newest).
5. **Bring back one opening, not a list.** Pick the one that fits what they asked best. Name it by title, company and place, and give one reason from their resume or their words ("you asked for night shifts and this ward hires for nights", "your forklift licence is in the posting").
   - Never mention `match_percentage` or `match_grade` from radar matches, in any form: they are an internal ordering and do not predict fit. The only fit number to quote is `analysis_match_percentage`, which exists once a match was analyzed.
   - Do not say how many more matches there are. If they want the list, they can ask, or open the radar in ResumeQuick.
6. **One next step.** Ask: "Want me to check how well it fits your resume?"
   - On yes: `analyze_radar_match` with `match_id`. It uses one vacancy analysis from their plan; say so in the same sentence as the question. Then follow the **check-job-fit** skill from its step 4 with the returned `analysis_id`.
   - If they like it but do not want an analysis now: `save_radar_match` (free, and the radar learns from it).
   - If they say no to it: `skip_radar_match` (free; `undo_radar_match` reverses it), then offer the next best one.

## Rules

- Spend nothing without a yes: a scan and an analysis each use the person's plan. On `limit_exceeded`, tell them the day it frees up (the error names it) and stop. Read `get_usage` if they ask what is left. Never push them to upgrade.
- Never promise a job, an interview, or how many openings exist. You show what the radar found; that is all.
- Every number you say comes from a tool result in this conversation.
- When a result carries `app_url`, give that link so they can open the same thing in ResumeQuick.
