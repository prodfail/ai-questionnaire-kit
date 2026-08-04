# AI Vendor Questionnaire Kit

Answer AI security questionnaires without guessing, overclaiming, or leaving blanks.

Enterprise buyers have started adding AI governance questionnaires to vendor due
diligence. If you sell B2B software, one is probably coming — often attached to a renewal,
usually with a short deadline, typically landing on someone who has never written answers
like this before.

This repository is the reference material for answering them accurately.

---

## What's here

| | |
|---|---|
| [`answer-library/`](answer-library/) | ~45 common questions across 7 domains. Each has three answer variants by maturity level, notes on what the reviewer is actually checking, and the specific wording that gets you rejected. |
| [`policy-templates/`](policy-templates/) | An AI Acceptable Use and Governance Policy template. Reviewers ask for this document by name. |
| [`intake/`](intake/) | The 40-question internal intake that gathers everything needed to answer a questionnaire. Start here. |
| [`qa-checklist.md`](qa-checklist.md) | Consistency and evidence review. Run before sending. |

## Start here

1. Fill out [`intake/client-intake.md`](intake/client-intake.md). Budget 30–45 minutes.
   Two items require checking an actual console setting and an actual contract rather
   than answering from memory — they're marked.
2. Read [`answer-library/00-how-to-use.md`](answer-library/00-how-to-use.md) to pick your
   maturity tier.
3. Work through the domain files, adapting the tier that's **true for you**.
4. Run [`qa-checklist.md`](qa-checklist.md).

---

## The premise

> A reviewer is not looking for a perfect program. They are looking for evidence that
> somebody has thought about this, owns it, and can describe it honestly.

Most questionnaire advice assumes you should present the strongest possible posture. That
advice is wrong, and it's why so many questionnaires fall apart at the evidence request.

A well-written "not yet — here's what we do instead, and here's the timeline" scores better
with a competent reviewer than a vague "yes." Reviewers read hundreds of these. They can
tell. And an overclaim that gets discovered doesn't just fail one question — it taints
every other answer, including the true ones.

So every question here has three answer variants, tiered by maturity:

- **Tier A** — formal program, documented, evidence exists
- **Tier B** — practices are real and consistent, documentation is partial
- **Tier C** — early, ad hoc but not reckless, honest about the gap

**Tier C is not disqualifying.** Enterprise buyers sign with early-stage vendors
constantly. They just need it disclosed so they can record it in their own risk register.

The test for which tier you're in: *if they asked for evidence tomorrow, could you produce
it?*

---

## The seven domains

1. **[Governance and inventory](answer-library/01-governance-and-inventory.md)** — who owns AI risk, what AI you run, how new tools get approved
2. **[Data and training](answer-library/02-data-and-training.md)** — the section that decides the deal
3. **[Vendors and models](answer-library/03-vendors-and-models.md)** — providers, subprocessors, deployer vs. provider status
4. **[Security controls](answer-library/04-security-controls.md)** — prompt injection, logging, agent permissions
5. **[Privacy and legal](answer-library/05-privacy-and-legal.md)** — GDPR roles, EU AI Act classification, data residency
6. **[Transparency and oversight](answer-library/06-transparency-and-oversight.md)** — disclosure, content marking, human review
7. **[Incident and monitoring](answer-library/07-incident-and-monitoring.md)** — AI incidents, drift, attestations

---

## Things worth fixing before you answer

Working through the intake usually surfaces a handful of gaps that are cheap to close and
convert a weak answer into a strong one. The recurring ones:

- **AI providers missing from your subprocessor list.** A genuine GDPR Art. 28 gap, and a
  ten-minute fix.
- **No AI system inventory.** Two hours with your SaaS spend and your cloud bill. Most of
  the questionnaire is impossible to answer accurately without it.
- **No AI input/output logging.** Usually a few hours. "We don't log" is a serious finding.
- **Unpinned model versions.** Your system's behavior can change with no deployment on your
  side.
- **No per-tenant kill switch.** Converts several questions into strong answers at once.
- **An over-permissioned agent service account.** The most likely of these to become a real
  incident.

---

## Regulatory context

The EU AI Act's Article 50 transparency obligations took effect **2 August 2026**.
Obligations for high-risk systems were deferred to December 2027, with certain
sector-specific obligations to August 2028. Penalties reach €15M or 3% of worldwide annual
turnover.

For most B2B software companies the practical Article 50 obligations are narrow: disclose
when users interact with an AI system, and mark synthetic content in machine-readable form.
The common failure is not the difficulty — it's not having done the small amount of work
required.

Regulatory dates and provider terms both move. Verify current requirements before relying
on any statement here.

---

## Scope and limits

This covers **AI-specific** questions. It assumes you already have answers for general
security questionnaire content — encryption, access control, SOC 2 status, BCDR. If you
don't, that's a more foundational gap and you should close it first.

**This is not legal advice.** EU AI Act role classification, GDPR lawful basis, and
automated decision-making determinations are legal questions. Anything that becomes a
contractual representation should be reviewed by counsel before it goes out.

Nothing here should be submitted without verifying it against your actual configuration and
contracts. The templates are a starting point for accurate answers, not a substitute for
knowing what's true about your systems.

---

## Contributing

Questions from real questionnaires that aren't covered here are the most useful
contribution — open an issue with the wording as it was asked. Corrections to regulatory
detail are welcome and appreciated, especially as EU AI Act guidance develops.

## License

[CC BY 4.0](LICENSE). Use the templates in your internal policies and questionnaire
responses freely, including commercially and without attribution. Attribution is requested
only if you redistribute this material as a collection.
