# When to suggest a System One model in a workflow

This file is an addition made in the fork `Daniele0218/skill-modelli-decisionali`. It is not part of the official TypeSafe
skill. The official skill explains how to build an integration once someone has decided to use a System One model (a
"decision model") such as Jev. This file covers the step before that: noticing, while you design or review any workflow,
the places where a decision model fits, and proposing it to the user.

Facts about Jev below (question types, speed, price, weak spots) come from the TypeSafe docs as read on 27 November 2026
and checked again on 1 December 2026. They change. Before quoting a number to the user, check the
[models page](https://docs.typesafe.ai/go/models.md) and the
[jaggedness page](https://docs.typesafe.ai/go/jaggedness.md). Facts about Cloudflare's open Clef and Clairic models are in
[open models](open-models.md), checked on 1 December 2026.

## What you do

While you plan, build or review a workflow, an automation, an agent pipeline or a script, look at each step and ask
whether it is a judgment that a decision model should make. When one passes the fit test below, tell the user in one or
two sentences and ask whether they want it. Build nothing until they say yes.

- Finish what the user asked for first. The suggestion comes after the work, not in place of it.
- Make at most one suggestion per task: the step where it helps most. Mention the others in one line only if the user
  asks for more.
- Do not repeat a suggestion the user declined.
- Answer in the user's language.
- If no step passes the fit test, say nothing about decision models.

## What a decision model is, in four lines

- It answers typed questions about a state your code sends: text, JSON, images.
- Four answer shapes: **Choice** (one of the options you list), **Noul** (the probability that a statement is true),
  **Score** (a position on levels you describe), **Box** (where something is in an image).
- The answer is data with calibrated probabilities. It never writes prose and never chooses its own next action.
- It is fast and cheap enough to sit in a request path and to run on every item: TypeSafe states that most Jev calls
  complete in about 100 ms, and Jev is priced per input token, with output free.

So it does not replace an agent or a chat model. It replaces the small judgment steps inside a workflow that code
cannot make and that are too many, too slow or too unreliable to hand to a generative model.

Jev is one model of this kind. Cloudflare's **Clef** models answer the same requests, with open weights, hosted on
Workers AI or local in Ollama.

### Its sibling: extraction models

An **extraction model**, such as Cloudflare's **Clairic**, does not choose among options. It returns one typed value per
field you define: an amount, a date, a name, a code, a duration, an estimate. Each value comes with a confidence score and
the probability that the input holds no answer. It fits the steps where test 2 below fails only because the answer is a
value that cannot be listed in advance. Both kinds of open model, and where to run them, are in
[open models](open-models.md).

## The fit test

Suggest a decision model for a step only when all five hold.

1. **It is a judgment about language or images.** Code cannot compute it from the data: tone, intent, topic, relevance,
   whether a text supports a claim, whether an image shows the product.
2. **The answer has a closed, typed shape.** One of a known list, yes or no with a probability, a level on a scale you
   can describe, a location in an image. If the step needs new text, it fails.
3. **A person could answer at a glance** from what you would put in the state. If it needs several steps of reasoning,
   or knowledge that is not in the state, it fails.
4. **Code acts on the answer.** It branches, filters, sorts, scores or routes to a person. An answer nobody reads is not
   a reason to add a model.
5. **Volume, speed or consistency matters.** The step runs on every item, or inside a live request, or the same input
   must get the same answer each time, or the workflow needs a probability to decide when to ask a person.

When only 1 to 4 hold and the step runs a few times a day inside a workflow that already calls a generative model,
leave it there. A new API, a key and a budget cost more than they save.

For an **extraction model**, read test 2 as "the answer is a typed value read from the input, or computed from it in
one or two steps", and test 3 as "a person could find or work it out at a glance". The other tests stay the same.

## Where to look in a workflow that already exists

These are the usual places. Each one is worth a second look, then the fit test.

| What you see | What a decision model does there |
|---|---|
| An LLM prompt that returns a label, a flag or a small JSON, parsed by code | One Choice or a few Nouls: typed output, no parsing, no retries on bad JSON |
| Keyword or regex rules that guess intent (`if "refund" in text`) | A Noul per intent, so wording the rule never met still matches |
| A triage or routing step: which team, which handler, which queue | A Choice over the destinations, with a companion Noul for "none of them" |
| A reasoning model called on every item, though few items need it | A Noul screen in front: the expensive call runs only when the screen passes |
| An LLM used as a judge or grader of another model's output | Nouls that check the output against its source, one claim each |
| A retrieval step that passes every hit to the answering model | A Score or Noul per passage, and code keeps the relevant ones |
| Extraction where code can list the candidates (amounts, dates, emails) | Code finds the candidates, a Choice picks the intended one |
| An LLM prompt, a regex or a person copying amounts, dates, names or codes out of emails, PDFs or photos | An extraction model: one typed field per value, with `p_null` to catch what is missing |
| Deduplication or record matching | One Noul per candidate pair: same entity or not |
| Moderation, guardrails, policy checks on messages going in or out | One request with a Noul per rule, and code decides pass, review or block |
| Picking a tool, a skill or a function for an agent turn | A Choice over the tools, then questions that fill the arguments |
| A review queue where a person checks everything | Nouls with thresholds: clear cases pass, the uncertain band goes to the person |
| A check on generated images or creatives before they are published | Nouls on the defects that matter, and a Box when the place matters |

## Code, decision model, generative model or person

Give each step to the cheapest thing that does it reliably.

| The step is | Give it to |
|---|---|
| Arithmetic, counting, comparing dates, exact lookups, thresholds, business rules | Code |
| A quick judgment about text or images with a closed answer | Decision model |
| Reading a value out of text, images or a PDF: an amount, a date, a name, a code | Extraction model |
| Writing, summarizing, translating, planning, reasoning in several steps, using tools | Generative or reasoning model |
| Irreversible or costly actions, and cases the model is unsure about | A person |

A good workflow often uses several of these: code owns the flow, the decision model makes the small judgments, the
extraction model reads the values, a generative model writes when something must be written, and a person sees only the
cases that need one.

## When not to suggest it

- **The step generates content.** Use a generative model.
- **The step is math, counting or date comparison.** Keep it in code. A decision model can extract the parts of a date;
  code compares them.
- **The step needs several hops of reasoning** or knowledge that is not in the state.
- **Code alone already decides it reliably.** Say so if the user asks, and stop there.
- **It is a one-off.** If the agent does the task once in this conversation, a model call adds nothing.
- **The answer set cannot be listed.** Free-form output is not a typed question. If the answer is a value in the input,
  such as an amount or a date, suggest an extraction model instead.
- **The data may not leave the machine** and the user has no local option. Clef and Clef-flash run locally in Ollama
  with the same API; check the hardware notes in [open models](open-models.md) before you promise anything.
- **The decision is high-stakes and the content may be written to steer the model** (adversarial text). Test hard first,
  and keep a person on the uncertain cases.
- **The user has no API key or budget for it** and does not want one. Before you drop the idea, check the free options
  in [open models](open-models.md): the free daily allocation on Workers AI and Clef-flash in Ollama need no TypeSafe
  key.

## Where it sits in the flow

When you describe the suggestion, name one of these positions, because it tells the user what changes.

- **Gate.** Before an expensive stage. A Noul decides whether the stage runs at all.
- **Router.** At a fork. A Choice picks the branch, and a companion Noul says when no branch fits.
- **Selector.** After code has listed candidates. The model picks one, and code copies it.
- **Scorer.** Before a sort or a ranking. Scores on separate dimensions, combined in code with weights you can change.
- **Verifier.** After a generative step. Nouls check its output against the source, and failures go back or go to a
  person.
- **Escalator.** Around any of the above. Start with 0.7 for yes and 0.3 for no on a Noul; what falls between goes to a
  person or to a reasoning model.
- **Reader.** Before code that needs values. An extraction model fills typed fields, and code checks them (sums, dates,
  the order they belong to) before it uses them.

Questions that share the same state go in one request and run in parallel, so several of these positions can cost one
call.

## How to say it

One or two sentences, in the user's words, with these parts:

1. the step, named as it is in their workflow;
2. what the model would answer (the question, in plain words) and what code does with the answer;
3. what it replaces, and what gets better: cost, speed, consistency, or fewer cases for a person;
4. what it needs: an API key (TypeSafe or Cloudflare) or a local model and the hardware for it, permission to send that
   data, a small budget for tests;
5. the alternative if they say no.

Then ask one question: do you want me to add it?

Example, for an inbox workflow that sends every email to a reasoning model:

> In the "classify the email" step a decision model could answer two questions, "is this a refund request?" and "which
> of the customer's orders is it about?", and the code would send only the refund requests to the long reply. Today
> every email goes through the reasoning model; this way most of them cost a fraction and take about a tenth of a
> second. It needs a TypeSafe API key and your OK to send the email text. Otherwise the step stays as it is. Do you
> want me to add it?

## Short cases

**Ad comments.** A script collects comments under ads and a person reads all of them. Fit: judgment on text, closed
answers, runs on hundreds of items. Suggest Nouls for "asks about price or shipping", "says it is a scam", "is spam",
and let code sort the queue so buying questions come first. The replies stay with the person or a generative model.

**Lead form.** A workflow scores leads with an LLM prompt that returns a number from 1 to 10. Fit: closed answer, runs
on every lead, the number changes between runs. Suggest Scores on separate dimensions (budget stated, urgency, fit with
the service), with each level described as a situation, combined in code.

**RAG answers.** An assistant answers from documents and sometimes cites the wrong passage. Fit: a verifier. Suggest one
Noul per claim, "does this passage support this sentence?", and let code drop or flag what is not supported.

**Monthly report.** A workflow writes a summary of the month's numbers. No fit: the step is generation, and the numbers
are arithmetic. Say nothing.

**Invoice due dates.** A script decides which invoices are overdue. No fit: it is a date comparison. Keep it in code.

**Supplier invoices.** A person copies the supplier, the date, the taxable amount, the VAT and the total from PDF
invoices into a sheet every month. Fit for an extraction model: the answers are values, not options, and the work
repeats. Suggest Clairic fields (text, a date, numbers with two decimals and the currency), let code check that the
taxable amount plus the VAT equals the total, and send to the person only the invoices with a low `confidence` or a high
`p_null`.

## After the user says yes

Go back to `SKILL.md` and follow its workflow from the start: write the truth table first, design the state, write the
questions, ask for permission before sending test requests, then integrate. Read the live docs for the request syntax.
For Clef or Clairic, read [open models](open-models.md) for the endpoint, the request and the limits.
