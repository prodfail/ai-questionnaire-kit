# Domain 7 — Incident Response, Monitoring, and Assurance

Reviewers use this domain to test whether your AI program is real or documentary. The
strongest answers here connect AI to processes you already run, rather than describing a
parallel AI-specific apparatus that probably doesn't exist.

---

## Q7.1 — Does your incident response process cover AI-specific incidents?

**Tier A**
> Yes. AI-related incidents are handled under our established incident response plan, with
> an AI-specific addendum defining scenarios and response steps: unintended disclosure of
> sensitive data through model output, prompt injection resulting in unauthorized action or
> data access, cross-tenant data exposure via retrieval or caching, harmful or materially
> incorrect output causing customer impact, agent action outside intended scope, and AI
> provider compromise or outage.
>
> Roles, severity classification, and escalation follow our existing IR plan. Customer
> notification commitments are set out in our [DPA / MSA] at [N hours] from determination.
> The plan is tested [annually] through tabletop exercises, with AI scenarios included in
> our most recent exercise on [DATE].

**Tier B**
> Yes. AI incidents are handled under our incident response plan, which includes
> AI-specific scenarios such as data exposure through model output and prompt injection.
> Severity classification, escalation, and customer notification follow our standard
> process and contractual commitments.

**Tier C**
> AI-related incidents are handled under our existing incident response process, which
> covers data exposure and unauthorized access regardless of the system involved.
> [ROLE] leads response. We have not yet developed AI-specific playbooks or run an
> AI-focused tabletop; this is [planned / under consideration].

**The Tier A tell is the scenario list.** Anyone can say "our IR plan covers AI." Naming
six concrete AI failure modes demonstrates you've actually thought it through, and it costs
you nothing but the thinking.

---

## Q7.2 — Will you notify us of AI-related incidents, and within what timeframe?

**Tier A**
> Yes. Security incidents affecting customer data, including those originating in AI
> systems, are notified per our contractual commitment of [N hours] from determination of a
> reportable incident. Notification includes the nature of the incident, data categories
> and scope affected, containment actions taken, and remediation status, with updates as
> the investigation progresses. We do not apply a different or longer standard to AI-related
> incidents.

**Tier B / C**
> Yes. AI-related incidents affecting customer data are subject to the same notification
> commitments as any other security incident — [N hours] per our DPA.

**Never** offer a longer notification window for AI incidents than for others. It implies
you consider AI incidents less serious, and reviewers notice.

---

## Q7.3 — How do you monitor AI output quality, drift, or degradation?

**What they're checking:** whether "it got worse and nobody noticed" is a realistic outcome.
Genuinely relevant given how often providers update models underneath you.

**Tier A**
> We maintain an evaluation suite covering representative cases for each AI feature, run
> before releases and when a provider model version changes. We monitor production signals
> including user override and correction rates, feedback submissions, error and refusal
> rates, and latency. Material degradation triggers review by [ROLE]. Provider model version
> changes are treated as changes under our change management process rather than accepted
> silently, and we [pin model versions where the provider supports it].

**Tier B**
> We test AI features against a set of representative cases before releases and when model
> versions change, and we monitor user feedback and correction rates in production. Quality
> issues are triaged by [ROLE].

**Tier C**
> We rely primarily on user feedback channels and support reports to identify AI output
> quality issues, which are triaged by [ROLE]. We do not yet run automated evaluation
> suites. [Where true: "We pin model versions so that provider-side updates do not change
> behavior without our deliberate action."]

**Version pinning is the highest-value item here** if you don't do it. Unpinned models mean
your system's behavior can change without any deployment on your side — which is both a real
operational risk and a question you'll keep failing.

---

## Q7.4 — Do you have third-party attestations covering AI systems?

**Tier A**
> Our SOC 2 Type II report covers the systems and infrastructure supporting our AI
> features, and AI-specific controls are included within the scope of our [Security /
> Confidentiality] criteria. Our most recent report covers [PERIOD] and is available under
> NDA. [Where applicable: "We are pursuing ISO/IEC 42001 certification for our AI
> management system, targeted for DATE."] We map our AI controls to [NIST AI RMF].

**Tier B**
> Our SOC 2 Type II covers the infrastructure supporting our AI features. AI-specific
> controls are not separately scoped in the report, though the underlying access control,
> logging, change management, and vendor management controls apply to AI systems. Report
> available under NDA.

**Tier C**
> We do not currently hold third-party attestations. [If applicable: "We are pursuing
> SOC 2 Type II with a target report date of DATE."] Our AI providers hold [SOC 2 Type II /
> ISO 27001], and we can provide their reports where their terms permit.

**Do not imply your SOC 2 covers AI controls if it doesn't.** This is verifiable — they'll
read the report — and getting caught inflating scope taints every other answer.

---

## Q7.5 — Do you maintain records of AI system operation for audit?

*Increasingly asked in EU AI Act framing, which contemplates automatic log retention for
high-risk systems over an appropriate period, with six months as a common reference point.*

**Tier A**
> Yes. We retain logs of AI system operation — requests, responses, model and version
> invoked, user and tenant attribution, and timestamps — for [PERIOD, ideally ≥6 months] in
> tamper-evident, access-controlled storage. Retention meets or exceeds the record-keeping
> expectations we have assessed as applicable, and supports incident investigation and
> customer inquiry. We additionally retain documentation of AI system design, risk
> assessment, testing, and change history.

**Tier B**
> Yes. AI operation logs are retained for [PERIOD] with access controls, alongside our
> design and change documentation for AI features.

**Tier C**
> AI system activity is captured in our application logs and retained for [PERIOD]. We
> maintain change history for AI features through our version control and deployment
> records.

---

## Q7.6 — How do you handle AI provider security incidents?

**Tier A**
> Our agreements with AI providers include security incident notification commitments.
> Provider incidents are triaged under our incident response process: we assess whether our
> data was in scope, determine customer impact, and notify affected customers under our own
> notification commitments where impact is confirmed or reasonably suspected. We monitor
> provider security advisories and status channels, and provider incident history is
> considered in our recurring vendor reviews. Where a provider incident warrants it, we can
> [suspend the affected feature / fail over to an alternate provider].

**Tier B**
> Provider incidents are handled under our incident response process. We assess whether our
> data was affected and notify customers per our commitments where impact is identified. We
> monitor provider advisories and can disable affected AI features if needed.

**Tier C**
> If an AI provider notifies us of a security incident, we assess whether our data was
> involved and notify affected customers under our standard notification commitments. We
> can disable the affected AI feature while we investigate.

**The disable capability is the substantive part** of this answer at every tier. If you
can't turn a feature off quickly, that's the gap to close.
