# What Is CHFI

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

1. Describe CHFI as a vendor-backed digital-forensics credential with a dated source note
2. Separate a certification from the training that prepares a candidate for it
3. Explain why authority and scope precede any contact with evidence
4. Distinguish an observation from an inference in a forensic note
5. Name four artefacts that make a finding reviewable
6. Recognise marketing claims and refuse to repeat them as policy
7. Identify who benefits from the path and who should choose a different goal
8. Reach a documented decision about whether CHFI serves your objective

The objectives are written as observable outcomes: each ends in a document, a
decision, or a labelled statement you can hand to a reviewer. They are not a
memory test for tool names. If you can meet them without opening a command
reference, you already hold the portable part of forensic practice. Return to
this list before the practice section and mark each item Yes, Partial, or No.

---

## The short answer, and why the longer one matters

CHFI preparation is not a memory contest for tool names. It is learning to turn a questioned event into authorised, preservable, reviewable evidence.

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
| Role and scope | What question may I answer, and under whose authority? | Written mandate, scope note, named owner | Authority comes before access |
| Evidence lifecycle | Which step could change the evidence if done out of order? | Lifecycle map with stop gates | Preserve before analyse |
| Integrity | How do I show this artefact is the one first observed? | Hash record, timestamps, custody log | Integrity beats convenience |
| Reasoning | What separates an observation from an inference? | Labelled claim table | Never promote a lead into a conclusion |
| Reporting | Can another examiner reproduce my reasoning? | Finding template and QA checklist | The report is an evidence product |

```
intake -> authority -> preserve -> acquire -> examine -> report -> review
  |         |          |          |          |         |        |
  +--------- STOP gates apply before each arrow is crossed -------+
```

Read the diagram as a set of gates rather than a race. Each arrow asks a
question you must answer in writing before crossing it. If a gate fails, the
correct move is STOP or ESCALATE, not a creative workaround. In casework a failed
gate protects both the evidence and the examiner.

For the reasoning behind these rows, start with [CHFI vs GCFA, EnCE & CFCE](chfi-vs-others.md), [Legal Authority, Chain of Custody & Ethics](legal-and-ethics.md).

---

## Key concepts and how they connect

Forensic work fails more often from confused definitions than from missing
tools. The table below fixes the meaning of the terms used throughout this
article. Read the middle column as the testable part: if you cannot point to an
artefact for a concept, you are repeating vocabulary rather than applying it.

| Concept | Working definition | Evidence you should be able to name | Common confusion |
|---|---|---|---|
| Credential | A third-party marker after a bounded assessment | Official page and candidate policy | Dated observation treated as permanent policy |
| Practical benchmark | What a person can demonstrate under constraints | Scenario notes and reviewed outputs | Confusing a sample with total competence |
| Evidence integrity | A defensible link between artefact and record | Hash value, time, source, custody entry | Skipping the record and trusting memory |
| Forensic readiness | An organisation's ability to preserve useful evidence | Policies, logs, trained staff, retention rules | Buying tools without defining ownership |

**Credential.** A third-party marker after a bounded assessment Without that discipline, the word becomes a label that hides a gap.

**Practical benchmark.** What a person can demonstrate under constraints A precise definition also makes peer review faster, because the reviewer knows exactly what you are claiming.

**Evidence integrity.** A defensible link between artefact and record When the definition is loose, two examiners can describe the same record in incompatible ways.

**Forensic readiness.** An organisation's ability to preserve useful evidence Keep the definition in your own glossary so you stop borrowing meaning from a marketing page.

---

## Technical anatomy of a defensible conclusion

A credential tells you that a bounded assessment happened. The useful part of CHFI is the set of technical judgements behind that assessment. Strip away the branding and a forensic conclusion is a chain of small objects: a source, an artefact identifier, a time, a integrity value, a custody entry, an observation, an inference, and a limitation. If any link is missing, the conclusion is not more persuasive; it is simply unsupported. Learn these objects first and tool names become secondary.

