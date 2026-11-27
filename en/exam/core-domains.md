# Core Domains: Evidence, Artefacts & Analysis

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

1. Explain how acquisition, artefacts, and analysis connect
2. Distinguish volatile and persistent evidence at a concept level
3. Read a timeline as competing claims rather than one story
4. Describe what logs and memory can and cannot prove
5. Recognise web, email, mobile, and cloud artefact categories
6. Treat anti-forensics as a reason to widen corroboration, not a recipe
7. Label observations, inferences, and unknowns
8. Produce a domain map another examiner can challenge

The objectives are written as observable outcomes: each ends in a document, a
decision, or a labelled statement you can hand to a reviewer. They are not a
memory test for tool names. If you can meet them without opening a command
reference, you already hold the portable part of forensic practice. Return to
this list before the practice section and mark each item Yes, Partial, or No.

---

## The short answer, and why the longer one matters

CHFI core domains are connected by one habit: name the artefact, record its context, and state the confidence of every claim.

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
| Acquisition | What makes a copy defensible? | Authority record, hash, and time | Copy with a record, not hope |
| Filesystem artefacts | What does metadata show and not show? | Metadata note with source and limits | Metadata is a lead, not intent |
| Timelines | Which clock and source produced this event? | Timeline with source labels | Conflict needs explanation, not editing |
| Memory and logs | What would disappear if the system stopped? | Volatile-source note and log inventory | Order of collection matters |
| Web, email, mobile, cloud | Where does the evidence actually live? | Responsibility map and artefact list | Location changes meaning |
| Anti-forensics awareness | What could make a record incomplete? | Corroboration log and limitation statement | Absence is not proof of cleaning |

```
authority -> copy -> metadata -> timeline -> correlate -> claim -> limitation
     |          |          |           |           |          |          |
     +---- a claim without a source label returns to correlate ------+
```

Read the diagram as a set of gates rather than a race. Each arrow asks a
question you must answer in writing before crossing it. If a gate fails, the
correct move is STOP or ESCALATE, not a creative workaround. In casework a failed
gate protects both the evidence and the examiner.

For the reasoning behind these rows, start with [Investigation Lifecycle: From Intake to Courtroom](../fundamentals/investigation-lifecycle.md), [Labs, Toolkits & Safe Practice](labs-and-toolkits.md).

---

## Key concepts and how they connect

Forensic work fails more often from confused definitions than from missing
tools. The table below fixes the meaning of the terms used throughout this
article. Read the middle column as the testable part: if you cannot point to an
artefact for a concept, you are repeating vocabulary rather than applying it.

| Concept | Working definition | Evidence you should be able to name | Common confusion |
|---|---|---|---|
| Image | A recorded copy of a source | Hash, source, time, authority | Calling an unlogged copy an image |
| Metadata | Data about an artefact rather than its content | Field name, source, and timestamp | Treating a timestamp as intent |
| Timeline | An ordered set of labelled observations | Source column and clock assumption | Hiding conflicting sources |
| Volatile data | Information lost when power or state changes | Collection-order note | Assuming it will still exist later |
| Corroboration | Independent support for a claim | Two or more source types | One artefact carrying the whole case |

**Image.** A recorded copy of a source Without that discipline, the word becomes a label that hides a gap.

**Metadata.** Data about an artefact rather than its content A precise definition also makes peer review faster, because the reviewer knows exactly what you are claiming.

**Timeline.** An ordered set of labelled observations When the definition is loose, two examiners can describe the same record in incompatible ways.

**Volatile data.** Information lost when power or state changes Keep the definition in your own glossary so you stop borrowing meaning from a marketing page.

**Corroboration.** Independent support for a claim Without that discipline, the word becomes a label that hides a gap.

---

## Where good work fails

Every row below describes a shortcut taken before a record existed. The table
is not a list of exotic mistakes; these are ordinary pressures that appear in
busy labs, incidents, and offices. Read the last column as the habit that
prevents the failure, not as a slogan.

| Failure pattern | What it looks like | Concrete cost | Habit that prevents it |
|---|---|---|---|
| Copy without hash | The exact artefact cannot be identified | Chain challenge | Hash at creation |
| Timestamp certainty | A clock is treated as absolute | Wrong sequence claims | State clock assumptions |
| Single-source timeline | One log builds the whole story | Contradictions ignored | Label every row |
| Late volatile capture | State changed before observation | Evidence lost | Plan order before action |
| Anti-forensic guesswork | Missing data is called deliberate hiding | Overclaiming | Record absence as limitation |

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
Authority recorded? --no--> STOP
        | yes
