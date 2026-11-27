# Investigation Lifecycle: From Intake to Courtroom

> **Independent, unofficial study resource.** CHFI, EC-Council, and other
> credential or product names are trademarks of their respective owners. This site
> is not affiliated with, endorsed by, or connected to EC-Council. It contains no
> official courseware, no lab reproductions, no exam dumps, and no copyrighted
> vendor material.

> **Authorised evidence only.** Every activity discussed here assumes evidence
> you own, hold under a written mandate, or are expressly authorised to examine.
> This article covers legal authority, custody, reasoning, documentation, and
> defence. It contains no commands, acquisition procedures, evidence-alteration
> steps, anti-forensics instructions, password or key recovery methods, covert
> tracking, or surveillance guidance. It is education, not legal, financial, tax,
> or regulatory advice. Certification terms change; verify current details on the
> official page on the date you decide.

---

## Learning objectives

After working through this article you should be able to:

1. Name each phase from intake through review
2. Explain what may change if phases are reordered
3. Write an intake note that separates request from conclusion
4. Apply preservation logic before examination
5. Distinguish acquisition from examination
6. Connect a hypothesis to evidence and counter-evidence
7. Recognise when a case needs escalation rather than more analysis
8. Close a case with a reviewable record

The objectives are written as observable outcomes: each ends in a document, a
decision, or a labelled statement you can hand to a reviewer. They are not a
memory test for tool names. If you can meet them without opening a command
reference, you already hold the portable part of forensic practice. Return to
this list before the practice section and mark each item Yes, Partial, or No.

---

## The short answer, and why the longer one matters

A lifecycle is a set of gates, not a checklist to race through. Order protects evidence and makes later claims defensible.

First, a certification is a **sample of work**, not a whole person. It can
support a statement about a bounded, assessed exercise. It cannot prove
authority to examine someone else's device, familiarity with your local law, or
the quality of a report nobody has reviewed.

