# AI Acceptable Use and Governance Policy

> **Template.** Replace every `[BRACKETED]` value. Delete sections that don't apply rather
> than leaving aspirational text — a policy describing controls you don't operate is worse
> than a shorter, accurate one, because it becomes an audit finding and a
> misrepresentation risk.
>
> Reviewers ask for this document by name. Having it is a large share of the value.

---

**Policy owner:** [ROLE]
**Approved by:** [ROLE]
**Effective date:** [DATE]
**Last reviewed:** [DATE]
**Review cycle:** Annual, or upon material change to AI use

---

## 1. Purpose

This policy governs how [COMPANY] evaluates, adopts, and uses artificial intelligence
systems. It exists to allow the productive use of AI while protecting company, customer,
and personal data and meeting our contractual and regulatory obligations.

## 2. Scope

This policy applies to all employees, contractors, and third parties acting on behalf of
[COMPANY], and to all AI systems used in the course of company business — whether embedded
in our products, used internally for productivity, or accessed through third-party
services. It applies regardless of whether the AI system is paid for by the company.

## 3. Definitions

| Term | Definition |
|---|---|
| **AI system** | Software that generates outputs such as content, predictions, recommendations, or decisions from input data using machine learning or similar techniques. |
| **AI agent** | An AI system that can take actions in other systems, rather than only producing output for human review. |
| **Provider** | An organization that develops an AI system, or places one on the market under its own name. |
| **Deployer** | An organization that uses an AI system under its own authority. [COMPANY] is a deployer of third-party models. |
| **Prompt** | Input submitted to an AI system, including any data included with it. |

## 4. Roles and responsibilities

| Role | Responsibility |
|---|---|
| [EXECUTIVE ROLE] | Executive accountability for AI risk. Approves this policy. |
| [SECURITY/TECH ROLE] | Reviews and approves new AI systems and use cases. Maintains the AI system inventory. Assesses AI vendors. |
| [ENGINEERING ROLE] | Implements required technical controls in AI features. Ensures changes to AI functionality receive security review. |
| [LEGAL/PRIVACY ROLE] | Reviews contractual and regulatory implications, including DPAs and regulatory classification. |
| All personnel | Comply with this policy. Obtain approval before using a new AI tool with company or customer data. Report suspected AI-related incidents. |

## 5. Approved use

AI systems may be used for business purposes where the use has been approved under
Section 6 and complies with the data restrictions in Section 7.

Personnel remain **fully accountable for output they use or act upon.** AI output is a
draft, not an authority. Where output is used in customer deliverables, code, security
decisions, or external communications, the responsible individual must review it for
accuracy before use.

## 6. Approval of AI systems

No AI system may be used with company or customer data until approved by [ROLE].

Approval requires review of:

1. The intended use case and data categories involved
2. Whether the provider uses submitted data for model training — **use for training is
   disqualifying** for any system processing company or customer data
3. Data retention periods and deletion commitments
4. Data processing location and transfer mechanisms
5. Availability of a Data Processing Agreement where personal data is involved
6. The provider's security posture, including independent attestations
7. Whether the system takes autonomous actions, and if so, its permission scope

Approved systems are recorded in the AI System Inventory (Section 9). Approval is
reassessed [annually] and whenever the provider materially changes its terms.

## 7. Data restrictions

The following **must not** be submitted to any AI system without written approval from
[ROLE]:

- Customer data, except through AI features approved for that purpose
- [Protected health information / regulated data categories applicable to you]
- Payment card data
- Credentials, API keys, private keys, or secrets of any kind
- Personal data of special categories under GDPR Art. 9
- Source code from [restricted repositories], where applicable
- Information subject to third-party confidentiality obligations

Consumer-tier AI interfaces **must not** be used with any company or customer data.
Only approved business or enterprise tiers, which carry appropriate data terms, may be
used. Where an equivalent consumer and business tier exist, personnel must confirm they
are operating in the approved tier.

## 8. Prohibited uses

