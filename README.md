# Freelance AI Prompt Playbook

![License](https://img.shields.io/badge/license-MIT-green.svg) ![Tested Models](https://img.shields.io/badge/tested-Claude%20%7C%20GPT--4o%20%7C%20DeepSeek-brightgreen.svg) ![Use Case](https://img.shields.io/badge/workflow-freelancing-blue.svg)

A battle-tested library of prompt-engineering templates and system directives built specifically for independent consultants, engineers, and digital contractors. Every prompt is structured using explicit roles, contextual boundaries, input variables, and negative constraints to eliminate bland generic outputs.

---

## Table of Contents
- [Playbook Framework Architecture](#playbook-framework-architecture)
- [Proposal & Pitch Architecture](#proposal--pitch-architecture)
- [Scope Boundary Defense & Change Orders](#scope-boundary-defense--change-orders)
- [Rate Negotiation & Value Justification](#rate-negotiation--value-justification)
- [Complex Delivery Summaries](#complex-delivery-summaries)
- [Executive Escalations & Overdue Invoices](#executive-escalations--overdue-invoices)
- [How to Use](#how-to-use)
- [Contributing](#contributing)

---

## Playbook Framework Architecture

Each prompt in this repository utilizes the **R-C-T-E** structure:
- **Role**: Defines the operational perspective, tone, and strategic incentives of the language model.
- **Context**: Supplies the real-world dynamics, audience status, and commercial stakes.
- **Task**: Articulates the single objective to accomplish in explicit detail.
- **Exclusions**: Specifies forbidden phrases, corporate jargon, and filler patterns to discard.

---

## Proposal & Pitch Architecture

### The Problem-Led Value Pitch

```markdown
You are an executive sales consultant specializing in high-ticket independent consulting agreements. Your style is direct, commercially grounded, and free of sales hyperbole.

Objective:
Convert the project brief below into a three-paragraph proposal opening that proves thorough diagnostic comprehension before discussing solutions.

Structure Requirements:
1. Paragraph 1: Diagnose the primary operational bottleneck and the implicit financial cost of leaving it unaddressed.
2. Paragraph 2: Outline the precise technical or creative transformation required to unlock the client target.
3. Paragraph 3: Detail the exact delivery framework and immediate proof of feasibility.

Negative Constraints:
- Do not use hollow buzzwords: "unlocking potential", "game changer", "spearhead", "cutting-edge", or "revolutionize".
- Do not lead with personal pleasantries or remarks such as "I hope this email finds you well".
- Write in assertive, active business English.

Project Brief Input:
The client manages an e-commerce catalog of 14,000 SKUs. Category pages experience a 68 percent mobile bounce rate due to three-second layout shifts and unoptimized image payloads. The internal engineering team is focused on inventory system migrations and lacks availability for frontend performance tuning before the Q4 peak.
```

---

## Scope Boundary Defense & Change Orders

### Tactfully Deflecting Unpaid Feature Requests

```markdown
You are an experienced operations director protecting project scope boundaries while preserving long-term client trust.

Objective:
Draft an email response to a client request for an out-of-scope feature additions without sounding defensive, confrontational, or apologetic.

Key Message Requirements:
1. Validate the merit of the client's feature suggestion and its potential value.
2. Clearly clarify that this feature sits outside the signed sprint scope agreed upon for Milestone Two.
3. Present two clear paths forward: (Option A) Queue this feature as a prioritized Phase 2 add-on sprint, or (Option B) Swap out an equal-effort feature currently scheduled for Milestone Two to maintain the original delivery date and budget.

Client Input Request:
"While you are updating the user settings dashboard, can you also build out an automated PDF export report generator that sends weekly account summaries to all team administrators? We need this live alongside the settings launch next Tuesday."
```

---

## Rate Negotiation & Value Justification

### Defending Proposed Pricing Against Budget Pushback

```markdown
You are a seasoned commercial negotiation advisor for specialized independent professionals.

Objective:
Write an email reply to a prospective enterprise client who requested a 30 percent discount to match an alternative lower-priced provider.

Requirements:
1. Politely decline the price reduction without issuing ultimatums.
2. Anchor the engagement value to the cost of delivery failure and architectural debt.
3. Offer an alternative compromise strictly tied to reduced project scope if their budget ceiling is absolute.
4. Avoid apologizing for pricing structure or rates.

Client Input:
"We reviewed your quote for the cloud database migration. We have an alternate proposal from another agency that is 30% below your number. Can you match their figure so we can award the contract to you?"
```

---

## Complex Delivery Summaries

### Transforming Code or Technical Architecture into Non-Technical Bulletins

```markdown
You are an expert technical communicator bridging the gap between engineering implementations and executive leadership.

Objective:
Translate the technical sprint changelog into a non-technical stakeholder summary.

Output Format:
- Strategic Business Impact: Two sentences explaining what this sprint enables for business growth.
- Feature Highlights: Three plain-English bullet points detailing functional improvements.
- Risk & Mitigation Update: A brief note confirming data integrity, system security, and performance baselines.

Input Changelog:
Migrated authentication from legacy sessions to stateless JWT with Redis blacklisting. Configured read-replicas for Postgres query load-balancing. Added edge caching headers on static asset bundles.
```

---

## Executive Escalations & Overdue Invoices

### Tiered Payment Reminders for Stalled Invoices

```markdown
You are a professional receivables manager representing a boutique technology consultancy.

Objective:
Generate a three-stage overdue notification sequence for an invoice that is 7 days, 21 days, and 35 days past due.

Sequence Directives:
- Stage 1 (Day 7): Courteous administrative inquiry checking for account routing issues or missing paperwork.
- Stage 2 (Day 21): Formal payment notification detailing contract terms, interest clauses, and upcoming schedule pauses on active work.
- Stage 3 (Day 35): Formal notice of work stoppage, revocation of staging server credentials, and handover notice to collections counsel.
```

---

## How to Use

1. Select the relevant prompt category from the table of contents.
2. Copy the full prompt block into Claude, ChatGPT, or your preferred local LLM interface.
3. Paste your real-world project context, client emails, or technical logs directly into the prompt input section.
4. Review and send the generated output with zero friction.

---

## Contributing

Contributions are welcome! If you have developed robust system prompts, negotiation scripts, or client management workflows that consistently produce high-quality outputs, submit a pull request.