---
title: An agent that can't approve anything: pricing loans with Copilot Studio
kind: project
project: northlake-deal-pricing-agent
status: published
date: 2026-12-10
summary: A Copilot Studio agent that turns a one-sentence loan request into a priced deal. A Power Automate flow does all the maths, every policy answer cites its clause, and anything below the hurdle goes to a human approver.
tags: Copilot Studio, Power Automate, Dataverse, Python, pytest
---

*Northlake Bank is fictional. The 50 clients, every figure and the three policy documents are synthetic, and nothing here is real pricing or financial advice.*

## The idea in one line

The agent turns a plain-English request into a structured deal and explains the result. A deterministic flow does all the maths. A person makes every decision that falls outside policy. The model talks, the code counts, and a human decides.

## The production problem

A relationship manager wants to know whether a corporate loan is priced well enough to approve. The answer depends on three things a bank guards closely:

- **RAROC** (risk-adjusted return on capital), for the deal and for the whole client relationship
- **pricing floors**, the minimum spread by client rating, facility and tenor
- **the approval matrix**, which says who has to sign off when a deal falls short

In many banks this lives in a pricing spreadsheet, a policy PDF and an email chain for approvals. That causes predictable problems: re-keyed deal terms, slow policy lookups, exceptions routed to the wrong person, and an audit trail spread across inboxes. Any automation has to get the arithmetic exactly right, cite the policy behind each answer, route exceptions to the right approver, and log every request.

Those are exactly the things a language model should not be trusted to calculate or waive.

## What AI makes possible that wasn't before

Before LLMs, the front end of a pricing tool was a form. You found the right screen, filled every mandatory field in the right format, and searched the policy PDF yourself. Rule-based bots could fill slots, but only for requests phrased the way they were scripted.

With a language model in front:

- **One sentence becomes a structured deal.** *"Offer C-0142 a $50M 3-year revolver at SOFR + 125 bp with a 25 bp upfront fee"* turns into client, facility type, amount, tenor, spread and fee. If something is missing, the agent asks for it in one question.
- **Policy questions are answered in plain words, with the clause.** *"What's the minimum spread for a rating-6 client on a 3-year revolver?"* returns SOFR + 110 bp and cites LPP 3.2.
- **One conversation covers pricing, policy and follow-up.** *"Status of DR-00012?"* works in the same chat.

The AI handles the conversation. None of the numbers that matter come from it.

## How it works

1. Copilot Studio's **generative orchestration** reads the request and extracts the deal terms.
2. It calls the **Price Deal** agent flow in Power Automate. The flow looks up the client's rating, expected-loss rate and capital rate, then calculates deal RAROC and relationship RAROC.
3. The flow compares the result with the **15% hurdle** and the approval matrix. The C-0142 revolver above comes back at 16.00% and is approved.
4. Anything below the hurdle, or any policy exception, goes to a **human approver through Power Automate Approvals**. *"Price a $75M 5-year term loan for C-0117 at SOFR + 140 bp, 20 bp upfront"* comes back at 14.28% and waits for the segment head.
5. Every request, rejected input included, is written to a **Dataverse audit table** with both RAROC figures, the policy clause and the final decision.

Policy questions skip the flow and go to retrieval over three documents: the Loan Pricing Policy, the RAROC Methodology and the Approval Matrix.

## Decisions I made, and what they cost

### 1. The language model never calculates RAROC

RAROC, the floors and the approval matrix are expressions in the Power Automate flow. The model passes the extracted terms in and reports what comes back. Nothing in the agent itself holds a number that matters.

### 2. The agent can't approve anything

It can only report what the flow and the approver decided. Below-hurdle deals go to a named approver through Power Automate Approvals.

**The cost:** some requests end as "pending" rather than with an answer. In a bank, that is the correct outcome.

### 3. A Python mirror for a flow you can't unit test

Power Automate flows are hard to test automatically. So there's a Python copy of the pricing logic, `raroc_reference.py`, with a pytest suite that runs in CI on GitHub Actions. Every constant (the hurdle, the floors, the rating bands) lives in one `constants.yaml`, so the policy documents, the reference model and the flow read the same values. Rounding copies the flow exactly: half-up to four decimal places. When the flow and the reference model disagree, the tests show it first.

**The cost:** two implementations to keep in step. The mirror shows the logic is right, not that the flow is, so a policy change has to update both.

### 4. No clause, no answer

Every policy answer cites the clause it came from. If the policy doesn't cover a question, the agent says so instead of guessing.

### 5. Reject, don't guess

The flow validates inputs such as the client ID format and rejects a malformed request instead of guessing what was meant. Rejected input goes into the audit table too, so those cases can be found and reviewed.

### 6. Low-code on purpose

My other banking agent, the [KPI Variance Explainer](kpi-variance-explainer.html), is code-first on Databricks. I built this one on Copilot Studio, Power Automate and Dataverse because many banks already run on the Microsoft stack and have Power Platform teams to maintain it. A bank's reviewers would look at four things first: the flow, the Dataverse audit table, the approval routing and the constants file.

### 7. A public demo with no sign-in

Reviewers can chat with the live agent without an account. To set that up I verified my own domain in a free Microsoft Entra tenant. The demo is capped at 50 priced requests a day.

## Challenges along the way

- **Orchestration can misread a badly written request.** A low-code agent gives you less control over how terms are extracted than your own code would. Input validation in the flow and logging of rejected requests are the safety net.
- **Keeping two implementations honest.** The reference model and the flow have to change together. One shared constants file and matching rounding rules cover most of the risk.
- **Testing a flow at all.** Without a native unit-test story for flows, the Python mirror and CI became the test harness.
- **No formal eval scorecard yet.** Unlike the KPI agent, this one doesn't have a scored evaluation set yet. A fuller README with screenshots, a video and a test scorecard is still to come.

## What production would still need

A formal evaluation set for term extraction and policy answers, the bank's own identity and approval groups in place of demo ones, and change control that updates the flow, the reference model and the constants file together. The architecture already keeps the agent away from anything that decides money.

## Try it

- Live demo: [deals.inkandinfra.com](https://deals.inkandinfra.com). Client IDs run from C-0101 to C-0150.
- Source, policy documents and tests: [github.com/hpk369/northlake-deal-pricing-agent](https://github.com/hpk369/northlake-deal-pricing-agent)

## The takeaway

Language models are now good enough to sit between a person and a bank's systems: they understand the request, choose the right tool and explain the result. They aren't good enough to own the numbers or the decisions. Build the agent so that the parts that matter are code you can test, data you can trace and people who can approve, and the AI becomes the easiest part of the system to trust.
