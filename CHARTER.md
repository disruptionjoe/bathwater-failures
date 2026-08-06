# bathwater-failures — CHARTER

**Status: RATIFIED by Joe in direct chat, 2026-08-05**, in five chunks.
Supersedes the draft of the same date. Commission: WI-145
(`portfolio/commissions.yaml`, canonical owner `system-attention`).

**Repository:** `bathwater-failures` · **public** · **NBL Research Domain**.

**Architecture placement** (post-OUT-018, verified 2026-08-05): domain
truth lives in the repository. The **lane manifest** and
**operating-architecture extension** are schema-validated canon objects
(`system-canon/contracts/lanes/lane-manifest.schema.json` v1.0;
`.../operating-architecture/operating-architecture-extension.schema.json`
v1.0). The **registry row** lives in
`system-operations/maps/repository-contract-registry.yaml`. **Execution
records** live in System Runtime. Sections 3–4 below are the ratified
SOURCE CONTENT for those canon objects, not the objects themselves.

---

## 1. Identity and thesis

The name is a hook, not a description. The failure it names is throwing
out something valuable along with what deserved discarding — or never
looking for it, because a presupposition ruled out the search.

The work is characterizing what a cross-domain relationship actually is,
from useful analogy up to identity of object. **The value concentrates in
informative difference:** what two things share is often the least
interesting thing about them, and the sharpest results say precisely how
and where two things stop being the same.

### What it produces — three kinds of finding, all first-class

- **What something is.** This mechanism's mathematics is *that* object —
  checkable inside one domain by someone with no cross-domain expertise.
- **How two things relate.** Same object; same object up to a named
  invariant; dual; specialization; shared method; parallel conclusions
  from disjoint premises; or nothing beyond resemblance. Each stated with
  the structure that witnesses it.
- **What was looked for and isn't there.** A pattern searched for
  systematically across a stated denominator and found absent, with the
  obstruction named. This is a result, not a gap.

### Who it serves

The expensive part of cross-domain work is finding out whether a question
has already been answered. This makes that a lookup — including the
negative answers, which save as much work as the positive ones.

Machine-readability is a requirement, not a nicety. How rows are found is
an operating decision, deliberately not fixed here: the 2026-08-05 stress
test killed indexing-by-shared-object as the organizing principle,
because the best results connect things that share **no** object.

### Non-standing, and what this is not

This repository characterizes correspondences, not programs. It holds no
authority over any research repository and its characterizations imply no
ranking of them. It is not a physics program — sibling members keep full
research authority and are cited by pointer, never absorbed. It is not a
claim generator. It is not a simulation-hypothesis vehicle.

---

## 2. Purpose, Passion, Practice

Inherited from and serving the NBL Research Domain Constitution
(ratified 2026-07-22), not invented here.

**Purpose.** Make cross-domain correspondence a checkable claim rather
than a rhetorical move, so ambitious research can borrow across fields
without borrowing error. NBL's purpose is discoveries worthy of the
highest honors; this repository serves it by making one specific move —
*"that field already solved this"* — verifiable rather than asserted. Its
deliverable is a public record of which correspondences hold, which fail,
precisely how, and which were never looked for because a presupposition
ruled out the search.

**Passion.** Test whether publishing the failures in typed detail earns
more than publishing only the wins. NBL's passion already names
willingness to abandon attractive ideas that do not survive; this is
where that willingness becomes legible to outsiders rather than internal.
If the bet is wrong, the evidence will be in this repository's own
record, which is the point.

**Practice.** Two loops. **Internally:** decompose a domain before
matching; state each candidate as one theorem with no domain vocabulary;
run divergent work blind; record every characterization with the
structure that witnesses it and the check that could kill it.
**Outwardly:** this repository is a **producer of methodological
evidence, not an owner of methodological conclusions** — recurring
methods, failures, and epistemic observations feed AI Epistemology, per
NBL's own practice clause. It does not claim the method as its
contribution.

---

## 3. North Star

The North Star is the `purpose` of the `north_star: true` lane, per the
lane contract. Ratified text:

> Establish what cross-domain mathematical correspondences actually
> hold — including which fail, precisely how, and which were searched for
> and found absent — each stated with the structure and evidence that make
> the work checkable.

**Progress measure.** Coverage against a declared target set; the split
between characterizations whose check has been **retired with a result**
versus merely **named**; the count of located absences; and the count of
characterizations that have been attacked and survived.

*Dropped:* attachments-per-object as a compounding meter. The 2026-08-05
stress test measured 1.19 and killed the thing it was meant to measure.

---

## 4. Lanes and operating contracts

**Two lanes at v0**, the schema minimum, per the system council's
overbuild finding.

- **Lane 1 — progress, `north_star: true`.** Establish what
  correspondences hold, at checkable grade. Purpose as §3.
- **Lane A — stewardship.** Keep the ledgers honest, the vocabulary
  non-drifting, and the pointers alive.

**No publish lane and no editions at v0.** A lane describing an activity
nobody currently performs is decoration. Publication becomes a lane when
this program decides to publish — that decision is ours to make and is not
waiting on anything outside it.

**`channel_contract_refs: []`** — deliberately empty, matching mature
sibling practice. Channels are declared when a repeated shape of work
actually exists, not in advance.

**Everything else inherited** from the lane contract: governed admission
posture; domain-standard `forbidden_outputs` (another owner's canon or
authoritative state; automation enrollment, activation, cadence, trigger
or scheduler state; external action without exact direct-chat
authorization); execution posture and control per schema.

---

## 5. Guards

Boundaries are **inherited by reference** — member sovereignty from the
NBL constitution, forbidden outputs from the lane manifest. Restating
them here would create a second copy that can drift.

What follows is only what is specific to this repository.

1. **Characterizations are made by this program's own process**, which is
   stated in full so a reader can check the work rather than trust it. Per
   NBL's constitution, methodological *conclusions* belong to AI
   Epistemology; this repository produces evidence, not conclusions.
2. **Every gate checks form; none checks truth.** Well-formed rows with
   fabricated citations would pass everything and be worse than nothing,
   because they would be credible. Mitigation: every citation carries a
   quoted snippet, and sampled rows are checked against sources by
   someone who did not write them.
3. **The named degeneration:** the record of what failed becoming a
   record of what *nearly* succeeded. Watch the ratio of located absences
   and hard negatives to positive characterizations; if it falls, the
   discipline is slipping.

---

## Provenance

Built 2026-08-03/05 as `Q-0076` in `joe-thinking-wiki` (18 files);
migrating with pointers left behind. Parent thread: the
game-engine-as-physics-lens capture (2026-07-27) and the
consensus-architecture question that followed. Ratification informed by
Joe's Advisory Council (13 lenses), a Science Council pass, a System
Council pass, and a schema stress test whose two preregistered kills both
fired. All prior characterizations and fences travel with their rows.

## Standing up: what is ready and what is owed

**Ready on repository creation:** this charter; the lane manifest emitted
from §3–4 and validated; the registry row (public, NBL, active); the
corpus migration with wiki pointers.

**Owed before the corpus is re-expressed:** a row schema that survives
the stress test's two kills — it needs a **third row kind** for
absence-against-a-denominator, plural `lineage`/`check`/`relation`, and
resolution of the four dead and four missing fields the test identified.
The stress test's own kill condition stands: any row needing a field the
schema lacks kills the schema as specified.
