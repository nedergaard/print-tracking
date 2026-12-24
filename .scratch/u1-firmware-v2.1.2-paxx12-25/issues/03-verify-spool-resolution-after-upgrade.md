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
  (plain-HTTP route `ingress-route-printer.yaml` confirmed live in the cluster
  2026-12-21: IngressRoute `spoolman-http-printer`; inter-VLAN source-IP
  preservation still unverified -- the firmware's own check on save is the
  decisive test): `http://spoolman.home.njensen.dk`
  or `http://192.168.70.200`), Spoolman Tag Storage = native tags.
- Moonraker checks (run from the vault host):
  `curl -s http://192.168.10.101:7125/printer/objects/list | jq -c '[.result.objects[] | select(test("spool";"i"))]'`
  and
  `curl -s http://192.168.10.101:7125/server/files/config/moonraker.conf | grep -i -A3 spoolman`

**2026-12-21 check results (run against Moonraker :7125):**
- Spoolman side re-verified via API: all three spools carry their native tag UID and
  `extra.spool_id` (JSON-encoded on the wire, as expected).
- Moonraker checks run -- all negative, root cause identified: the printer-side
  Spoolman integration is not yet enabled in firmware-config (empty `[spoolman]` in
  `extended2.cfg`, no `[spoollink]`/`[spoolman]` in the Moonraker config or
  components list, zero spool objects). See issue 02's 2026-12-21 findings and DIY
  steps.
- Re-run after the firmware-config steps:
  - `curl -s http://192.168.10.101:7125/server/info | jq -c '.result.components'` --
    expect `spoolman` and `spoollink` present.
  - `curl -s http://192.168.10.101:7125/printer/objects/list | jq -c '[.result.objects[] | select(test("spool";"i"))]'` -- expect spoollink objects.
  - `curl -s http://192.168.10.101:7125/server/files/config/extended/extended2.cfg` --
    `[spoolman]` should now carry `host:` and `tag_store: native`.
  - then the test print and the history `auxiliary_data` check above.

**2026-12-22 re-run results -- all green:**
- `/server/info` components: `spoolman` + `spoollink` loaded.
- `/printer/objects/list`: `gcode_macro SET_SPOOL_ID` present.
- `extended2.cfg` `[spoolman]`: `host: http://192.168.70.200`, `tag_store: native`.
- moonraker.log: `spoollink starting (spoolman: http://192.168.70.200, tag store:
  native)`; `Connecting To Spoolman: ws://192.168.70.200/api/v1/spool` ->
  `Connected to Spoolman Spool Manager` (plain-HTTP Traefik route + ClientIP
  matcher working after the externalTrafficPolicy: Local fix); `field
  filament/variant: exists` (>= 0.27.0 native check passed); `spool_ids changed:
  [] → [0, 0, 0, 0]` (four channels tracked, none assigned yet).
- Cluster: traefik HR Ready on pinned 42.3.0; Service `externalTrafficPolicy:
  Local`, VIP pinned via `metallb.io/loadBalancerIPs`.

**2026-12-22 test print result (job 000099, gridfinity-2-1-0-coffee_PLA_35m15s.gcode,
2 colours, spools assigned via SpoolKid v0.39 to toolheads 1+4):**
- [x] Test print completes. (status: completed)
- [~] Moonraker `/server/history/list` shows the job's `auxiliary_data` with
      `provider: "spoolman"`, `name: "spool_ids"` -- **interface present** (older jobs
      have no such entry at all), but **`value: []` -- empty**. FAIL on data.
- Root cause (moonraker.log + klippy.log): SpoolKid v0.39 connected to Moonraker
      (08:19/08:25) but its "assign to toolhead" never reached the printer side --
      no `spool_ids changed` after startup `[0,0,0,0]`, no `set active spool` with
      real IDs, zero `SET_SPOOL_ID` executions in klippy.log, Moonraker active
      spool still `null`. spoollink DID see the tool changes during the print
      (extruder <-> extruder3 = toolheads 1+4), so the printer knew the nozzles
      but not the spools. Without reader hardware, the only printer-side
      assignment path is the `SET_SPOOL_ID` macro.
