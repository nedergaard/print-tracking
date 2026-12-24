---
context-type: project
slug: print-tracking
---

# Context

Glossary for the print-tracking feature and the 3D-printing notes it writes into the Obsidian vault (`nedergaard/leandervault`, notes under `para.resources/3d/printer/`).

## Printjob

A single print run on the printer. One printjob per plate started. Identified in the vault as `printjob_<date>_<slug>` and tagged `3dprint/printjob`.

A printjob is an event: it happened at a time, on a printer, for a duration. It is not a part and not a material record.

## Output

A record that a printjob produced copies of one [[Model]]. One output per distinct (printjob x model) pair, carrying a unit count.

An output is an **event record**, not an inventory item. It states what a past print run produced; it is never decremented when a part is used, gifted, or discarded. It is immutable and fully regenerable from the printjob plus its gcode, which is what makes the service idempotent and a mis-parse fixable by deleting and re-running.

Outputs answer: "how many of model X have I printed, and when?"

Outputs are written for every terminal printjob state, not only successes; the state is recorded on the output.

Stock on hand ("what is in the drawer right now") is deliberately *not* an output. If tracked later it is a separate, aggregating note type.

## Usage

A record of material consumed by a printjob: one usage note per (printjob x [[Slot]]), carrying grams extruded, the [[Spool]] it came off and the nozzle it passed through.

The grams are the job history's per-slot slicer estimates -- the only per-slot source today; measured actuals exist only as a whole-job total -- and every usage note carries an `assumptions` entry marking them as estimates (`method: slicer_estimate`), per ADR 0011. They were never sourced from the gcode parse.

Usage is material accounting. It is *not* a record of what was produced -- that is an [[Output]]. Usage deliberately does **not** reference a Model: when a printjob prints two models from one filament, the grams attributable to each model are not knowable, and the vault's rule is to record only facts, leaving estimation to query time.

## Model

A curated note about a printable design: name, category, source URL, local folder. Tagged `3dprint/model`.

A model is curated content, authored by a human. It is not derived from a filename.

## Skinny printjob

After the split a Printjob note records only the run: printer, date, duration, and the printer-reported terminal state. It carries no model, units, filament, or grams -- those belong to [[Output]] and [[Usage]]. Every print gets the same three-note shape, including the trivial single-model single-filament case, so that there is exactly one place to look for any given fact.

## Model stub

A Model note created by the service because gcode named a model file it could not match to an existing Model. A model file is any of the extensions the slicer may load -- `.stl`, `.step`, `.stp`, `.3mf`, `.obj` -- not an STL specifically; see [[Object label]].

Tagged distinctly from a curated Model so that machine-made placeholders never masquerade as curated content and can be listed for merging.

Merging is hand work, and the accepted path is reactive: a stub is merged when it appears. A merge is not finished until the label's filename is added to the curated note's `model-files` -- without it, the same stub reappears on the next print of that model.

Matching is exact, never fuzzy: a wrong model link is unrecoverable noise in a 366-model vault, whereas an unmatched stub is visible work.

## Create-only writer

The service creates notes and never modifies one that already exists. A note's existence is the record that its source event was processed. Regenerating a note -- after a parser fix, say -- is done by deleting it and letting the service write it again.

This is what keeps [[Output]] an immutable event record while still leaving room for hand-added keys: the service simply never comes back.

## Assembly

A slicer-side grouping of several objects. When objects are grouped, the gcode reports the group's name in place of the source filenames, so model identity is lost.

An assembly is therefore *not* a [[Model]] and never becomes a [[Model stub]]. The service refuses to derive a model from a name that is not a filename, and surfaces the printjob for manual handling instead. Not grouping objects in the slicer is a standing workflow rule.

Unrelated to the vault's `3dprint/assembly` experiment notes (`assembly_*`, with their `bom:` lists): those are out of scope for this project and share only the word.

## Unattributed material

