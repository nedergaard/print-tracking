# 01: Upgrade Spoolman to a version with native RFID tag support

**What to do:** Human task (homelab deployment). Upgrade the Spoolman instance
(`spoolman.home.njensen.dk`, app under `homelab-apps/apps/spoolman/`) from the currently
targeted 0.26.1 to a release that supports **native tags** (`rfid_tag` on spools) -- the
mechanism Extended Firmware v2.1.2-paxx12-25's spoollink migrated to.

- [ ] Pick the Spoolman release with native tag/NFC support; record the version.
- [ ] Upgrade the deployment; confirm the API answers and the UI loads.
- [ ] Confirm native tag support on the API (spool payload carries `rfid_tag`).

**Context:** Spoolman currently holds no data (verified 2026-12-18), so there are no
existing `card_uids` custom-field entries to migrate -- the join is established fresh on
native tags. Do not bother preserving `card_uids`.

**Blocked by:** None (start immediately; 02 depends on this).

**Status:** ready-for-human

References: release v2.1.2-paxx12-25 (native tags migration),
`print-watcher/docs/IMPLEMENTATION-PLAN.md` section 18 (Spoolman 0.26.1 gotchas).
