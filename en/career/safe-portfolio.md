# Building a Safe Portfolio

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

1. Choose artefacts you are free to publish
2. Sanitise without destroying the reasoning shown
3. Redact consistently and explain what was removed
4. Label synthetic material honestly
5. Keep provenance for each item
6. Avoid client and employer confidential material
7. Request review before publication
8. State the limits of every portfolio item

The objectives are written as observable outcomes: each ends in a document, a
decision, or a labelled statement you can hand to a reviewer. They are not a
memory test for tool names. If you can meet them without opening a command
reference, you already hold the portable part of forensic practice. Return to
this list before the practice section and mark each item Yes, Partial, or No.

---

## The short answer, and why the longer one matters

A safe portfolio shows reasoning without exposing real people, real case data, or someone else's confidentiality.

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
| Publishable artefact | Do you own or have explicit permission to share it? | Permission note and source label | When in doubt, do not publish |
| Sanitisation | What identifiers can be removed safely? | Redaction log with categories | Consistency beats improvisation |
| Synthetic label | Is the reader told this is practice data? | Clear synthetic marker | Honesty protects credibility |
| Provenance | Where did this item come from and when? | Source and creation note | Unattributed work invites doubt |
| Review | Did someone check for accidental disclosure? | Reviewer note and date | Challenge before publishing |

```
idea -> permission -> synthetic substitute -> sanitise -> provenance -> review -> publish
   |          |                 |                 |             |            |          |
   +---- no permission means stop or replace, never publish first ---+
```

Read the diagram as a set of gates rather than a race. Each arrow asks a
question you must answer in writing before crossing it. If a gate fails, the
correct move is STOP or ESCALATE, not a creative workaround. In casework a failed
gate protects both the evidence and the examiner.

For the reasoning behind these rows, start with [Careers After CHFI](chfi-careers.md), [Next Certifications & Skills](next-steps.md).

---

## Key concepts and how they connect

Forensic work fails more often from confused definitions than from missing
tools. The table below fixes the meaning of the terms used throughout this
article. Read the middle column as the testable part: if you cannot point to an
artefact for a concept, you are repeating vocabulary rather than applying it.

| Concept | Working definition | Evidence you should be able to name | Common confusion |
|---|---|---|---|
| Sanitisation | Removing identifying detail while keeping the teaching point | Redaction categories | Half-removed identifiers |
| Synthetic marker | A clear note that data was created for practice | Visible label | Passing practice off as real |
| Provenance | A record of origin and handling | Source note | Loss of context |
| Disclosure | The act of making material public | Permission and redaction record | Publishing first, asking later |
| Limitation | A statement of what the item does not show | Boundary paragraph | Overclaiming from a lab |

**Sanitisation.** Removing identifying detail while keeping the teaching point Without that discipline, the word becomes a label that hides a gap.

**Synthetic marker.** A clear note that data was created for practice A precise definition also makes peer review faster, because the reviewer knows exactly what you are claiming.

**Provenance.** A record of origin and handling When the definition is loose, two examiners can describe the same record in incompatible ways.

**Disclosure.** The act of making material public Keep the definition in your own glossary so you stop borrowing meaning from a marketing page.

**Limitation.** A statement of what the item does not show Without that discipline, the word becomes a label that hides a gap.

---

## Technical anatomy of a safe portfolio item

A portfolio should prove reasoning without exposing anyone's records. The safe unit is a synthetic case with a known answer, a method note, and a source list. If an item needs a real customer artefact to make sense, it is not a portfolio item; it is a disclosure risk.

| Item | Technical content | Disclosure risk | Safe substitute |
|---|---|---|---|
| Case question | One bounded decision with a stated mandate | Names a real organisation | Invent an organisation and role |
| Artefact set | Synthetic records with identifiers | Copied from real evidence | Generate records yourself |
| Timestamp table | Clock value, source and assumption | Real event times | Shift dates and keep relationships |
| Claim map | Observed, inferred, unverified labels | Real people named | Use role labels |
| Report excerpt | Bounded finding with limitation | Confidential wording | Rewrite in your own words |
| Method note | Why each step was chosen | Proprietary process | Describe the decision, not the internal tool |
| Ground truth | Known answer and comparison | Answer from a real case | Create your own answer first |

### Worked synthetic portfolio entry

An entry begins with a fictional mandate for a fictional organisation and one question about a configuration record. The artefact set is generated in a lab: three records with identifiers and a stated snapshot time. The timestamp table lists each clock value, its source and the assumption used for comparison. The claim map separates one observation from one inference and lists one unverified item. The report excerpt states what the records showed and stops before intent. The method note explains why a second source was checked and what would have changed the conclusion. The ground-truth sheet states the designed answer and the learner's actual answer, including the difference. Nothing in the entry identifies a real person, organisation, provider or case. A reviewer can challenge the reasoning because the sources and assumptions are visible, without needing access to anyone else's confidential material. That is the whole point of a safe portfolio.

