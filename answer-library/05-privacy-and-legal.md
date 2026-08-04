# Domain 5 — Privacy, Legal, and Regulatory

> **Not legal advice.** This library gives you language that accurately describes common
> arrangements. Whether a given regulation applies to you, and what role you hold under it,
> is a legal determination. Anything touching EU AI Act role classification, GDPR lawful
> basis, or automated decision-making should be confirmed with counsel before it goes into
> a contract or an attestation.

---

## Q5.1 — What is your role under the EU AI Act?

**Current as of August 2026.** Article 50 transparency obligations took effect 2 August
2026. Obligations for high-risk systems were pushed to December 2027, with certain
sector-specific obligations to August 2028. Reviewers ask this now because their own
compliance program requires them to classify their vendors.

**Most common — deployer, limited risk**
> We act as a **deployer** of AI systems under the EU AI Act. We use third-party
> general-purpose AI models via API without training, fine-tuning, or substantially
> modifying them, and we do not place AI systems on the EU market under our own name.
>
> Our AI features are **not** high-risk systems under Annex III: they do not perform
> biometric identification, and are not used for employment decisions, access to essential
> services, creditworthiness, education access, law enforcement, or migration purposes.
>
> Where our systems interact directly with individuals or generate content, we meet the
> Article 50 transparency obligations applicable from 2 August 2026 by [DESCRIBE — see
> Domain 6].

**If you fine-tune or brand your own AI system**
> We may act as a **provider** with respect to [SYSTEM], as we [fine-tune MODEL / place an
> AI system on the market under our own name]. We have assessed this system as [risk
> category] because [REASONING]. Our compliance activities include [technical
> documentation, record-keeping, transparency measures, human oversight design]. We are
> tracking the phased obligation dates, including the extension of high-risk obligations to
> December 2027.

**If you have no EU nexus**
> We do not currently offer services to users in the EU and have assessed the EU AI Act as
> not presently applicable to our operations. We monitor this as our market expands. Our AI
> governance program is designed to align with [NIST AI RMF / ISO 42001] and would support
> EU AI Act compliance if we enter that market.

**Common error:** claiming to be a deployer while shipping a fine-tuned model under your
own brand. Get the classification right — it determines a materially different obligation
set, and a wrong answer here is one a sophisticated reviewer's counsel will catch.

---

## Q5.2 — What is the lawful basis for personal data processed by AI systems? (GDPR)

**Tier A**
> Where we process personal data through AI systems on behalf of customers, we act as a
> **processor** under GDPR Art. 28, processing only on documented instructions from the
> customer as controller. The customer determines the lawful basis for that processing.
> Our DPA at [URL] governs this relationship and incorporates SCCs for transfers outside
> the EEA. Our AI providers are engaged as subprocessors under equivalent terms.
>
> Where we process personal data as a controller — [e.g., internal operational uses] — our
> lawful basis is [legitimate interests / contract performance], documented in our record
> of processing activities, with a legitimate interests assessment completed where relied
> upon.

**Tier B**
> We act as a processor for customer personal data processed through AI features, under our
> DPA at [URL], processing only on customer instruction. Our AI providers are subprocessors
> under equivalent terms with SCCs where applicable.

**Tier C**
> We process customer personal data as a processor under our Data Processing Agreement,
> acting on customer instructions. AI features do not change this relationship — our AI
> provider acts as a subprocessor and is contractually restricted to processing on our
> instruction, with no rights to use the data for its own purposes.

---

## Q5.3 — Where is data processed geographically?

**Tier A**
> Our primary infrastructure operates in [REGION(S)]. AI inference occurs in [REGION],
> using [PROVIDER]'s [regional endpoint / data residency offering]. Where processing
> involves transfer outside the EEA, we rely on Standard Contractual Clauses supplemented
> by [transfer impact assessment / additional technical measures]. Regional processing
> commitments are available for [EU / specific regions] — see [URL]. Provider locations are
> disclosed in our subprocessor register.

**Tier B**
> Data is processed in [REGION]. Our AI provider processes inference requests in [REGION].
> Transfers outside the EEA are covered by Standard Contractual Clauses in our DPA and our
> providers' terms.

**Tier C**
> Our infrastructure is hosted in [REGION] and our AI provider processes requests in
> [REGION]. We rely on Standard Contractual Clauses for transfers outside the EEA. We do
> not currently offer region-pinned processing.

**Check your provider's actual routing.** Default API endpoints frequently route across
regions unless you've explicitly selected a regional endpoint. This is a common
inadvertent misstatement.

---

## Q5.4 — Do AI systems make automated decisions about individuals?

**What they're checking:** GDPR Art. 22 and EU AI Act high-risk classification. Both hinge
on this.

**Most companies**
> No. Our AI systems do not make decisions producing legal or similarly significant effects
> concerning individuals. AI output is [informational / advisory / a draft for human
> review], and any consequential decision is made by a human user who reviews the output and
> retains full discretion to disregard it. GDPR Art. 22 is therefore not engaged.

**If AI meaningfully influences consequential decisions**
> Our AI systems [DESCRIBE ROLE] in decisions regarding [DOMAIN]. A human reviewer
> [DESCRIBE the actual review — see the warning below] before any decision takes effect.
> Individuals may [request human review / contest a decision / obtain an explanation] via
> [MECHANISM]. We have assessed this system as [CLASSIFICATION] under the EU AI Act and
> apply [CONTROLS].

**Do not claim human review that is rubber-stamping.** "A human clicks approve" is not
meaningful human oversight under either GDPR Art. 22 or the EU AI Act if the human lacks
the information, authority, time, or competence to actually disagree. Regulators and
sophisticated reviewers both test this. If your review is nominal, either strengthen it or
describe it accurately.

---

## Q5.5 — Do you have a DPA covering AI processing, and does it flow down to AI providers?

**Tier A**
> Yes. Our DPA at [URL] covers all processing of customer personal data, including
> processing through AI features. It incorporates SCCs, specifies our security measures,
> commits to breach notification within [N hours], and grants audit rights. AI providers
> are engaged as subprocessors under agreements imposing obligations no less protective
> than those we owe our customers, including prohibition on use of data for their own
> purposes and on training.

**Tier B**
> Yes. Our standard DPA covers AI processing and lists our AI providers as subprocessors.
> We have executed DPAs with each AI provider containing training-exclusion and
> confidentiality terms.

**Tier C**
> Yes. Our DPA covers all processing of customer data, including AI features, and we have
> executed [PROVIDER]'s data processing terms, which prohibit use of submitted data for
> training and restrict them to processing on our instruction.

---

## Q5.6 — Who owns AI-generated output, and how do you address IP risk?

**Common arrangement**
> Output generated from a customer's input through our service belongs to the customer, as
> set out in [SECTION] of our terms. We claim no ownership of customer input or of output
> generated from it.
>
> We rely on the IP indemnification our AI providers offer for their generated output
> [SPECIFY — most enterprise AI providers now offer this for their commercial tiers], and
> we [do / do not] extend indemnification to customers under [SECTION] of our agreement.
>
> We note, as our terms state, that AI-generated content may not be eligible for copyright
> protection in some jurisdictions and that customers remain responsible for reviewing
> output before relying on it.

**Two things reviewers look for:** whether you pass through provider indemnification, and
whether your terms are honest about the copyrightability question. Being upfront on the
second reads as competence, not weakness.
