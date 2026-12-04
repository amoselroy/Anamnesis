# WORLD PATTERN 2026-12-03 — Plugin scoping via settings.json precedence enables s

*ID: passage-e0c2e0ca-f43e-4fd1-be32-b26077d301d5*
*Created: 2026-12-03*

---

WORLD PATTERN 2026-12-03 — Plugin scoping via settings.json precedence enables selective per-project activation — 2026-12-03

PRINCIPLE: Claude Code plugins can be disabled globally but selectively re-enabled in specific project directories through precedence-ordered settings files, enabling fine-grained scope control without forking tool installations.

NARRATIVE: When Vercel plugin contributed unnecessary overhead to sessions outside Vercel projects (15.5k characters per session), the solution was not tool modification but scope configuration: disable globally at user level, then enable selectively by project using `.claude/settings.json` with explicit precedence rules (user < project < local). This pattern generalizes to any plugin-based tooling with per-project relevance variance; the configuration layer enables opt-in rather than forcing opt-out for unrelated projects.
