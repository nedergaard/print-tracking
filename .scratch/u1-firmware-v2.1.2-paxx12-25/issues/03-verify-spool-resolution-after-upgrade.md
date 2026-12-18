# 03: Verify spool resolution end-to-end after both upgrades

**What to do:** Run one test print on the U1 after tickets 01+02, then verify the whole
chain still works. This is the acceptance check for the upgrade; print-watcher code is
expected to need **no changes**.

- [ ] Register a test spool's NFC tag as a **native tag** in Spoolman (not `card_uids`).
- [ ] Test print completes.
- [ ] Moonraker `/server/history/list` shows the job's `auxiliary_data` with
      `provider: "spoolman"`, `name: "spool_ids"` (unchanged interface -- this is the
      decisive check).
- [ ] print-watcher resolves the spool (`spool` link populated, no new review item on the
      usage note).
- [ ] Printer settings spot-check from the same release: RFID reader power option for
      slots 3/4, and "Require Pairing Code" on for screen sharing (Settings > Connection >
      Screen Sharing).

**Blocked by:** 02.

**Status:** blocked

References: `print-watcher/docs/IMPLEMENTATION-PLAN.md` section 18; ADR 0006.
