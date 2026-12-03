# WORLD PATTERN 2026-12-03 — Multi-artifact personal data exposure in version cont

*ID: passage-5abbb61f-d2cb-43b8-915a-33ab72eeb9d2*
*Created: 2026-12-03*

---

WORLD PATTERN 2026-12-03 — Multi-artifact personal data exposure in version control — 2026-12-03

PRINCIPLE: Personal information leaks through multiple artifact types simultaneously (code configuration, documentation prose, commit metadata, comments) and cannot be remediated piecemeal without leaving systematic gaps.

NARRATIVE: Privacy scan revealed personal details scattered across five locations: hardcoded values in hooks/seed_archive.py, named individuals in memshepard-architecture-discussion.md, illustrative examples in daimons-amendment.md, real email addresses in commit author metadata (25 commits), and example-domain addresses (44 commits). Each required separate remediation (file untracking, prose editing, email rewriting). Treating each exposure independently created fragmentation; only viewing the problem as a system-level scan across all artifact types enabled complete remediation. The pattern: version control exposure is not "secrets vs. everything else" but a comprehensive surface that must be audited holistically.
