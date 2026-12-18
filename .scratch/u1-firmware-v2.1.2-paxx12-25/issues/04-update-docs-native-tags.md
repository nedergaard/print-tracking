# 04: Update project docs from `card_uids` to Spoolman native tags

**What to build:** Doc-only task, after ticket 03 confirms the new mechanism works.

- [ ] `docs/adr/0006-spool-identity-comes-from-spoolman.md` -- spoollink now resolves via
      native tags, not the `card_uids` custom field.
- [ ] `docs/adr/0007-master-spools-are-owned-assets-attachment-lives-on-the-spool-note.md`
      -- "fresh Spoolman `card_uids` entry" wording.
- [ ] `docs/system-design.md` (Spool Resolution sections, ~lines 766 and 1233).
- [ ] `print-watcher/docs/IMPLEMENTATION-PLAN.md` section 18 -- including re-verifying the
      "verified against Spoolman 0.26.1" gotchas against the upgraded Spoolman version.
- [ ] `.scratch/print-watcher-migration/issues/04-spoolman-preconditions.md` and
      `issue-04-wizard.sh` -- "registered in Spoolman's `card_uids`" becomes native tags.
- [ ] Record the firmware/Spoolman versions now in use.

**Blocked by:** 03 (docs must describe verified behavior, not assumed).

**Status:** blocked

References: ADR 0006, ADR 0007, spec.md in this folder.
