# 01: Upgrade Spoolman to a version with native RFID tag support

**What to do:** Human task (homelab deployment). Upgrade the Spoolman instance
(`spoolman.home.njensen.dk`, app under `homelab-apps/apps/spoolman/`) from the previously
targeted 0.26.1 to a release that supports **native tags** -- the mechanism Extended
Firmware v2.1.2-paxx12-25's spoollink migrated to.

- [x] Pick the Spoolman release with native tag/NFC support; record the version.
      **Selected: 0.27.1** (native tags introduced in 0.27.0; 0.27.1 latest stable).
      Docker tag has no `v` prefix -- `ghcr.io/donkie/spoolman:0.27.1`.
- [x] Upgrade the deployment; confirm the API answers and the UI loads.
      Verified 2026-12-20: `/api/v1/openapi.json` reports version 0.27.1, API answers,
      web UI serves HTML, TLS valid without cert errors.
- [x] Confirm native tag support on the API with a linked tag.
      **Corrected 2026-12-20:** the mechanism is not an `rfid_tag` field but a `tags[]`
      array of linked `Tag` entities on the spool (and filament) payload. A Tag is a
      hardware UID normalized to uppercase hex with separators stripped; one UID
      identifies exactly one spool or filament (409 on conflict). Link:
      `POST /api/v1/spool/{id}/tag` with `{"uid": "...", "format": "..."}` (uid accepted
      in any shape; format informational, free-form). Unlink:
      `DELETE /api/v1/spool/{id}/tag/{uid}`. Readers report scans to
      `POST /api/v1/tag/scan` and receive `matched_spool_id`/`matched_filament_id`.
      **Confirmed 2026-12-20:** spool 3 carries `tags: [{uid: "048E72A1832681",
      added: "2026-12-20T11:56:20Z"}]`, written by SpoolKid's "Link Tag" after
      enabling **Settings → Spoolman → Tag Identity → "Identify Spools By: Tag
      Links" + "Spoolman Tags"** (v0.38) -- the store switches live there. Spools
      1-2 (created before the setting was enabled) still have empty `tags[]`; re-run
      Link Tag for them if their physical tags exist. Follow-up for issue 03: all
      spools still lack `extra.spool_id` (the vault join key for print-watcher).

**Incidental finding, fixed 2026-12-20:** the spoolman TLS certificate had expired
2026-11-05 because the cert-manager controller deployment had been manually scaled to 0
(git never declared this; Flux drift detection was off, so nothing reverted it; the
Certificate's Ready=True status was stale). Scaled back to 1 replica -- the cert
auto-renewed (revision 2, Not After 2027-03-20, renewal 2027-02-18). Permanent fix
authored in the `homelab-cluster` working tree (`replicaCount: 1` +
`driftDetection.mode: enabled` in `infrastructure/cert-manager/helm-release.yaml`),

**Context:** Spoolman held no data at planning time (verified 2026-12-18); the join is
established fresh on native tags. Do not bother preserving `card_uids`.

**Blocked by:** None (02 depends on this).

**Status:** done (2026-12-20) -- Spoolman 0.27.1 deployed, native tag link verified
end-to-end from SpoolKid. Vault-join key (`extra.spool_id`) tracked under issue 03.

References: release v2.1.2-paxx12-25 (native tags migration),
`print-watcher/docs/IMPLEMENTATION-PLAN.md` section 18 (Spoolman 0.26.1 gotchas),
Spoolman 0.27.1 live API schema (`/api/v1/openapi.json`, fetched 2026-12-20).
