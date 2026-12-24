# Per-slot spool identity from history, with install-note fallback

ADR 0006 recorded the multi-slot spool pairing as unknowable: history `spool_ids` is a
flat deduplicated list, and matching by position would be a guess presented as a fact.
Verified evidence on 2026-12-22 (job `00009A`, Extended Firmware v2.1.2-paxx12-25,
Spoolman 0.27.1) showed per-spool attribution is real — Spoolman `used_weight` readings taken just
before and after the job gave exact per-spool grams — but not durable: Spoolman keeps only a
cumulative `used_weight`, so a later-polling service cannot reconstruct the split.

The design review of 2026-12-24 (print-watcher issue 14, `/grill-with-docs` session
with the owner) decided the mechanism. This ADR records that decision and amends ADR
0006's consequences. The after-the-fact poller architecture is unchanged.

## Decision

- **D1 — Mechanism.** A Moonraker component persists per-slot spool identity into job
  history `auxiliary_data` at print time. print-watcher reads it after the fact on its
  next poll: no availability requirement, no live capture, no websocket subscription.
  ADR 0006's "sanctioned future work" is taken up; its rejection of live capture
  stands.
- **D2/D4 — Field-less jobs.** Jobs whose history lacks the per-slot field (all
  historical jobs, and jobs printed before the component lands) resolve the pairing
  from hand-written **spool-install notes**: one note per mounting interval, named
  `spool-install_<installed-date>_slot<N>_<spool-stem>`, tagged `3dprint/spool-install`,
  with explicit `installed`/`removed` bounds (blank `removed` = still mounted) — the
  nozzle-install pattern. Compiled once from the owner's ~100 recorded mountings
  before the milestone-5 dry run, so historical notes are written correctly the first
  time. Not hardcoded, not a monolithic table; reuses issue 06's interval resolver.
- **D5 — Resolution order and contradictions.** History field primary when present;
  spool-install notes fill gaps; when both exist and disagree, the `spool` key stays
  bare with a review item naming both records — refused, never silently resolved, never
  matched by position. Agreement or a single source produces no review item.
- **D3 — Ownership.** The agent drafts the component (spec + code, test-first against
  stubbed Moonraker parts); the owner owns deployment and merge decisions across
  firmware upgrades.
- **D6 — Upstream track.** Primary: signal and request revival of upstream PR #725
  (per-spool extrusion accumulator injecting `spool_usage` into history
  `auxiliary_data`; open, unmerged, based on 2.0.0-era develop). Fallback: the agent
  drafts our own minimal identity-only component, offered upstream as a new PR. The
  upstream repo accepts no feature requests — PRs are the proposal channel; feedback
  collects in its issue #617; there is no documented voting mechanism.
- **D7a — Grams semantics.** `extruded-grams` carries the job history's per-slot
  **slicer estimates** — the only per-slot source today; measured actuals exist only
  as a whole-job total. Every usage note renders an `assumptions` entry marking the
  grams as estimates (`method: slicer_estimate`). Revisit when the #725 diff study
  confirms whether `spool_usage` is measured actuals. Grams were never sourced from
  the gcode parse; issue 05's parser is outputs-only.
- **D7b — Remap handling.** Standing workflow rule: no send-time remapping of
  filaments to mounted slots; slice with the correct extruder assignment (same pattern
  as the `exclude_object` rule). History per-slot arrays stay slicer-indexed, so a
  remap would silently misattribute grams, spool and nozzle. Verification task: does
  the firmware persist an applied extruder map anywhere readable? If not, the D1
  component's scope extends to persist it per job in `auxiliary_data` so print-watcher
  can translate or refuse.

## Considered Options

- **A — Status quo** (bare `spool` + review item on every multi-spool job, corrected by
  hand): rejected as a permanent state — review items would persist where facts are
  now obtainable, and the vault's review-item query is the authoritative backlog.
- **B — Service-side `used_weight` bracketing** (snapshot at job start/end): rejected —
  reverses the poller architecture (needs job-start detection), 80-second prints slip
  between polls, service downtime loses the before-snapshot, delta boundaries blur at
  mid-extrusion tool changes, and per-spool grams do not map onto slot-keyed usage
  notes without amount-matching (a guess presented as a fact) or a grammar change that
  breaks nozzle-wear attribution.
- **C — Firmware-persisted history field** (chosen): durable, total coverage regardless
  of service uptime or print duration, poller architecture intact, slot-keyed grammar
  unchanged. Cost: owning Python in the printer's firmware environment — mitigated by
  the D6 upstream track and by spoollink already running there.
- **Hardcoded pairing table** (instead of spool-install notes): rejected — physical-world
  facts belong in the vault, and a second mechanism would duplicate issue 06's interval
  resolver.
- **Silent resolution of source contradictions**: rejected — a plausible wrong link is
  worse than a visible hole.

## Consequences

- **Amends ADR 0006.** The "pairing is unknowable" consequence is replaced: the pairing
  is attributable from the history per-slot field when present, from spool-install
  notes otherwise, and a review item remains only where neither answers. The poller
  architecture, the rejection of live capture, and the read-only-against-Spoolman rule
  are unchanged.
- **Supersedes plan text.** IMPLEMENTATION-PLAN.md section 4's `Spools.Resolve`
  doctrine and section 18's "slot-accurate attribution is out of scope" are superseded
  by this ADR; the plan text itself is updated when issues 04/07 are implemented
  (flagged here, not edited in this change).
- **CONTEXT.md updated**: *Unattributed material* (pairing now attributable),
  new *Spool installation* entry, *Usage* and *Nozzle wear* (grams are flagged
  estimates), *Slot* (no-remap standing rule).
- **Nozzle wear inherits the estimate nature** of per-slot grams; the grams-not-hours
  measurement decision (ADR 0003) stands.
- **New review reason** needed for history-field vs spool-install-note contradictions;
  the controlled vocabulary is owned by issue 04.
- **Open verification tasks** (agent, before issue 07 implementation): whether the
  firmware persists an applied extruder map and whether a remap rewrites
  history-metadata indexing; the #725 diff study (is `spool_usage` measured actuals,
  and does it carry per-channel identity or only per-spool totals).
- **PR #725 cannot be flashed as-is** on v2.1.2-paxx12-25: its 2.0.0-era base predates
  the native-tag store switch, so using it requires a rebase onto current develop first.
