# Domain 2 — Data Handling and Model Training

**This is the section that decides the deal.** Nearly every rejection traces back to a
question in this domain, and specifically to Q2.1.

Before writing anything here, go verify the actual configuration. Do not answer from
memory or from what a vendor's marketing page says. Check the setting in the console and
check the contract. The most common cause of a bad answer here is a default nobody looked at.

---

## Q2.1 — Is customer data used to train, fine-tune, or improve AI models?

*Variants: "Will our data be used for model training?" / "Do you use customer content to
improve your services?" / "Is our data used to train third-party models?"*

**What they're checking:** the single question their legal team cares most about. A "yes"
is close to disqualifying at regulated buyers, and often triggers a contractual
prohibition even at unregulated ones.

**Answer this in two parts** — your own models, and your vendors' models. Reviewers
routinely catch vendors who answer only the first half.

**Tier A**
> No. Customer data is not used to train, fine-tune, or otherwise improve any model,
> either our own or those of our AI providers.
>
> For third-party models, we use enterprise API endpoints under agreements that
> contractually prohibit use of submitted data for training. Specifically: [PROVIDER —
> e.g., "OpenAI API under their standard API data usage policy, which excludes API data
> from training"], [PROVIDER]. Consumer-tier interfaces, which may carry different data
> terms, are prohibited for company and customer data under our acceptable use policy.
>
> Where we operate our own models, they are trained only on [licensed / synthetic /
> internally generated] data. Customer data is excluded by design.

**Tier B**
> No. Customer data is not used for model training. We access third-party models through
> enterprise API agreements that contractually exclude submitted data from training
> [NAME PROVIDERS]. We do not train or fine-tune our own models on customer data.

**Tier C**
> No. We do not train or fine-tune any models. We use third-party AI services via their
> business/API tiers, under which submitted data is not used for training. Our policy
> prohibits submitting customer data to consumer AI interfaces where different data terms
> may apply.

### If the answer is genuinely yes

Do not hide it and do not soften it into ambiguity — a discovered misrepresentation here
is far worse than a disclosed yes. Say it plainly, then bound it:

> Yes, in a limited and specific respect. [EXACT DESCRIPTION — what data, for what
> purpose, in what system]. This is [opt-in / opt-out via SETTING / limited to
> aggregated and de-identified data / limited to customers on our free tier]. Customers
> may [exclude their data via MECHANISM]. Data used for this purpose is [describe
> minimization, de-identification, retention limit]. We can contractually commit to
> excluding your data from this use, and this is available as a standard contract term.

That last sentence is the one that saves the deal. If you can offer a contractual carve-
out, lead with the fact that you can.

**Before you accept a "yes":** check whether it's actually a default you can turn off. In
a large share of cases, the "yes" is an unreviewed vendor setting rather than a deliberate
product decision, and flipping it converts a deal-threatening answer into a clean "no."

---

## Q2.2 — What categories of data are submitted to AI systems?

**What they're checking:** whether you know, and whether regulated data is in scope.

**Tier A**
> Our AI system inventory records the data categories processed by each system. In
> aggregate, data submitted to AI systems is limited to [e.g., customer-submitted document
> text, support ticket content, product telemetry]. Submission of [PHI / payment card data
> / credentials / special-category personal data under GDPR Art. 9] to AI systems is
> prohibited by policy and enforced through [DLP tooling / input filtering / architectural
> controls]. Data classification rules governing AI submission are documented in our
> [POLICY NAME].

**Tier B**
> Data submitted to AI systems is limited to [CATEGORIES]. Our policy prohibits submitting
> [regulated categories] to AI systems. We rely primarily on policy and engineering review
> rather than automated enforcement.

**Tier C**
> AI systems in our product process [CATEGORIES]. Internally, staff use of AI tools is
> restricted by policy to non-sensitive data; customer data and [regulated categories] may
> not be submitted without approval from [ROLE].

**Don't say:** "all customer data may be processed." Scope it, even loosely.

---

## Q2.3 — How long is data submitted to AI systems retained, and where?

**Tier A**
> Prompt and completion data submitted to our AI providers is retained by the provider for
> [N days, typically 0–30] for abuse monitoring under our enterprise agreement, after which
> it is deleted. [Note zero-retention arrangements if you have them.] Within our own
> systems, AI inputs and outputs are retained for [PERIOD] under our data retention
> schedule and are deleted per our standard deletion process. Processing occurs in
> [REGION]; see our subprocessor list at [URL] for provider locations.

**Tier B**
> Data submitted to our AI providers is retained per their enterprise terms — currently
> [N days] for [PROVIDER] — and is not used for training. Within our systems, AI inputs
> and outputs follow our standard data retention schedule of [PERIOD]. Processing occurs
> in [REGION].

**Tier C**
> We use [PROVIDER]'s API, under which submitted data is retained for [N days] for abuse
> monitoring and then deleted. We do not separately retain AI inputs and outputs beyond
> [what your application logs retain and for how long]. Processing occurs in [REGION].

**Go verify the number.** Provider retention windows changed materially through 2025–2026
and differ by tier and by whether zero-retention was negotiated. A wrong number here is a
correction email later.

---

## Q2.4 — Can customers request deletion of data processed by AI systems?

**Tier A**
> Yes. Data processed by AI systems is subject to the same deletion rights and processes
> as all other customer data. Deletion requests are fulfilled within [N days] across
> primary storage, backups per our backup retention cycle, and logs. Because we do not use
> customer data for training, there is no model retraining or unlearning requirement
> associated with deletion. Our AI providers delete submitted data on their retention
> cycle and provide contractual deletion commitments.

**Tier B**
> Yes. AI-processed data is covered by our standard data deletion process and is deleted
> within [N days] of a verified request. As we do not train models on customer data, no
> model-level remediation is required.

**Tier C**
> Yes. Customer data processed by AI features is deleted alongside other customer data on
> request, per our standard process. Data held transiently by our AI provider is deleted on
> their retention cycle of [N days].

**The sentence that matters** is the one noting no model retraining is needed. Reviewers
worry about data being irreversibly baked into model weights. Say it explicitly.

---

## Q2.5 — Is data segregated between customers in AI processing?

**Tier A**
> Yes. AI requests are scoped to a single tenant's data at the point of retrieval, and
> tenant isolation controls that apply to our primary data stores apply equally to data
> used in AI features. Where retrieval-augmented generation is used, the retrieval index is
> [partitioned per tenant / filtered by tenant identifier with authorization enforced
> server-side]. No shared context, embedding store, or cache spans tenants.

**Tier B**
> Yes. AI features operate on a single tenant's data per request, enforced by the same
> authorization layer that governs all data access in our application. Embeddings and
> retrieval indexes are scoped per tenant.

**Tier C**
> Yes. Our AI features process data only within the requesting customer's tenant, using the
> same access controls that apply throughout our application. We do not maintain shared
> cross-customer indexes or context.

**If you use RAG or embeddings, expect a follow-up.** Cross-tenant leakage through a shared
vector index is a known and actively probed failure mode. If your index isn't partitioned
or filtered server-side, that is a real finding — fix it rather than wording around it.

---

## Q2.6 — Do you use customer data to generate outputs visible to other customers?

**Tier A / B / C — this should be a flat no for nearly everyone**
> No. Outputs generated from a customer's data are returned only to that customer. We do
> not surface one customer's data, or derivatives of it, to any other customer.

If any part of your product does aggregate across customers — benchmarks, trend data,
"companies like yours" features — disclose it here and describe the aggregation and
de-identification. Reviewers find these features during the demo. Disclosing it in the
questionnaire is far better than being caught not having.
