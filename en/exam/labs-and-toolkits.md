# Labs, Toolkits & Safe Practice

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

1. Design a lab that cannot touch production or personal data
2. Create synthetic evidence with known ground truth
3. Classify tools by function rather than brand loyalty
4. Apply a read-first mindset to every exercise
5. Record a teardown so the lab can be rebuilt
6. Recognise when an exercise has crossed an ethical boundary
7. Keep a lab journal that another learner can audit
8. Close each session with a reviewable note

The objectives are written as observable outcomes: each ends in a document, a
decision, or a labelled statement you can hand to a reviewer. They are not a
memory test for tool names. If you can meet them without opening a command
reference, you already hold the portable part of forensic practice. Return to
this list before the practice section and mark each item Yes, Partial, or No.

---

## The short answer, and why the longer one matters

A forensic lab is a controlled evidence environment. Its value comes from isolation, synthetic data, and records, not from collecting more tools.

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
| Isolation | What can this lab reach outside itself? | Network and account boundary note | Isolate before you experiment |
| Synthetic data | What is the known truth of this artefact? | Seed note with expected findings | Ground truth makes learning measurable |
| Tool category | What job does this tool class perform? | Function map with inputs and outputs | Category beats brand collecting |
| Read-first | What can be learned without changing state? | Observation log before any action | Change only with a reason |
| Teardown | Can the lab be rebuilt from the notes? | Snapshot list and rebuild record | Repeatability is part of skill |

```
design -> isolate -> seed -> observe -> record -> reset -> review
   |         |         |         |          |        |        |
   +--- a boundary breach sends work back to design, not forward ---+
```

Read the diagram as a set of gates rather than a race. Each arrow asks a
question you must answer in writing before crossing it. If a gate fails, the
correct move is STOP or ESCALATE, not a creative workaround. In casework a failed
gate protects both the evidence and the examiner.

For the reasoning behind these rows, start with [Core Domains: Evidence, Artefacts & Analysis](core-domains.md), [A Practical Study Plan](study-plan.md).

---

## Key concepts and how they connect

Forensic work fails more often from confused definitions than from missing
tools. The table below fixes the meaning of the terms used throughout this
article. Read the middle column as the testable part: if you cannot point to an
artefact for a concept, you are repeating vocabulary rather than applying it.

| Concept | Working definition | Evidence you should be able to name | Common confusion |
|---|---|---|---|
| Lab boundary | The edge between practice and real systems | Written isolation note | Practising on a live account |
| Ground truth | The known state planted for an exercise | Seed record and expected answer | Guessing what the exercise intended |
| Read-first | Preferring observation before state change | Observation log | Instant action without a question |
| Tool category | A functional class such as viewing or comparing | Function map | Collecting icons instead of understanding |
| Teardown | Returning the lab to a known state | Snapshot and rebuild record | Leaving a dirty environment |

**Lab boundary.** The edge between practice and real systems Without that discipline, the word becomes a label that hides a gap.

**Ground truth.** The known state planted for an exercise A precise definition also makes peer review faster, because the reviewer knows exactly what you are claiming.

**Read-first.** Preferring observation before state change When the definition is loose, two examiners can describe the same record in incompatible ways.

**Tool category.** A functional class such as viewing or comparing Keep the definition in your own glossary so you stop borrowing meaning from a marketing page.

**Teardown.** Returning the lab to a known state Without that discipline, the word becomes a label that hides a gap.

---

## Technical anatomy of a safe practice lab

A lab is a controlled evidence generator. If you cannot state its ground truth, isolation, snapshot point and reset rule, it is not a lab; it is a collection of files you happen to be looking at. The technical skill is designing conditions where a wrong answer can be detected.

| Component | Purpose | Artefact to keep | Failure mode |
|---|---|---|---|
| Isolation boundary | Keeps practice material away from real accounts | Written network and account boundary | A personal device joins the lab |
| Synthetic case data | Gives known answers without real people | Ground-truth sheet created before practice | Real data used because it feels authentic |
| Source inventory | Names every artefact in the exercise | List with identifiers and creation note | An unlabelled file becomes evidence |
| Snapshot point | Defines the state under study | Snapshot identifier and time | Examiner forgets which state was examined |
| Observation journal | Separates what was seen from what was guessed | Timestamped entries with claim labels | Tool output copied as conclusion |
| Ground-truth check | Reveals whether the reasoning was correct | Comparison note with differences explained | Answer checked only by memory |
| Reset rule | Returns the lab to a clean state | Reset record and date | Yesterday's contamination persists |

### Worked synthetic lab session

