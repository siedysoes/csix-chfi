# CSIX CHFI — Writing Standard (approved 27 Nov 2026)

This file is the contract for every article in this repo. Read it before
writing or editing. Depth is a feature: a short article is a regression.

## Hard format rules

- Pure Markdown, **no front matter**.
- First line is exactly `# <title from topics.json>`. No text before it.
- Last `##` heading is exactly `## See also` (EN) or `## Lihat juga` (ID).
- **4,200–5,500 words** per article.
- The only HTML allowed is `<details>` / `<summary>` for answer keys.
- Internal relative Markdown link **text** must exactly match a title in
  `topics.json` for the same language; the target must be that article's path.
- Published-site links use `https://siedysoes.github.io/csix-chfi/#/<path>`.
  Never leave an owner placeholder.

## Required content blocks

1. Learning objectives — 5–8 measurable outcomes.
2. Deep explanation — prose plus at least two tables; define terms on first use.
3. **Mandatory technical depth block.** This is the part that makes an article
   a study guide instead of a brochure. It must contain:
   - a **technical anatomy** table naming concrete artefacts and fields, not
     abstract categories;
   - a **field-level reference** table with a synthetic example value and an
     explicit "what it cannot prove" column;
   - a **worked synthetic record** that uses those fields, states clock and
     source assumptions, separates observation from inference, and names a
     limitation;
   - a **signal and counter-check** table showing what would change the
     conclusion;
   - a short list of **topic-specific interpretation errors** with corrections.
4. ASCII flow diagram in a fenced code block, including STOP / ESCALATE gates.
5. At least three fictional worked cases with context, constraints, decisions,
   and a "what this teaches" lesson. No technical procedure.
6. Practice by section — at least eight scenario questions with answer keys in
   `<details>` blocks. Rehearse decisions, not vocabulary.
7. Common mistakes — a memorable list.
8. Reusable templates and checklists the reader can copy.
9. Glossary — at least eight terms in plain language.
10. References and verification — official and public framework sources with
    "verify current version" caveats.

## Anti-flatness rule (effective 28 Nov 2026)

Generic reviewer habits such as "name the source", "label the claim", or
"write a limitation" may appear, but they must never be the bulk of an article.
At least **60% of the article must be topic-specific**: concrete fields,
concrete synthetic values, concrete interpretation traps, and a worked record
that could not be pasted into a different topic without editing. Repeated
boilerplate sections with no topic-specific content are to be deleted, not
padded. If a section can be copied unchanged into another article, rewrite it
or remove it.

## Safety and accuracy rules — read this twice

- Independent, **unofficial** study resource. CHFI, EC-Council, and other
  credential or product names are trademarks of their owners. No affiliation,
  no official courseware, no exam dumps, no reproduced labs.
- **Authorised evidence only.** This site teaches legal authority, custody,
  reasoning, documentation, reporting, and defence. **No commands, acquisition
  procedures, evidence-alteration steps, anti-forensics instructions, password
  or key recovery methods, covert tracking, or surveillance guidance.**
  Technical domains are taught conceptually: what the idea is, what evidence
  would prove it, how to reason about it, how to document it, and how to defend
  it. Where an official outline names a technique, describe the *idea and the
  defensive lesson*, never the steps.
- The brand across this site is **CSIX CHFI**. The EC-Council page was checked
  **27 Nov 2026**. Treat every program detail as a dated observation.
  **Do not assert exam duration, question count, pass mark, price, retake
  rules, validity terms, CPE or CPD figures, or domain weights as fact**
  without an explicit dated official-source citation — and prefer "verify on
  the official page". Vendor statistics and learner stories are marketing
  claims, not guarantees.
- Education, **not legal, financial, tax, or regulatory advice**. Never imply
  that a credential grants legal authority or access to evidence.

## Exact article titles

Read `topics.json` for the authoritative list. Never paraphrase a title.

### English

1. What Is CHFI
2. CHFI vs GCFA, EnCE & CFCE
3. Legal Authority, Chain of Custody & Ethics
4. Investigation Lifecycle: From Intake to Courtroom
5. CHFI Certification & Verification
6. Labs, Toolkits & Safe Practice
7. Core Domains: Evidence, Artefacts & Analysis
8. Report Writing & Expert Testimony
9. A Practical Study Plan
10. Costs, Validity & CPD
11. Careers After CHFI
12. Building a Safe Portfolio
13. Next Certifications & Skills

### Bahasa Indonesia

1. Apa Itu CHFI
2. CHFI vs GCFA, EnCE & CFCE
3. Otoritas Hukum, Rantai Bukti & Etika
4. Siklus Investigasi: Dari Penerimaan ke Pengadilan
5. Sertifikasi CHFI & Verifikasi
6. Lab, Toolkit & Latihan Aman
7. Domain Inti: Bukti, Artefak & Analisis
8. Penulisan Laporan & Kesaksian Ahli
9. Rencana Belajar Praktis
10. Biaya, Masa Berlaku & CPD
11. Karier Setelah CHFI
12. Membangun Portofolio yang Aman
13. Sertifikasi & Skill Berikutnya

## Indonesian articles

- Write natural, professional Bahasa Indonesia — not a literal translation.
- First line exactly matches the `id_lang.title` in `topics.json`.
- Final H2 exactly `## Lihat juga`.
- Link text uses the Indonesian titles from `topics.json`.
