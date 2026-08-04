# How to Use This Answer Library

## The problem this solves

Your customer's procurement or security team sent you an AI vendor questionnaire. It has
somewhere between 20 and 80 questions. It arrived with a deadline attached to a contract
renewal, and nobody at your company has written answers to questions like this before.

The instinct is to either (a) leave things blank, or (b) claim controls you don't have.
Both lose deals. Blanks read as "we haven't thought about this." Overclaims get caught at
the next diligence round or, worse, become a contractual misrepresentation.

This library gives you a third option: **accurate answers that are written well.**

## The core principle

> A reviewer is not looking for a perfect program. They are looking for evidence that
> somebody at your company has thought about this, owns it, and can describe it honestly.

A well-written "not yet, here's our plan and here's what we do instead" scores better with
a competent reviewer than a vague "yes." Reviewers read hundreds of these. They can tell.

## Maturity tiers

Every question in this library has three answer variants. Pick the one that is **true for
you**, not the one that sounds best.

| Tier | Who you are | Typical company |
|------|-------------|-----------------|
| **Tier A** | Formal program, documented, evidence exists | Post-SOC 2, dedicated security staff |
| **Tier B** | Practices exist and are consistent, documentation is partial | Series A/B, security is someone's half-job |
| **Tier C** | Early. Ad hoc but not reckless. Honest about the gap. | Seed stage, no dedicated security function |

**Tier C answers are not disqualifying.** A Tier C answer that names a real compensating
control and a real target date is a normal, fundable answer. Enterprise buyers sign
contracts with Tier C vendors constantly — they just want it disclosed so they can put it
in their own risk register.

## How to pick a tier

Ask, for each answer: *if the customer asked me for evidence of this tomorrow, could I
produce it?*

- Yes, a document exists → Tier A
- Yes, but I'd have to write it up from what we actually do → Tier B
- No → Tier C

Never claim a tier you cannot evidence. The follow-up request for evidence is the single
most common way an overclaimed questionnaire falls apart.

## Rules that apply to every answer

1. **Never leave a field blank.** "Not applicable" with a one-line reason always beats
   empty. Blanks get flagged for follow-up; reasoned N/As usually don't.

2. **Answer the question that was asked**, then add context. Reviewers scan for the
   yes/no first. Lead with it.

3. **Name a role, not a person.** "The Head of Engineering owns this" survives turnover.
   "Dave owns this" does not, and it tells the reviewer you have a bus-factor problem.

4. **Dates must be real.** If you write "policy targeted for Q1," someone will ask in Q2.
   An honest "no current timeline" is safer than a date you'll miss.

5. **Distinguish what you build from what you buy.** Most questionnaire pain comes from
   conflating "we use a vendor's AI feature" with "we built and trained a model." These
   carry completely different obligations. See `03-vendors-and-models.md`.

6. **Match the scope of the question.** If they ask about the AI in the product you sell
   them, don't volunteer your internal use of coding assistants. Answer accurately within
   scope; over-disclosure creates review surface for no benefit.

## The answers that actually kill deals

These are the ones to catch before the questionnaire goes back:

| Answer | Why it kills |
|--------|--------------|
| "Customer data may be used to improve our models" | Near-automatic rejection at any regulated buyer. If true, fix the underlying config before answering. Usually it's a default setting nobody checked. |
| "We do not log AI system inputs and outputs" | Reads as an inability to investigate an incident. Even minimal logging is worth standing up before you answer. |
| Any blank in the privacy or data-residency section | Triggers legal review, which adds weeks. |
| "We do not know which models/subprocessors are used" | Reads as no vendor management at all. An incomplete inventory is far better than no inventory. |
| Contradictions between sections | The fastest way to lose reviewer trust. Run the consistency check in `delivery/qa-checklist.md`. |

## Before you send

Run the QA checklist. The two failure modes that matter are **internal contradiction**
(section 2 says no customer data touches models, section 5 says data is retained for
tuning) and **unevidenced claims** (anything Tier A you can't produce a document for).

## A note on scope

This library covers AI-specific questions. It assumes you already have answers for
general security questionnaire content — encryption, access control, SOC 2 status, BCDR.
If you don't, that's a different and more foundational gap, and you should close it first.
