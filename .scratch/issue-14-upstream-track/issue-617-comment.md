# POSTED — issue #617 comment (upstream track, decision D6)

Posted on:
https://github.com/paxx12-snapmaker-u1/SnapmakerU1-Extended-Firmware/issues/617

**Posted by the owner 2026-12-24, edited before posting.** Not independently verified
— the page fetch returned a stale render. The text below is the pre-edit draft, kept
for the record. Context: print-tracking issue 14 design review, 2026-12-24 (ADR 0011).
#617 is the maintainer's own collection point for Spoolman/SpoolLink feedback; the
repo accepts no feature requests as new issues.

---

SpoolLink/Spoolman feedback from a U1 on v2.1.2-paxx12-25 +
Spoolman 0.27.1 (native tags):

The integration works for me.

My feature request, also on PR #725: please persist per-job spool attribution in
history auxiliary_data, per-slot identity, or per-spool measured grams as #725
proposes.

Today spool_ids is a flat list and Spoolman doesn't keep history over used amounts,
so a reader cannot later reconstruct which spool fed which slot; I need that for
my print-tracking Obsidian notes. #725 looks like exactly the right thing and
I would be happy to test it, if rebased onto current develop.

Secondary request: persist the applied extruder map (SET_PRINT_EXTRUDER_MAP) per job
as well. Send-time remapping silently leave the slicer-indexed per-slot metadata arrays
pointing at the wrong physical slots.