The print data attributes material to a [[Slot]] -- index, colour, type, grams -- and to nothing more physical than that. It gives a nozzle diameter but no nozzle identity, and a slot index but no spool identity.

Both gaps are now closed from outside the print data rather than by guessing at it. A [[Nozzle installation]] supplies the nozzle; Spoolman, reached through the printer's job history, supplies the [[Spool]]. Neither fact is ever inferred from the print data, which is why a [[Usage]] note leaves the key bare when no record answers for it.

The *pairing* on a multi-slot job is no longer unattributable (ADR 0011): the per-slot
spool field persisted in job history supplies it when present, and [[Spool installation]]
notes supply it otherwise. A [[Review item]] is recorded only where neither answers, and
the pairing is never resolved by position.

## Filament

A *type* of filament: a product, identified by brand, material, colour and product line, with the properties that follow from being that product -- diameter, density, temperatures. Tagged `3dprint/filament`.

A filament is not a physical thing and is never consumed. It is the answer to "what is this made of", and many [[Spool]]s may be of one filament.

The word previously meant a physical spool in this vault, which is what made `filament` on a [[Usage]] note ambiguous: the key named a product but pointed at an instance. The term now matches Spoolman's, where Filament is likewise the product and Spool the instance, so that one vocabulary spans both systems.

## Spool

One physical spool of one [[Filament]]. Tagged `3dprint/spool`, and identified by a `spool-id` such as `1a` -- the ordinal, per filament, of purchases of that filament, and a sequence within that purchase -- which is printed on a physical label stuck to the spool.

A spool's note is created at purchase, with its `spool-id` complete, so that the vault reflects inventory and filenames are stable from creation. The physical spool carries no id label until first use: it is printed and stuck when the refill is started, and a plain refill's id is matched to a physical spool only at that moment -- identical refills are interchangeable, so whichever refill is started takes a not-yet-started spool's id, and a mixed order is told apart by its filament. A refill bought bundled with a [[Master spool]] is identified from day one, because the master spool's id written on the shrink-wrap names it.

A spool bought as a refill records `spool-type: refill`: it is a bare core with no hardware of its own, and can run only on a [[Master spool]]. A spool with its own hardware records `spool-type: spool`, and is ready to use as-is with `master-spool` blank. The field is present on every spool note -- absence is not used to carry meaning, because a query cannot ask for it without a silent failure.

A spool note holds identity and provenance: what it is, when it was bought, from whom, its manufacturer lot, the NFC tag assigned to it, and the [[Invoice line]] it was bought on. It does **not** hold live state. How much remains, where it currently is, and whether it is archived are Spoolman's to know, because Spoolman is the thing being told about every gram as it is extruded.

The apparent exceptions are lifecycle -- `unopened`, `active`, `spent`, [[Off-spool]] -- and which [[Master spool]] is mounted on it, which stay in the vault because they are physical judgements a human makes, not running figures. "This spool is spent and went in the bin" and "412 g remain" are two different facts, and Spoolman can only express the second.

A spool's NFC tag is never moved to another spool. The tag is retired with the spool it was assigned to -- it may be adhered to a [[Master spool]]'s disk, but a master spool is a mounting surface and never carries an identity across refills. That is what makes its uid a permanent identity rather than one more interval to track. Tags cost pennies; an interval model costs a design.

## Off-spool

A [[Spool]] state, not a new entity: the filament is kept loose, without any spool hardware. Which spool it came from is still known -- the note keeps its identity and provenance, and only the state changes.

The remainder is kept because it may be fused onto another spool, and it is the right material for a very small model. The spool's NFC tag will be stored with the loose filament rather than discarded, so the chip follows the material out of the hardware.

## Spool stub

A [[Spool]] note created by the service because a print used a spool the vault has no note for. Tagged distinctly, like a [[Model stub]], so machine-made placeholders never masquerade as curated content.

