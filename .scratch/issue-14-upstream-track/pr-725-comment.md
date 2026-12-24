# POSTED — PR #725 comment (upstream track, decision D6)

Posted on:
https://github.com/paxx12-snapmaker-u1/SnapmakerU1-Extended-Firmware/pull/725

**Posted by the owner 2026-12-24, edited before posting; verified live on the PR
page.** The text below is the pre-edit draft, kept for the record. Context:
print-tracking issue 14 design review, 2026-12-24 (ADR 0011). Owner confirmed track
(i): signal + request revival, with the agent's own draft as fallback.

---

Chiming in with a concrete use case for this PR.

I run print-watcher, a small after-the-fact poller that reads Moonraker job history
and writes per-job notes (printjob / output / usage) into an Obsidian vault,
including which physical spool each slot's grams came off. Today history's
`spool_ids` is a flat list with no slot mapping, so multi-spool jobs cannot be
attributed durably.

Verified on my U1 (Extended Firmware v2.1.2-paxx12-25, Spoolman 0.27.1, native tags):
test job `00009A` recorded `auxiliary_data` `spool_ids: [4, 5]`, and Spoolman
`used_weight` readings taken just before and just after the job differed by exactly
the per-spool grams (spool 4: 0.058 g, spool 5: 0.045 g) — so the attribution is real, 
but Spoolman keeps only a cumulative
counter, and a service polling after the fact cannot reconstruct the split. A per-job
field in `auxiliary_data`, which is what this PR adds, is exactly what I need; my 
service reads history after the fact.

Two questions about the shape:

1. Is `spool_usage` measured actuals (accumulator fed by real extrusion during the
   print), or derived from slicer estimates?
2. Does it carry per-channel identity (which spool on which toolhead), or only
   per-spool totals? My usage notes are keyed per slot, so slot→spool pairing is what
   I need most.

One practical note: this branch is based on 2.0.0 develop. Before it can run on current 
firmware it needs a rebase that preserves the `tag_store: native` work. 
Happy to test a rebased build on my U1 and report back.

Related: does the firmware persist an applied extruder map (`SET_PRINT_EXTRUDER_MAP`)
anywhere in job history? Send-time remaps would otherwise silently misattribute the
slicer-indexed per-slot metadata arrays. A record per job of the applied map would
let later readers translate or refuse.
