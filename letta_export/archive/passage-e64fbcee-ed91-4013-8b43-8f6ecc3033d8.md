# SESSION CHUNK 2026-11-28 — Daemon Refinement, Production Features, and Data Life

*ID: passage-e64fbcee-ed91-4013-8b43-8f6ecc3033d8*
*Created: 2026-11-29*

---

SESSION CHUNK 2026-11-28 — Daemon Refinement, Production Features, and Data Lifecycle Management

STRUCTURED
Files: C:\Users\Amos\projects\showings\book_tour.py
Errors: Exit code 1
exit=0
2026-11-28 13:00  Could not read ShowingTime email: CANCELLED
Tools used: Bash, PowerShell, Edit
URLs: https://hobnjre.team/showings, https://hobnjre.team/showings-home, https://hobnjre.team/showings-home`, https://hobnjre.team/showings-privacy`, https://hobnjre.team/showings-terms`
Dates: November 27, 2026, Dec 1

SUMMARY
After confirming daemon deployment, the user requested a series of refinements to production behavior. The user noted unnecessary resource use: the daemon was polling every 5 minutes around the clock, even during night hours (midnight to 7 AM) when no one would be working. The daemon was modified to skip entirely during quiet hours, with the window configurable in config.json as a new `quiet_hours` setting ([0, 7]). No emails are lost during quiet periods since the Gmail search covers the last 7 days; overnight confirmations simply fill in at the first 7 AM run.

Cancellation and decline handling was the next focus. The daemon was receiving "CANCELLED" and "DECLINED" emails from ShowingTime but wasn't acting on them meaningfully — it was just logging them to attention.txt. The user requested that cancellations and declines be treated as actual events: the affected calendar line should be rewritten to show the outcome (e.g., "CANCELLED by AMOS ELROY (Showing Agent): Booked in error") and moved below the dashed line separator, the same way unavailable showings are placed. The access information previously filled in should be preserved, since it could be reused in rescheduled attempts. The parser was extended to recognize cancellation and decline emails, extract the declining/cancelling party and reason, and apply these changes to the calendar. Tests pass, and the feature was verified against real emails in the user's mailbox (24 West 19th and 140 West 3rd).

Alert emails were added as a complement to the attention.txt file. When the daemon encounters an unhandled situation (an email it can't match to a plan, an unrecognized email type, etc.), it now sends an alert email to aelroy@gmail.com with subject "[Showings] needs attention: {reason}". A same-incident dedupe window ensures no more than one alert per problem per period; successful processing clears the incident. Routine outcomes (confirmations, cancellations, declines) don't trigger alerts since they're already visible in the calendar. The privacy policy was updated to disclose that Showings sends alert emails.

The daemon's interaction with manually edited calendar descriptions was clarified. The user indicated they may append notes to showing lines or add text to the description field. The original design would overwrite the entire description on each daemon update, losing edits. The new behavior starts from the current calendar content and modifies only the showing lines the daemon wrote previously, preserving any user-added text. If a line has been substantially edited (no longer starts with the daemon's last write), the daemon alerts the user to the new line text instead of overwriting. This keeps hand-written notes safe while still updating access info and moving cancellations.

Data lifecycle and cleanup became the focus as the user considered long-term storage. The tool stores plan files, processed email IDs, logs, and cached address lookups, with no automatic cleanup specified. The user requested that all data for past days be forgotten automatically: plans from prior days are deleted (keeping only current and future plans); logs are trimmed to current day; email IDs are pruned to match Gmail's 7-day window. Address caches (geocode.json) were kept since they're date-agnostic and improve performance on repeat lookups, but the user refined this to expire lookups unused for 90 days. The daemon now performs all cleanup at the start of its run before any other work. The calendar events themselves are never touched by cleanup, allowing the user to review past visits.
