# WORLD PATTERN 2026-11-29 — Code and configuration divergence creates version-mis

*ID: passage-9cf8e8bd-237e-405f-93d9-d15951eedd2d*
*Created: 2026-11-29*

---

WORLD PATTERN 2026-11-29 — Code and configuration divergence creates version-mismatch hazards on rollback — 2026-11-29

PRINCIPLE: When code and configuration are stored separately (code in version control, external config in user directories or cloud), reverting code without reverting configuration produces hidden inconsistencies where old code runs against new config.

NARRATIVE: During MemShepherd lock and startup-order fixes, code changes added a new `--trim-first` option to chunk_archive.py that the startup hook references in settings.json. The settings.json lives outside the repository (in ~/.claude/memshepherd/, not git-tracked), so code reversion and config reversion have independent lifecycles. The rollback script therefore must restore both the code branch AND the settings.json file, because reverting only the branch would run old scripts against new settings that specify features the old code doesn't implement. If only the branch is reverted, the system breaks silently without warning—the old code doesn't error on the unrecognized option; it simply fails to work correctly. This pattern recurs anywhere code and configuration have decoupled durability: environment variables frozen at container-startup time, settings files in user directories, remote configuration services updated independently of code releases. Standard version-control workflows assume code and config are co-versioned; they are not, requiring explicit dual-reversion procedures.
