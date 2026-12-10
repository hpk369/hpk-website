---
title: The customer side of RAG
kind: note
status: published
date: 2026-12-08
summary: What a customer actually needs from retrieval-augmented generation: answers that cite their own documents, and an honest "I don't know".
tags: RAG
---

## RAG in one paragraph, for the person buying it

A language model only knows what it was trained on. It has never seen your policies, your product manuals or last quarter's pricing sheet. Retrieval-augmented generation (RAG) fixes that by looking things up first. When someone asks a question, the system searches your documents for the passages that match it, hands those passages to the model, and asks the model to answer from them. Done well, every answer points back to the page it came from. Nobody retrains the model: you add or change a document, and the next answer uses it.

That is the pitch. Here is what it looks like once a real customer switches it on.

## Where it breaks in customer environments

The model is rarely the problem. Nearly every complaint I would expect traces back to the documents or to the search step.

**1. It finds the wrong passage, then answers confidently from it.** Search returns something that *sounds* related: last year's policy instead of this year's, the Canadian version instead of the US one. The model does exactly what it was told and answers from that passage. To the user it looks like the AI made something up. In fact the retrieval handed it the wrong page.

**2. The answer isn't in the documents, and it answers anyway.** Someone asks about a product the knowledge base doesn't cover. If the system has no rule for "nothing relevant came back", the model fills the gap from its general knowledge. That is the worst outcome for a customer, because the answer *looks* grounded and isn't.

**3. The documents themselves are the problem.** Scanned PDFs with no text layer. Tables that come out as a jumble of numbers. Three drafts of the same policy, all still in the folder. A permissions model where the AI can read files that some of its users can't. None of this is a model problem, and none of it is fixed by a better model.

## What the customer engineer actually does

**Discovery questions, before anything is switched on:**

- Which documents should it answer from, who owns them, and how often do they change?
- What should it say when the answer isn't there? (Get this in writing. It decides how the system is tuned.)
- Can every user see every document, or does access depend on who is asking?
- What are ten real questions your team gets every week, and what's the right answer to each?

That last question becomes the evaluation set: a short list of real questions with known answers, re-run every time a document or setting changes.

**The rollout checklist:**

- Clean the source: one current version of each document, text that can actually be extracted, tables checked by hand.
- Every answer shows its sources, as links a user can click.
- A clear refusal when search finds nothing good enough, instead of a guess.
- Access rules applied at search time, so a user only ever retrieves what they're allowed to open.
- The evaluation set runs before launch and after every change.

**The debugging path, when a customer says "it gave a wrong answer":**

1. Get the exact question, the time and the user.
2. Look at what search returned for that question, *before* the model saw it.
3. If the right passage wasn't there, it's a retrieval problem: the document is missing, out of date, badly split or worded differently from the question.
4. If the right passage was there and the answer still went wrong, it's a generation problem: the instructions, the model, or too many passages crowding out the right one.
5. Add the question to the evaluation set so it can't quietly come back.

Step 2 is the one that saves the most time. Most "the AI is wrong" tickets are settled the moment you see what search actually handed the model.

**When to escalate to engineering:** the right passage is retrieved and the model still contradicts it, the same question gives different answers run to run, a user sees content they shouldn't have access to, or latency climbs as the document set grows. The access case is a security incident, not a quality issue, and goes up immediately.

## What it means for the customer

- **Cost:** every question now pays for a search and for a longer prompt, because the retrieved passages go in with it. Sending fewer, better passages saves money and usually improves the answer.
- **Latency:** the search step adds time before the model starts writing. Most users accept that if they can see the sources.
- **Security and compliance:** the AI can only be as careful as the permissions on the documents. If access isn't checked at search time, RAG becomes a very fast way to find files someone shouldn't see.
- **Workflow:** someone has to own the documents. A RAG system is a content project with a model attached. The team that keeps the knowledge base current matters more than the team that picked the model.

## Where this shows up in my own work

My [KPI Variance Explainer](kpi-variance-explainer.html) uses RAG for one narrow job: looking up the bank's glossary, so the agent's definition of "revenue" matches the SQL and the Power BI report. It never retrieves numbers. Those come from governed functions, because a passage of text is the wrong place to get a figure someone will act on. Keeping RAG to the work it is good at, finding the right words, is most of what makes it trustworthy.