Unlike a [[Nozzle installation]], a stub here is legitimate: Spoolman answers with the spool's material, colour, brand and diameter, so the note asserts facts rather than existing to silence a warning.

A stub never points at a stub. If the spool's product matches no [[Filament]] note exactly, `filament` is left bare and a [[Review item]] raised -- the product facts sitting on the stub are what a human needs to decide which filament it belongs to, and a placeholder pointing at a placeholder is two guesses deep.

## Purchase order

One real-world order of filament spools or master spools. Tagged `3dprint/purchase-order`, one note per order, named `purchase-order_<date>_<slug>` -- the slug is a human-chosen descriptor, present in every name, and the note name is the order's identity.

An order holds what an invoice holds at the top: `purchase-date`, `retailer`, `shipping-dkk`. No total: the sum of its lines' prices plus shipping is derived, never stored. A purchase never had an identity before -- `purchase-order-code` on a [[Spool]] is the ordinal, per filament, of purchases of that filament, so a mixed order leaves several codes and no fact tying them to one purchase, and a purchase that brought only master spools leaves none (ADR 0008).

## Invoice line

One line of an order's invoice. Tagged `3dprint/purchase-line`, named `purchase-line_<date>_<order-slug>_<line-number>`, the line number taken from the invoice. The price-bearing unit: what the seller priced is the line, so prices live on lines and nowhere else, and a line's composition is the backlinks -- the [[Spool]] and [[Master spool]] notes whose `purchase-line` points here -- cross-checked against the line's counts.

Field presence on a line is looser than on a spool note: an absent count means zero, and `refill-reference-price-dkk` is three-valued -- absent when the line brought no master spools, bare when it brought them but the plain-refill market price was never observed, filled with the fact. That is safe because line queries are presence filters, where a missing field matching nothing is the correct result; the spool-note doctrine guards against negation, which fails silently while looking valid.

Costs are estimates and live at query time: a spool item's cost and a master spool's value are computed from its line by inline queries written into the note bodies, never stored. The allocation always exhausts the line price -- spool costs and master spool values sum to what was actually paid -- and a master spool's value is clamped at zero, so a bulk discount's surplus goes back to the refills (ADR 0008).

## Master spool

A reusable pair of plastic disks mounted on a refill spool's cardboard core so that it can stand and rotate on rollers. Tagged `3dprint/master-spool`, one note per physical pair, identified by a short label such as `ms1` printed on a sticker -- the master-spool counterpart of a [[Spool]]'s `spool-id`.

