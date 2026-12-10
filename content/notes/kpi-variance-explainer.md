---
title: The model talks, the code counts: building a KPI agent a bank could trust
kind: project
project: kpi-variance-explainer
status: published
date: 2026-12-10
summary: A LangGraph agent on Databricks that explains why a bank's KPIs moved. The model handles the language, six governed SQL functions supply every number, and a check blocks any answer whose figures don't match.
tags: Databricks, LangGraph, Unity Catalog, RAG, MLflow, Power BI
---

*Northlake Bank is fictional. Every client, deal and figure in this post is synthetic.*

## The idea in one line

Let the language model do the language work: read the question, pick the right analysis, write the explanation. Keep every number in governed code, and check the model's answer against that code before anyone reads it. I've started calling this **the model talks, the code counts**.

## The production problem

Every month, a bank's management asks the same kind of question. Why did Industrials revenue miss plan? Which clients earn less than our hurdle rate on the capital we give them? Did anything fail to reconcile?

In most banks an analyst answers. They pull figures from the warehouse, the CRM and the finance ledger, line them up against plan, and write the commentary by hand. Dashboards show *what* moved. They rarely explain *why*, and they never suggest what to do about it. By the time the write-up has been reviewed, the next question has arrived.

Three things make this hard to automate in production:

- **The numbers have to be exactly right.** A confident sentence with one wrong figure is worse than no answer. People act on it, and it damages trust in every number that follows.
- **Definitions drift.** "Revenue" in the SQL, in the Power BI measure and in the analyst's head are often three slightly different things.
- **Every answer needs a trail.** When someone questions a figure, you have to show exactly where it came from.

## What AI makes possible that wasn't before

Before LLMs there were two ways to automate this, and both hit a wall. A dashboard answers the questions its designer anticipated, in the layout they chose. A rule-based chatbot answers questions phrased the way its intents expect. Neither can take *"Why did Industrials revenue miss plan in Q3?"*, work out that it needs a variance for one segment and one quarter plus the deals behind it, and write three readable sentences about the result.

A language model can. The new capability is the combination:

- It **understands a loosely worded question** and maps it to the right analysis and arguments.
- It **chains lookups on its own**: the variance, then its drivers, then the deals that slipped, without anyone hard-coding that path.
- It **writes the commentary** an analyst would have written, in seconds instead of days.
- It **retrieves by meaning**, so "what counts as revenue?" finds the right glossary entry even when the wording differs.

What a model can't be trusted with is the arithmetic, or with carrying a figure correctly from a table into a sentence. So the design question was never "can the model explain a variance?" It was **"how do I make it impossible for a wrong number to reach the reader?"**

## How it works

1. The question goes to a **LangGraph agent** running in a Hugging Face Space.
2. The agent chooses from **six Unity Catalog SQL functions**, such as `get_kpi`, `variance_drivers` and `pipeline_conversion`. It passes arguments, never SQL. The arguments are validated and bound as parameters.
3. For definitions, it uses **RAG over the bank's glossary** in Databricks Vector Search. The SQL functions, the Power BI measures and the agent all follow that one glossary.
4. A writer step drafts the answer from the tool results.
5. A **number check** compares every figure in the draft with the tool results.
6. If a figure doesn't match, the draft goes back with the mismatch. After two failed retries the commentary is withheld and the reader sees only the tool tables.

Under each answer, **Show your work** opens the tool calls, the SQL that ran, the definitions used and the result of the number check.

Here's a real recorded run from Nov 25, 2026. Asked why Industrials missed plan in Q3, the agent made four governed tool calls and answered that the segment missed by $8.8M, mostly because two M&A mandates slipped from August to November. M&A Advisory accounts for 85% of the miss and Lending for 15%. The number check matched 15 of 15 figures, and the whole run took 25.9 seconds.

Underneath the agent, a daily serverless Databricks job moves synthetic data from bronze to silver to gold Delta tables. Silver applies data-quality rules and quarantines bad rows. Gold is a star schema with a GL reconciliation control. When a break appears (in the demo, a $1.2M Severity 1 break in Transaction Banking), the agent cites the SOP for who owns it and how to escalate. A Power BI model sits on the same gold tables.

