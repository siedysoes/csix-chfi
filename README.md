# csix-chfi

![csix-chfi banner](assets/banner.svg)

**Free bilingual (EN/ID) CHFI study guides — legal authority, chain of custody, acquisition concepts, artefacts, timelines, reporting, labs, and careers. Authorised evidence only. No tampering or tracking procedures.**

[![CI](https://github.com/siedysoes/csix-chfi/actions/workflows/ci.yml/badge.svg)](https://github.com/siedysoes/csix-chfi/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-22d3ee)](https://siedysoes.github.io/csix-chfi/)
[![EC-Council](https://img.shields.io/badge/EC--Council-CHFI-22d3ee)](https://www.eccouncil.org/certification/computer-hacking-forensic-investigator/)

`csix-chfi` is a structured knowledge base about the **EC-Council Certified
Hacking Forensic Investigator (CHFI)** path. The official page was checked
**27 Nov 2026**. Program wording, exam logistics, prices, validity, renewal,
CPE or CPD figures, and domain weights can change, so verify all of them on the
[official page](https://www.eccouncil.org/certification/computer-hacking-forensic-investigator/)
before making a decision.

This site explains what the credential represents, how it compares with GCFA,
EnCE, and CFCE, why legal authority and custody come before any contact with
evidence, how an investigation runs from intake to review, what core domains
such as acquisition, artefacts, timelines, memory, network, web, mobile, and
cloud actually ask you to reason about, how to write a finding that survives
review, and how to build a safe portfolio.

Each article is a **full study guide** (about 4,200–5,500 words) with learning
objectives, a mandatory technical-depth block (concrete artefact fields,
synthetic example values, worked records, counter-checks, and interpretation
traps), ASCII decision diagrams, fictional worked cases, scenario exercises
with answer keys, reusable templates, a glossary, and dated verification notes.
The material is meant to be studied, not skimmed. Generic filler is rejected
by the [writing standard](WRITING-STANDARD.md): at least 60% of every article
must be specific to its topic.

> ⚠️ **Independent study resource.** CHFI, EC-Council, and other credential or
> product names are trademarks of their respective owners. This project is
> **unofficial** and **not affiliated with or endorsed by EC-Council**. It
> contains no official courseware, no lab reproductions, no exam dumps, and no
> copyrighted content. Exam duration, question count, pass mark, price, retake
> policy, validity terms, CPE or CPD figures, and domain weights are
> deliberately not stated as permanent facts — verify everything on the
> official page.
>
> 🛡️ **Authorised evidence only.** These guides teach legal authority, custody,
> reasoning, documentation, and defence. They contain **no commands,
> acquisition procedures, evidence-alteration steps, anti-forensics
> instructions, password or key recovery methods, covert tracking, or
> surveillance guidance**. Technical topics are described conceptually: what
> the idea is, what evidence would prove it, how to document it, and how to
> defend it. Practise only with synthetic data or evidence you are mandated to
> examine.
>
> 📄 **Not advice.** This is education, not legal, financial, tax, or
> regulatory advice. Vendor statistics and learner stories are marketing
> claims, not guarantees.

> 🌐 **Read it on the web:** **https://siedysoes.github.io/csix-chfi/**

## What's inside

### Fundamentals (4 articles)

| Article | You'll learn |
|---------|--------------|
| [What Is CHFI](en/fundamentals/what-is-chfi.md) | What the credential represents and who it suits |
| [CHFI vs GCFA, EnCE & CFCE](en/fundamentals/chfi-vs-others.md) | Comparing scope and audience, not prestige |
| [Legal Authority, Chain of Custody & Ethics](en/fundamentals/legal-and-ethics.md) | Mandates, consent, jurisdictions, privacy, and STOP gates |
| [Investigation Lifecycle: From Intake to Courtroom](en/fundamentals/investigation-lifecycle.md) | The end-to-end workflow as reviewable gates |

### Exam & Practice (6 articles)

| Article | You'll learn |
|---------|--------------|
| [CHFI Certification & Verification](en/exam/certification-and-verification.md) | Source ladders, dated observations, and claim confidence |
| [Labs, Toolkits & Safe Practice](en/exam/labs-and-toolkits.md) | Isolation, synthetic ground truth, journals, and teardown |
| [Core Domains: Evidence, Artefacts & Analysis](en/exam/core-domains.md) | Acquisition, metadata, timelines, volatility, and corroboration |
| [Report Writing & Expert Testimony](en/exam/report-and-testimony.md) | Claim maps, limitations, peer review, and spoken boundaries |
| [A Practical Study Plan](en/exam/study-plan.md) | Weekly loops, retrieval, feedback, and plateaus |
| [Costs, Validity & CPD](en/exam/cost-validity.md) | Cost categories and dated policy caveats |

### Career Paths (3 articles)

| Article | You'll learn |
|---------|--------------|
| [Careers After CHFI](en/career/chfi-careers.md) | DFIR roles mapped by tasks, authority, and evidence skills |
| [Building a Safe Portfolio](en/career/safe-portfolio.md) | Synthetic artefacts that show reasoning without disclosure |
| [Next Certifications & Skills](en/career/next-steps.md) | Gap analysis before choosing depth, breadth, or another badge |

Every article exists in **English** (`en/`) and **Indonesian** (`id/`).

## Read on the web

The site is a static single-page app (no server, no tracking) served by GitHub
Pages — it renders the Markdown files in this repo live:

- 🌐 **https://siedysoes.github.io/csix-chfi/**
- Language toggle **EN ↔ ID** in the top bar
- Search box filters topics as you type
- In-article links navigate without page reloads

## Repository layout

```
csix-chfi/
├── index.html        # web app shell
├── app.js            # router + search + language toggle
├── style.css         # dark theme, cyan branding
├── topics.json       # topic manifest (titles + paths, EN/ID)
├── assets/           # banner and vendored renderer
├── en/               # English articles
│   ├── fundamentals/
│   ├── exam/
│   └── career/
├── id/               # Indonesian articles
│   ├── fundamentals/
│   ├── exam/
│   └── career/
├── scripts/          # manifest and link validator
└── .github/workflows # CI: manifest + Markdown hygiene
```

## Contribute

1. Fork and add/edit Markdown under `en/` (and translate under `id/`).
2. Register new topics in `topics.json` (both languages).
3. Keep every article between 4,200 and 5,500 words and follow
   [WRITING-STANDARD.md](WRITING-STANDARD.md).
4. Run `python3 scripts/validate.py` before opening a pull request.

## License

MIT — see [LICENSE](LICENSE).
