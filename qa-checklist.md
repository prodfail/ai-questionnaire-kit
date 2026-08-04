# QA Checklist — Run Before Sending

Two failure modes matter: **internal contradiction** and **unevidenced claims**. Both
destroy reviewer trust in every other answer, including the true ones.

---

## 1. Consistency

Contradictions are the fastest way to lose a reviewer. These pairs must agree:

- [ ] **Training exclusion vs. retention.** If you said data isn't used for training, no
      later answer may describe retaining data for tuning, improvement, or "quality."
- [ ] **Provider list vs. subprocessor list.** Every provider named anywhere in the
      questionnaire appears on the public subprocessor list — and vice versa.
- [ ] **Deployer claim vs. fine-tuning.** If you claimed deployer status under the EU AI
      Act, no answer may describe training or fine-tuning models.
- [ ] **"No automated decisions" vs. product description.** If you said AI output is
      advisory, nothing elsewhere may describe AI deciding, approving, scoring, or routing
      without a human.
- [ ] **Logging vs. incident response.** If you claimed AI incident investigation
      capability, you must have said inputs and outputs are logged.
- [ ] **Tenant isolation vs. retrieval architecture.** If you claimed no cross-tenant data
      sharing, no answer may describe a shared index, cache, or embedding store.
- [ ] **Opt-out vs. architecture.** If you said customers can disable AI features, confirm
      that's actually enforced and someone can execute it today.
- [ ] **Region claims vs. actual endpoints.** If you stated a processing region, confirm a
      regional endpoint is explicitly selected rather than defaulted.

## 2. Evidence

For every **Tier A** answer, ask: *if they request evidence tomorrow, can I produce it?*

- [ ] Every named policy exists as a document, with an owner and a date.
- [ ] Every stated review cadence has actually happened at least once.
- [ ] Every named date — pen test, policy review, tabletop — is real and verifiable.
- [ ] Every attestation claim matches the actual report scope. Do not imply SOC 2 covers
      AI controls if the report doesn't scope them.
- [ ] Every retention number was verified against the provider's current terms, not recalled.
- [ ] Every contractual commitment quoted matches the actual executed contract language.

**Downgrade anything that fails.** A Tier B answer you can evidence beats a Tier A answer
you can't.

## 3. Completeness

- [ ] No blank fields. Every question has an answer or a reasoned "not applicable."
- [ ] No "N/A" without a reason attached.
- [ ] No "industry best practices," "as needed," or "where appropriate" standing alone as
      an answer.
- [ ] Every role reference is a role, not a person's name.
- [ ] Every date is real; no aspirational timelines you'll miss.

## 4. Scope discipline

- [ ] Answers address the AI in the product being purchased. Internal productivity tool use
      is disclosed only where the question actually asks.
- [ ] No volunteering of roadmap, architecture detail, or known issues beyond what's asked.
- [ ] Nothing disclosed that's covered by another customer's NDA.

## 5. The deal-killers

Confirm none of these appear:

- [ ] "Customer data may be used to improve our models" — if this is true, verify it's not
      just an unreviewed default before accepting it as the answer.
- [ ] "We do not log AI inputs and outputs."
- [ ] "We do not know which models are used."
- [ ] Any blank in the privacy or data-residency section.
- [ ] An AI-specific breach notification window longer than the general one.
- [ ] A claim of human oversight that is actually a rubber stamp.

## 6. Legal review

- [ ] Anything becoming a contractual representation has been reviewed by counsel.
- [ ] EU AI Act role classification confirmed with counsel if there's any EU nexus.
- [ ] No commitment made that the company can't operationally honor today.

## 7. Final read

- [ ] Read it start to finish in one pass, as a skeptical reviewer would.
- [ ] The three weakest answers are identified, and there's a plan for the follow-up.
- [ ] Someone other than the author has read it.

---

**If a reviewer asks a follow-up you can't answer, say so and give a date.** "We don't have
that today; here's what we do instead, and here's when we'll have it" is a normal, survivable
answer. Guessing is not.
