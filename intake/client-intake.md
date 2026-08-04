# Intake Questionnaire

Answer these and you can complete most AI vendor questionnaires. Every question here maps
to something a reviewer will ask.

**Time required:** 30–45 minutes, but two items need verification rather than recall:
**Q3.1** (training exclusion) and **Q3.2** (retention). Check the actual console setting
and the actual contract. Do not answer those from memory or from a marketing page — this
is the most common source of a wrong answer.

---

## 1. Company and scope

1.1 Company name, and the legal entity name that appears on contracts:

1.2 Approximate headcount:

1.3 What does your product do, in two sentences a non-customer would understand?

1.4 Do you have customers or users in the EU or UK? *(Determines EU AI Act and GDPR relevance.)*

1.5 Do you process any regulated data — PHI, payment card data, financial account data, children's data?

1.6 Existing attestations: SOC 2 Type I/II, ISO 27001, ISO 42001, HITRUST, none. Include report date and period if held.

1.7 Who sent the questionnaire, and what's the deadline?

---

## 2. AI inventory

For each AI feature or tool — in your product **and** internal tools used with company or customer data:

| # | Feature / tool | Provider & model | Purpose | Data it processes | Customer-facing? |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

2.1 Do you train, fine-tune, or host your own models? If yes, which and on what data?

2.2 Do any AI features **take actions** — send email, modify records, call external APIs, execute code — rather than only returning output for a human to read?

2.3 Do you use retrieval over customer data (RAG, embeddings, vector search)? If yes, how is the index separated between tenants?

---

## 3. Data handling — **verify, don't recall**

3.1 **For each provider: is submitted data excluded from training?** Where did you confirm this — console setting, contract clause, or provider policy page? Which tier/endpoint are you on?

> This single answer decides more deals than the rest of the questionnaire combined. If
> the answer is yes-it-is-used, check whether it's a changeable default before we write
> anything — it usually is.

3.2 **How long does each provider retain submitted data?** Where did you confirm it? Do you have a zero-retention arrangement?

3.3 What geographic region does inference run in? Have you explicitly selected a regional endpoint, or are you on the default? *(Defaults often route across regions.)*

3.4 Are AI providers listed on your public subprocessor list? Link:

3.5 Do you have executed DPAs with each AI provider?

3.6 Are AI inputs and outputs logged? What fields, retained how long, where?

3.7 How long is customer data retained generally, and what's your deletion SLA?

---

## 4. Controls

4.1 Can the model access data stores directly, or does retrieval go through your application layer with the user's permissions enforced there?

4.2 How are prompts assembled — from specific defined fields, or by passing records to the model?

4.3 Is model output escaped or validated before rendering?

4.4 Are model versions pinned, or do you take provider updates automatically?

4.5 Has AI been included in any penetration test or security testing? Firm and date:

4.6 **If you have agents (2.2 = yes):** what identity do they run as, what's the permission scope, what actions are allowlisted, and what requires human confirmation?

4.7 Can AI features be disabled — globally? Per-tenant? Self-service or via support?

---

## 5. Governance

5.1 Who owns AI risk? Give the **role**, not a name:

5.2 Do you have a written AI policy? Attach it, or note "none."

5.3 Is there an approval step before a new AI tool is used with company data? Describe what actually happens, not what should happen.

5.4 Is AI covered in security awareness training?

5.5 Does your incident response plan mention AI? Have you run an AI tabletop?

---

## 6. Transparency

6.1 Are AI features labeled as AI in your interface?

6.2 Does AI-generated content carry machine-readable provenance marking, or only a visible label? *(Art. 50(2) requires machine-readable.)*

6.3 Is AI output advisory, or does it drive decisions with legal or significant effects on individuals?

6.4 If it influences such decisions: what does the human review actually consist of, and does the reviewer have the information and authority to disagree?

6.5 Where is AI use documented for customers? Link:

---

## 7. Contractual

7.1 Link to your DPA, subprocessor list, terms of service:

7.2 What's your breach notification commitment (hours from determination)?

7.3 Do you pass through AI provider IP indemnification to customers?

7.4 Who owns AI-generated output under your terms?

---

## 8. Anything else

8.1 Anything about your AI use you'd be uncomfortable disclosing?

> Answer this honestly — it's the most valuable question here. Whatever it is, we need to
> handle it deliberately rather than have a reviewer find it. There's almost always a way
> to describe a real limitation accurately without losing the deal. Being caught concealing
> one is what loses deals.

8.2 Have you answered an AI questionnaire before? If so, attach it — consistency with prior answers matters.