Hash present? --no--> REWORK COPY
        | yes
Source labelled? --no--> LABEL SOURCE
        | yes
Corroboration sought? --no--> REWORK
        | yes
STATE CLAIM AND LIMIT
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

### Case 1 - Case A — The deleted-file claim

**Context.** A witness insists a file was deleted deliberately.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** The examiner records metadata and corroborating logs, then states what cannot be established. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Technical traces support questions; intent needs more than a timestamp.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 2 - Case B — The timeline conflict

**Context.** Three sources give different times for the same login.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** The analyst keeps all three, labels clock sources, and refuses to merge them. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Preserving conflict is better than inventing smoothness.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 3 - Case C — The cloud sync artefact

**Context.** A file appears on an endpoint and in a cloud sync folder.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** The investigator maps responsibility and records which copy was examined, avoiding a false duplication claim. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Location and ownership decide meaning.

Review question: which gate in this case would you have opened first, and what would you have written in it?

---

## Self-assessment worksheet

Answer Yes, Partial, or No before reading any key. Partial is a study target,
not a shame label. The evidence column forces you to name an artefact rather than
a feeling.

| Question | Answer | Evidence you can point to | Next action if not Yes |
|---|---|---|---|
| Explain how acquisition, artefacts, and analysis connect? |  |  | Re-read the relevant table. |
| Distinguish volatile and persistent evidence at a concept level? |  |  | Re-read the relevant table. |
| Read a timeline as competing claims rather than one story? |  |  | Re-read the relevant table. |
| Describe what logs and memory can and cannot prove? |  |  | Re-read the relevant table. |
| Recognise web, email, mobile, and cloud artefact categories? |  |  | Re-read the relevant table. |
| Treat anti-forensics as a reason to widen corroboration, not a recipe? |  |  | Re-read the relevant table. |
| Label observations, inferences, and unknowns? |  |  | Re-read the relevant table. |
| Produce a domain map another examiner can challenge? |  |  | Re-read the relevant table. |
| Can I say who authorised this examination and where the authority is written? |  | Scope note or mandate | Stop technical work until authority is written. |
| Can I state what I did not verify in this topic? |  | Limitations paragraph | Add a limitations line to the relevant note. |

Ten Yes answers suggest a clear decision. Several Partial answers are normal. Any No in the authority row means stop technical work.

---

## Practice by section

Answer aloud or in notes before opening each key. These questions rehearse
decisions, not vocabulary recall. A wrong answer is useful if it exposes a gate
you had not written down.

**Q1.** Q1. What makes an image defensible?
<details><summary>Key</summary>

**A1.** A recorded authority, exact source, hash, and time.

</details>

**Q2.** Q2. What is metadata evidence of?
<details><summary>Key</summary>

**A2.** A property recorded by a system; it is a lead, not proof of human intent.

</details>

**Q3.** Q3. Why label every timeline row?
<details><summary>Key</summary>

**A3.** Because source and clock assumptions determine how much weight the row can carry.

</details>

**Q4.** Q4. What is volatile data?
<details><summary>Key</summary>

**A4.** Information that may be lost when power, state, or session changes.

</details>

**Q5.** Q5. What can logs not prove by themselves?
<details><summary>Key</summary>

**A5.** They cannot prove intent or a complete sequence without corroboration.

</details>

**Q6.** Q6. Where do web and email artefacts differ from host files?
<details><summary>Key</summary>

**A6.** They often live in services and providers, not only on one device.

</details>

**Q7.** Q7. How should anti-forensics be treated here?
<details><summary>Key</summary>

**A7.** As a prompt to seek independent corroboration and state limitations, never as a how-to.

</details>

**Q8.** Q8. What closes a domain analysis?
<details><summary>Key</summary>

**A8.** A labelled claim set with source, confidence, and open questions.

</details>

If you missed several questions, do not reread the whole article. Find the
table row that covers the miss, rewrite it in your own words, and create one
small synthetic exercise in your own lab. The next section gives you a repeatable
structure for that work.

---

## Common mistakes worth memorising

Short phrases are easier to recall than long rules. Keep this list next to the templates.

