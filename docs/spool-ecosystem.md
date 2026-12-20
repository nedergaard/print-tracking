# Spool ecosystem: Spoolman, spoollink, SpoolKid

How the three systems around a physical spool fit together, and the workflow for
adding one. Companion to [ADR 0006](adr/0006-spool-identity-comes-from-spoolman.md),
`system-design.md` section 18 and `CONTEXT.md` ("Spool", "Unattributed material").

Sources: live Spoolman 0.27.1 API schema (`/api/v1/openapi.json`, fetched
2026-12-20) -- **verified**; paxx12 Extended Firmware docs (Spoolman Integration
page, `docs/design/rfid.md` via PR #805) and the SpoolKid README (marko-p/SpoolKid)
-- **vendor documentation, re-verify on device after flashing**. Ongoing migration
state lives in `.scratch/u1-firmware-v2.1.2-paxx12-25/`.

## Roles

- **Spoolman** (server): the inventory database. Filaments are products, Spools are
  physical instances (CONTEXT.md vocabulary). It stores the tag-to-spool *links*
  and answers lookups. It never reads tags itself.
- **spoollink** (printer firmware component, paxx12 Extended Firmware): runs on the
  U1. Reads NFC tag UIDs at the printer's RFID readers, resolves them to a Spoolman
  spool, and sets the active spool in Moonraker.
- **SpoolKid** (iOS app): a console that talks to *both* ends -- Spoolman as its
  backend (library UI, link writing) and the printer over Moonraker (Printer tab:
  what each toolhead T1-T4 holds, and where each value came from). It supports
  three interchangeable backends (on-device library, Spoolman, FilaMan); only the
  Spoolman one matters here.

## Three distinct things -- do not conflate

1. **NDEF data on the tag.** OpenSpool JSON and similar, written by apps like
   SpoolKid. Prefill data for humans and apps. Not used for resolution.
2. **The tag's hardware UID.** Readable by any reader regardless of chip content.
   This is what spoollink reads.
3. **The link.** A server-side record "UID X belongs to spool Y". This is what
   resolution matches against.

Writing NDEF data (1) does not create the link (3): a tag can scan back readable
data while Spoolman shows no link -- the situation behind the "tags empty"
confusion during the December 2026 migration.

## The two joins

```
NFC tag              Spoolman                Moonraker             vault
  | UID                 |                       |                    |
  v                     |                       |                    |
spoollink --printer join-> spool --sets active-> [spoolman] --> history |
  (matches UID            (via tag store)       component   auxiliary_data
   in selected store)                                  spool_ids      |
                                                                    v
                                                     print-watcher reads history
                                                                    |
                                              spool --vault join-----> Spool note
                                               via extra.spool_id <-> spool-id
```

- **Printer join** -- UID to spool via the tag store (below). The card_uids to
  native-tags migration affects *only* this join.
- **Vault join** -- Spoolman spool to vault Spool note via the `spool_id` custom
  field in the spool's `extra` (value like `1a`; key must match `^[a-z0-9_]+$`, and
  extra values are JSON-encoded on the wire -- `system-design.md` section 18
  gotchas). print-watcher decodes it and matches the vault note. Unaffected by the
  tag-store migration, which is why the service needs no code changes.

A spool is fully wired only when *both* joins exist. The spools created via SpoolKid
in December 2026 had neither (`tags: []`, `extra: {}`).

## Two stores, one reader

| | `card_uids` (legacy) | native tags (Spoolman 0.27+) |
|---|---|---|
| Where | spool `extra.card_uids` | first-class `Tag` entities, listed in `tags[]` |
| UID handling | free-form string | normalized: uppercase hex, separators (`: - _` and spaces) stripped |
| Constraint | none enforced | one UID identifies exactly one spool *or* filament; conflict returns 409 with the holder's id |
| Printer default | default store | experimental, opt-in |

