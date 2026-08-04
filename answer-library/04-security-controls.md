# Domain 4 — AI-Specific Security Controls

This domain has gotten sharper through 2026 as reviewers moved from generic questions to
ones that test whether you understand AI-specific attack surface. Prompt injection and
agent permissions are the two areas where a generic answer is now visibly inadequate.

---

## Q4.1 — How do you protect against prompt injection?

*Variants: "What controls address adversarial inputs to AI systems?" / "How do you prevent
manipulation of AI system instructions?"*

**What they're checking:** whether you know that prompt injection has no complete fix and
must be handled architecturally. The wrong answer is claiming you've solved it.

**Tier A**
> We treat prompt injection as a persistent risk that cannot be fully eliminated through
> input filtering, and address it primarily through architecture:
>
> - **Least privilege.** The model has no direct access to data stores or privileged
>   operations. All data retrieval and actions occur through an application layer that
>   enforces the requesting user's authorization independently of model output.
> - **Untrusted content isolation.** Content originating from outside the user's trust
>   boundary is [structurally delimited / processed in a separate context] and is never
>   treated as instruction.
> - **Constrained action surface.** Where the model triggers actions, those are limited to
>   an allowlist of defined operations with validated parameters, not arbitrary execution.
> - **Human confirmation** is required for [irreversible / externally visible /
>   privilege-changing] operations.
> - **Output handling.** Model output is treated as untrusted input by downstream systems
>   and is escaped/validated before rendering or execution.
> - **Testing.** Prompt injection scenarios are included in our [penetration testing /
>   security testing] scope, most recently [DATE].

**Tier B**
> We address prompt injection architecturally rather than relying on filtering. The model
> cannot access data or take actions directly — retrieval and actions go through our
> application layer, which enforces the requesting user's permissions independently of
> model output. Actions available to the model are limited to a defined set. Model output
> is escaped before rendering. We include AI-specific scenarios in our security testing.

**Tier C**
> Our AI features are read-only and do not take actions on a user's behalf, which limits
> injection impact to influencing generated text rather than triggering unauthorized
> operations. Data retrieval is performed by our application under the requesting user's
> permissions, not by the model. Model output is escaped before rendering to prevent
> injection into downstream contexts.

**Don't say:** "We sanitize inputs to prevent prompt injection." Input sanitization is not
a reliable control against prompt injection, and saying so tells an informed reviewer you
don't understand the problem. The credible answer is always about limiting what the model
can *do*, not what it can *read*.

---

## Q4.2 — Are AI system inputs and outputs logged?

**What they're checking:** whether you could investigate an incident. "No" is a serious
finding.

**Tier A**
> Yes. We log AI system requests and responses including timestamp, authenticated user and
> tenant, model and version invoked, and the operation performed. Logs are retained for
> [PERIOD] in [SYSTEM], are access-controlled and tamper-evident, and are integrated with
> our centralized logging and monitoring. Sensitive content within logs is [redacted /
> access-restricted to ROLE]. Log retention supports our incident investigation and, where
> applicable, the record-keeping expectations under the EU AI Act.

**Tier B**
> Yes. AI requests and responses are logged with user, tenant, timestamp, and model
> invoked, retained for [PERIOD] alongside our application logs, with access restricted to
> [ROLE].

**Tier C**
> Yes. AI interactions are captured in our application logs, including which user made the
> request and when, retained for [PERIOD]. We do not have AI-specific monitoring or
> alerting beyond our general application logging.

**If the honest answer is no**, stand up basic logging before you send the questionnaire.
This is usually a few hours of work and converts a serious finding into a clean answer.

---

## Q4.3 — What controls govern AI agents that can take actions?

**Highly current — reviewers began asking this in earnest in 2026.** If you deploy agentic
features, expect it. If you don't, say so clearly; it's a strong answer.

**If you have no agentic features**
> Our AI features are limited to generating text and structured output returned to the
> user. They do not take autonomous actions, call external systems, or modify data. Any
> action resulting from AI output is initiated explicitly by a user.

