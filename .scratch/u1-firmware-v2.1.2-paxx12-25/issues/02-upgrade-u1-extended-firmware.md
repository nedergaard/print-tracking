# 02: Upgrade Snapmaker U1 to Extended Firmware v2.1.2-paxx12-25

**What to do:** Human task (printer). Install
https://github.com/paxx12-snapmaker-u1/SnapmakerU1-Extended-Firmware/releases/tag/v2.1.2-paxx12-25
on the U1 (stock base 2.1.2.159) and reboot.

- [ ] Firmware installed, printer rebooted.
- [ ] `spoollink` component present in Moonraker (same check as
      `.scratch/print-watcher-migration/issue-04-wizard.sh` stage 2).
- [ ] spoollink now resolves tags via Spoolman **native tags** (not `card_uids`) --
      confirm in the firmware's spoollink config/log after a tag is presented.

**Why blocked:** spoollink on this release resolves tags against Spoolman native tags;
without ticket 01's Spoolman upgrade there is nothing to resolve against and every job
loses its spool link.

**Blocked by:** 01.

**Status:** blocked

References: release v2.1.2-paxx12-25; ADR 0006; `.scratch/print-watcher-migration/issues/04-spoolman-preconditions.md`.
