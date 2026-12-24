# 02: Upgrade Snapmaker U1 to Extended Firmware v2.1.2-paxx12-25

**What to do:** Human task (printer). Install
https://github.com/paxx12-snapmaker-u1/SnapmakerU1-Extended-Firmware/releases/tag/v2.1.2-paxx12-25
on the U1 and reboot. **Current build (learned 2026-12-20): 2.0.0-paxx12-24** -- an older
Extended Firmware, not stock; it predates the native-tags migration (PR #805), so any
spoollink on it resolves via `card_uids` only and exposes no `tag_store` setting for
SpoolKid v0.38's auto-store-matching to detect. New release's stock base is 2.1.2.159.
**Target confirmed (2026-12-20):** human will install the tagged **v2.1.2-paxx12-25
pre-release** (not a nightly) -- re-verify setting names/locations after flashing;
this tagged build is the reproducible reference for the issue-03 acceptance test.

- [x] Firmware installed, printer rebooted. (Reported 2026-12-20: upgraded to 2.1.2;
      confirmed 2026-12-21 via Moonraker `/printer/info`: `software_version:
      "2.1.2-paxx12-25"`, state `ready`.)
- [x] `spoollink` component present in Moonraker (same check as
      `.scratch/print-watcher-migration/issue-04-wizard.sh` stage 2).
      **Confirmed 2026-12-22:** `/server/info` components list carries `spoolman`
      and `spoollink`; moonraker.log shows both loaded and
      `spoollink starting (spoolman: http://192.168.70.200, tag store: native)`.
- [x] spoollink now resolves tags via Spoolman **native tags** (not `card_uids`) --
      confirm in the firmware's spoollink config/log after a tag is presented.
      **Config confirmed 2026-12-22:** `extended2.cfg` `[spoolman]` carries
      `host: http://192.168.70.200` + `tag_store: native`; log shows spoollink
      connected to Spoolman over the plain-HTTP Traefik route (websocket
      connected, `field filament/variant: exists` -- the >= 0.27.0 native-tag
      check passed). Resolution of an actual tag happens at assignment/scan --
      verified by issue 03's test print.

**Pre-flight findings from the firmware docs + PR #805 (2026-12-20):**
- The printer reads only ONE tag store, picked under **Spoolman Tag Storage** in
  firmware-config (`tag_store: card_uids|native` in `[spoolman]` of `extended2.cfg`;
  card_uids is the default, native marked experimental; docs may describe a newer
  release than v2.1.2-paxx12-25 -- verify on the flashed printer). A tag linked only
  as a native tag will NOT resolve while the printer reads `card_uids`.
- Apps must use the same store as the printer. SpoolKid settings located 2026-12-20
  (v0.38): **Settings → Spoolman → Tag Identity → "Identify Spools By: Tag Links"**
  with the **"Spoolman Tags"** toggle -- after enabling it, SpoolKid's Link Tag
  writes native tag links (verified on spool 3, uid 048E72A1832681). Before the
  toggle was on, Link/Write Tag produced no Spoolman-side link. The printer-side
  store setting (firmware-config → Spoolman Tag Storage) still needs verifying =
  native.
- Tag linking can be done from the printer itself after flashing: the firmware-config
  Spoolman dialog's Create/Assign tabs link the detected tag's UID in the selected
  store (alternative to the API link in ticket 01).
- Reachability: docs require "Spoolman must be reachable from the printer over HTTP"
  (URL with scheme+port set under Settings > Integrations > Spoolman Integration).
  Our Spoolman is behind Traefik with a permanent http->https redirect and a
  private-CA cert; whether the firmware client supports https + private CA is
  undocumented. Plain-HTTP path: `apps/spoolman/ingress-route-printer.yaml` in
  homelab-apps -- committed as 841e26b, pushed, and **confirmed live in the cluster
  2026-12-21** (IngressRoute `spoolman-http-printer`, web entrypoint, ClientIP-
  scoped to 192.168.10.101, no redirect middleware; live spec matches the file).
  Inter-VLAN source-IP preservation **verified 2026-12-22**: the spoollink
  websocket connected through the ClientIP-matched route, which is only possible
  if the printer's real source IP arrived intact (no NAT on this path). The
  firmware URL is now `http://spoolman.home.njensen.dk` (option A; see issue 03).
- **Decision 2026-12-21 (human): narrow RouterOS 7.x firewall opening instead of a
  new "IoT-trusted" VLAN.** The printer needs exactly one flow: 192.168.10.101 ->
  192.168.70.200 tcp/80 (Traefik web entrypoint -> plain-HTTP Spoolman route).
  Drafted rule (place before the IoT->servers drop; return traffic rides the
  established/related accept):

  ```
  /ip firewall filter add chain=forward action=accept connection-state=new \
      protocol=tcp src-address=192.168.10.101 dst-address=192.168.70.200 dst-port=80 \
      comment="print-tracking: U1 -> Spoolman via Traefik (plain HTTP)" \
      place-before=<IoT->servers drop rule>
  ```

  No NAT between the IoT VLAN and VNET70 (the Traefik route's ClientIP matcher
  depends on the printer's real source IP). Awaiting application on the router,
  then the firmware-config steps above. Prefer the IP URL over the hostname to
  avoid a printer-side DNS dependency.
- **Diagnosis 2026-12-21 (after the router rule was applied):** the router rule
  works (counter incremented, response returned) but the printer's curl got
  **404 from Traefik** -- Host matched, ClientIP did not. Root cause: the
  traefik Service had `externalTrafficPolicy: Cluster`, so kube-proxy SNATs
  external traffic and Traefik sees the node IP, never the printer's --
  ClientIP matchers cannot work. Fix authored in homelab-cluster
  (`infrastructure/traefik/helmrelease.yaml`, working tree 2026-12-21):
  pin chart 42.3.0 (43.x schemas reject the file's legacy values keys --
  the HR was already failing reconciliation on 43.3.1), convert values to
  `service.spec` shape, add `externalTrafficPolicy: Local`, pin the VIP via
  `metallb.io/loadBalancerIPs: 192.168.70.200` annotation (default-pool is a
  32-IP range). Landed 2026-12-22: HR Ready on pinned 42.3.0, Service shows
  `externalTrafficPolicy: Local`. Router masquerade check **closed by evidence
  2026-12-22**: the spoollink websocket connected through the ClientIP-matched
  plain-HTTP route -- only possible if the printer's real source IP arrived
  intact, so the router does not NAT this path (a NAT would have produced the
  404 seen before the cluster fix).
- Moonraker flow unchanged (active spool tracked in Moonraker, history
  auxiliary_data `spool_ids` as before) -- print-watcher still needs no changes.

**2026-12-21 verification findings (run against Moonraker :7125):**
- Advanced Mode is on: `http://192.168.10.101/firmware-config/` answers 200.
- Spoolman Integration is NOT yet configured on the printer: `[spoolman]` in
  `extended/extended2.cfg` is empty (the file ends at the section header);
  `moonraker.conf` has no `[spoolman]`/`[spoollink]`; the `/server/info` components
  list has no `spoolman`/`spoollink`; `/printer/objects/list` has zero spool
  objects (222 objects total).
- Authoritative docs fetched at the v2.1.2-paxx12-25 tag (saved next to this issue:
  `nfc_spoolman_setup.main.md` -- identical to the tag version,
  `nfc_spoolman_setup.v2.1.2-paxx12-25.md`, `spoolman.md.v2.1.2-paxx12-25.md`,
  `design-spoolman.md.v2.1.2-paxx12-25.md`, `afc-lite.md.v2.1.2-paxx12-25.md`).
  Key facts for our setup:
  - `spoollink` is a Moonraker component loaded from a `[spoollink]` section that
    firmware-config renders from `tag_store` in `[spoolman]` of `extended2.cfg`;
    it drives Moonraker's built-in `spoolman` component (active-spool tracking ->
    history `auxiliary_data` `spool_ids`), so print-watcher's interface is unchanged.
  - The **Spoolman Tag Storage** setting appears in firmware-config once Spoolman
    Integration is enabled; default `card_uids`, native experimental; native needs
    Spoolman >= 0.27.0 (ours: 0.27.1, checked by spoollink via `GET api/v1/info`).
  - Switching stores runs `spoollink_migrate.py`, which moves `card_uids` links;
    our spools have zero `card_uids` entries (all links already native), so the
    switch has nothing to move and existing native links stay untouched.
  - SpoolKid from v0.37 turns on the store the printer reads and copies links into
    it -- keep app and printer on the same store (ours: native).
  - Interim spool assignment without reader hardware: `SET_SPOOL_ID CHANNEL=0
    SPOOL_ID=<id>` (macro provided by the integration itself, with or without
    AFC-Lite).
  - The baze reader (this project's `snapmaker-u1-drybox-nfc-reader`) has Full
    SpoolLink support -- reports the UID for every detected tag (UID-only mode by
    default), so it will resolve via native tags once the hardware is ready.
  - AFC-Lite is a Fluidd/Mainsail UI stub only; `extended/klipper/afc.cfg` is
    already present on the printer. Not part of the resolution chain.

**Remaining human steps (DIY in firmware-config, http://192.168.10.101/firmware-config/):**
1. **Settings > Integrations > Spoolman Integration**: set to **Enabled** and enter
   the Spoolman URL `http://spoolman.home.njensen.dk` (or `http://192.168.70.200`)
   -- the plain-HTTP Traefik route scoped to the printer's IP (no redirect
   middleware). The printer validates reachability before saving; Klipper and
   Moonraker restart themselves. (From other hosts the route correctly 301s to
   https -- the ClientIP matcher only exempts the printer's IP, so the decisive
   reachability test is the firmware's own check on save.)
2. **Spoolman Tag Storage** (appears once enabled): set to **Spoolman native
   tags**. The migration will find no `card_uids` links to move.
3. **Filament Detection**: leave as `snapmaker` for now -- no reader hardware is
   active yet (Baze readers in build; SpoolKid on iPhone is the interim scan
   path). Revisit when the Baze hardware lands.
4. Interim spool assignment until readers exist: `SET_SPOOL_ID CHANNEL=0
   SPOOL_ID=<id>` from the Fluidd/Mainsail console, or the SpoolKid scan flow --
   verify what SpoolKid pushes to the printer.

After these, re-run the issue-03 checks.

**Why blocked:** spoollink on this release resolves tags against Spoolman native tags;
without ticket 01's Spoolman upgrade there is nothing to resolve against and every job
loses its spool link.

**Blocked by:** 01 (done 2026-12-20); router rule applied 2026-12-21; Traefik
`externalTrafficPolicy: Local` fix landed 2026-12-22 (HR Ready on pinned 42.3.0).

**Status:** done (2026-12-22) -- firmware verified, printer-side Spoolman
integration configured and connected end-to-end (spoollink loaded, native tag
store, Spoolman websocket connected through the plain-HTTP route). Remaining
verification of actual spool resolution is issue 03's test print.

References: release v2.1.2-paxx12-25; ADR 0006; `.scratch/print-watcher-migration/issues/04-spoolman-preconditions.md`;
step-by-step runbook: `../upgrade-procedure.md` (backup → upgrade → post-upgrade SSH hygiene).