| Object | What it records | Question it answers | Caveat |
|---|---|---|---|
| Source label | The system or record that supplied the artefact | Where did this come from and who controlled it | A screenshot without a source label is a recollection |
| Artefact identifier | A name or path tied to one exact object | Which object was actually examined | Two files with the same name are not the same object |
| Integrity value | A hash recorded when the artefact was first seen | Has the object stayed the same since | A hash proves sameness, not truth or authorship |
| Creation time | A timestamp asserted by the source system | When the system says the record was made | Clock skew, time zones and resets can make it wrong |
| Observation time | The time you first saw the artefact | When the examiner actually handled it | Never merge this with creation time in one cell |
| Custody entry | A dated handover with a named holder | Who possessed it and why | A gap in the log weakens the whole chain |
| Claim label | Observed, inferred, or unverified | How strongly the statement may be read | Switching labels mid-paragraph destroys trust |

### Worked synthetic record

Consider a note that says an account was active during a meeting. The weak version is one sentence: the account was logged in at 10:15. The technical version lists its parts. The source is an authentication record exported under a written mandate, not a screenshot from a chat. The artefact identifier is the exact export filename plus a hash recorded at first view. Creation time is the event time in UTC, with the clock source noted. Observation time is when the examiner opened the export, in local time, with its own clock note. The custody entry names who delivered the export and when. The observation is narrow: the record contains an authentication event for that account at that UTC time. The inference is separate: the account may have been used by its owner, but the record alone cannot prove who typed. The unverified item is whether another person had access to the credential. The finding therefore says active authentication event, not the person was present. That difference is not pedantry; it is the boundary a reviewer will test.

### Signals that change the conclusion

| Signal | Supports | Could also mean | Next check |
|---|---|---|---|
| Hash matches first record | The artefact is unchanged | Both copies were altered identically before hashing | Check who recorded the first hash and when |
| Creation time earlier than observation | Normal ordering | Clock skew or backdated metadata | Record the clock source for both times |
| Second source agrees | Corroboration | Both sources inherit the same bad clock | Find a source with an independent time base |
| No custody entry | Unknown handling | A log exists but was not attached | Request the missing entry or mark the gap |

Study these seven objects until you can name them without notes. When you meet a new topic later, ask which of them it touches. That question turns any vendor domain into a reviewable structure rather than a list of nouns.

---

## Fields a reviewer will look for

These fields turn a statement into an address. They are descriptive, not procedural.

| Field or value | Technical meaning | Example from a synthetic record | What it cannot prove |
|---|---|---|---|
| Artefact ID | Names one exact object in the record | export-2026-11-27A.log | That the object is authentic |
| Hash algorithm label | Shows which digest rule was used | SHA-256 | That the source data was correct at creation |
| UTC event time | Clock time attached to the activity itself | 2026-11-27T09:41:18Z | That the clock was accurate |
| Observation time | When a reviewer first saw the artefact | 2026-11-28T02:10:00Z | That observation caused the event |
| Custody entry | Names a handoff with date and role | intake, analyst R, 2026-11-28 | That no other handoff occurred |
| Claim label | States the narrow assertion being made | observed copy matches index | That the assertion covers unexamined copies |

### Interpretation errors to avoid

- Calling a hash proof of truth. Record it as proof of sameness only.
- Treating observation time as event time. Label each clock separately.
- Saying a custody entry proves an unbroken chain. It documents only listed handoffs.
- Reading a claim label as a conclusion about the whole case. Keep it scoped to one artefact.

---

## Where good work fails

Every row below describes a shortcut taken before a record existed. The table
is not a list of exotic mistakes; these are ordinary pressures that appear in
busy labs, incidents, and offices. Read the last column as the habit that
prevents the failure, not as a slogan.

| Failure pattern | What it looks like | Concrete cost | Habit that prevents it |
|---|---|---|---|
| Skipping authority | Examiner starts before the mandate is written | Inadmissible work and personal liability | STOP until written authority exists |
| Label-first analysis | Tool output is called a conclusion | Overstated findings and peer rejection | Label every claim as observed or inferred |
| Unrecorded handling | Artefact moves without a custody entry | Broken chain and lost confidence | Record each handover at the time |
| Vendor-page quoting | A blog number is repeated as fact | Wrong exam or policy assumptions | Attach a date and source tier |
| Single artefact focus | One screenshot stands alone | Finding collapses under review | Corroborate with independent records |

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
Can I name the authority? --no--> STOP
        | yes