**Tier A (agentic features present)**
> AI agents operate under scoped, non-human identities with permissions limited to the
> specific operations required, provisioned through our standard identity management and
> reviewed [quarterly] alongside human access reviews. Specifically:
>
> - Agents act **within the requesting user's authorization scope** and cannot exceed it;
>   agent permissions are the intersection of the agent's grant and the user's rights.
> - Available actions are an **explicit allowlist** with validated parameters.
> - **Irreversible or externally visible actions** — [deletion, payment, external
>   communication, permission changes] — require human confirmation.
> - Agent actions are **logged with full attribution** to the initiating user and are
>   distinguishable from human-initiated actions in audit logs.
> - Agents operate under **[rate limits / spend caps / blast-radius constraints]**.
> - Credentials are [short-lived / vaulted / rotated on SCHEDULE] and never exposed to the
>   model context.

**Tier B**
> Our AI agents operate with scoped credentials limited to required operations, act within
> the requesting user's permissions, and are restricted to a defined set of actions. Agent
> actions are logged and attributable. [Irreversible actions require confirmation.]

**Tier C**
> Our agentic functionality is limited to [DESCRIBE NARROWLY]. It operates under [a
> service account with access limited to SCOPE] and cannot [delete data / communicate
> externally / modify permissions]. Actions are logged. We have deliberately kept the
> action surface narrow rather than implementing broad autonomy.

**The question behind the question** is over-permissioned service accounts — an agent
running with admin scope because that was easiest. If that describes you, fix it before
answering; it's the most likely thing to become a real incident.

---

## Q4.4 — Do you filter or moderate AI outputs?

**Tier A**
> Yes. Outputs pass through [provider-level safety filtering plus our own checks] before
> being returned. Controls address [harmful content / PII leakage / prompt or system
> instruction disclosure / injection into downstream rendering contexts]. Output is
> treated as untrusted and escaped before rendering. Filtering effectiveness is evaluated
> [as part of our release testing] and failures are logged and reviewed.

**Tier B**
> Yes. We rely on our provider's built-in safety filtering and apply our own validation
> for [format / PII / prohibited content] before returning output to users. Output is
> escaped before rendering.

**Tier C**
> We rely on the safety filtering built into our AI provider's platform, and we escape
> model output before rendering to prevent injection into the browser context. We do not
> currently apply additional content moderation, as our use case [DESCRIBE why the risk is
> bounded — e.g., "generates structured summaries of the user's own uploaded documents
> rather than open-ended content"].

---

## Q4.5 — Do you perform security testing of AI systems?

**Tier A**
> Yes. AI systems are included in our annual third-party penetration testing scope, most
> recently [DATE] by [FIRM], with AI-specific scenarios covering prompt injection,
> authorization bypass through the AI layer, cross-tenant data access, and agent
> permission boundaries. Internally we run [adversarial testing / red-team exercises /
> automated evaluation suites] against AI features before release. Findings are tracked to
> remediation in [SYSTEM]. A summary report is available under NDA.

**Tier B**
> Yes. AI features are included in our penetration testing scope [FREQUENCY], and we test
> AI-specific scenarios including prompt injection and authorization bypass before
> significant releases. Findings are tracked to remediation.

**Tier C**
> AI features are covered by our general application security testing, including our
> [annual penetration test / code review process]. We have performed targeted testing of
> [prompt injection / authorization boundaries] but do not yet have a formal recurring
> AI-specific testing program.

---

## Q4.6 — How do you prevent sensitive data leaking into prompts?

**Tier A**
> Data submitted to AI systems is constrained at the application layer — prompts are
> assembled server-side from a defined set of fields rather than from arbitrary records,
> so the data reaching the model is bounded by design. [DLP / pattern-based detection]
> screens for [credentials, payment data, regulated identifiers] before submission.
> Data classification rules governing AI submission are documented in [POLICY], and
> engineering review of changes to prompt construction is required.

**Tier B**
> Prompts are assembled server-side from defined fields rather than raw records, bounding
> what can reach the model. Our policy prohibits including [regulated data categories], and
> changes to prompt construction go through code review.

**Tier C**
> Our application controls what data is included in prompts — it is assembled from
> specific fields required for the feature rather than passing arbitrary customer records
> to the model. Internally, our acceptable use policy prohibits staff from submitting
> customer or sensitive data to AI tools without approval.

**The strong answer here is architectural**, not detective. "The prompt is built from
these six fields" is more convincing than "we scan for sensitive data," because it bounds
the problem rather than chasing it.
