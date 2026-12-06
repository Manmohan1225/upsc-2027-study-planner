# UPSC CSE 2027 Planner – V45 Daily Topic Coverage

Based on V44. This is an additive feature update; the four-window timetable, test calendar, revision system, weekly targets/rewards, backlog rules, previous-day history, activity log, trackers, and existing `upsc27v2_` storage namespace are retained.

## New: Daily topics to cover

The Home dashboard now has a separate date-wise checklist with two assigned syllabus topics for each selected day:
- GS daily topic (from the existing date-based GS topic assignment, rotating across GS areas)
- Chemistry Optional daily topic (from the existing detailed date-based Optional syllabus assignment)

Each item can be checked independently. Completion is saved by date in the new `upsc27v2_dailyTopicCoverage` key and remains separate from the global subject-wise Topic Tracker. Changing the date in the daily planner updates the displayed assignments and their saved checks.

The existing GS and Chemistry syllabus topic trackers remain the authoritative overall syllabus-completion records. The daily checklist is intended to make each day's assigned coverage explicit and reviewable.

## Install

Back up your planner. Extract this ZIP and replace `index.html` and `sw.js` in the GitHub repository root. Commit both to `main`, then wait for GitHub Pages deployment. Keep other assets in place. Data remains browser-local; export backups regularly.