A learner builds an exercise about a missing document. Before opening anything, they write the ground truth: the document was renamed, not deleted, and a configuration record was changed at a stated time. They list the three synthetic artefacts in the exercise, each with an identifier, and record the snapshot time. They keep the exercise isolated from real accounts and note that boundary in the lab journal. During practice they write only labelled observations: a record contains a rename entry at a stated time; a configuration record shows a changed value. Their inference is that rename is a better explanation than deletion. After the session they open the ground-truth sheet and compare. They notice they initially treated a missing file as deletion, which was wrong, and record that mistake in a short error note. They then reset the lab and note the date. The learning artefact is not the correct answer. It is the comparison between reasoning and known truth, which can be repeated with a different case next week.

### Signals that the lab is teaching the wrong lesson

| Signal | Supports | Could also mean | Next check |
|---|---|---|---|
| No ground-truth sheet | Cannot score the exercise | The trainer keeps it privately | Ask for a known-answer summary |
| Real account details present | Stop using the material | They are synthetic lookalikes | Confirm provenance in writing |
| Snapshot time missing | State is ambiguous | It is recorded elsewhere | Add it to the journal before analysis |
| No reset record | Contamination risk | Reset is automatic | Document the rule and date |

A good lab makes error visible. If your practice never produces a surprise, you are probably confirming what you already believed rather than testing your reasoning.

---

## Lab fields a reviewer will look for

These fields describe a synthetic lab record and how its observations were bounded. They are conceptual descriptors, not operating instructions.

| Field or value | Technical meaning | Example from a synthetic record | What it cannot prove |
|---|---|---|---|
| Lab ID | Stable identifier for one teaching exercise | LAB-FS-04 | That the exercise matched a real event |
| Snapshot ID | Label for one fixed teaching image state | SNAP-04-B | That no later change occurred outside the image |
| Ground-truth answer | Instructor-held expected finding for scoring | MFT 11842 is the target entry | That a learner reasoned correctly |
| Isolation boundary | Stated limit of the synthetic environment | Host-only image, no network | That a tool behaves the same in the field |
| Observation journal entry | Time-ordered note of what was seen | Entry 07: value unchanged after reload | That the note was made at the stated time |
| Reset date | Date the teaching image returns to baseline | 2026-11-30 | That a reset actually occurred |

### Lab interpretation errors to avoid

- Treating a lab ID as proof of realism. It names a teaching exercise only.
- Reading a ground-truth answer as learner performance. Score the response separately.
- Assuming a snapshot ID fixes time. It labels a state, not a clock reading.
- Using an isolation boundary claim to prove tool safety. The boundary is a scope note.

---

## Where good work fails

Every row below describes a shortcut taken before a record existed. The table
is not a list of exotic mistakes; these are ordinary pressures that appear in
busy labs, incidents, and offices. Read the last column as the habit that
prevents the failure, not as a slogan.

| Failure pattern | What it looks like | Concrete cost | Habit that prevents it |
|---|---|---|---|
| Live-data practice | Real accounts enter the lab | Privacy harm and bad evidence | Use synthetic data only |
| Unknown ground truth | No one knows the expected result | Learning cannot be checked | Write a seed note |
| Tool hoarding | Many tools, no function map | Slow decisions under pressure | Map function first |
| Silent state change | Actions are not logged | Findings cannot be explained | Log every action |
| No reset | Dirty lab persists between sessions | Results become unreliable | Snapshot and tear down |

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
Boundary written? --no--> DESIGN
      | yes
Data synthetic? --no--> REPLACE DATA
      | yes
Ground truth recorded? --no--> SEED NOTE
      | yes
Action logged? --no--> REWORK
      | yes
RESET AND REVIEW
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

### Case 1 - Case A — The work laptop

**Context.** A learner considers using a work laptop for a practice image.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** They refuse and build an isolated lab with synthetic files instead. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Mixing employment systems with practice creates avoidable risk.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 2 - Case B — The shared image

**Context.** Two learners use the same practice image but get different results.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** They compare seed notes and discover one had changed state before observing. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Ground truth and logs turn confusion into a fixable problem.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 3 - Case C — The cloud trial

**Context.** A cloud trial is used for a lab without a spending or access boundary.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** The learner records a budget limit, narrow roles, and a teardown date before starting. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Convenience is not a control.

Review question: which gate in this case would you have opened first, and what would you have written in it?

---

## Self-assessment worksheet

Answer Yes, Partial, or No before reading any key. Partial is a study target,
not a shame label. The evidence column forces you to name an artefact rather than
a feeling.

| Question | Answer | Evidence you can point to | Next action if not Yes |
|---|---|---|---|
| Design a lab that cannot touch production or personal data? |  |  | Re-read the relevant table. |
| Create synthetic evidence with known ground truth? |  |  | Re-read the relevant table. |
| Classify tools by function rather than brand loyalty? |  |  | Re-read the relevant table. |
| Apply a read-first mindset to every exercise? |  |  | Re-read the relevant table. |
| Record a teardown so the lab can be rebuilt? |  |  | Re-read the relevant table. |
| Recognise when an exercise has crossed an ethical boundary? |  |  | Re-read the relevant table. |
| Keep a lab journal that another learner can audit? |  |  | Re-read the relevant table. |
| Close each session with a reviewable note? |  |  | Re-read the relevant table. |
| Can I say who authorised this examination and where the authority is written? |  | Scope note or mandate | Stop technical work until authority is written. |
| Can I state what I did not verify in this topic? |  | Limitations paragraph | Add a limitations line to the relevant note. |