The printer reads **one** store, selected by `tag_store` (`card_uids` \| `native`)
in the `[spoolman]` section of `extended2.cfg` -- firmware-config, "Spoolman Tag
Storage". Apps must write the same store the printer reads; Spoolman serves both
simultaneously, so the choice is purely printer+app configuration. Switching stores
on the printer migrates existing links (Moonraker stopped meanwhile; "Retry Spoolman
Tag Migration" under Troubleshooting).

Native-tag API (verified against 0.27.1):

- `POST /api/v1/spool/{id}/tag` body `{"uid": "...", "format": "..."}` -- uid
  accepted in any shape, normalized before storing; `format` informational,
  free-form. Same pair exists for filaments.
- `DELETE /api/v1/spool/{id}/tag/{uid}` -- uid matched normalized.
- `POST /api/v1/tag/scan` -- *external readers* report scans; the response carries
  `matched_spool_id` / `matched_filament_id`. Ephemeral, broadcast over websockets.
  This is **not** the endpoint spoollink uses.
- spoollink resolution itself: matches the scanned UID against spool candidates
  fetched from Spoolman (docs mention a 1000-spool candidate limit).

## Who writes what

| Actor | Writes |
|---|---|
| SpoolKid library UI | filaments and spools in Spoolman |
| SpoolKid tag write | NDEF data onto the chip (OpenSpool JSON default; also OpenPrintTag, OpenTag3D, Anycubic ACE, ELEGOO, TigerTag) |
| SpoolKid link sync | UID-to-spool links into its enabled store(s); per firmware docs, v0.24+ supports the native store and v0.37+ auto-matches the store the printer reads -- needs a printer exposing `tag_store`, i.e. post-migration firmware. *Documented, not yet verified on device.* |
| firmware-config (printer) | Spoolman dialog Create/Assign tabs link the detected tag's UID in the printer's selected store; `SET_SPOOL` macro assigns by spool id (`SPOOL_ID: 0` clears and unlinks) |
| Spoolman web UI / API | links via the tag endpoints above; `extra` fields (`spool_id`, legacy `card_uids`) via PATCH |
| print-watcher | nothing -- read-only against Spoolman and Moonraker (ADR 0006) |

SpoolKid's store settings were located 2026-12-20 (v0.38): **Settings → Spoolman →
Tag Identity → "Identify Spools By: Tag Links"**, with the **"Spoolman Tags"**
toggle enabled. After that, SpoolKid's "Link Tag" action writes native tag links
(verified: spool 3 gained `tags: [{uid: "048E72A1832681", ...}]`); before it, Link
and Write Tag produced no Spoolman-side link. (The README also notes some
utility/recovery switches live in iOS Settings > SpoolKid.)

## Workflow: adding a spool

1. **Filament (product).** Create in Spoolman if new: vendor, material, color,
   density, diameter, temperatures. SpoolKid can pull products from the SpoolmanDB
   catalogue.
2. **Spool (instance).** Create with initial weight, lot, location; assign the
   filament.
3. **Vault join key.** Set the spool's `extra.spool_id` to the vault label code
   (`1a`...) and keep the vault Spool note in sync -- created at purchase with its
   `spool-id` complete, per CONTEXT.md; provenance lives on invoice lines.
4. **Physical tag.** Stick the NFC tag on the spool; optionally write OpenSpool
   NDEF via SpoolKid (prefill only -- not required for resolution).
5. **Printer join.** Link the UID to the spool in the store the printer reads
   (native tags after the v2.1.2-paxx12-25 upgrade): SpoolKid with its native store
   enabled, `POST /api/v1/spool/{id}/tag`, the Spoolman web UI, or the printer's own
   firmware-config Assign tab.
6. **Verify end-to-end.** Spool payload shows `tags[]` *and* `extra.spool_id`; scan
   at the printer and watch SpoolKid's Printer tab (its per-value provenance and
   tag/printer/library disagreement flags are the debugging surface); run a test
   print and check Moonraker history `auxiliary_data` for `spool_ids`.

## Reachability

spoollink runs on the printer and needs its own path to Spoolman: the docs require
"Spoolman must be reachable from the printer over HTTP", URL with scheme and port
configured under Settings > Integrations > Spoolman Integration. The homelab's
Traefik setup (permanent http->https redirect, private-CA cert) is not necessarily
compatible with the firmware's HTTP client, so a printer-scoped plain-HTTP ingress
route exists: `homelab-apps/apps/spoolman/ingress-route-printer.yaml` (ClientIP
matcher on the printer's static lease, no redirect). Whether the firmware client
supports https with the private CA is undocumented -- verify after flashing and
remove the plain-HTTP route if it does.

## Open verification items (after flashing v2.1.2-paxx12-25)

- Store setting's actual name/location on the installed build (docs track current
  builds; `tag_store` in `extended2.cfg` is the documented key).
- Whether spoollink normalizes UIDs the same way Spoolman does when matching
  candidates -- Spoolman normalizes on store and lookup, but the firmware's
  client-side comparison is undocumented. A format mismatch here would silently
  break resolution.
- Firmware HTTP client TLS support (private CA) -- decides whether the plain-HTTP
  ingress route stays.
- Moonraker side is expected unchanged: `[spoolman]` in `moonraker.conf`, history
  `auxiliary_data` `spool_ids` -- the decisive issue-03 check.
