# Genealogy Research Protocol — a verification skill for delegated research

Draft packaged Nov 11, 2026, for download from the Substack piece. Built from the workflow the genealogy program actually ran on: delegated agent passes over parish registers, census returns and published indexes, with every accepted claim verified against a primary record before it entered the tree. The protocol is written for genealogy, and the discipline transfers to any delegated research where the cost of a confident error is high.

---

## What this skill does

It governs how an AI agent (or a team of agents) conducts genealogical research on a principal's behalf: how sources are ranked, how claims are recorded, how identity decisions are made, how disagreements between records are carried, and what gets escalated to the principal for judgment. It is a verification protocol first and a research method second.

## When to use it

- Reconstructing a family line from parish registers, civil records, census returns, cemetery records, passenger lists or land records.
- Extending or auditing an existing tree built from compiled genealogies or online indexes.
- Any delegated historical research where two people share a name, a place, or a family, and a wrong merge would corrupt everything downstream.

## Source hierarchy

Rank every source before it is used. A claim is only as strong as the highest-ranked source that supports it.

1. **Primary records**: the register act itself (baptism, marriage, burial), the census page, the notarial contract, the land title. The image of the record, not a transcription of it.
2. **Structured indexes of primary records**: databases that transcribe and link register acts (for Québec, LAFRANCE / GenealogyQuebec). Reliable for finding records; the act image governs when the two disagree.
3. **Compiled genealogies and published family histories**: useful as maps of where to look. Never sufficient on their own for an identity decision.
4. **Crowd-sourced trees**: leads only. Treat every claim in an unsourced tree as unverified, however many trees repeat it. Repetition is not corroboration when the trees copied each other.

## The workflow

### 1. Claim inventory first

Before any conclusion is drawn, list every load-bearing claim the research depends on: names, dates, places, parentage, marriages, and the implied relationships between them. Characterizations count as claims. A claim that is not on the inventory does not get decided by accident in the course of other work.

### 2. Delegated passes, defined in advance

Research runs in passes, each with a defined question, a defined source set, and a defined output format. A pass returns candidate claims with the records that support them. A pass never returns conclusions. Wide coverage is achieved by parallel passes over different parishes, record sets or databases, each pass reporting independently so results can be compared rather than merely accumulated.

### 3. Verbatim transcription before interpretation

Every act relied on is transcribed word for word before anyone interprets it, including the formulaic passages, because the formulas carry information: "veuf de" states a prior marriage; "feu" states a death; an omitted forename is itself a fact. Interpretation happens on the transcription, never on a summary of it. Where a word is uncertain, the uncertainty is marked in the transcription, not resolved silently.

### 4. Second-pass verification

No claim enters the tree on a single read. A second, independent pass re-reads the record and confirms or contests the first reading. The second pass works from the record, not from the first pass's conclusion. This is the step that consumes most of the effort, and it is not optional: in the program this protocol is drawn from, delegated verification accounted for the large majority of all work performed.

### 5. Confidence labels, never silently upgraded

Every claim carries one label, and the label changes only when new primary evidence arrives.

- **Proven**: a primary record in hand states it directly.
- **Strongly supported**: convergent evidence from independent records, short of a single act that states it.
- **Contested**: two records or two readings disagree, and the disagreement is shown, not resolved by preference.
- **Unresolved**: the evidence has not been found, or the sources are exhausted and the gap is stated plainly.

A claim published as "strongly supported" stays that way in every later use. Labels are never upgraded in retelling.

### 6. No identity merges on similarity

Same name, similar spelling, matching spouse's name, same parish: noted as a candidate link, never collapsed into one person without a record that links them. Two people with the same name in the same region are the normal case in register research, not the exception. A merge made on similarity corrupts every generation built on top of it. Where the evidence separates two same-named people, the separation is documented with the same care as a merge.

### 7. Escalation discipline

Judgment calls belong to the principal, not the agent. Escalate with: the question stated in one sentence, the evidence for each option, the label each option would carry, and a recommendation. The principal's decision is recorded with its date and basis. Routine verification does not escalate; identity decisions, contested readings that would change the tree's shape, and any claim about a person who may be living always do.

### 8. Corrections log

Errors are recorded, not buried: the original claim, the corrected claim, the record that corrected it, and the date. The log ships with the work. A research program with no corrections log is not one that made no errors; it is one that did not record them.

### 9. Privacy gate

No living person is named or made identifiable. Recent generations are described by role and relationship only: no names, no exact dates, no locations, no photographs. Anyone who could still be living by age is treated as living. Historical ancestors are named only when long deceased and sourced from public records. Method is publishable; family specifics are not the product.

### 10. Audit trail

Every accepted claim is traceable to a specific record a reader can pull themselves: repository, collection, parish or place, act type, date, and image or folio reference where available. If a claim cannot be traced, it is not finished.

## Templates

**Claim inventory row**

| Claim | Source(s) | Highest rank | Label | Verified by second pass | Notes |
|---|---|---|---|---|---|
| | | | | | |

**Corrections log row**

| Date | Original claim | Corrected claim | Correcting record | Label after correction |
|---|---|---|---|---|
| | | | | |

**Escalation note**

- Question:
- Option A and its evidence:
- Option B and its evidence:
- Label each option carries:
- Recommendation:
- Principal's decision and date:

## Worked patterns (generalized from real cases)

- **The same-name pair.** Two men of the same name, a generation apart, married women of the same surname in the same region. An early inference assigned a burial record to the wrong man. Independent re-reads of the register images settled the assignment, and the original inference, not the record, turned out to be the error. Rule applied: no merge and no assignment on name similarity; the act's own wording governs.
- **The attractive reading.** A difficult act admitted two readings, one of which completed the line neatly. The neat reading was carried as contested until a side-by-side re-read settled it. Rule applied: a reading that conveniently completes the tree gets more scrutiny, not less.
- **The exhausted line.** One ancestor's parentage is named in no surviving source. Rather than adopt the most repeated claim in online trees, the line is recorded as unresolved, with the searches performed listed so a later researcher starts from the exhaustion, not from zero. Rule applied: absence of evidence is reported as a result, with the search documented.

## Limits

The protocol assumes records exist and are legible. It cannot manufacture a record that was never kept or did not survive, and it will leave lines unresolved where the honest answer is that the evidence is gone. It also assumes the principal's time for escalations: the judgment calls are the work, and a protocol that removes them has removed the researcher's contribution along with the researcher's errors.