Can I name the exact artefact? --no--> STOP
        | yes
Can I record the time and source? --no--> STOP
        | yes
Can I state what I did not verify? --no--> REWORK
        | yes
PROCEED TO NEXT GATE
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

### Case 1 - Case A — The lawyer wants proof

**Context.** A lawyer asks whether a credential proves an expert can testify.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** The investigator separates the marker from the sample of work it represents and asks for the actual report and scope. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** A credential opens a conversation; it does not replace a reviewable record.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 2 - Case B — The friend's laptop

**Context.** A learner wants to practise on a friend's laptop with verbal permission.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** They decline and build a synthetic lab instead, recording the boundary in a scope note. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Informal consent is not a custody record; safe practice needs clean evidence.

Review question: which gate in this case would you have opened first, and what would you have written in it?

### Case 3 - Case C — The SOC lead

**Context.** A blue-team lead wants CHFI to improve incident work.

**Constraints.** The people involved have limited time, incomplete records, and a written
scope that does not answer every question. None of those facts widens authority;
each is a reason to write the boundary down before continuing.

**Decisions.** They map the credential to evidence handling, timeline reasoning, and reporting gaps rather than prestige. They record the observation, label the inference separately, and state what
remains unverified before sharing the note with anyone.

**What this teaches.** Fit is decided by the work you need to do, not by a logo.

Review question: which gate in this case would you have opened first, and what would you have written in it?

---

## Self-assessment worksheet

Answer Yes, Partial, or No before reading any key. Partial is a study target,
not a shame label. The evidence column forces you to name an artefact rather than
a feeling.

| Question | Answer | Evidence you can point to | Next action if not Yes |
|---|---|---|---|
| Describe CHFI as a vendor-backed digital-forensics credential with a dated source note? |  |  | Re-read the relevant table. |
| Separate a certification from the training that prepares a candidate for it? |  |  | Re-read the relevant table. |
| Explain why authority and scope precede any contact with evidence? |  |  | Re-read the relevant table. |
| Distinguish an observation from an inference in a forensic note? |  |  | Re-read the relevant table. |
| Name four artefacts that make a finding reviewable? |  |  | Re-read the relevant table. |
| Recognise marketing claims and refuse to repeat them as policy? |  |  | Re-read the relevant table. |
| Identify who benefits from the path and who should choose a different goal? |  |  | Re-read the relevant table. |
| Reach a documented decision about whether CHFI serves your objective? |  |  | Re-read the relevant table. |
| Can I say who authorised this examination and where the authority is written? |  | Scope note or mandate | Stop technical work until authority is written. |
| Can I state what I did not verify in this topic? |  | Limitations paragraph | Add a limitations line to the relevant note. |

Ten Yes answers suggest a clear decision. Several Partial answers are normal. Any No in the authority row means stop technical work.

---

## Practice by section

Answer aloud or in notes before opening each key. These questions rehearse
decisions, not vocabulary recall. A wrong answer is useful if it exposes a gate
you had not written down.

**Q1.** Q1. What does CHFI reasonably evidence about a holder?
<details><summary>Key</summary>

**A1.** It evidences a bounded, assessed sample of digital-forensics work, not unlimited competence or authority.

</details>

**Q2.** Q2. Why does authority precede acquisition?
<details><summary>Key</summary>

**A2.** Because contact with evidence changes the record; without authority the work may be inadmissible and personally risky.

</details>

**Q3.** Q3. Name the two labels every claim should carry.
<details><summary>Key</summary>

**A3.** Observation and inference, each linked to a source and time.

</details>

**Q4.** Q4. What is a dated source note?
<details><summary>Key</summary>

**A4.** A record of what an official page said on a specific date, with a review trigger.

</details>

**Q5.** Q5. Why is a hash useful in a forensic note?
<details><summary>Key</summary>