Second, the brand moves. When the official page was checked on 27 Nov 2026, it
presented the CHFI program with current wording and linked policies. That is a
**dated observation**, not a permanent entitlement. Exam logistics, prices,
validity wording, renewal paths, CPE or CPD figures, question counts, pass marks,
and domain weights are deliberately not restated as fact here. Verify each one
on the [official EC-Council page](https://www.eccouncil.org/certification/computer-hacking-forensic-investigator/) on the day it matters.

Third, the market is loud. Vendor pages, training sellers, learner stories, and
social posts all carry claims. They describe someone's experience or promotion,
not your result, an employer's rule, or a court's standard.

A defensible one-sentence answer:

> CHFI is a vendor-backed digital-forensics credential whose value lies in the
evidence handling, reasoning, and reporting it represents; its current terms must
be verified on the official EC-Council page, and it never replaces legal
authority, chain of custody, or judgment.

Keep all three clauses. Most bad advice comes from dropping one: the badge
becomes a person, the dated observation becomes a permanent rule, or a marketing
claim becomes a budget decision.

---

## What you will actually study

Searchers rarely want a trademark summary; they want to know what the work is
made of. For this topic, a fair answer is a set of **technical questions you can
answer** and **artefacts you can produce**, not a list of tool names. Every area
below is framed as question -> evidence -> defensive lesson. The mechanics belong
to official training and to labs you own or are mandated to examine; this site
stays with the judgement around them.

| Study area | Technical question you should answer | Artefact that shows learning | Defensive lesson |
|---|---|---|---|
| Intake | What was asked, by whom, and with what deadline? | Intake note with named requester | Start with the question, not the tool |
| Documentation | What was seen before anything changed? | Scene notes, photographs, timestamps | Record before you move |
| Preservation | What must be protected from change? | Preservation plan and stop rules | Preservation precedes examination |
| Acquisition | How was a defensible copy made? | Acquisition record with hash and authority | Copy once, document always |
| Examination | What does the copy show under a stated question? | Hypothesis table and claim labels | Analysis answers the intake question |
| Review | Could another examiner follow the same path? | Peer-review checklist | Closure requires challenge |

```
intake -> document -> preserve -> acquire -> examine -> conclude -> review -> close
  |          |            |           |          |           |          |        |
  +----- each arrow is a gate; a failed gate returns work, not blame ------+
```

Read the diagram as a set of gates rather than a race. Each arrow asks a
question you must answer in writing before crossing it. If a gate fails, the
correct move is STOP or ESCALATE, not a creative workaround. In casework a failed
gate protects both the evidence and the examiner.

For the reasoning behind these rows, start with [What Is CHFI](what-is-chfi.md), [Legal Authority, Chain of Custody & Ethics](legal-and-ethics.md).

---

## Key concepts and how they connect

Forensic work fails more often from confused definitions than from missing
tools. The table below fixes the meaning of the terms used throughout this
article. Read the middle column as the testable part: if you cannot point to an
artefact for a concept, you are repeating vocabulary rather than applying it.

| Concept | Working definition | Evidence you should be able to name | Common confusion |
|---|---|---|---|
| Intake | The formal start of a bounded question | Request note and authority | Beginning work before defining the question |
| Preservation | Protecting state from change | Preservation plan and record | Analysing the original when a copy will do |
| Acquisition | Creating a recorded, verifiable copy | Hash, time, source, method category | Treating an unlogged copy as evidence |
| Hypothesis | A testable explanation linked to evidence | Claim table with counter-evidence | Seeking only confirming material |
| Review | Independent challenge of the reasoning | Peer checklist and response log | Closing without challenge |

**Intake.** The formal start of a bounded question Without that discipline, the word becomes a label that hides a gap.

**Preservation.** Protecting state from change A precise definition also makes peer review faster, because the reviewer knows exactly what you are claiming.

**Acquisition.** Creating a recorded, verifiable copy When the definition is loose, two examiners can describe the same record in incompatible ways.

**Hypothesis.** A testable explanation linked to evidence Keep the definition in your own glossary so you stop borrowing meaning from a marketing page.

**Review.** Independent challenge of the reasoning Without that discipline, the word becomes a label that hides a gap.

---

## Technical anatomy of the lifecycle gates

A lifecycle is not a poster with seven arrows. It is a sequence of gates, and each gate must produce an artefact that a reviewer can inspect. The technical work is the artefact, not the arrow. When a gate is skipped, the next stage still runs, but its output carries an unstated assumption.

| Gate | Decision to record | Artefact produced | Cost of skipping |
|---|---|---|---|
| Intake | What question does this work support | Request note with requester and date | Analysis answers the wrong question |
| Authority | Who approved this exact activity | Mandate and scope note | Work may be unusable and personally risky |
| Preservation | What could disappear before examination | Preservation notice and volatile-source list | Missing records later |
| Identification | Which sources are in scope | Source inventory with identifiers | Relevant evidence never examined |
| Collection | What exact objects were taken, under whose custody | Object list with hash and handover entry | Chain disputes |
| Examination | What is directly visible in each object | Labelled observation table | Tool output mistaken for fact |
| Analysis | What do observations mean together | Claim map with confidence and counter-check | A neat story with no disproof |
| Reporting and review | What can be stated and what remains open | Bounded finding plus QA record | Overstated testimony |

### Worked synthetic sequence

A small case starts with a request about an unexpected configuration change. Intake produces a one-paragraph question and a named requester. Authority produces a mandate that lists two servers and excludes all endpoints. Preservation produces a note that short-retention logs should be protected before examination begins. Identification produces an inventory of the two servers, their log sources, and their configuration records, each with an identifier. Collection produces a list of exported objects with hashes and a handover entry from the system owner. Examination produces separate rows: one log record shows a change event at a stated UTC time; a configuration record shows a different value at a later time. Analysis keeps them separate and adds a counter-check: a change ticket could explain the event, so the ticket system is checked and the result recorded as absent. Reporting states that a change event is visible in the log, that the configuration value later differed, and that no matching ticket was found in the checked source. It does not state who made the change. The limitation names the unchecked source. Every arrow in the lifecycle has left an artefact behind.

### Signals that the sequence needs rework

| Signal | Supports | Could also mean | Next check |
|---|---|---|---|
| Short retention window | Preserve early | The log was already rotated | Record the gap and search another source |
| Source not in inventory | Scope problem | It was added later | Update the inventory with a dated note |
| Hash differs from collection list | Possible change | A different object was selected | Return to the object list before analysis |
| Ticket absent | Limitations matter | Ticket system was outside scope | State the boundary instead of inferring intent |

Practise the lifecycle on synthetic cases until the artefact list feels natural. The goal is not to memorise eight names. It is to notice which artefact is missing when a conclusion sounds too clean.

---

## Lifecycle fields

These fields mark stages from the intake question to quality review at a conceptual level. They are not a sequence of actions.

| Field or value | Technical meaning | Example from a synthetic record | What it cannot prove |
|---|---|---|---|
| Intake question ID | Tracks one question posed at intake | Q-014, ownership of mailbox | That the question was answered |
| Mandate ref | Points to the authority for this stage | MAND-2026-117, section 2 | That later stages reuse the same authority |
| Preservation notice ID | Identifies the notice that defined scope | HOLD-2026-008 | That scope never changed later |
| Source inventory ID | Names the listed source for this object | INV-003, shared drive export | That the source was the only one |
| Object hash | Stores a digest of the examined copy | SHA-256, 9f2a41c0...c41d7b | That the original was never altered |
| QA reviewer | Names the role that checked the note | reviewer K, not author | That the reviewer verified every source |

### Interpretation errors to avoid

- Confusing an intake question with a finding. An ID tracks a question, not its answer.
- Treating a preservation notice ID as a frozen scope. Later amendments can exist.
- Reading an object hash as proof of original integrity. It describes the examined copy.
- Assuming a QA reviewer replaces source checking. Review and sourcing are separate.

---

## Where good work fails

Every row below describes a shortcut taken before a record existed. The table
is not a list of exotic mistakes; these are ordinary pressures that appear in
busy labs, incidents, and offices. Read the last column as the habit that
prevents the failure, not as a slogan.

| Failure pattern | What it looks like | Concrete cost | Habit that prevents it |
|---|---|---|---|
| Rushed intake | The question stays vague | Analysis drifts into fishing | Write the question first |
| Original-first work | Examination touches the source | State changes and integrity fails | Preserve, then copy |
| Unlogged copy | No hash or time is recorded | Copy cannot be tied to the source | Record at creation |
| Confirmation bias | Only supporting notes are kept | Finding collapses under review | Seek counter-evidence |
| Late escalation | A hard case is pushed to closure | Error becomes permanent | Escalate at the gate |

The pattern in every row is the same: a record created at the time is worth
more than a perfect reconstruction written later. When any row applies, use the
two words that are always allowed in a forensic notebook: STOP and ESCALATE. A
stop is not an admission of defeat; it is the control that keeps the work
reviewable. Escalate to the named authority, a senior examiner, or qualified
counsel, and write down who answered and when.

---

## Decision gates

This is a **decision aid**, not a technical procedure and not a prediction of
an exam result. It turns the ideas above into branches you can follow honestly.
The words STOP, REWORK, and ESCALATE are deliberate: each one sends the work
back to a human decision instead of letting momentum make it.

```
Question written? --no--> INTAKE
      | yes
Authority recorded? --no--> STOP
      | yes
Copy defensible? --no--> REACQUIRE
      | yes
Counter-evidence sought? --no--> REWORK
      | yes
REVIEW THEN CLOSE
```

The early gates are about authority and scope; the middle gates are about
records and corroboration; the last gate is about saying what you did not
verify. Escalation is legitimate. Ask the mandating authority to put the answer
in writing, ask a senior examiner to challenge your claim table, and ask legal
advisers about jurisdiction before any cross-border question. A gate that
cannot be answered is a finding about your information, not a defect in you.

---

## Three fictional case studies

These cases contain no technical procedure. They show judgment under different
constraints, which is the part of forensics that transfers between tools and
employers.

### Case 1 - Case A — The missing device

**Context.** A device is reported missing and the team wants to examine a backup immediately.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** They write the intake question, confirm authority, and preserve the backup before any examination. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Urgency is not a reason to skip the first gates.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 2 - Case B — The insider allegation

**Context.** An allegation names a person and a date range, but the log retention window is short.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** The team records the window gap, escalates the retention question, and limits claims to available records. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Absence of data is a limitation, not a conclusion.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 3 - Case C — The breach timeline

**Context.** A responder has three conflicting timestamps for the same event.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** They label each source, state the clock assumptions, and refuse to merge them into one narrative. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Conflict is evidence of work to do, not noise to hide.

Review question: which gate in this case would you have opened first, and what would you have written in it?

---

## Self-assessment worksheet

Answer Yes, Partial, or No before reading any key. Partial is a study target,
not a shame label. The evidence column forces you to name an artefact rather than
a feeling.

| Question | Answer | Evidence you can point to | Next action if not Yes |
|---|---|---|---|
| Name each phase from intake through review? |  |  | Re-read the relevant table. |
| Explain what may change if phases are reordered? |  |  | Re-read the relevant table. |
| Write an intake note that separates request from conclusion? |  |  | Re-read the relevant table. |
| Apply preservation logic before examination? |  |  | Re-read the relevant table. |
| Distinguish acquisition from examination? |  |  | Re-read the relevant table. |
| Connect a hypothesis to evidence and counter-evidence? |  |  | Re-read the relevant table. |
| Recognise when a case needs escalation rather than more analysis? |  |  | Re-read the relevant table. |
| Close a case with a reviewable record? |  |  | Re-read the relevant table. |
| Can I say who authorised this examination and where the authority is written? |  | Scope note or mandate | Stop technical work until authority is written. |
| Can I state what I did not verify in this topic? |  | Limitations paragraph | Add a limitations line to the relevant note. |

Ten Yes answers suggest a clear decision. Several Partial answers are normal. Any No in the authority row means stop technical work.

---

## Practice by section

Answer aloud or in notes before opening each key. These questions rehearse
decisions, not vocabulary recall. A wrong answer is useful if it exposes a gate
you had not written down.

**Q1.** Q1. What does intake record?
<details><summary>Key</summary>

**A1.** The request, requester, authority, scope, and question in the requester's own words.

</details>

**Q2.** Q2. Why does documentation precede movement?
<details><summary>Key</summary>

**A2.** Because the first observation is the baseline against which later change is judged.

</details>

**Q3.** Q3. What is the difference between acquisition and examination?
<details><summary>Key</summary>

**A3.** Acquisition creates a recorded copy; examination answers a question from that copy.

</details>

**Q4.** Q4. Why preserve before analysing?
<details><summary>Key</summary>

**A4.** Analysis changes state or attention; preservation protects the ability to review the starting condition.

</details>

**Q5.** Q5. What makes a hypothesis useful?
<details><summary>Key</summary>

**A5.** It is testable, bounded, and paired with evidence that could disprove it.

</details>

**Q6.** Q6. When should a case be escalated?
<details><summary>Key</summary>

**A6.** When authority, scope, jurisdiction, or integrity cannot be resolved at the current level.

</details>

**Q7.** Q7. How should conflicting timestamps be reported?
<details><summary>Key</summary>

**A7.** As separate observations with source, clock assumption, and confidence label.

</details>

**Q8.** Q8. What closes a case?
<details><summary>Key</summary>

**A8.** A reviewable record that states the answer, the limits, and the next owner.

</details>

If you missed several questions, do not reread the whole article. Find the
table row that covers the miss, rewrite it in your own words, and create one
small synthetic exercise in your own lab. The next section gives you a repeatable
structure for that work.

---

## Common mistakes worth memorising

Short phrases are easier to recall than long rules. Keep this list next to the templates.

- **Rushed intake.** The question stays vague -> Write the question first.
- **Original-first work.** Examination touches the source -> Preserve, then copy.
- **Unlogged copy.** No hash or time is recorded -> Record at creation.
- **Confirmation bias.** Only supporting notes are kept -> Seek counter-evidence.
- **Late escalation.** A hard case is pushed to closure -> Escalate at the gate.
- **Authority from a badge.**
- **A timestamp treated as intent.**
- **Absence treated as proof.**

---

## Reusable templates and checklists

Copy these into your notes. They are structures, not conclusions; value comes
from honest use. Fill every line, including the one that records what you do not
know.

```
Case id:          [internal reference]
Question:         [what the requester wants answered]
Authority:        [document + date]
Scope:            [included and excluded]
Preservation:     [what must not change]
Copy record:      [source + hash + time]
Hypothesis:       [current explanation]
Counter-evidence: [what would disprove it]
Limitations:      [what cannot be claimed]
Closure owner:    [name and date]
```

### Verification log

| Date | Source checked | Claim or artefact | Exact observation | Confidence | Checked by |
|---|---|---|---|---|---|
| 27 Nov 2026 | EC-Council official page | Program wording | Dated observation; logistics not reproduced here | High for observation | [your name] |

### Weekly loop

```
Monday:    Read one concept; write it in plain language.
Tuesday:   Map it to a lab question; confirm the boundary and mandate.
Wednesday: Observe; record facts separately from inferences.
Thursday:  Write one hypothesis and one counter-observation.
Friday:    Draft a neutral finding with a limitation and an owner.
Weekend:   Self-review; update the verification log.
```

---

## How an examiner reads a record

Technical conclusions are only as strong as the path a reviewer can retrace.
For this topic, that path starts with four ordinary questions asked in the same
order every time. None requires a tool list; all require a written answer. If you
cannot answer one of them, the honest result is an open question in your notes
rather than a confident sentence in a report.

**Where did the record come from?** Name the source, the custodian, and the
authority that allowed you to look at it. 'Intake' is useful here precisely
because it forces a source label: a statement without a source is a recollection,
not evidence. Write the identifier of the exact artefact, the time you first saw
it, and the person who handed it to you. If any of those is missing, mark the
record as incomplete and keep it out of conclusions until the gap is resolved.

**When was it created, and when did you observe it?** These are two different
times and should never share a cell in a table. Creation time is a claim made by
a system; observation time is a claim made by you. Clocks can be wrong,
synchronised badly, or set in another region, so record the clock source beside
every timestamp. When two records disagree, preserve both instead of choosing
the one that makes the story smoother.

**What else was happening at the same time?** A single artefact rarely carries
enough context for a finding. Look for an independent record that could support
or weaken the same statement: a custody entry, a configuration record, a second
log source, or a witness statement. This is the habit behind corroboration. It
does not promise certainty, but it stops one tidy-looking file from becoming the
whole case.

**What would change your mind?** Write the disproof before the conclusion. If
you cannot name any observation that would weaken your current explanation, you
are not doing analysis; you are defending a preference. The fourth question is
also the cheapest ethical control in the notebook, because it reminds you that
absence of data is a limitation and never evidence of deliberate hiding.

Ask the four questions in order and the rest of the article becomes practical
rather than decorative. The tables give you vocabulary; this habit gives you
something to write when a real record is in front of you.

---

## From question to finding: a repeatable structure

A finding is not a paragraph that appears after the interesting work; it is a
structure you can fill while the work is still small enough to correct. The table
below turns the topic into six steps. Each step produces one artefact and has one
failure mode worth watching for.

| Step | Question to answer | Artefact to keep | Failure to avoid |
|---|---|---|---|
| Intake | What decision does this work support? | Request note with requester and date | Starting before the question is written |
| Boundary | Who authorised this exact activity? | Mandate, scope, and exclusions | Letting urgency widen the scope |
| Observation | What is directly visible in the source? | Source-labelled note with time | Recording an inference as a fact |
| Inference | What might the observation mean? | Claim with reasoning and confidence | Promoting a lead into a conclusion |
| Corroboration | What independent record could disagree? | Second-source comparison | Keeping only supporting material |
| Finding | What can be stated, and what remains open? | Bounded finding and limitations | An orphan claim with no source |

In this topic, **Intake** is where the structure becomes concrete; **Rushed intake**
is the shortcut it is designed to catch.

Notice that the last step does not remove uncertainty; it carries it forward in
a labelled form. A reader who sees a limitation understands where the boundary
of the work lies, and that understanding is more valuable than a longer,
more certain-sounding paragraph.

Use the structure for small exercises before using it on anything consequential.
A short synthetic case with a known answer will show you which step you skip
under pressure. Most people skip corroboration; the second most common skip is
the boundary. Both are visible in the artefact list, which is why the table asks
for an artefact at every step.

---

## Working with uncertainty out loud

Forensic reports are read by people who were not present during the
examination. They cannot see your hesitation, so hesitation must be written down.
The purpose is not to weaken the work; it is to make the strength of each
statement explicit.

| Label | When to use it | What the reader may conclude |
|---|---|---|
| Observed | The source directly showed it and the source is named. | It happened in that record at that recorded time. |
| Inferred | A reasoned explanation connects two or more observations. | It is plausible within the stated limits and could be wrong. |
| Unverified | The claim depends on a source you could not inspect. | Treat it as an open question, not as a finding. |

Use the three labels consistently. Switching from observed to inferred inside a
single paragraph is the fastest way to lose a reviewer's trust, even when the
underlying analysis is sound. If a sentence changes category, start a new
sentence and give it its own label.

Uncertainty is also a scheduling signal. When a row stays unverified because a
source was unavailable, record what was unavailable and who owns the follow-up.
Do not quietly fill the gap with an assumption. A clear open question can be
assigned; a hidden assumption tends to become a fact in the next person's
summary.

This habit has a defensive payoff outside the report. Teams that label
uncertainty notice missing logs, short retention windows, and unclear ownership
earlier. Those are exactly the weaknesses that make future investigations hard.
The note you write for one case becomes input to better evidence readiness for
the next one.

Finally, be honest about the limits of your own role. A credential, a lab, and
a careful notebook do not make you the authority on law, privacy, or testimony.
When the question crosses into those areas, label the boundary and escalate.
That is professional behaviour, not a gap in knowledge.

---

## Keeping the work reviewable

Reviewability is the practical test of everything in this article. Before you
call a note finished, check that another person could answer the question
without asking you to explain what you meant.

| Check | Question | Pass condition |
|---|---|---|
| Authority | Is the written basis named? | Document and date are recorded |
| Scope | Is the boundary stated with exclusions? | In and out are both listed |
| Source | Is every artefact identified? | Identifier and hash or equivalent exist |
| Time | Are creation and observation separated? | Both appear with clock assumptions |
| Claims | Are observations and inferences labelled? | Each claim carries one label |
| Corroboration | Was a second source considered? | Result recorded, positive or negative |
| Limits | Is what is unknown stated? | At least one limitation is explicit |
| Owner | Is the next action assigned? | A name and date are present |

A failed check is not a reason to hide the note. It is a reason to return to the
relevant gate and fix the record while the context is still fresh. In a busy
case, an incomplete but honest note is far more useful than a polished note with
silent gaps. Keep the check table beside your template and use it before every
handover.

---

## Companion pages on the published site

These are the published web editions of related topics. Use them as navigation, not as authority.

- [What Is CHFI](https://siedysoes.github.io/csix-chfi/#/en/fundamentals/what-is-chfi) - web edition.
- [Legal Authority, Chain of Custody & Ethics](https://siedysoes.github.io/csix-chfi/#/en/fundamentals/legal-and-ethics) - web edition.
- [Core Domains: Evidence, Artefacts & Analysis](https://siedysoes.github.io/csix-chfi/#/en/exam/core-domains) - web edition.
- [Report Writing & Expert Testimony](https://siedysoes.github.io/csix-chfi/#/en/exam/report-and-testimony) - web edition.

---

## Glossary

Definitions are deliberately plain. If a definition needs a tool name to make sense, shorten it until it does not.

| Term | Plain-language meaning |
|---|---|
| **Intake** | Formal recording of a bounded question and its authority |
| **Documentation** | The dated description of what was observed before change |
| **Preservation** | Actions that protect state from alteration |
| **Acquisition** | Creation of a recorded, verifiable copy |
| **Examination** | Analysis of a copy against the stated question |
| **Hypothesis** | A testable explanation with a disproof path |
| **Counter-evidence** | Material that could weaken the current explanation |
| **Escalation** | Moving a decision to a higher authority |
| **Closure** | A documented end state with limits and owner |
| **Review** | Independent challenge of the work |

---

## References and verification

- EC-Council, *official CHFI certification page* —
  [https://www.eccouncil.org/certification/computer-hacking-forensic-investigator/](https://www.eccouncil.org/certification/computer-hacking-forensic-investigator/). Checked **27 Nov 2026**. Primary source for the program
  observation and linked candidate policies. Exam logistics, prices, validity,
  renewal, CPE or CPD figures, question counts, pass marks, and domain weights
  are not reproduced as permanent facts; re-check on your decision date.
- EC-Council candidate policies and help material linked from that page. Use
  only for current official clarification and record the exact article and date.
- ISO/IEC 27037 — guidance on identification, collection, acquisition, and
  preservation of digital evidence. Verify the current edition and local adoption.
- ISO/IEC 27041, 27042, and 27043 — investigation, analysis, and process
  standards. Confirm the editions in force before citing them.
- NIST SP 800-86, *Guide to Integrating Forensic Techniques into Incident
  Response* — general method reference; check for successors.
- NIST SP 800-61, *Computer Security Incident Handling Guide* — response
  context for forensic work; verify the current revision.
- SWGDE and ENISA good-practice documents — community and public-sector
  references; check publication dates and scope.
- Your organisation's policies, mandate, retention rules, and local law take
  precedence over any public methodology or marketing page.
- Vendor statistics and learner stories are marketing claims; none are reported
  here as fact, and no outcome is guaranteed.

This article is educational. It is not legal, financial, tax, or regulatory
advice, and it does not replace official course material, a written mandate, or
professional judgment.

One last reminder about how to use this page. Read it once for the map, then
keep it beside your notes as a set of questions rather than a set of answers.
The tables are deliberately compact so that you can add examples from
authorised practice in your own words. When a real case tempts you to write a
detail you have no permission to share, replace it with a synthetic example and
keep the reasoning. That single habit keeps your learning portable, your
portfolio honest, and the people behind the records protected. It also makes
review easier, because a reviewer can challenge your method without needing
access to someone else's confidential material.

## See also

- [What Is CHFI](what-is-chfi.md)
- [Legal Authority, Chain of Custody & Ethics](legal-and-ethics.md)
- [Core Domains: Evidence, Artefacts & Analysis](../exam/core-domains.md)
- [Report Writing & Expert Testimony](../exam/report-and-testimony.md)