- **Root cause refined 2026-12-22 (source-level, SpoolKid v0.39 + firmware
      v2.1.2-paxx12-25):** SpoolKid never uses SET_SPOOL_ID (owner decision: it
      marks the toolhead official and loading an untagged spool wipes it). It
      sends `SET_PRINT_FILAMENT_CONFIG CONFIG_EXTRUDER=<ch> ... FILAMENT_SPOOL_ID=<id>`
      -- but includes FILAMENT_SPOOL_ID **only when `PrinterService.sharesSpoolman`**
      is true: a strict normalized-URL string comparison (scheme included) between
      the printer's reported `config.spoolman.server` (rendered from extended2.cfg
      host = `http://192.168.70.200`) and the app's own Spoolman address
      (`https://spoolman.home.njensen.dk`). Mismatch -> no spool ID sent -> the
      "printer uses a different Spoolman" warning the user saw. Firmware side
      confirmed: patch 06-add-spool-id-support.patch stores FILAMENT_SPOOL_ID per
      channel in print_task_config; spoollink.py subscribes to
      `print_task_config: ["filament_spool_id"]`, logs `spool_ids changed`, and
      syncs the active spool to Moonraker's spoolman component -> history
      auxiliary_data. So with matching URL identities the whole chain works
      without any macro workaround.
- Fix options (identities must match byte-for-byte after normalization):
  A. Both sides `http://spoolman.home.njensen.dk` -- printer via the existing
     Host+ClientIP Traefik route (needs printer DNS; firmware validates on save);
     SpoolKid via its explicitly supported same-host http->https upgrade redirect
     (SpoolmanRedirectGuard preserves method/body; phone already trusts the
     private CA). B. Both sides `https://spoolman.home.njensen.dk` -- needs the
     firmware to trust the private CA; test via the firmware-config save check;
     if it works it is the cleanest end state (the plain-HTTP route's own comment
     says to remove it once https is confirmed). C. Feature request to the
     SpoolKid author: host:port comparison or an explicit same-instance override
     (one physical Spoolman behind two URLs is treated as two instances).
- [x] Join key: spools 4 (yellow PLA Recycled, color F1DD38) and 5 (black
      azurefilm, color 000000) now carry `extra.spool_id` (`2a` / `1b`).
- **RESOLVED 2026-12-22 (option A):** both sides now use
      `http://spoolman.home.njensen.dk` -- extended2.cfg `[spoolman] host:
      http://spoolman.home.njensen.dk` (option B, https on the printer, failed the
      firmware's save-time reachability check as expected: private CA). SpoolKid
      re-assignment showed no different-Spoolman warning; moonraker.log shows
      `set active spool: channel=3 spool_id=4 → 5` / `channel=0 spool_id=5 → 4`
      during the print (toolhead 1 = channel 0 = spool 4 yellow, toolhead 4 =
      channel 3 = spool 5 black).
- **DECISIVE CHECK PASSED 2026-12-22:** job `00009A`
      (test_spool_assignemnt_PLA_28s.gcode, completed) history `auxiliary_data`:
      `provider: "spoolman"`, `name: "spool_ids"`, **`value: [4, 5]`**. The
      interface print-watcher reads is unchanged and now populated.
- **Usage loop also verified:** Spoolman remaining weights decremented during the
      test print (spool 4: 609.0 → 608.94 g; spool 5: 1000.0 → 999.955 g) --
      Moonraker's spoolman component counts grams down over the websocket.
- Remaining before this ticket closes:
  - [ ] print-watcher resolves the spool on the vault host (not this machine):
        check the notes for job 00009A -- `spool` link populated (2a / 1b), no new
        review item; if the vault lacks Filament notes matching "PLA Recycled"
        (yellow) / "azurefilm" (black), bare `filament` + review items on the
        stubs are expected per CONTEXT.md Spool stub rules.
  - [ ] Printer settings spot-check: RFID reader power option for slots 3/4, and
        "Require Pairing Code" on for screen sharing (Settings > Connection >
        Screen Sharing).
- Follow-up (non-blocking): file the SpoolKid feature request (option C) --
      host:port comparison or same-instance override; the strict scheme-inclusive
      string match is fragile.
- print-watcher runs on the vault host (not this machine) -- check what it wrote
      for job 000099 (empty spool_ids -> bare spool keys / review items expected)
      and whether the vault has Filament notes matching "PLA Recycled" yellow and
      "azurefilm" black (else stubs get bare `filament` + review items, per
      CONTEXT.md Spool stub rules).

**Blocked by:** 02 (done 2026-12-22) -- waiting on the test print.

**Status:** 2026-12-22 -- **decisive check PASSED** (job 00009A history
`auxiliary_data` spool_ids `value: [4, 5]`; usage loop verified via Spoolman
remaining weights). URL identities aligned on `http://spoolman.home.njensen.dk`
(option A; option B https failed the firmware check). Remaining: print-watcher
resolution check on the vault host + the two printer settings spot-checks, then
this ticket closes and 04 unblocks.

References: `print-watcher/docs/IMPLEMENTATION-PLAN.md` section 18; ADR 0006.
