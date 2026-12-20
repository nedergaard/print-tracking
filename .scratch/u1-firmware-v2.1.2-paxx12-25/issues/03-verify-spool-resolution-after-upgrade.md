# 03: Verify spool resolution end-to-end after both upgrades

**What to do:** Run one test print on the U1 after tickets 01+02, then verify the whole
chain still works. This is the acceptance check for the upgrade; print-watcher code is
expected to need **no changes**.

- [x] Register a test spool's NFC tag as a **native tag** in Spoolman (not `card_uids`).
      Verified via API 2026-12-20 -- all three spools fully wired: spool 1 (PETG HF
      Black) uid `046A78A1832681` / spool_id `3a`; spool 2 (PETG HF blue) uid
      `049B85A1832681` / `1a`; spool 3 (PETG HF blue) uid `048E72A1832681` / `1b`.
      Physical tags stuck on the physical spools; `extra.spool_id` filled on all
      three (values JSON-encoded on the wire, per the section-18 gotcha --
      print-watcher decodes them).
- [ ] Test print completes.
- [ ] Moonraker `/server/history/list` shows the job's `auxiliary_data` with
      `provider: "spoolman"`, `name: "spool_ids"` (unchanged interface -- this is the
      decisive check).
- [ ] print-watcher resolves the spool (`spool` link populated, no new review item on the
      usage note).
- [ ] Printer settings spot-check from the same release: RFID reader power option for
      slots 3/4, and "Require Pairing Code" on for screen sharing (Settings > Connection >
      Screen Sharing).

**State at pause (2026-12-20):** ticket 01 done, 02 firmware installed; all three
Spoolman spools fully wired (native tag + physical tag + `extra.spool_id`). Remaining
before this ticket's test print -- issue 02's printer-side verifications:

- firmware-config: Spoolman Integration enabled, URL reachable from the printer
  (plain-HTTP route `ingress-route-printer.yaml` is live: `http://spoolman.home.njensen.dk`
  or `http://192.168.70.200`), Spoolman Tag Storage = native tags.
- Moonraker checks (run from the vault host):
  `curl -s http://192.168.10.101:7125/printer/objects/list | jq -c '[.result.objects[] | select(test("spool";"i"))]'`
  and
  `curl -s http://192.168.10.101:7125/server/files/config/moonraker.conf | grep -i -A3 spoolman`

**Blocked by:** 02 (remaining verifications above).

**Status:** paused 2026-12-20 -- resumable at the checks above, then the test print.

References: `print-watcher/docs/IMPLEMENTATION-PLAN.md` section 18; ADR 0006.
