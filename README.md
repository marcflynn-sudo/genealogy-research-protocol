# Genealogy Research Protocol

A verification skill for delegated research — the protocol a team of AI agents ran under to reconstruct family lines from parish registers, census returns and published indexes, with every accepted claim verified against a primary record before it entered the tree.

It is written for genealogy, and the discipline transfers to any delegated research where the cost of a confident error is high.

Origin: Marc Flynn, "What Genealogy Taught Me About Running Agents" — [Oversight as Evidence, Nov 30, 2026](https://oversightasevidence.substack.com/p/what-genealogy-taught-me-about-running). The program behind it ran 490 delegated agent passes; the protocol is what kept the work honest.

## What it does

It governs how an agent (or a team of agents) conducts research on a principal's behalf: how sources are ranked, how claims are recorded, how identity decisions are made, how disagreements between records are carried, and what gets escalated to the principal for judgment. Verification first, research method second.

## The ten rules, in one line each

1. **Claim inventory first** — list every load-bearing claim before any conclusion is drawn.
2. **Delegated passes, defined in advance** — each pass has a question, a source set and an output format; a pass returns candidate claims, never conclusions.
3. **Verbatim transcription before interpretation** — transcribe the record word for word; interpretation happens on the transcription, never on a summary.
4. **Second-pass verification** — no claim enters on a single read; a second, independent pass re-reads the record itself.
5. **Confidence labels, never silently upgraded** — Proven / Strongly supported / Contested / Unresolved; a label changes only on new primary evidence.
6. **No identity merges on similarity** — same name is a candidate link, never a merge without a record that links them.
7. **Escalation discipline** — judgment calls belong to the principal, with the question, the evidence for each option, and the label each would carry.
8. **Corrections log** — errors are recorded, not buried; the log ships with the work.
9. **Privacy gate** — no living person is named or made identifiable.
10. **Audit trail** — every accepted claim is traceable to a specific record a reader can pull themselves.

The full protocol, with templates and three worked patterns, is in `genealogy-research-protocol-skill.md`.

## How to use it

Give the skill file to your agent (or team) as its operating instruction before the research starts, and require the claim inventory and the corrections log as deliverables alongside the research itself. If a claim has no second pass, it has no label above Unresolved.

## What is not in here

No family data. No names, dates, places or records from the genealogy program this protocol was drawn from — method only, publishable as written.

## Licence

Apache License 2.0 (to be added at repo creation via GitHub's licence picker — see MOVE-PLAN.md).
