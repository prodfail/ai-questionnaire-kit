# Domain 1 — AI Governance and System Inventory

Reviewers start here because it's diagnostic. If you can't say who owns AI risk and what
AI you're running, the rest of your answers carry less weight regardless of content.

---

## Q1.1 — Do you have a formal AI governance policy?

*Variants: "Do you maintain a written policy governing AI use?" / "Is AI use governed by
documented internal policy?"*

**What they're checking:** whether AI decisions are made by a process or by whoever felt
like shipping something.

**Tier A**
> Yes. We maintain a written AI Acceptable Use and Governance Policy, reviewed annually
> and most recently updated [DATE]. It defines approved AI systems and use cases,
> prohibited uses, data classification rules governing what may be submitted to AI
> systems, vendor review requirements, and human oversight expectations. It is owned by
> [ROLE] and acknowledged by all staff during onboarding and at annual policy refresh.

**Tier B**
> Yes. We maintain a written AI Acceptable Use Policy covering approved tools, prohibited
> data types, and review requirements for new AI vendors. It is owned by [ROLE]. Formal
> annual review and staff attestation are being added as part of our [FRAMEWORK] program;
> current target is [DATE].

**Tier C**
> Not yet as a standalone policy. AI use is currently governed under our existing
> Acceptable Use and Data Classification policies, which restrict submission of
> [customer data / PHI / regulated data] to any external service without review, and that
> restriction applies to AI tools. [ROLE] approves new AI tools before adoption. A
> dedicated AI governance policy is [in draft / planned for DATE].

**Don't say:** "We follow industry best practices." It's the single most recognizable
non-answer in the genre and reviewers treat it as a "no."

---

## Q1.2 — Who is accountable for AI risk within your organization?

**What they're checking:** that a named role owns this, and that it's senior enough to
say no to a shipping team.

**Tier A**
> [ROLE, e.g., Chief Information Security Officer] holds executive accountability for AI
> risk. Day-to-day review is performed by [ROLE/committee], which evaluates proposed AI
> use cases against our governance policy prior to deployment. AI risks are recorded in
> our enterprise risk register and reviewed [quarterly] with leadership.

**Tier B**
> [ROLE] is accountable for AI risk and approves new AI systems and use cases prior to
> deployment. Material risks are escalated to [ROLE/leadership] as part of our regular
> security review cadence.

**Tier C**
> [ROLE, e.g., our CTO] is accountable for AI-related decisions, including approval of new
> AI tools and review of how they handle company and customer data. Given our size we do
> not have a separate AI governance committee; this responsibility sits with our existing
> [security / engineering leadership] function.

**Don't say:** a person's name with no role. Don't say "all employees are responsible" —
that means nobody is, and reviewers read it that way.

---

## Q1.3 — Do you maintain an inventory of AI systems in use?

**What they're checking:** that you know what you're running. This is also the single
most useful artifact for *you* — most of the rest of the questionnaire is impossible to
answer accurately without it.

**Tier A**
> Yes. We maintain a documented AI system inventory covering each system's purpose, the
> underlying model and provider, data categories processed, business owner, risk
> classification, and whether it is customer-facing. The inventory is reviewed [quarterly]
> and updated as part of our change management process. New AI systems cannot be deployed
> to production without an inventory entry.

**Tier B**
> Yes. We maintain an inventory of AI systems used in our product and internally,
> recording purpose, provider, and data categories processed. It is updated when new tools
> are adopted. Formal review cadence and risk classification are being added.

**Tier C**
> We maintain a list of AI tools and services in use, including the providers involved and
> what each is used for. It is not yet a formal risk-classified inventory with a defined
> review cycle, though [ROLE] approves new AI tools before adoption so additions are
> tracked. Formalizing this is [in progress / planned].

**If you genuinely have nothing:** build the list before you answer. It is a two-hour
exercise — check your SaaS spend, your cloud bill, and ask engineering what API keys
exist. Answering "no" here when you could have answered "yes" in an afternoon is a
self-inflicted wound.

---

## Q1.4 — How do you classify the risk level of your AI systems?

*Often EU AI Act–driven. See `05-privacy-and-legal.md` for the role question.*

**Tier A**
> We classify AI systems using a documented risk framework aligned to the EU AI Act risk
> categories and [NIST AI RMF / ISO 42001]. Classification considers whether the system
> makes or materially influences decisions about individuals, the data categories
> processed, whether output is customer-facing, and the degree of human oversight applied.
> Classification determines the review depth, testing, and oversight controls required
> before deployment.

**Tier B**
> We assess each AI system before deployment based on whether it processes personal or
> customer data, whether it is customer-facing, and whether its output influences
> decisions about individuals. Higher-sensitivity systems receive additional review and
> human oversight. We are formalizing this into a documented classification scheme
> aligned to [FRAMEWORK].

**Tier C**
> We do not yet use a formal risk classification scheme. In practice we distinguish
> between AI used for internal productivity, which carries data-handling restrictions
> under our acceptable use policy, and AI used in our product, which goes through security
> review before release. None of our AI systems make automated decisions about individuals
> [ADJUST IF UNTRUE — see Q5.4].

---

## Q1.5 — Do employees receive training on approved AI use?

**Tier A**
> Yes. AI acceptable use is covered in onboarding and in annual security awareness
> training, with role-specific guidance for engineering on secure AI development
> practices. Completion is tracked and reported to leadership.

**Tier B**
> Yes. AI acceptable use is covered in our security awareness training and communicated
> when the policy is updated. Completion is tracked.

**Tier C**
> AI use expectations are communicated to staff through our acceptable use policy and
> onboarding materials rather than a dedicated training module. Dedicated AI training is
> [planned / under consideration].

---

## Q1.6 — Do you have a process for approving new AI tools or use cases?

**What they're checking:** shadow AI. This is a top-three reviewer concern in 2026,
because the honest answer at most companies is "people expense whatever they want."

**Tier A**
> Yes. New AI tools and use cases require review and approval by [ROLE/committee] prior to
> adoption. Review covers data categories the tool will process, the provider's data
> handling and training practices, contractual terms including any DPA, and required
> oversight controls. Approved tools are added to our AI system inventory. Procurement and
> expense controls are configured to route AI tool requests through this process.

**Tier B**
> Yes. New AI tools require approval from [ROLE] before adoption or before any company or
> customer data is submitted to them. Review covers what data the tool will handle and the
> provider's stated data-use and retention practices.

**Tier C**
> Employees are required under our acceptable use policy to obtain approval from [ROLE]
> before using a new AI tool with any company or customer data. This is a lightweight
> review rather than a formal intake process. We recognize unapproved tool adoption as a
> risk and [describe what you actually do — e.g., "review SaaS spend periodically for
> unapproved services"].

**Don't say:** "Employees may use any publicly available AI tool." Even if true, say what
data restrictions apply. Unrestricted use with no data boundary is a finding at any
reviewer with a pulse.
