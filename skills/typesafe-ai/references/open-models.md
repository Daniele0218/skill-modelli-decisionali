# Open System One models: Clef for decisions, Clairic for extraction

This file is an addition made in the fork `Daniele0218/skill-modelli-decisionali`. It is not part of the official TypeSafe
skill. It covers the models outside TypeSafe that follow the same System One idea: the **Clef** decision models and the
**Clairic** extraction models, both released by Cloudflare with open weights under the Apache-2.0 license.

The facts below were checked on 1 December 2026 against the Hugging Face model cards, the Cloudflare Workers AI docs and
changelog, and the Ollama System One API reference (see [Sources](#sources)). Prices, limits and model versions change
often: check the linked pages before you quote a number to the user. The benchmark scores in the model cards come from
the vendor's own runs, so validate on the user's task before you promise quality.

## Three kinds of model

| Kind | What it returns | Use it when | Invoice example |
|---|---|---|---|
| Decision model (Jev, Clef) | A probability for each option you listed | The answer is one of a known set, a yes or no, or a level on a scale | Approve, send to review, or reject |
| Extraction model (Clairic) | One typed value per field, with confidence scores | The answer is a value you cannot list in advance: an amount, a date, a name, a code, a duration | Read the total and the due date |
| Generative model (an LLM) | Free text | Something has to be written | Explain the mismatch to the supplier |

Decision and extraction models never write prose and never choose their own next action. As in the rest of this skill,
the model supplies the inputs and code owns the logic.

## Decision models compatible with Jev: the Clef family

Clef models take the same request as Jev, a `state` and a map of `questions`, and return the same response: `model`,
`answers` keyed by question ID, and `usage`. Cloudflare states that the API is fully compatible with Jev and SystemOne,
so an integration moves from Jev to Clef by changing the endpoint and the model name. Everything in `SKILL.md` about the
state, the questions, the criteria and reading the answers applies to Clef unchanged.

| Model | Size | What it reads | Best for |
|---|---|---|---|
| Clef | 27B, post-trained from Qwen3.8-27B | text, JSON, images, video | the most precise decisions |
| Clef-flash | 9B, post-trained from Qwen3.5-9B | text, JSON, images, video | speed and price |
| Clef-omni | 30B mixture of experts with 3B active, from Qwen3-Omni-30B-A3B | text, JSON, images, audio (WAV, MP3), video (MP4, WebM) | decisions about sound and video |

Differences from Jev:

- The question types are `noul`, `choice` and `score`. **Box**, a location in an image, is Jev's: do not plan it on Clef.
- Workers AI accepts up to 64 questions per request. Jev sets no number of questions: only the context limits a request.
- Video depends on where the model runs. On Workers AI, Clef and Clef-flash take text and up to four images (PNG, JPEG
  or WebP), and audio and video go to Clef-omni. Ollama takes text and images. Clef and Clef-flash read video only
  when you host the weights yourself.
- Jev reads text and PNG or JPEG images; it takes no audio and no video.

### Where to run Clef

**Hosted on Workers AI (Cloudflare).** No GPU is needed. The model IDs are `@cf/cloudflare/clef`,
`@cf/cloudflare/clef-flash` and `@cf/cloudflare/clef-omni`. The body is the System One request, with `model` set to
`clef`, `clef-flash` or `clef-omni`. From a Worker:

```js
const response = await env.AI.run("@cf/cloudflare/clef-flash", {
  model: "clef-flash",
  state: "Checkout has been failing for every customer for the last hour.",
  questions: {
    urgent: { type: "noul", instructions: "Is this support request urgent?" },
    team: {
      type: "choice",
      instructions: "Which team should handle this request?",
      criteria: {
        billing: "Payments, invoices, and refunds",
        technical: "Outages, errors, and configuration",
      },
    },
  },
});
// response.answers.urgent.noul is the probability that the request is urgent
// response.answers.team.choice is the most probable team
```

Over HTTP, send the same JSON body to
`POST https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai/run/@cf/cloudflare/clef-flash` with the header
`Authorization: Bearer <API_TOKEN>`. The REST API wraps the answer in the usual Cloudflare envelope, under `result`. Keep
the token on the server, as with the TypeSafe key.

| Model | Price per million input tokens | Context on Workers AI |
|---|---|---|
| `@cf/cloudflare/clef-flash` | $0.038 | 24K tokens (the open weights support more when you host them yourself) |
| `@cf/cloudflare/clef-omni` | $0.15 | 64K tokens |
| `@cf/cloudflare/clef` | $0.24 | 64K tokens |

- Output tokens are free. Images, and audio and video for Clef-omni, are converted to input tokens. For comparison, Jev
  costs $0.042 per million input tokens.
- A text state that does not fit the context is cut to fit, with no error: keep the state inside the context, above all
  on Clef-flash. When the images and the questions alone exceed the context, the request fails.
- Every Cloudflare account gets a free allocation of 10,000 Neurons a day, on the free and on the paid Workers plan. At
  the rates above that is about 2.9 million input tokens a day on Clef-flash, 0.73 million on Clef-omni and 0.46 million
  on Clef. Beyond it you need the Workers Paid plan ($5 a month plus usage).
- The model pages list zero data retention.

**Local with Ollama.** It is free and the data stays on the machine, but it needs a strong GPU or some patience. Ollama
runs the Clef models natively behind `POST http://localhost:11434/v1/systemone`, with no API key:

```sh
ollama pull clef-flash    # 9B (Q8_0), about 10 to 12 GB on disk
ollama pull clef          # 27B (Q4_K_M), about 18 to 20 GB on disk
```

- Ollama's docs ask for version 0.35.1 or later for the Clef models, but the library builds report `requires 0.40.4`
  in `ollama show`: use a current version.
- To try a question without writing code: `ollama run clef-flash --ask "Is a refund being requested?" < ticket.txt`.
  A bare `--ask` is answered yes or no; `--choice` or `--level` after it turn it into a choice or a score.
- The body is the same System One request, with `"model": "clef-flash"` or `"model": "clef"`. Images go in `images` as
  plain base64 strings of PNG, JPEG or WebP files (not URLs, not data URLs).
- `keep_alive` sets how long the model stays loaded after the answer; `0` unloads it at once.
- Local limits: the text and the schema up to 64 KiB, the whole request up to 32 MiB, one JSON response, no streaming,
  no video. The input is never truncated, so it must fit the loaded context.
- Ollama also serves `clef:cloud`, which needs an Ollama paid plan or purchased credits.
- Ollama's library lists other open decision models behind the same endpoint, for text only: Nimble (9B, from Bespoke
  Labs, Apache-2.0) and Tev1 (4B, from Together AI, MIT), the lightest of the four. They were not tested for this file:
  see Ollama's [decision guide](https://docs.ollama.com/capabilities/decision).

Measured on one PC (Windows 10, RTX 3090 with 24 GB, 32 GB of RAM, Ollama 0.40.19) on 1 December 2026, with a request of
four questions and about 470 input tokens:

- **Clef-flash:** the first call took 68 to 122 seconds while the model loaded, then about 0.6 seconds per request. With
  Ollama's default settings (context of 16,384 tokens) it filled the 24 GB of GPU memory and placed 31% of itself on the
  CPU. Memory use therefore depends on Ollama's settings more than on the size of the file: check `ollama ps` after the
  first call. On a smaller GPU Ollama splits the model between GPU and CPU, which still works, more slowly.
- **Clef:** about 21 GB of GPU memory and about 3 seconds per request once loaded (measured in October 2026 with
  Ollama 0.35.1).

The request used in that test, and the answer, shortened:

```json
{"model": "clef-flash", "keep_alive": 0,
 "state": "Buongiorno, ho ricevuto il pacco ieri ma la borsa ha la cerniera rotta. Vorrei indietro i soldi, non un cambio. Grazie, Marta",
 "questions": {
  "team": {"type": "choice", "instructions": "Which team should handle the customer message?",
           "criteria": {"return_refund": "Return or refund", "shipping": "Delivery status or delay",
                        "exchange": "Exchange for another size or item", "other": "Anything else"}},
  "urgency": {"type": "score", "instructions": "How urgent is the request?",
              "criteria": ["Can wait", "Within a few days", "Very urgent"]},
  "wants_refund": {"type": "noul", "instructions": "Does the customer ask for her money back?"},
  "defective": {"type": "noul", "instructions": "Does the customer say the product is damaged or defective?"}}}
```

```json
{"model": "clef-flash",
 "answers": {
  "team": {"type": "choice", "choice": "return_refund", "confidence": 0.96,
           "probabilities": {"return_refund": 0.971, "other": 0.013, "exchange": 0.011, "shipping": 0.006}},
  "urgency": {"type": "score", "score": 1.33, "confidence": 0.0,
              "legend": {"0": "Can wait", "1": "Within a few days", "2": "Very urgent"},
              "probabilities": {"0": 0.146, "1": 0.378, "2": 0.476}},
  "wants_refund": {"type": "noul", "noul": 0.965},
  "defective": {"type": "noul", "noul": 0.932}},
 "usage": {"input_tokens": 474, "output_tokens": 0}}
```

The state is Italian and the instructions are English: that mix worked well. The test used Italian names for the
questions and the options; they are shown in English here. Note the score: its probabilities are spread over two
levels, so code should treat it as uncertain rather than read `1.33` as a fact.

**Your own server.** SGLang serves Clef at `/v1/systemone`; Cloudflare's examples run it on one H200. The reference
Python code (`joint_schema_model.py`, with PyTorch and Transformers) is in each Hugging Face repository.

## Extraction models: the Clairic family

Clairic answers with values instead of choices. You send a `state` and a schema of typed `fields`. It returns one typed
value per field: read from the input, computed from it, or predicted beyond it, or `null` when the input does not
determine it. It generates no tokens: each answer is decoded under the rules of its type, so every answer is a valid
value of that type. That does not make it correct.

| Model | Size | What it reads | Status |
|---|---|---|---|
| Clairic | 27B, from Qwen3.8-27B | text, images, PDF | preview |
| Clairic Flash | 9B, from Qwen3.5-9B | text, images, PDF | early research preview |

### The request

- `model`: `clairic` or `clairic-flash`.
- `state`: the source text. A `text` answer is a span of this string: it is copied from the input, not written.
- `images`: optional PNG, JPEG or WebP files, in base64. `documents`: optional PDFs, as data URIs or as `content_type`
  and `base64` objects. The model card limits embedded inputs to 4 MiB each and 8 MiB in total, with four images or
  PDF pages per request, and rejects remote URLs.
- `fields`: a map from field name to its specification. The types are `text`, `number`, `date`, `time`, `datetime`,
  `duration`, `boolean`, `enum`, `object`, `list`, `compute`, `estimate` and `forecast`.
  - `instructions` says what to return.
  - Numbers take `unit` and `decimals`. Lists declare their `items`.
  - `estimate` and `forecast` need `min` and `max`; a forecast also needs `horizon` and `interval`.
  - `nullable` is true by default. `source_only: true` accepts only values printed in the input. `knowledge: true`
    allows answers from general knowledge.
- `reference_date`: an ISO date for relative dates such as "net 30" or "next Monday".
- `options.include_quantiles` adds quantiles to estimates and forecasts; `options.return_state_text` returns the text the
  model kept.

```js
const response = await env.AI.run("@cf/cloudflare/clairic", {
  model: "clairic",
  state: "Invoice INV-2291 from Northwind Supply, issued 2026-09-02, net 30. 4 pallets at $250.00 each, shipping $80.00.",
  fields: {
    invoice_number: { type: "text" },
    issued: { type: "date" },
    due_date: { type: "date", instructions: "Issue date plus the net payment days" },
    total: { type: "number", decimals: 2, unit: "USD", instructions: "Amount due including shipping" },
  },
});
```

### The answer

- Each field has `value`, `confidence` and `p_null`, the probability that the input holds no answer for it. A `text`
  answer also has `span`, its position in `state`; a list has `spans`.
- `guess` is the best candidate even when `value` is `null`. In Cloudflare's own example, the guess for a missing
  purchase-order number was the invoice number. Never use `guess` as the answer.
- An `estimate` has `value`, `mean`, `median`, `p10`, `p90`, `p_below` and `p_above`. A `forecast` has one value per step.
- At the top level, `usage` counts the tokens and the `passes`, and `truncated` is a warning flag. The model card
  describes it as input truncation; the Workers AI schema says it is true when a generated answer or a list is invalid
  or incomplete. Either way, do not use the result as it is when `truncated` is true.

Read it like this: check `truncated` first; gate each field on `p_null` and `confidence`, never on the value alone; send
the uncertain fields to a person or to a second check. Values that must agree, such as taxable amount plus VAT equals
total, are checked in code.

### Limits Cloudflare states for the preview

- Arithmetic: one or two steps (totals, differences, conversions, date arithmetic) are reliable. Long chains and sums
  over many table rows are not: extract the inputs with Clairic and do the math in code.
- Estimates are good when the input holds evidence, such as comparables or history. Without it, the interval is wide.
- Forecasts are basic. The next step follows the recent pattern; later steps flatten toward the average; events the
  series does not show, such as holidays, are not anticipated. It does not replace a time-series model trained on the
  user's data.
- Intervals are trained to be calibrated, but they can run narrow on unfamiliar data.
- Dates without a year are resolved from context. When a field depends on today's date, set `reference_date` or write
  the date in the state.

### Where to run Clairic

**Hosted on Workers AI.** The pricing page lists `@cf/cloudflare/clairic` at $0.24 per million input tokens from
1 December 2026, after a launch price of $0.10 (on that day the model page still showed $0.10);
`@cf/cloudflare/clairic-flash` costs $0.10. Output is free. Both have a context of 65,536 tokens.

- Billing counts passes. Each `text` field runs in its own pass, the other fields share one, and every pass includes the
  whole state and all the images. A request with many text fields over a long document costs a multiple of its size:
  `usage.passes` shows how many.
- The same free daily allocation of 10,000 Neurons covers about 1.1 million input tokens on Clairic Flash and about 0.46
  million on Clairic.

**Local.** Ollama does not run Clairic (no support found on 1 December 2026). The official route is the Python runtime in
the Hugging Face repository (`clairic_model.py`, with `load_release_model` and `systemone`). It needs Python 3.11 or
later and the pinned `requirements.txt`, which includes torch 2.13, transformers 5.10.2 and xgrammar; the fast kernels in
that file install only on Linux x86-64. The Clairic Flash weights are 19.6 GB, so plan on a GPU with 24 GB or more;
Clairic 27B is 55.9 GB and needs a data-center GPU. Neither was run locally for this file.

Community GGUF conversions of Clairic exist for llama.cpp, but they leave out Cloudflare's typed head: no `confidence`,
no `p_null`, no estimates and no forecasts. Used that way, Clairic is an ordinary model with JSON-schema output, and the
guidance in this file does not apply to it.

## Choosing a model and a place to run it

| Situation | Use |
|---|---|
| The answer is one of known options, a yes or no, or a level | A decision model: Jev or Clef |
| The answer is a value: an amount, a date, a name, a code, a duration, a forecast | An extraction model: Clairic |
| The step needs a location in an image (Box) | Jev |
| The state includes sound or video | Clef-omni on Workers AI |
| The user has no TypeSafe key and no budget | Workers AI within the free daily allocation, or Clef-flash on their own PC with Ollama |
| The data must not leave the machine | Clef or Clef-flash in Ollama. For extraction, Clairic Flash only with the Python runtime and a 24 GB GPU |
| An app or a server that must always be on, with many users | A hosted model: Jev or Workers AI |
| The official TypeSafe SDKs are needed | Jev |

## Decision and extraction together

The two kinds combine well, with code between them.

- **Gate, then extract.** A Noul asks "is this an invoice?" and only invoices go to Clairic.
- **Extract, then decide.** Clairic reads the supplier, the total and the due date; code compares them with the order
  and today's date; a Choice settles what code cannot, such as "does the email dispute the amount?".
- **Extract instead of generate.** Where a prompt asks a generative model for a JSON of values, Clairic returns typed
  values with confidence scores, and nothing has to be parsed.

## Testing and permission

The rule in [Test with the live API](../SKILL.md#test-with-the-live-api) applies here too: ask first, say what data will
be sent, and say which key or account will be used. On Workers AI that is the user's Cloudflare account and API token,
and calls beyond the free allocation are billed. A local Ollama call sends nothing off the machine, but it loads a large
model into GPU memory: on a GPU that others use, ask first and unload the model afterwards with `"keep_alive": 0`.

## Sources

- Hugging Face model cards: [Clef](https://huggingface.co/Cloudflare/clef),
  [Clef-flash](https://huggingface.co/Cloudflare/clef-flash), [Clef-omni](https://huggingface.co/Cloudflare/clef-omni),
  [Clairic](https://huggingface.co/Cloudflare/clairic), [Clairic Flash](https://huggingface.co/Cloudflare/clairic-flash).
- Workers AI model pages: [clef](https://developers.cloudflare.com/workers-ai/models/clef/),
  [clef-flash](https://developers.cloudflare.com/workers-ai/models/clef-flash/),
  [clef-omni](https://developers.cloudflare.com/workers-ai/models/clef-omni/),
  [clairic](https://developers.cloudflare.com/workers-ai/models/clairic/),
  [clairic-flash](https://developers.cloudflare.com/workers-ai/models/clairic-flash/), and
  [pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/).
- Cloudflare: [extraction models](https://developers.cloudflare.com/workers-ai/concepts/extraction-models/), and the
  changelog posts for [Clef](https://developers.cloudflare.com/changelog/post/2026-10-01-clef-workers-ai/),
  [Clef-omni and the Clef-flash price](https://developers.cloudflare.com/changelog/post/2026-10-09-clef-omni-workers-ai/)
  and [Clairic](https://developers.cloudflare.com/changelog/post/2026-10-19-clairic-workers-ai/).
- Cloudflare blog: [Clef decision models](https://blog.cloudflare.com/clef-decision-models/) and
  [Clairic](https://blog.cloudflare.com/clairic-extraction-model/).
- Ollama: [System One API](https://docs.ollama.com/api/systemone), the
  [decision guide](https://docs.ollama.com/capabilities/decision), and the library pages for
  [clef](https://ollama.com/library/clef), [clef-flash](https://ollama.com/library/clef-flash),
  [nimble](https://ollama.com/library/nimble) and [tev1](https://ollama.com/library/tev1).
- TypeSafe: the [models page](https://docs.typesafe.ai/go/models.md), for Jev's price, inputs and limits.