- **Copy without hash.** The exact artefact cannot be identified -> Hash at creation.
- **Timestamp certainty.** A clock is treated as absolute -> State clock assumptions.
- **Single-source timeline.** One log builds the whole story -> Label every row.
- **Late volatile capture.** State changed before observation -> Plan order before action.
- **Anti-forensic guesswork.** Missing data is called deliberate hiding -> Record absence as limitation.
- **Authority from a badge.**
- **A timestamp treated as intent.**
- **Absence treated as proof.**

---

## Reusable templates and checklists

Copy these into your notes. They are structures, not conclusions; value comes
from honest use. Fill every line, including the one that records what you do not
know.

```
Domain:            [acquisition / artefact / timeline / service]
Artefact:          [identifier + hash]
Source:            [where it came from and when]
Observation:       [what was directly seen]
Inference:         [what it may mean]
Corroboration:     [independent source]
Limitation:        [what remains unknown]
Confidence:        [observed / inferred / unverified]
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
authority that allowed you to look at it. 'Image' is useful here precisely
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

In this topic, **Acquisition** is where the structure becomes concrete; **Copy without hash**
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

## A final pass: three questions reviewers ask

Before a note leaves your desk, imagine a reviewer who has not met you and has
no reason to trust your tone. That reviewer asks three questions, in this order.
The answers are short, but writing them changes the quality of everything above
them.

| Reviewer question | Weak answer | Strong answer |
|---|---|---|
| Can you show the source? | It was in the log somewhere. | Source identifier, artefact hash, observation time, and custodian are recorded. |
| Did you consider the opposite? | I did not see anything else. | A named second source was checked and the negative result is recorded. |
| What did you leave open? | Nothing. | Two limitations are stated with an owner and a follow-up date. |

The first question turns a statement into an address. A reviewer should be able
to go to the same artefact and see the same thing you saw, which is why an
identifier and a time matter more than an adjective. If the artefact cannot be
named, the statement belongs in a working-notes section, not in a finding. This
is the difference between an assertion and an evidence-backed claim, and it is
the most common reason a careful piece of work gets sent back.

The second question asks whether you looked for material that would weaken your
answer. Most analysts naturally collect support for the first explanation that
made sense. Recording a counter-check, even when it found nothing, shows that
the conclusion survived an attempt to break it. It also gives the reader a
measurement of coverage: an unchecked alternative is unknown territory, while
a checked and rejected alternative is information.

The third question is about the shape of honesty. Every examination has gaps:
records that were not kept, sources outside the mandate, clocks that disagree,
or time that ran out. Naming those gaps is not a confession of poor work. It is
the step that lets a manager decide whether to commission more work, an engineer
decide where to add logging, and a reviewer decide how much weight to give the
finding. A report that claims to have no open questions usually has not looked
hard enough.

Answer the three questions in a short block at the end of every note. The
habit takes a minute and prevents most of the rework that follows a handover.

---

## Companion pages on the published site

These are the published web editions of related topics. Use them as navigation, not as authority.

- [Investigation Lifecycle: From Intake to Courtroom](https://siedysoes.github.io/csix-chfi/#/en/fundamentals/investigation-lifecycle) - web edition.
- [Labs, Toolkits & Safe Practice](https://siedysoes.github.io/csix-chfi/#/en/exam/labs-and-toolkits) - web edition.
- [Report Writing & Expert Testimony](https://siedysoes.github.io/csix-chfi/#/en/exam/report-and-testimony) - web edition.
- [Next Certifications & Skills](https://siedysoes.github.io/csix-chfi/#/en/career/next-steps) - web edition.

---

## Glossary

Definitions are deliberately plain. If a definition needs a tool name to make sense, shorten it until it does not.

| Term | Plain-language meaning |
|---|---|
| **Image** | A recorded copy tied to a source |
| **Hash** | A value identifying the exact artefact examined |
| **Metadata** | Data describing an artefact's properties |
| **Timeline** | An ordered set of source-labelled observations |
| **Volatile data** | Evidence likely to disappear with state change |
| **Artefact** | A digital object with potential evidence value |
| **Triage** | Prioritising what to examine first |
| **Corroboration** | Independent support from another source |
| **Cloud responsibility** | Shared duties between provider and customer |
| **Anti-forensics awareness** | Recognising why a record may be incomplete |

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

- [Investigation Lifecycle: From Intake to Courtroom](../fundamentals/investigation-lifecycle.md)
- [Labs, Toolkits & Safe Practice](labs-and-toolkits.md)
- [Report Writing & Expert Testimony](report-and-testimony.md)
- [Next Certifications & Skills](../career/next-steps.md)