### Signals to remove or rewrite an item

| Signal | Supports | Could also mean | Next check |
|---|---|---|---|
| Real name in a record | Disclosure risk | It is already public | Replace with a role label |
| Provider or tool branding dominates | Marketing, not reasoning | Tool is incidental | Move the method note forward |
| No known answer | Cannot show correctness | Answer is held privately | Build a synthetic case with a known answer |
| No limitation section | Overstated finding | Writer forgot | Add one explicit limitation |

Before publishing any item, apply one test: could a reader reconstruct a real person or case from it? If yes, replace the detail and keep the reasoning. Your portfolio should demonstrate judgement, not access.

---

## Fields a reviewer will look for

These fields are what a reviewer will look at when checking a portfolio entry against its synthetic case record. They describe labels, redaction, and grading limits, not methods for handling real material.

| Field or value | Technical meaning | Example from a synthetic record | What it cannot prove |
|---|---|---|---|
| Case ID | Indexes the practice scenario in the portfolio | CASE-SYN-021 | That the scenario reflects a real incident |
| Synthetic artefact ID | Points to a made-up item used for study | ART-SYN-021-04 | That the item came from a real system |
| Role label | Marks the viewpoint assigned in the exercise | Reviewer, not operator | That the person held that role at work |
| Redaction note | Records which fields were hidden in the copy | Hidden: name, IP, account | That no private data remains anywhere |
| Ground-truth answer | Stores the expected answer key for grading | Key: two matching timestamps | That the answer fits other cases |
| Disclosure check | Shows the sharing decision for the record | Share class: teaching only | That the record is safe for every audience |

### Interpretation errors to avoid

- Treating a case ID as a real case number. It only indexes a teaching scenario.
- Calling a synthetic artefact real evidence. The ID marks a study item, not provenance.
- Reading a redaction note as a guarantee of privacy. It lists intended hidden fields only.
- Using a ground-truth answer as a universal rule. It is valid for that synthetic case only.

---

## Where good work fails

Every row below describes a shortcut taken before a record existed. The table
is not a list of exotic mistakes; these are ordinary pressures that appear in
busy labs, incidents, and offices. Read the last column as the habit that
prevents the failure, not as a slogan.

| Failure pattern | What it looks like | Concrete cost | Habit that prevents it |
|---|---|---|---|
| Real case shortcut | A client artefact is posted for effect | Confidentiality breach | Use synthetic data |
| Partial redaction | A name is removed but a path remains | Re-identification risk | Redact by category |
| Hidden provenance | No one knows where the item came from | Trust problem | Record origin |
| Overclaiming | A lab item is presented as field work | Credibility damage | Label honestly |
| No review | Publication happens without a second look | Accidental disclosure | Require review |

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
Right to publish? --no--> REPLACE OR STOP
         | yes
Synthetic marked? --no--> MARK IT
         | yes
Redaction complete? --no--> REDACT BY CATEGORY
         | yes
Provenance recorded? --no--> RECORD ORIGIN
         | yes
REVIEW THEN PUBLISH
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

### Case 1 - Case A — The real-case photo

**Context.** A learner wants to post a screenshot from an actual case.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** They replace it with a synthetic equivalent and keep the reasoning notes. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** The lesson survives; the confidentiality risk does not.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 2 - Case B — The client log

**Context.** A consultant asks whether a client log can be anonymised and shared.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** They check the contract, decide against it, and write a generic pattern instead. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Permission comes before clever redaction.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 3 - Case C — The lab writeup

**Context.** A learner publishes a lab exercise but forgets to mark it synthetic.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** A reviewer asks for a visible marker and a limitations paragraph. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Clear labelling makes the work more credible, not less.

Review question: which gate in this case would you have opened first, and what would you have written in it?

---

## Self-assessment worksheet

Answer Yes, Partial, or No before reading any key. Partial is a study target,
not a shame label. The evidence column forces you to name an artefact rather than
a feeling.

| Question | Answer | Evidence you can point to | Next action if not Yes |
|---|---|---|---|
| Choose artefacts you are free to publish? |  |  | Re-read the relevant table. |
| Sanitise without destroying the reasoning shown? |  |  | Re-read the relevant table. |
| Redact consistently and explain what was removed? |  |  | Re-read the relevant table. |
| Label synthetic material honestly? |  |  | Re-read the relevant table. |
| Keep provenance for each item? |  |  | Re-read the relevant table. |
| Avoid client and employer confidential material? |  |  | Re-read the relevant table. |
| Request review before publication? |  |  | Re-read the relevant table. |
| State the limits of every portfolio item? |  |  | Re-read the relevant table. |
| Can I say who authorised this examination and where the authority is written? |  | Scope note or mandate | Stop technical work until authority is written. |
| Can I state what I did not verify in this topic? |  | Limitations paragraph | Add a limitations line to the relevant note. |