## Decisions I made, and what they cost

### 1. The model never writes SQL

Text-to-SQL demos well and supports badly. When a customer reports a wrong number, I want to trace it to one function and one set of arguments, not to a query the model invented that morning. Governed functions give me that trace, and Unity Catalog permissions apply to them like any other object.

**The cost:** the agent can only answer what the six functions cover. A new kind of question means writing and reviewing a new function. For a bank, I think that's the right trade.

### 2. A wrong number blocks the answer

The number check is a gate. Two retries, then the commentary is dropped and the reader gets the raw tables.

**The cost:** some answers arrive without the nice paragraph. A plain table that's right beats a fluent paragraph that's wrong.

### 3. One glossary for the agent, the SQL and Power BI

If the agent's idea of "revenue" differs from the dashboard's, the two will disagree in front of an executive. So there is one glossary, and the SQL, the DAX measures and the RAG index all follow it.

### 4. Test against figures the code didn't produce

If the expected answers come from the same SQL the agent uses, the eval only proves the code agrees with itself. So the data generator plants the stories (the slipped mandates, the under-hurdle clients, the reconciliation break) and writes down the expected figures independently. The SQL and the agent never see them.

### 5. Show the work by default

Every answer carries its tool calls, SQL, definitions and number-check result. That's what lets a reviewer trust it, and it's what a support engineer needs when someone asks "where did this come from?"

### 6. A real demo on a small budget

I wanted reviewers to use the live agent, not watch a video. It runs on Databricks Free Edition behind a Hugging Face Space. The public demo allows 5 questions per visit, 300 characters per question, and an hourly cap across all visitors. If Databricks is unavailable, the Space shows recorded answers to the suggested questions and labels them as recordings.

## Challenges along the way

- **Groundedness came in below target.** The LLM judge scored 86% against a 90% target. Both misses had the right numbers in the wrong sentence, for example a correct figure attached to the wrong cause. The number check can't catch that, because every figure does match a tool result. The judge did catch it, which is exactly why I kept both checks.
- **The number check can't judge framing.** It stops wrong figures, but not a model that states a cause too strongly. So the commentary is a draft for a person to review, and I say so in the README.
- **Making synthetic data worth asking about.** Random data gives boring answers. The generator had to plant realistic stories, such as deals slipping a quarter, clients below the hurdle with cross-sell whitespace, and a reconciliation break, so the agent had something real to explain.
- **Credentials.** The Space uses a personal access token kept in Space secrets. That's fine for a demo. A real rollout would use a service principal.
- **A backend that sleeps.** Free tiers go idle. Recorded answers and an honest "recorded run" label mean a reviewer never sees a blank page.

## How I know it works

Fifteen questions, with expected figures written by the data generator, scored in MLflow. Run of Nov 25, 2026:

| Metric | Target | Result |
|---|---|---|
| Number accuracy | 100% | 100% |
| Tool selection | ≥ 95% | 100% |
| Groundedness (LLM judge) | ≥ 90% | 86% |
| Retrieval relevance (LLM judge) | ≥ 85% | 100% |
| Guardrails | 2/2 | 2/2 |

## What production would still need

This is a prototype meant to hand to a bank's technology team, not a production system. Before real use it would need a service principal instead of a token, rate limiting and prompt-injection handling on the server, a human reviewer for commentary, and the eval set re-run on every change. The parts a bank would keep are the governed tools in Unity Catalog, one shared glossary, the data-quality and reconciliation controls in the pipeline, and an evaluation set anyone can re-run.

## Try it

- Live demo: [insights.inkandinfra.com](https://insights.inkandinfra.com)
- Source, architecture and scorecard: [github.com/hpk369/kpi-variance-explainer](https://github.com/hpk369/kpi-variance-explainer)

Questions to try:

- *Why did Industrials revenue miss plan in Q3?*
- *Which clients are below the RAROC hurdle but have cross-sell whitespace?*
- *Are there any reconciliation breaks?*

The same principle on a low-code stack: [How the Northlake Deal Pricing Agent works](northlake-deal-pricing-agent.html), a loan-pricing agent that isn't allowed to approve anything.
