# Domain 3 — Models, Providers, and Subprocessors

The distinction that governs this entire domain:

- **You are a deployer** if you call somebody else's model through an API. This is most companies.
- **You are a provider** if you train, fine-tune, or substantially modify a model, or if
  you put your own name on an AI system you place on the market.

Under the EU AI Act these carry materially different obligations, and reviewers
increasingly ask you to state which you are. Conflating them is the most common technical
error in this section. See `05-privacy-and-legal.md` Q5.1.

---

## Q3.1 — Which AI models and providers do you use?

**What they're checking:** that you can name them. Vagueness here reads as no vendor
management.

**Tier A**
> Our AI system inventory records the model and provider for each system. Currently:
>
> | System / Feature | Provider | Model | Purpose | Data categories |
> |---|---|---|---|---|
> | [Feature] | [Provider] | [Model] | [Purpose] | [Categories] |
>
> All providers are listed in our subprocessor register at [URL], and customers receive
> [N days] advance notice of subprocessor changes. Model or provider changes go through
> our change management process and vendor review.

**Tier B**
> We use [PROVIDER] via their enterprise API for [PURPOSE], and [PROVIDER] for [PURPOSE].
> These are listed in our subprocessor list at [URL]. We do not train or host our own
> models.

**Tier C**
> We use [PROVIDER]'s API for [PURPOSE]. That is currently our only AI provider. We do not
> train or host our own models.

**Give the table if you can.** It answers four other questions at once and reviewers
consistently respond well to it.

---

## Q3.2 — Are AI providers listed as subprocessors, and do customers get notice of changes?

**What they're checking:** GDPR Art. 28 compliance. An AI provider processing personal
data is a subprocessor, full stop. Companies miss this constantly because the AI vendor
feels like a "tool" rather than a data processor.

**Tier A**
> Yes. All AI providers that process personal data on our behalf are listed in our
> subprocessor register at [URL]. We maintain a Data Processing Agreement with each,
> incorporating Standard Contractual Clauses where transfers outside the EEA occur.
> Customers are notified [N days] in advance of new or replacement subprocessors and may
> object per our DPA.

**Tier B**
> Yes. Our AI providers are listed as subprocessors at [URL] and we have DPAs in place with
> each. Customers receive advance notice of subprocessor changes.

**Tier C**
> Yes — [PROVIDER] is disclosed as a subprocessor and we have executed their DPA. We
> notify customers of subprocessor changes [describe mechanism, e.g., "by email to account
> administrators"].

**If your AI providers are not on your subprocessor list, add them before answering.**
This is a genuine compliance gap, not a documentation nicety, and it's an easy one to
close.

---

## Q3.3 — What due diligence do you perform on AI providers?

**Tier A**
> AI providers are assessed under our third-party risk management program before adoption
> and on a [annual] recurring basis. Assessment covers: independent security attestations
> (SOC 2 Type II, ISO 27001); data handling terms, specifically training exclusion and
> retention; data residency and transfer mechanisms; DPA and SCC availability; security
> architecture including tenant isolation; incident notification commitments; and service
> continuity. Findings are documented and material risks are recorded in our risk register.

**Tier B**
> We review AI providers before adoption, covering their security attestations, data
> handling and training terms, retention, and DPA availability. Reviews are documented and
> repeated when terms change materially.

**Tier C**
> Before adopting an AI provider, [ROLE] reviews their security documentation and data
> handling terms — specifically whether submitted data is used for training, how long it
> is retained, and whether a DPA is available. We prefer providers holding SOC 2 Type II or
> ISO 27001. This review is not yet a formalized recurring program.

---

## Q3.4 — Do you train, fine-tune, or modify models?

**Most companies (Tier A/B/C alike)**
> No. We use third-party foundation models via API without training, fine-tuning, or
> weight modification. Our AI functionality is implemented through prompt design,
> retrieval of the customer's own data, and application logic around the model's output.
> Under the EU AI Act we act as a **deployer** rather than a provider for these systems.

**If you do fine-tune**
> Yes. We fine-tune [MODEL] for [PURPOSE]. Training data consists of [SOURCES — be
> specific; if customer data is involved, see Q2.1, which governs]. Fine-tuned models are
> [single-tenant / shared across customers — say which, it matters enormously]. Training
> data is reviewed for [PII removal / licensing / quality] before use. Model versions are
> tracked and evaluated against [BENCHMARKS] before release.

**Shared-vs-single-tenant is the follow-up question** if you fine-tune. A model fine-tuned
on one customer's data and served to others is a data leakage vector, and a sophisticated
reviewer will ask. Have the answer ready.

---

## Q3.5 — What happens if your AI provider has an outage or terminates service?

**What they're checking:** concentration risk. Increasingly common since 2025.

**Tier A**
> Our AI system inventory identifies provider dependencies for each feature. [Feature]
> degrades gracefully to [FALLBACK BEHAVIOR] during provider unavailability rather than
> failing the broader application. We maintain [a secondary provider / an abstraction layer
> permitting provider substitution] and have validated [MODEL] on [ALTERNATE PROVIDER].
> Provider dependency is reflected in our business continuity plan, and AI-dependent
> features are classified as [TIER] in our service tiering.

**Tier B**
> AI-dependent features are designed to degrade gracefully rather than block core
> application functionality. Our integration is abstracted such that we could substitute
> providers, though we have not fully validated an alternate provider in production.

**Tier C**
> We currently depend on [PROVIDER] for our AI features. If unavailable, [FEATURE] is
> unavailable but core application functionality is unaffected. We have not implemented a
> secondary provider; we consider this an accepted risk given [feature is non-critical /
> stage of company].

An honest accepted-risk statement is fine here. Reviewers accept concentration risk that
is *identified and bounded* far more readily than risk that hasn't been considered.

---

## Q3.6 — Do you use open-source or self-hosted models?

**If no**
> No. We use hosted commercial models via API only.

**If yes**
> Yes. We run [MODEL] [self-hosted in our VPC / on MODEL_HOST]. Model weights are obtained
> from [SOURCE] and verified via [checksum / signature]. The model runs in [ENVIRONMENT]
> with [network isolation / no outbound access]. We track the model's license
> ([LICENSE]) and have confirmed our use complies with it. Model updates go through our
> change management process.

**Two follow-ups to expect:** license compliance (some "open" model licenses restrict
commercial use or impose acceptable-use terms that flow down to you), and weight
provenance. Self-hosting is a strong answer on data residency — lead with that benefit.
