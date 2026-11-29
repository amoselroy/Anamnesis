# SESSION CHUNK 2026-11-28 — Google Cloud OAuth Publishing and Daemon Deployment

*ID: passage-7aa7b255-7903-481b-a52e-cb73d6fe48fe*
*Created: 2026-11-29*

---

SESSION CHUNK 2026-11-28 — Google Cloud OAuth Publishing and Daemon Deployment

STRUCTURED
Files: C:\Users\Amos\projects\showings\book_tour.py
Errors: Exit code 1
exit=0
2026-11-28 13:00  Could not read ShowingTime email: CANCELLED
Tools used: Bash, PowerShell, Edit
URLs: https://hobnjre.team/showings, https://hobnjre.team/showings-home, https://hobnjre.team/showings-home`, https://hobnjre.team/showings-privacy`, https://hobnjre.team/showings-terms`
Dates: November 27, 2026, Dec 1

SUMMARY
The session resumed from a prior context-limited work, picking up immediately after the user had created the legal pages (home, privacy, terms) on GoHighLevel at hobnjre.team. The user reported "showings-main saved," confirming the home page was live. The core task was completing Google Cloud OAuth setup: publishing the Showings app to production so it could move from testing mode (with 7-day token expiry) to production (indefinite tokens), then running the consent flow to establish Gmail and Calendar permissions, then installing the ShowingsDaemon Windows Task Scheduler job.

The publishing attempt initially failed with a generic "An error updating your app has occurred" message. The diagnosis was that Gmail scopes are classified as "restricted" by Google, normally requiring a costly third-party security review for public apps. The recommendation was to retry once (transient console errors are common), or fall back to testing mode with weekly re-consent, or switch to Internal app status (if running on Google Workspace, which aelroy@gmail.com is not). On retry, the publish succeeded without visible changes to the Branding configuration, suggesting a transient backend issue. The app moved to production status.

The consent flow was initiated via `google_auth.py` run in a background task. The user proceeded through the unverified-app warning (expected for a private, unreviewed app), granted all permissions for Gmail and Calendar, and confirmed completion. The token was saved to the oauth token file with indefinite lifetime (not the 7-day testing-mode lifetime).

The daemon was then installed as a Windows Task Scheduler job (ShowingsDaemon) set to run every 5 minutes during user sign-in. A manual test run confirmed it executed cleanly, read Gmail (finding 4 ShowingTime emails from the last 7 days), and exited without error. Remarkably, the daemon had already processed two of the live Dec 1 test bookings from earlier work, automatically filling their calendar lines with access information from the real confirmation emails — the first validation that the email parser worked correctly against real ShowingTime HTML, not just test fixtures. A third email (cancellation for 24 West 19th St from an earlier test) arrived unmatched, writing a note to attention.txt but not yet handled.

The session established that all core infrastructure — Google permissions, scheduled execution, real email reading, calendar access — was now in place and working. The user was left with two manual tasks: cancelling the two live Dec 1 bookings (which would generate more "CANCELLED" emails for testing), and reviewing the auto-filled calendar entry before publication.
