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

- [x] Firmware installed, printer rebooted. (Reported 2026-12-20: upgraded to 2.1.2.)
- [ ] `spoollink` component present in Moonraker (same check as
      `.scratch/print-watcher-migration/issue-04-wizard.sh` stage 2).
- [ ] spoollink now resolves tags via Spoolman **native tags** (not `card_uids`) --
      confirm in the firmware's spoollink config/log after a tag is presented.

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
  undocumented. Plain-HTTP path drafted 2026-12-20 in the homelab-apps working
  tree: `apps/spoolman/ingress-route-printer.yaml` -- web-entrypoint route scoped
  to the printer's IP (192.168.10.101 via ClientIP matcher, no redirect
  middleware; hostname + Traefik-VIP matchers so the firmware URL works with or
  without printer DNS). Awaiting human commit+push. Verify inter-VLAN routing
  preserves the printer's source IP (no NAT), then set the firmware URL to
  http://spoolman.home.njensen.dk (or http://192.168.70.200).
- Moonraker flow unchanged (active spool tracked in Moonraker, history
  auxiliary_data `spool_ids` as before) -- print-watcher still needs no changes.

**Why blocked:** spoollink on this release resolves tags against Spoolman native tags;
without ticket 01's Spoolman upgrade there is nothing to resolve against and every job
loses its spool link.

**Blocked by:** 01.

**Status:** blocked

References: release v2.1.2-paxx12-25; ADR 0006; `.scratch/print-watcher-migration/issues/04-spoolman-preconditions.md`;
step-by-step runbook: `../upgrade-procedure.md` (backup → upgrade → post-upgrade SSH hygiene).