Ten Yes answers suggest a clear decision. Several Partial answers are normal. Any No in the authority row means stop technical work.

---

## Practice by section

Answer aloud or in notes before opening each key. These questions rehearse
decisions, not vocabulary recall. A wrong answer is useful if it exposes a gate
you had not written down.

**Q1.** Q1. What is the first lab control?
<details><summary>Key</summary>

**A1.** Isolation from production and personal systems.

</details>

**Q2.** Q2. What is synthetic evidence?
<details><summary>Key</summary>

**A2.** Data created for practice with a known, recorded ground truth.

</details>

**Q3.** Q3. Why classify tools by function?
<details><summary>Key</summary>

**A3.** Because function transfers across products; brand familiarity does not.

</details>

**Q4.** Q4. What does read-first mean?
<details><summary>Key</summary>

**A4.** Gathering observations before taking any action that changes state.

</details>

**Q5.** Q5. Why log every action?
<details><summary>Key</summary>

**A5.** So findings can be explained and repeated by another person.

</details>

**Q6.** Q6. What belongs in a teardown record?
<details><summary>Key</summary>

**A6.** Snapshots, changed settings, remaining artefacts, and a rebuild path.

</details>

**Q7.** Q7. When should an exercise be abandoned?
<details><summary>Key</summary>

**A7.** When it touches real data or a system outside the written boundary.

</details>

**Q8.** Q8. What makes a lab note auditable?
<details><summary>Key</summary>

**A8.** Authority, boundary, seed note, action log, result, and limitation.

</details>

If you missed several questions, do not reread the whole article. Find the
table row that covers the miss, rewrite it in your own words, and create one
small synthetic exercise in your own lab. The next section gives you a repeatable
structure for that work.

---

## Common mistakes worth memorising

Short phrases are easier to recall than long rules. Keep this list next to the templates.

- **Live-data practice.** Real accounts enter the lab -> Use synthetic data only.
- **Unknown ground truth.** No one knows the expected result -> Write a seed note.
- **Tool hoarding.** Many tools, no function map -> Map function first.
- **Silent state change.** Actions are not logged -> Log every action.
- **No reset.** Dirty lab persists between sessions -> Snapshot and tear down.
- **Authority from a badge.**
- **A timestamp treated as intent.**
- **Absence treated as proof.**

---

## Reusable templates and checklists

Copy these into your notes. They are structures, not conclusions; value comes
from honest use. Fill every line, including the one that records what you do not
know.

```
Session id:        [date and short label]
Boundary:          [included and excluded systems]
Seed note:         [what was planted and expected]
Tool functions:    [category and purpose]
Observation log:   [time + what was seen]
State changes:     [time + reason]
Result:            [what the exercise taught]
Limitation:        [what the lab cannot model]
Reset:             [snapshot and teardown record]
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
authority that allowed you to look at it. 'Lab boundary' is useful here precisely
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

In this topic, **Isolation** is where the structure becomes concrete; **Live-data practice**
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

- [Core Domains: Evidence, Artefacts & Analysis](https://siedysoes.github.io/csix-chfi/#/en/exam/core-domains) - web edition.
- [A Practical Study Plan](https://siedysoes.github.io/csix-chfi/#/en/exam/study-plan) - web edition.
- [Building a Safe Portfolio](https://siedysoes.github.io/csix-chfi/#/en/career/safe-portfolio) - web edition.
- [CHFI Certification & Verification](https://siedysoes.github.io/csix-chfi/#/en/exam/certification-and-verification) - web edition.

---

## Glossary

Definitions are deliberately plain. If a definition needs a tool name to make sense, shorten it until it does not.

| Term | Plain-language meaning |
|---|---|
| **Lab** | A controlled environment for authorised practice |
| **Synthetic data** | Created data with a recorded expected state |
| **Isolation** | A boundary preventing contact with real systems |
| **Ground truth** | The known answer planted in an exercise |
| **Read-first** | Observation before state-changing action |
| **Function map** | A table of what each tool class does |
| **Snapshot** | A saved state used to rebuild the lab |
| **Teardown** | Returning the lab to a known clean state |
| **Lab journal** | A dated record of actions and results |
| **Boundary note** | Written statement of what is in and out of scope |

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

- [Core Domains: Evidence, Artefacts & Analysis](core-domains.md)
- [A Practical Study Plan](study-plan.md)
- [Building a Safe Portfolio](../career/safe-portfolio.md)
- [CHFI Certification & Verification](certification-and-verification.md)