Ten Yes answers suggest a clear decision. Several Partial answers are normal. Any No in the authority row means stop technical work.

---

## Practice by section

Answer aloud or in notes before opening each key. These questions rehearse
decisions, not vocabulary recall. A wrong answer is useful if it exposes a gate
you had not written down.

**Q1.** Q1. What is the first portfolio gate?
<details><summary>Key</summary>

**A1.** Whether you have the right to publish the artefact at all.

</details>

**Q2.** Q2. What is sanitisation?
<details><summary>Key</summary>

**A2.** Removing identifying detail while preserving the teaching point.

</details>

**Q3.** Q3. Why redact by category?
<details><summary>Key</summary>

**A3.** Because partial redaction leaves re-identification paths.

</details>

**Q4.** Q4. What is a synthetic marker?
<details><summary>Key</summary>

**A4.** A visible statement that the data was created for practice.

</details>

**Q5.** Q5. What is provenance?
<details><summary>Key</summary>

**A5.** A record of where the item came from and how it was handled.

</details>

**Q6.** Q6. When should review happen?
<details><summary>Key</summary>

**A6.** Before publication, with a named reviewer and date.

</details>

**Q7.** Q7. What limitation belongs in each item?
<details><summary>Key</summary>

**A7.** What the artefact does not demonstrate in a real environment.

</details>

**Q8.** Q8. Why avoid client material?
<details><summary>Key</summary>

**A8.** Because confidentiality and contract duties outrank portfolio convenience.

</details>

If you missed several questions, do not reread the whole article. Find the
table row that covers the miss, rewrite it in your own words, and create one
small synthetic exercise in your own lab. The next section gives you a repeatable
structure for that work.

---

## Common mistakes worth memorising

Short phrases are easier to recall than long rules. Keep this list next to the templates.

- **Real case shortcut.** A client artefact is posted for effect -> Use synthetic data.
- **Partial redaction.** A name is removed but a path remains -> Redact by category.
- **Hidden provenance.** No one knows where the item came from -> Record origin.
- **Overclaiming.** A lab item is presented as field work -> Label honestly.
- **No review.** Publication happens without a second look -> Require review.
- **Authority from a badge.**
- **A timestamp treated as intent.**
- **Absence treated as proof.**

---

## Reusable templates and checklists

Copy these into your notes. They are structures, not conclusions; value comes
from honest use. Fill every line, including the one that records what you do not
know.

```
Item id:            [short label]
Source:             [synthetic or permitted]
Permission note:    [who approved and when]
Teaching point:     [what this shows]
Redactions:         [categories removed]
Provenance:         [origin and handling]
Limitation:         [what it does not prove]
Reviewer:           [name and date]
Published at:       [location]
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
authority that allowed you to look at it. 'Sanitisation' is useful here precisely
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

In this topic, **Publishable artefact** is where the structure becomes concrete; **Real case shortcut**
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

- [Careers After CHFI](https://siedysoes.github.io/csix-chfi/#/en/career/chfi-careers) - web edition.
- [Next Certifications & Skills](https://siedysoes.github.io/csix-chfi/#/en/career/next-steps) - web edition.
- [Labs, Toolkits & Safe Practice](https://siedysoes.github.io/csix-chfi/#/en/exam/labs-and-toolkits) - web edition.
- [Report Writing & Expert Testimony](https://siedysoes.github.io/csix-chfi/#/en/exam/report-and-testimony) - web edition.

---

## Glossary

Definitions are deliberately plain. If a definition needs a tool name to make sense, shorten it until it does not.

| Term | Plain-language meaning |
|---|---|
| **Sanitisation** | Removing identifiers while keeping the lesson |
| **Redaction** | The act of removing specific detail |
| **Synthetic marker** | A visible practice-data label |
| **Provenance** | A record of origin and handling |
| **Disclosure** | Making material available to others |
| **Permission** | Explicit right to publish or reuse |
| **Limitation** | A statement of what an item does not show |
| **Reviewer** | A person who checks before publication |
| **Re-identification** | Recovering identity from leftover detail |
| **Portfolio item** | A safe artefact that shows reasoning |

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

- [Careers After CHFI](chfi-careers.md)
- [Next Certifications & Skills](next-steps.md)
- [Labs, Toolkits & Safe Practice](../exam/labs-and-toolkits.md)
- [Report Writing & Expert Testimony](../exam/report-and-testimony.md)