**A5.** It identifies the exact artefact examined so another person can compare like with like.

</details>

**Q6.** Q6. What is forensic readiness?
<details><summary>Key</summary>

**A6.** The organisational habit of preserving useful evidence through policy, logging, retention, and trained staff.

</details>

**Q7.** Q7. How should a marketing statistic be treated?
<details><summary>Key</summary>

**A7.** As a claim requiring provenance, sample, and date, not as a decision input by itself.

</details>

**Q8.** Q8. What would make you defer CHFI?
<details><summary>Key</summary>

**A8.** If your goal needs a different jurisdiction, specialism, or hands-on legal role that this path does not address.

</details>

If you missed several questions, do not reread the whole article. Find the
table row that covers the miss, rewrite it in your own words, and create one
small synthetic exercise in your own lab. The next section gives you a repeatable
structure for that work.

---

## Common mistakes worth memorising

Short phrases are easier to recall than long rules. Keep this list next to the templates.

- **Skipping authority.** Examiner starts before the mandate is written -> STOP until written authority exists.
- **Label-first analysis.** Tool output is called a conclusion -> Label every claim as observed or inferred.
- **Unrecorded handling.** Artefact moves without a custody entry -> Record each handover at the time.
- **Vendor-page quoting.** A blog number is repeated as fact -> Attach a date and source tier.
- **Single artefact focus.** One screenshot stands alone -> Corroborate with independent records.
- **Authority from a badge.**
- **A timestamp treated as intent.**
- **Absence treated as proof.**

---

## Reusable templates and checklists

Copy these into your notes. They are structures, not conclusions; value comes
from honest use. Fill every line, including the one that records what you do not
know.

```
Question:            [the decision this note supports]
Authority:           [document + date + named approver]
Scope:               [included] / [excluded]
Artefact:            [identifier + hash + first-seen time]
Observation:         [what the source actually showed]
Inference:           [what I conclude and why]
Not verified:        [what remains open]
Next gate:           [STOP / ESCALATE / CONTINUE]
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
authority that allowed you to look at it. 'Credential' is useful here precisely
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

In this topic, **Role and scope** is where the structure becomes concrete; **Skipping authority**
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

- [CHFI vs GCFA, EnCE & CFCE](https://siedysoes.github.io/csix-chfi/#/en/fundamentals/chfi-vs-others) - web edition.
- [Legal Authority, Chain of Custody & Ethics](https://siedysoes.github.io/csix-chfi/#/en/fundamentals/legal-and-ethics) - web edition.
- [Investigation Lifecycle: From Intake to Courtroom](https://siedysoes.github.io/csix-chfi/#/en/fundamentals/investigation-lifecycle) - web edition.
- [Core Domains: Evidence, Artefacts & Analysis](https://siedysoes.github.io/csix-chfi/#/en/exam/core-domains) - web edition.

---

## Glossary

Definitions are deliberately plain. If a definition needs a tool name to make sense, shorten it until it does not.

| Term | Plain-language meaning |
|---|---|
| **CHFI** | A vendor-backed digital-forensics credential; verify current terms on the official page |
| **DFIR** | Digital forensics and incident response, two linked but distinct practices |
| **Chain of custody** | A dated record of who held an artefact and why |
| **Integrity** | The property that an artefact still matches its first recorded state |
| **Acquisition** | Creating a defensible copy under authority |
| **Triage** | Deciding what deserves attention first under time pressure |
| **Artefact** | A digital object that can carry evidence value |
| **Observation** | What was directly seen in an in-scope source |
| **Inference** | A conclusion reasoned from stated observations |
| **Forensic readiness** | The ability of an organisation to preserve useful evidence |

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

- [CHFI vs GCFA, EnCE & CFCE](chfi-vs-others.md)
- [Legal Authority, Chain of Custody & Ethics](legal-and-ethics.md)
- [Investigation Lifecycle: From Intake to Courtroom](investigation-lifecycle.md)
- [Core Domains: Evidence, Artefacts & Analysis](../exam/core-domains.md)