A master spool is an owned asset in the [[Spool]]'s sense, not a spool: it holds no filament, is never consumed, and outlives many refills. Its note holds identity and provenance -- brand, the disk pair's weight (the tare that makes a mounted spool's gross weight meaningful), and the [[Invoice line]] it arrived on. Its purchase facts live on that line; the note carries no `acquired-with`, because naming the purchase is the line link's job and naming the refill it arrived mounted on is the spool's own `master-spool` field, set from creation.

Attachment lives on the [[Spool]] note as `master-spool`, and is edited alongside `status` but is not the same fact: a clear accompanies `spent` or [[Off-spool]], and a mount accompanies `active` only when a refill is mounted onto an owned master spool at start. A refill bought bundled with a master spool arrives mounted, inside the shrink-wrap, while still `unopened`; it is noted at purchase -- every spool's note is created at purchase with its id complete, and a bundled refill's physical spool is identified from day one as well: the master spool's id written on the shrink-wrap names it, which a plain refill's indistinguishable siblings cannot do for each other -- so its spool note is born with the field already set, and the free count is never wrong. The master spool's own label is printed only at unpacking: a sticker cannot go through shrink-wrap. A bundled refill is started before a plain refill of the same filament -- a standing practice: starting the plain refill would tie up a second master spool on one filament type. Availability is therefore derived, never stored: a master spool is free when no spool links it, or only a spent or off-spool one does. A refill is ready to use as-is when its spool is `active` and links a master spool; a spool with its own hardware is ready without one. Only current attachment is recorded -- no mounting history, no reuse count -- because no question yet needs one.

Prices live on invoice lines, never on spool or master-spool notes. A line that brought master spools carries `refill-reference-price-dkk` -- absent when it brought none, bare when it brought them but the plain-refill market price was never observed, filled with the fact -- and the premium, the line's price minus its refills' reference price, is each master spool's estimated marginal value in that purchase. It is computed at query time, clamped at zero -- a bulk discount is not a payment to take the spools -- and never stored.

## Drybox

A dry-storage container for filament spools: a physical box, an owned asset in the [[Master spool]]'s sense. It holds no filament itself, is never consumed, and outlives the spools stored in it. Tagged `3dprint/drybox`, one note per physical box, named `drybox_<label>` and identified by a short label such as `db1` printed on a sticker -- the drybox counterpart of a [[Spool]]'s `spool-id` and a [[Master spool]]'s label.

A drybox note holds identity and placement, and nothing live: `label`, `location` (where the box itself sits -- a human-maintained physical judgement, present on every drybox note, bare when unknown), and `capacity-spools` (the unit is in the key name, per the `diameter-mm` convention). It carries no `purchase-line` -- provenance for the box is deliberately not tracked -- and no lifecycle status, because a field exists only when a query asks for it (ADR 0009).

Which [[Spool]] is inside a drybox is not a vault fact. A spool's location is live state and Spoolman's to know, so Spoolman's spool `location` names the drybox label (`db1`) and the two systems join on that label. The box's own `location` says where the box is, which Spoolman cannot hold because it has no container entity. "Where is spool X" is a Spoolman query, "where is db1" a vault query, and the compound answer joins the two at query time rather than copying live state into the vault. No humidity or desiccant telemetry is recorded anywhere; drying stays dated prose on the [[Filament]] note.

Which filaments want a drybox is a product property and lives on the [[Filament]] note as `storage: drybox`, never as a list on the drybox. Whether a drybox's upgrade is complete is [[Drybox part]] status, derived at query time, never stored.

## Drybox part

One item required to complete a [[Drybox]] upgrade: a printed part or a purchased part. Recorded as an entry in the drybox note's `printed-parts` or `purchased-parts` list, one entry per physical unit -- four rollers are four entries, each with its own `status`. Both keys are present on every drybox note, empty when there are none, because an absent key silently matches nothing in a query.

A `printed-parts` entry links the [[Model]] to print (`model`) and carries `status`; a `purchased-parts` entry carries a `name` and `status`, with no provenance. `status` is a stored fact from a controlled set: `needed`, `ordered`, `printed`, `bought`, `mounted`, `not-needed`. `mounted` is terminal for the box; `not-needed` covers the either/or case -- rollers printable or buyable: fulfill one, mark the other `not-needed`.

The status is authoritative for the box and is not derived from [[Output]]: an Output is an immutable event, never decremented, and which printed part is allocated to which box is a human judgement, so "a base was printed" and "db1's base is done" are two different facts, and the per-box status is the one that is not derivable. There is no cross-check and no review item -- the service never writes drybox notes; the fields are hand-maintained like a spool's `status`.

Derived at query time, never stored: per-box "what's missing" (entries whose status is neither `mounted` nor `not-needed`), "box complete" (every entry in both lists `mounted` or `not-needed`), and "do I need to print more parts for dryboxes" (`printed-parts` entries with `status: needed`, grouped by `model` across all dryboxes).

## Print outcome

The outcome of a printjob, drawn from a controlled set: success, cancelled, failed.

Outcome is distinct from *cause*. A cause of failure ("bed adhesion", "layer shift") is recorded separately and is only ever written by a human; the service knows outcomes, not reasons. Historically the two were conflated into a single free-text field, which is why the vault holds both `bed-adhesion` and `failed_bed-adhesion` as if they were outcomes.

## Printer job

The printer's own record of a print run, with its own sequential identifier. A [[Printjob]] note names the printer job it was derived from, which is what lets the service tell an already-recorded run from a new one -- and lets a human delete a note to have it rebuilt.

## Printjob slug

The name shared by the three notes a print run produces, of the form `<date>_<model-stem>_<job-id>` behind a note-type prefix: `printjob_2026-09-05_gridfinity-ext-cup-1x1_000050`, with `usage_...` and `output_...` built on the same stem so that a run's notes sort together.

A slug is a pure function of the [[Printer job]] alone, and the printer job's identifier is always part of it -- never appended only on collision. Two runs of the same model on the same day are ordinary, and the vault already holds pairs that differ by nothing but the slicer's duration suffix, so a name built from model and date is not unique. Appending the id unconditionally means no collision-handling path that fires only on rare inputs, and no run whose name depends on what was printed before it.

A slug is not the gcode filename. The filename is recorded verbatim on the [[Printjob]]; the slug is derived from it by stripping the slicer's `<profile>_<material>_<duration>` suffix and a trailing copy count. Those tokens are dropped because the facts they carry are recorded as keys elsewhere -- duration on the [[Printjob]], copies as units on the [[Output]] (see [[Instance]]) -- and a filename is the wrong place to keep a fact twice. A gcode name that is not slicer-shaped is kept whole rather than guessed at; the appended id keeps it unique regardless, which is what makes that fallback safe.

## Slot

A filament position on the printer, numbered. The printer has four, each with its own nozzle, so a slot identifies both the material path and the nozzle that wore.

Print data attributes material to slots, never to spools or nozzles. A slot is therefore the most precise thing the printer itself reports, and both [[Spool]] and nozzle identity have to be resolved against records kept outside the print data. See [[Unattributed material]].

The printer's own vocabulary, and the vault's older nozzle prose (`Installed in tool 2`), call this a *tool*. It is the same numbered position; `slot` is the canonical term.

The slicer's extruder assignment must match the physical slots: send-time remapping of filaments to mounted slots is a standing workflow prohibition (ADR 0011), because job-history per-slot arrays stay slicer-indexed and a remap would silently misattribute grams, spool and nozzle. Like `exclude_object`, this is a standing requirement of the workflow, not an optional nicety.

## Instance

One physical copy of an object on the plate. The slicer emits one instance definition per copy, which is what makes the `units` on an [[Output]] a counted fact rather than an estimate -- but only when object-exclusion output is enabled in the slicer profile. That setting is a standing requirement of the workflow, not an optional nicety.

## Object label

The name the slicer gives an object on the plate. It is the only link back to a [[Model]], and it is not a clean filename:

- The slicer appends a numeric disambiguator *after* the extension when two objects share a name, so two labels may denote one model. A trailing number is stripped only when what remains still ends in a model-file extension, so that a model genuinely named with a trailing number survives intact.
- A label with no model-file extension is not a filename and therefore not a model -- a CAD primitive or an [[Assembly]]. Having an extension is the signal the service keys on; no output is written for a label that lacks one.

## Nozzle installation

A human-written record that one physical nozzle occupied one [[Slot]] of one printer over one interval. One note per installation, tagged `3dprint/nozzle-install` and named `nozzle-install_<installed-date>_slot<N>_<nozzle-stem>`.

An installation is an interval, not an event: it carries an `installed` and a `removed` bound, and a blank `removed` means the nozzle is still in. Time of day is optional and local; a bare date means midnight. The end bound is recorded explicitly rather than implied by the next installation in the same slot, because an implied end makes a slot's last known nozzle cover all future time -- an unrecorded swap would then be attributed silently to the wrong nozzle, whereas an explicit end leaves a gap that can be seen and reported.

An installation is the only source of nozzle identity: the print data names a slot and a diameter, never a nozzle. It is never written by the service -- unlike a [[Model stub]], there is no fact available from which to derive one, so a missing installation is reported rather than papered over.

An installation is not a wear record. Wear remains a sum of grams over the [[Usage]] notes that link a nozzle; see [[Nozzle wear]]. Nothing stores a wear total, and an installation's interval is never used to compute one.

Contradictory records -- two installations covering one slot at one moment, or one nozzle in two slots at once -- are refused rather than resolved, on the same grounds as exact [[Model]] matching: a plausible wrong link is worse than a visible hole. The refusal is recorded on the [[Usage]] note as a [[Review item]] naming the records that conflict, so that the hole is visible where the work happens.

## Spool installation

A human-written record that one physical [[Spool]] occupied one [[Slot]] of one printer over one interval. One note per mounting, tagged `3dprint/spool-install` and named `spool-install_<installed-date>_slot<N>_<spool-stem>` -- the spool counterpart of a [[Nozzle installation]].

An installation is an interval, not an event: it carries an `installed` and a `removed` bound, and a blank `removed` means the spool is still mounted. The end bound is recorded explicitly rather than implied by the next installation in the same slot, because an implied end would silently attribute an unrecorded swap to the wrong spool, whereas an explicit end leaves a gap that can be seen and reported.

It is never written by the service. Its role is fallback (ADR 0011): the per-slot spool field in job history is primary when present, and a spool installation supplies the slot-to-spool pairing for jobs whose history lacks that field -- historical jobs, and jobs printed before the firmware component lands. Contradictory records -- two spools in one slot at one moment, or one spool in two slots at once, or a spool installation that contradicts the history field -- are refused rather than resolved: the [[Usage]] note keeps a bare `spool` key with a [[Review item]] naming the records. The notes are compiled once from the owner's mounting record before the milestone-5 dry run, drafted by the agent from that record for owner verification.

## Nozzle wear

Wear is measured in grams extruded through a nozzle, not hours run.

Per-nozzle *time* is not available: the printer reports one duration for the whole job, and a job spreads across up to four nozzles, so attributing that duration to a nozzle would over-count it once per slot. Grams per slot is the history's per-slot slicer estimate, flagged as an estimate on the [[Usage]] note (ADR 0011), and excludes travel, heating and idle time, during which no material passes through the nozzle at all.

Whole-job durations stay on the [[Printjob]] and are never copied onto [[Usage]].

A [[Nozzle installation]] is not part of this measurement. It attributes grams to a nozzle; it never measures them.

## Review item

A machine-written statement that a human needs to look at a note: `needs-review: true` alongside a `review` list of `{field, reason, candidates}`, where `reason` comes from a controlled vocabulary and `candidates` names the possibilities when there are any.

A review item is not an assumption. An `assumptions` entry says *we inferred this and it may be wrong*; a review item says *we know we do not know*, or *we do know and we doubt it*. The second case is why a review item may sit on a note whose field is populated: a cross-check that disagrees -- Spoolman naming one material where the gcode profile names another -- is the only signal that an otherwise plausible link is silently wrong, which is the failure this vault most wants to catch.

Review items live in the note rather than in a log because the vault is where the work gets done. A single query over `needs-review` is the whole backlog; a warning in a log nobody reads is not a work item at all.

Clearing one is a human act: fill the field in, delete the block. The service never revisits a note, so it never clears its own review items -- see [[Create-only writer]].

## Census

An exhaustive scan of the vault for one fact: every note carrying a given key, and every distinct parsed value of it -- not a sample. The 2026-10-09 census found 210 notes carrying `status-print` and 11 distinct parsed values; a value that enters the vault after the census is absent from the operator-authored map and the tool refuses on it. The migration's censuses (filament tuples, spool statuses, `#3dprint/filament` references) are produced by `pw census list-*` and must be covered completely by the maps the operator authors from them.
