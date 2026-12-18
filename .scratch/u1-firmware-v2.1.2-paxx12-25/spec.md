# Spec: Snapmaker U1 Extended Firmware v2.1.2-paxx12-25 upgrade + Spoolman native tags

Status: ready-for-human
Feature: u1-firmware-v2.1.2-paxx12-25
Specified: 2026-12-18, from the GitHub release
https://github.com/paxx12-snapmaker-u1/SnapmakerU1-Extended-Firmware/releases/tag/v2.1.2-paxx12-25
and the print-tracking project's spool-resolution design (ADR 0006, `docs/system-design.md`,
`print-watcher/docs/IMPLEMENTATION-PLAN.md` section 18).

## Problem Statement

The Snapmaker U1 is about to be upgraded to Extended Firmware v2.1.2-paxx12-25. That
release migrates spoollink from Spoolman's custom `card_uids` field to **Spoolman native
tags**, which is the mechanism the whole vault<->Spoolman spool join currently rests on.
The upgrade must land without silently breaking spool resolution in print-watcher, and the
project docs must stop describing the old `card_uids` mechanism.

Key fact recorded 2026-12-18: **Spoolman is running but holds no data** -- there is no
existing vault<->Spoolman link to break, so no data migration of `card_uids` entries is
needed. The join is being established fresh on native tags.

## Release highlights relevant to this project

- Migrated to Spoolman native tags from custom-made `card_uids` (requires a Spoolman
  version with native RFID tag support; print-watcher targets 0.26.1, where the tag API
  existed only on unreleased master).
- RFID reader power option for slots 3 and 4 (Snapmaker and OpenRFID detection).
- R3men Graphite heated bed option; Top Cover support (wizard, fan control, usage stats);
  Pushraker notifications; Fluidd 1.37.4 / Mainsail 2.19.0 bumps; camera flicker fix; MQTT
  certificate regeneration fix; screen-sharing pairing and 2-second E-Stop behavior
  changes. Stock firmware base 2.1.2.159.

## Impact assessment (decided 2026-12-18)

- **print-watcher code: no change expected.** The service reads
  `auxiliary_data[]` with `provider: "spoolman"`, `name: "spool_ids"` from Moonraker's
  `/server/history/list` -- that is Moonraker's built-in spoolman component, not the
  firmware's spoollink, so the native-tags migration should not alter it. Verified by
  ticket 03.
- **Spoolman deployment: must be upgraded first** to a version with native tag support;
  spool records then carry native `rfid_tag` values instead of `card_uids` entries.
- **Docs: update** ADR 0006, ADR 0007, `docs/system-design.md`,
  `print-watcher/docs/IMPLEMENTATION-PLAN.md` section 18 (incl. the "verified against
  Spoolman 0.26.1" gotchas), and the `.scratch/print-watcher-migration` issue-04
  checklist/wizard text that says tags are registered in `card_uids`.
- **No impact:** Fluidd/Mainsail bumps and Pushraker (the service polls Moonraker HTTP
  directly), Top Cover usage stats, camera fix. The MQTT cert fix matters only if homelab
  consumes the printer's broker. The screen-sharing pairing change is a printer setting
  to check (ticket 03), outside this project.

## Tickets

See `issues/` in this folder. Blocking edge: 02 is blocked by 01 (native tags need the
newer Spoolman; otherwise spoollink has nothing to resolve tags against and every job
loses its spool link).