AI systems must not be used to:

- Make final decisions affecting an individual's employment, compensation, access to
  services, or legal rights without meaningful human review
- Generate content presented as human-authored where disclosure is required by law,
  contract, or platform terms
- Perform emotion recognition or biometric categorization of individuals
- Generate synthetic media depicting real people without their consent
- Circumvent security controls, or process data the user is not otherwise authorized to
  access
- Any purpose prohibited by the AI provider's acceptable use terms

## 9. AI system inventory

[ROLE] maintains an inventory of AI systems in use, recording for each: system name and
purpose, provider and model, business owner, data categories processed, whether
customer-facing, whether it takes autonomous actions, and risk classification.

The inventory is reviewed [quarterly] and updated whenever an AI system is adopted,
materially changed, or retired.

## 10. Technical controls for AI features in our products

Where AI is incorporated into [COMPANY] products, the following apply:

- **Least privilege.** Models have no direct access to data stores or privileged
  operations. Retrieval and actions occur through the application layer, which enforces
  the requesting user's authorization independently of model output.
- **Tenant isolation.** AI processing is scoped to a single tenant per request. Shared
  indexes, caches, or context spanning tenants are prohibited.
- **Bounded prompts.** Prompts are assembled server-side from defined fields rather than
  arbitrary records.
- **Output handling.** Model output is treated as untrusted and validated or escaped
  before rendering or downstream use.
- **Logging.** AI requests and responses are logged with user, tenant, timestamp, and
  model version, retained for [PERIOD].
- **Agent constraints.** AI agents operate under scoped credentials limited to an
  allowlist of operations, cannot exceed the requesting user's permissions, and require
  human confirmation for irreversible or externally visible actions.
- **Version control.** Model versions are pinned where the provider supports it; version
  changes are managed as changes under change management.
- **Disablement.** AI features can be disabled globally and per-tenant without a
  deployment.

## 11. Transparency

Where users interact with an AI system, this is disclosed in the interface. Where our
products generate synthetic content, that content is marked as machine-generated in both
human-visible and machine-readable form where applicable.

[COMPANY] documentation identifies which product features use AI, their intended use,
and their known limitations.

## 12. Human oversight

AI output within [COMPANY] products is advisory. Users review output before acting on it
and may edit or reject it at any point. No AI system makes decisions producing legal or
similarly significant effects concerning individuals without meaningful human review by a
person with the information, authority, and competence to disagree.

## 13. Incident reporting

Suspected AI-related incidents must be reported immediately to [ROLE / CHANNEL].
Reportable events include:

- Sensitive or customer data disclosed through model output
- Prompt injection resulting in unauthorized action or data access
- Data from one tenant exposed to another through an AI feature
- An AI agent taking action outside its intended scope
- Materially incorrect output that caused or could cause customer harm
- Notification of a security incident from an AI provider

AI incidents are handled under the [COMPANY] Incident Response Plan. No separate or
extended notification timeline applies to AI incidents.

## 14. Training

Personnel receive guidance on this policy during onboarding and at [annual] refresh.
Engineering personnel working on AI features receive additional guidance on the technical
controls in Section 10.

## 15. Compliance and enforcement

Violations may result in disciplinary action up to and including termination, and for
contractors, termination of engagement. Exceptions to this policy require written approval
from [ROLE] and are recorded with a defined expiry date.

## 16. Regulatory position

[COMPANY] acts as a **deployer** of third-party AI systems under the EU AI Act. We do not
train, fine-tune, or substantially modify foundation models, nor place AI systems on the
market under our own name. [ADJUST IF UNTRUE — this determines a materially different
obligation set.]

Our AI systems are not high-risk systems under Annex III. Where our systems interact
directly with individuals or generate synthetic content, we apply the transparency
measures in Section 11 in accordance with Article 50, applicable from 2 August 2026.

This position is reassessed [annually] and upon material change to our AI use.

## 17. Revision history

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | [DATE] | [ROLE] | Initial issue |
