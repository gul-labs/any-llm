# @gullabs/google

Gemini provider adapter for any-llm. A thin mapping layer over `@google/genai` that converts `ResolvedRequest` → Gemini SDK params and maps the response back to `AdapterResult`. Never persists, never computes cost, never loops — pure request/response.

## Install

```bash
pnpm add @gullabs/google @gullabs/core @google/genai
```

**Peer dependency:** `@google/genai ^3.12.0` (the version the wire tests run on; the client is pinned to the Developer API at `v1beta`, see ADR-019)

## Key exports

| Export                                                                     | What it is                                                                                                    |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `googleProvider(opts?)`                                                    | `ProviderPlugin` factory — bundles the adapter, model descriptors, and pricing source                         |
| `geminiAdapter(opts?)`                                                     | Creates the `ProviderAdapter` for Gemini                                                                      |
| `GeminiAdapterOptions`                                                     | `{ client?: GeminiClientLike }` — inject a pre-built or fake client                                           |
| `GeminiClientLike`                                                         | Structural interface the adapter depends on (satisfied by real SDK and fakes)                                 |
| `buildGoogleClient(auth)`                                                  | Builds the real `@google/genai` client from `AuthMaterial`                                                    |
| `isGeminiCapacityError(err)`                                               | Detects Gemini Flex capacity errors (HTTP 503 only) for fallback                                              |
| `classifyGoogleError(err)`                                                 | The classifier every Gemini error goes through (`@gullabs/testing`'s fakes call it for you)                   |
| `GEMINI_INPUT_MIME_TYPES`                                                  | The media types a Gemini file upload and a Gemini request admit (`text/*`, `image/*`, `application/pdf`, ...) |
| `geminiModelDescriptors`, `gemmaModelDescriptors`, `defaultGeminiRegistry` | Built-in model descriptors + pre-built registry                                                               |
| `geminiPricingSource()`, `GEMINI_PRICING`, `resolveGeminiRates`            | Built-in Gemini pricing snapshot (concrete standard / flex rates, audio input rates where published)          |
| `GoogleFileStore`                                                          | Files API: upload + poll ACTIVE + delete                                                                      |
| `FileDeleteOptions`                                                        | `{ failClosed?, signal? }` — opt-in fail-closed delete (parity with `@gullabs/xai`)                           |

## File store delete modes

`GoogleFileStore.upload` takes an `AbortSignal` (an abort releases the caller at once, also while a poll request is pending, and the polling deadline ends a stalled poll request too; bytes already sent may still be stored by Google), keeps Google's own `File.error` when a file ends `FAILED` (a transient status code, `DEADLINE_EXCEEDED`, `INTERNAL` or `UNAVAILABLE`, is a retryable `server` error; any other is `bad_request`), and its polling timeout is `kind: 'server'`, **not retryable** (the upload succeeded; a retry would upload again and orphan the file). Store errors (`GoogleFileStore`, `GoogleCacheStore`) are classified exactly like `generate()` errors, with `provider: 'google'`.

`GoogleFileStore` takes a `scheduler` (the timer source of the poll wait; pass the client's `FakeClock` in tests, with `now: () => clock.now()` for the poll timeout), and the Gemini flex/standard client-side ceiling runs on the engine's `scheduler` too, so a `FakeClock` fires both. The default poll wait is cleared the moment the deadline or an abort ends the upload first, so no timer outlives `upload()`. `sleep` still replaces the poll wait wholesale, and a host's own `sleep` cannot be cancelled: a timer it sets stays pending until it fires.

`GoogleFileStore.delete` defaults to **fail-open** (errors → `onDeleteError`, resolve). Pass `{ failClosed: true }` when the host gates durable state on known success; not-found remains success (idempotent): HTTP 404, `NOT_FOUND`, and the HTTP 403 Google sends for an unknown or expired file id ("You do not have permission to access the File ... or it may not exist"). That 403 wording comes from public bug reports, not from a live capture here, and a real permission failure carries the same status, so the shape is treated as gone. `GoogleCacheStore.delete` follows the same rule (a 404, or the captured 403 `CachedContent not found`, is success and never reaches `onDeleteError`). Empty `handle.name` always throws `bad_request`.

```ts
import type { GoogleFileHandle, GoogleFileStore } from '@gullabs/google'

declare const store: GoogleFileStore
declare const handle: GoogleFileHandle

await store.delete(handle) // fail-open
await store.delete(handle, { failClosed: true }) // throw on non-not-found failure
```

## Model lifecycle

`gemini-3.1-flash-lite` carries `shutdownDate: '2027-05-07'` (replacement: `gemini-3.5-flash-lite`), read on Google's [deprecations page](https://ai.google.dev/gemini-api/docs/deprecations) (last updated 2026-10-01) on 2026-10-03. From 2027-02-06 on, the first successful call to it on a client has a `{ type: 'shutdown' }` warning saying so (once per client, not on every call). Google limits `gemini-2.5-flash-lite` to projects that have used it and announces no shutdown date, so none is set. Gemma 4 is not on the page. The ids removed on 2026-11-20 (one deprecated and routed to another model, two that Google serves with other models at other rates from 2026-12-01) are gone, with no alias: see ADR-048 and the changelog for the replacements.

## Quick example

```ts
import { createClient, composeProviders } from '@gullabs/core'
import { googleProvider } from '@gullabs/google'

const client = createClient({
  ...composeProviders([googleProvider()]),
})

// Auth is required per call — the library never reads environment variables.
const result = await client.generate(
  {
    provider: 'google',
    model: 'gemini-3.8-flash',
    messages: [{ role: 'user', parts: [{ kind: 'text', text: 'Hello' }] }],
  },
  { auth: { apiKey: 'YOUR_GEMINI_API_KEY' } },
)
```

## Function calling and Gemini 3 thought signatures

Gemini 3.x returns an opaque `thoughtSignature` on the first function call of each model turn
(and sometimes on a text part) and answers HTTP 400 if a replayed function call has lost it
(live capture, 2026-10-03, on the six 3.x models registered then; Google signs only the **first** call
of a parallel set, and every sequential step needs its own). Gemini 4 documents the same rule ("Pass the
full conversation history, including thought signatures"); its replay is wire-tested against the SDK
only, not live. The library handles this without keeping a
copy of your history. Continuation is `'history'`: append `result.message`, send the full history,
and pass `result.transientProviderState` back.

```ts
import { composeProviders, createClient } from '@gullabs/core'
import type { JsonValue, Message } from '@gullabs/core'
import { googleProvider } from '@gullabs/google'

const client = createClient({ ...composeProviders([googleProvider()]) })

const tools = [
  {
    name: 'get_weather',
    description: 'Current weather for a city',
    inputJsonSchema: { type: 'object', properties: { city: { type: 'string' } } },
  },
]
const base = { provider: 'google', model: 'gemini-3.6-flash', tools } as const
let messages: Message[] = [
  { role: 'user', parts: [{ kind: 'text', text: 'Weather in Paris?' }] },
]
let state: JsonValue | undefined

for (;;) {
  const result = await client.generate(
    {
      ...base,
      messages,
      ...(state !== undefined ? { transientProviderState: state } : {}),
    },
    { auth: { apiKey: 'YOUR_GEMINI_API_KEY' } },
  )
  if (result.toolCalls === undefined) break // result.text is the answer

  const toolResults = {
    role: 'user' as const,
    parts: result.toolCalls.map((c) => ({
      kind: 'tool-result' as const,
      toolCallId: c.toolCallId,
      toolName: c.toolName,
      result: { tempC: 18 }, // run the tool; any JSON value (non-objects are wrapped as { output })
    })),
  }
  messages = [...messages, result.message, toolResults] // unedited
  state = result.transientProviderState // the signature overlay; carries every earlier entry
}
```

`result.transientProviderState` is `{ google: { signatures: [{ messageIndex, partIndex, kind, model,
partSha256, signature }] } }`, an **overlay** that says which part of _your_ messages gets which
signature. `kind` is the signed part's kind (`'text'` or `'tool-call'`); `messageIndex` indexes the
messages the adapter receives (a middleware that adds or removes messages shifts them). `partSha256`
is the SHA-256 of the part's RFC 8785 canonical JSON, so an edited text or tool argument is
detected and key order does not matter (history stored in Postgres `jsonb` still verifies). Persist
it with the history it belongs to; it contains opaque provider tokens, not prompt text, and is never
written to the ledger.

**What is rejected and what is dropped.** A function-call signature is required, so the next request
is `bad_request` before dispatch when a function-call entry is stale (the call was edited, reordered
or removed, the message moved, or the entry was issued for another model string; signatures are not
replayed across models, and a declared alias is a different string from its canonical id), when an
assistant message with tool calls has no entry for its first call (this is also what rejects history
produced by another provider, or by Gemini 2.5), when two entries name the same part, or when the
state is malformed. A **text** signature is optional (Google accepts the next turn without it), so a
stale text entry (the text was trimmed, edited or moved, the message is gone, or it was issued for
another model) is dropped with a result warning and nothing else is lost; the dropped entry is not
carried into the next state. A host that `.trim()`s the final answer, or rebuilds it from
`result.text`, keeps working.

Google validates the signature only on function calls in the current turn (live capture, 2026-10-03:
an unsigned call in an older turn was accepted on `gemini-3.1-pro-preview` and `gemini-3.8-flash`).
The library still requires an entry for every replayed tool-call message, so history without
signatures never reaches Google by accident; keep a conversation that began on another provider on
that provider.

The library does not offer Google's dummy signature that bypasses validation: it degrades quality and
is a [BACKLOG](../../BACKLOG.md) item, not a default. Gemini 2.5 and Gemma need none of this.

### Trimming, compacting and rewinding the history

The overlay is addressed by message index, so removing messages from your history moves what the
indices mean. After you remove messages, pass their positions (in the history the state was issued
for) to `dropMessagesFromSignatureState(state, indices)`. It drops the entries of the removed
messages, shifts the later `messageIndex`es down, and returns `undefined` when nothing is left:

```ts
import type { JsonValue, Message } from '@gullabs/core'
import { dropMessagesFromSignatureState } from '@gullabs/google'

let messages: Message[] = []
let state: JsonValue | undefined // the previous result's transientProviderState

// Front-trim: drop the oldest turn (messages 0-3) to fit the context window.
messages = messages.slice(4)
state = dropMessagesFromSignatureState(state, [0, 1, 2, 3])

// Rewind: undo the last tool step (messages 5-6), then ask again.
messages = messages.slice(0, 5)
state = dropMessagesFromSignatureState(state, [5, 6])
```

The rule is whole turns only: remove a tool-call message together with its tool-result message, and
never keep a message that holds a function call while removing its entry. Compaction (replacing
several messages by one summary) works the same way if the summary takes the place of the range's first
message and you pass the rest of the range: replacing messages 0-3 with one user summary is
`messages = [summary, ...messages.slice(4)]` and `dropMessagesFromSignatureState(state, [1, 2, 3])`
(message 0 is a user message and never has an entry). Do not insert messages in front of kept ones; that
shifts indices upward and the helper only shifts them down. Without the helper, a stale function-call
entry is `bad_request`.

### Tool-call ids

Gemini returns a `functionCall.id` (`call_<number>` on the Developer API in the live capture); the
library uses it as `toolCallId` and sends it back on the `functionCall` and `functionResponse`. If a
response has no id, the library synthesizes `anyllm_call_<name>_<n>`, unique among the ids already in
your history, and **never sends it** to Gemini (a response is matched to its call by name and order,
which is what Gemini documents). Gemini 3 accepted a replay with provider ids, without ids, with
synthesized ids and with the same id repeated across steps (capture
`__fixtures__/function-call-ids-2026-10-03.json`).

### Empty responses and `countTokens`

A response with nothing to replay (the model produced only thoughts, for example when
`maxOutputTokens` was spent on reasoning) has `result.message.parts === []`. Do not append it to your
history: an assistant message with no parts is `bad_request`. Retry the call instead.

`countTokens` sends the history without signatures (Gemini accepts that), and `generate()` bills each
replayed signature (up to about 110 prompt tokens each, and model-dependent: 0 on some models). So
when the counted history holds function calls on a Gemini 3 model, `accuracy` is `'estimated'`, not
`'exact'`: the real count can be higher by up to one signature per signed call or text part. Without function calls, or on Gemini 2.5, it is
`'exact'`.

Provider output that cannot be hashed never fails a call that was billed: a lone surrogate in a
function call's arguments or in text returns the result with a warning naming the part and no
signature entry for it (the next turn is then `bad_request`, because the function call lacks its
signature), and `-0` is treated as `0`.

`geminiContentToMessages({ contents, model })` imports signatures from hand-authored
`@google/genai` history into the same overlay, returned as `transientProviderState` beside `messages`; `model` is required
when any part carries one.

## Thinking budgets and the output cap

`maxOutputTokens` **includes thinking tokens**. A model that thinks for the whole cap returns no answer
(`finishReason: 'length'`, empty text, `thinkingTokens > 0`), and the library warns about it after the fact
("maxOutputTokens (M) was used up by reasoning (T tokens); no answer was produced"). Gemini 2.5 models
take a thinking budget (`gemini-2.5-flash-lite` is the one registered), and the adapter turns
`reasoning.effort` into one:

| `reasoning.effort` | `thinkingBudget` | Note                       |
| ------------------ | ---------------- | -------------------------- |
| `none`             | 0                | Thinking off               |
| `low`              | 1,024            |                            |
| `medium`           | 8,192            |                            |
| `high`             | 24,576           | The 2.5 Flash-Lite maximum |

`xhigh` and `max` are rejected: they have no Gemini budget. `reasoning.budgetTokens` sets the budget
directly (0, or 512 to 24,576, per the 2.5 Flash-Lite schema) and cannot be combined with `effort`.
Gemini 3.x, Gemini 4 and Gemma 4 use `thinkingLevel` and have no token budget. On Gemini 4 `xhigh` is
`thinkingLevel: XHIGH` (Neon and Hydrogen only), and a call that sets no effort, or only
`includeThoughts`, sends the model's documented default level (see "Gemini 4").

When a budget model's `thinkingBudget` (from `effort` or `budgetTokens`) is **at or above**
`maxOutputTokens`, the result carries a warning ("thinkingBudget (B) is not below maxOutputTokens (M);
thinking may consume the whole cap and leave no answer"). It is a warning, not a rejection: Google says actual
thinking can under- or overflow the budget, so the combination is a risk, not an invalid request. The
common trap is `effort: 'high'` (24,576) with a small `maxOutputTokens`.

Gemini 3.x models take a level, not a budget, so there is nothing to compare with the cap. The adapter warns
when `reasoning.effort` is `high` and `maxOutputTokens` is below 4,096 (measured: thinking reached 4,000 tokens
in 7 of 72 3.x calls at `high`, up to 8,859). It does not warn at `low` or `medium` (no 3.x call reached 4,000
tokens there, and a smaller figure would rest on a prompt-dependent tail the sample cannot place), nor when
`reasoning` is omitted (the default level was not measured; on Gemini 4 the default level the adapter
sends draws no warning either). The same rule applies to an explicit `high` on Gemini 4, which the
measurement did not cover. Warnings never reject.

Measured thinking is prompt-driven and heavy-tailed: `docs/thinking-token-distribution.md` has p50, p95
and max per model and effort (336 calls, 2026-10-03; the raw records are kept outside this repository). At `high`, p95 was 2.5 to 6 times the p50, and the largest value was
8,859 tokens, so size `maxOutputTokens` for the answer **plus** thinking: under 4,096 is unsafe at `high`
and 1,024 was used up by thinking in most `high` calls.

## Model limits and input media types

Every descriptor states `limits: { contextWindow, maxOutputTokens }`. The Gemini 2.5 and 3.x model pages
(`ai.google.dev/gemini-api/docs/models/<id>`, read 2026-10-03) give 1,048,576 input and 65,536 output tokens,
and their config schemas cap `maxOutputTokens` at 65,536 (a larger value is `bad_request` before dispatch).
The Gemini 4 pages (`aistudio.google.com/docs/models/<id>`, read 2026-11-20) give a 1,048,576-token window
for input and output together, and a per-request output cap on a non-streaming call (what this adapter
sends) of 32,768 on Carbon and Argon and 65,536 on Neon and Hydrogen; the schemas cap `maxOutputTokens`
there. The Gemma 4 model card gives a 256K window (262,144) and **no output limit**, so
Gemma's `limits.maxOutputTokens` is `null`: no figure is invented, its schema applies no cap, and Google decides
what it accepts.

`capabilities.inputMimeTypes` is what a model takes in `inline-media` and `file-uri` parts; anything else, and an
empty type, is `bad_request` naming `messages[i].parts[j]` before dispatch (and in `countTokens`). Matching
ignores case and `; parameters` (`IMAGE/PNG`, `text/plain; charset=utf-8` pass) and the string you sent goes to
Google unchanged.

- **Gemini:** `application/pdf` and the families `text/*`, `image/*`, `audio/*`, `video/*`. Google lists image
  types (PNG, JPEG, WebP, HEIC, HEIF), audio and video types, but publishes no closed list for documents: its
  document page says PDF is understood natively and "you can pass other MIME types for document understanding,
  like TXT, Markdown, HTML, XML, etc." (extracted as plain text). The library therefore admits the documented
  families by prefix and leaves a type inside a family that Google does not take (for example an image format
  it does not decode) to Google's own error. `application/json`, `application/xml` and other `application/*`
  types are in no documented family and are rejected. A YouTube URL is a `file-uri` part: give it any
  `video/*` type (for example `video/mp4`).
- **Gemma 4:** `image/*` and `video/*`. The model card lists image input and video as frames (up to 60
  seconds at one frame per second) for the 31B and 26B A4B models and names no media types; audio input
  belongs to other Gemma sizes. That the Gemini API's Gemma endpoint takes a video part has not been probed.
- **`GoogleFileStore.upload`** applies the same Gemini rule (one shared function), so an empty or unadmitted type
  is `bad_request` before any bytes are sent, and a file that uploads can be used in `generate`.

## What it maps

- `serviceTier: 'flex'` → Gemini Flex service tier when the model descriptor supports it
- omitted `serviceTier` → provider-default request behavior
- `reasoning.includeThoughts` → `thinkingConfig.includeThoughts`; thought parts become `reasoningText`
- `reasoning.effort` → `thinkingBudget` (Gemini 2.5) or `thinkingLevel` (Gemini 3, Gemini 4, Gemma 4); Gemini 4 without an effort → its documented default level
- every generation request → `store: false` (top-level request field) and `automaticContinuation: false` (SDK option): the request-level logging override is set and the SDK never re-sends a request on its own; a flex call with `flexFallback` can still send a second, standard request (ADR-048)
- `reasoning.budgetTokens` → admitted only on Gemini 2.5 budget-api models; strict descriptors reject it on level-api models (see "Thinking budgets and the output cap")
- `output.jsonSchema` → `responseMimeType: 'application/json'` + verbatim `responseJsonSchema` when native structured output is enabled, and `tools[].inputJsonSchema` → `parametersJsonSchema` (both standard JSON Schema, in your key order; see "JSON Schema" below); the engine returns parsed output and `outputParsed` without validating shape
- `providerOptions.google.*` → typed provider-extension lane for admitted keys such as `cachedContent`, `safetySettings`, and exact tool declarations
- Usage: `promptTokenCount`→`inputTokens`, `candidatesTokenCount`+`thoughtsTokenCount`→`outputTokens` (GROSS)
- Errors: `401` and a bare `403` default to `invalid_auth`; `429`→`rate_limited`; `5xx`→`server`; timeouts; Gemini safety blocks are a 200-path `content_filter` when `promptFeedback.blockReason` is set, and so is an output filter stop (`SAFETY`, `RECITATION`, `BLOCKLIST`, `PROHIBITED_CONTENT`, `SPII`, `IMAGE_*`) that produced no text and no complete tool call (not retryable, usage attached; a stop that kept partial text is a success with `finishReason: 'content_filter'`). A function call is complete only when the candidate finished with `STOP` (or no finish reason): beside `MAX_TOKENS` (cut by the output cap), a filter stop or any other finish it is dropped from `toolCalls` and from `result.message`, a warning names it, and `finishReason` is `length`, `content_filter` or `other`, so a tool loop never runs a call Google stopped. A candidate-less 200 without a block reason is retryable `server`, unless it billed reasoning tokens (the output cap was spent on thinking: the same request fails the same way), which is not retryable. A call that reaches the adapter's own client-side ceiling (when no `timeoutMs` is set: 5 minutes standard, 25 minutes flex; on Gemini 4, 20 minutes standard or untiered, 25 minutes flex) or the SDK's transport timer is `timeout`, not retryable, `reason: 'transport_timeout'`, so `retryMiddleware` makes one attempt and the ledger holds one row. The structured body adds: `RetryInfo.retryDelay` → `retryAfterMs`; a per-day quota (`QuotaFailure` quota id containing `PerDay`) → `rate_limited`, not retryable, `reason: 'daily_quota'`; `API_KEY_INVALID` / `API_KEY_EXPIRED` (Google sends the first as HTTP 400) → `invalid_auth`; a stale `cachedContent` (HTTP 403, "CachedContent not found") → `bad_request`, `reason: 'cache_not_found'`. `retryMiddleware` (default `maxDelayMs` 60 s) sleeps a typical per-minute `retryDelay` and retries; a delay over 60 s stops the retry and the 429 surfaces with `retryAfterMs` for a scheduler (raise `maxDelayMs` to wait longer in process).
- `providerOptions.google.safetySettings` → `category` is one of `HARM_CATEGORY_HARASSMENT`, `_HATE_SPEECH`, `_SEXUALLY_EXPLICIT`, `_DANGEROUS_CONTENT`, `_CIVIC_INTEGRITY`, `_JAILBREAK` and `threshold` one of `HARM_BLOCK_THRESHOLD_UNSPECIFIED`, `BLOCK_LOW_AND_ABOVE`, `BLOCK_MEDIUM_AND_ABOVE`, `BLOCK_ONLY_HIGH`, `BLOCK_NONE`, `OFF` (Google's safety-settings guide, dated 2026-09-17); anything else is `bad_request` before dispatch.
- `providerOptions.google.cachedContent` cannot be sent with `system`, `tools` or `providerOptions.google.tools`: Gemini needs them stored in the cache, so pass `tools` / `toolConfig` (and `systemInstruction`) to `GoogleCacheStore.create` instead. The adapter rejects the combination before dispatch. `cachedContent` is admitted only on the models that cache explicitly (Gemini 2.5 Flash-Lite and 3.x; Gemini 4 caches implicitly only and Gemma 4 has no caching capability, so both reject it, and `GoogleCacheStore.create` rejects a Gemini 4 model before its token preflight). It takes the cache name, or `{ cacheName: handle.cacheName, toolKinds: handle.toolKinds }` from a `GoogleCacheHandle` (not the whole handle: the schema is strict and the type refuses it) (`handle.toolKinds` lists the kinds of tool the cache holds, empty when none); the request sent to Google carries only the name. A cache that holds `googleSearch` sends no search tool in the request, so a handle whose `toolKinds` includes it marks the call as a Search call (priced like a sent tool); with a bare name the library cannot know, so a `groundingMetadata` in the response is the evidence that Search ran (see "Search facts, grounding price and `requireGrounding`").
- Inline media is checked against Google's request limits before dispatch: an inline PDF over 50 MB (matched on the media type whatever its case or `; parameters`), or a request whose inline data and text exceed 100 MB, is `bad_request`; upload it with `GoogleFileStore` and send a `file-uri` part. The result's `providerMetadata.google.candidate` holds the candidate's raw `finishReason`, `finishMessage`, `safetyRatings`, `citationMetadata` and `urlContextMetadata` when Google sent them.

## JSON Schema

`output.jsonSchema` and `tools[].inputJsonSchema` are standard JSON Schema, sent as
`responseJsonSchema` and `parametersJsonSchema` exactly as you wrote them, key order included (put
`reasoning` before `answer` and the model generates in that order). There is no OpenAPI
`responseSchema` / `parameters` path, and `nullable` and uppercase type names are rejected.

Google accepts every keyword and silently ignores the ones it does not support, so the adapter
only lets through the ones it enforces and rejects the rest with `bad_request` and the JSON path
before dispatch (ADR-034; live probe on every Gemini and Gemma model, 2026-10-03, and Google's
structured-output guide read the same day):

- **Enforced:** `type` (a type array only as one type plus `'null'`), `properties`, `required`,
  `additionalProperties` (boolean or schema), `enum`, `anyOf`, `$ref` / `$defs` (recursive
  schemas too), `items`, `prefixItems` (and `items: false` to close a tuple), `minItems` /
  `maxItems`, `minimum` / `maximum`, and `format` for `date-time`, `date` and `email` (the
  values the probe exercised; `time` is named in Google's guide but no capture exercised it, so
  it is rejected).
- **Accepted, but soft:** `pattern`, `minLength` and `maxLength` are supported by Google yet obeyed
  only probabilistically (the probe saw violations on several models, at worst 4 of 7 samples).
  They are not guarantees: validate `output` yourself. The library never validates the result.
  `pattern` is held to a regex subset (no backreferences, property escapes, word boundaries,
  lookaround or inline modifiers) because no capture shows Google enforcing them.
- **Rejected, because Google ignores them:** `const`, `allOf`, `exclusiveMinimum` /
  `exclusiveMaximum`, `multipleOf`, `uniqueItems`, and `oneOf`, which Google reads as `anyOf`.
  `not`, `if`/`then`/`else`, `minProperties` and other `format` values are outside the enforced
  set too, and so is any `propertyNames` except `{ type: 'string' }` (what
  `z.record(z.string(), X)` emits; it constrains nothing and is accepted).
- **Gemini 4 is documentation-only.** No probe ran on it, so its profile is what Google's
  structured-output guide lists (read 2026-11-20): the keywords above except `pattern`,
  `minLength`, `maxLength` and `items: false`, and `format` for the values the guide names,
  `date-time`, `date` and `time` (not `email`). A portable schema can therefore be `bad_request` on
  Gemini 4.
- **Gemma 4 is stricter.** It ignored `format` (7 of 7 samples on both models) and
  `minLength` / `maxLength` (7 of 7 and 6 of 7), so those three keywords are rejected on a Gemma
  model. The profile follows the resolved model descriptor, so a declared alias of a Gemma model
  gets it too.
- **Annotations** (`$schema`, `$id`, `$comment`, `title`, `description`, `examples`, `default`,
  `deprecated`, `readOnly`, `writeOnly`) are always accepted.
- **Malformed schemas** (a value in a schema position that is not a schema, `maxLength: '3000'`,
  an invalid `pattern`, a cyclic JavaScript object, nesting deeper than 128) are `bad_request`
  with the path, before dispatch.

**Tool schemas rest on the output-schema probe.** The live probe (P3) ran `responseJsonSchema`
only; the only live `parametersJsonSchema` evidence is two trivial schemas (an object with one
string property and `additionalProperties: false`, and an empty `properties`) on the six 3.x
models. `$schema`, `$ref` / `$defs`, `anyOf`, `items: false` and type arrays are verified for
output schemas only, and the same profile is applied to tools. Do not read tool-schema acceptance
beyond trivial schemas as live-verified.

Zod: `z.literal('x')` emits `const`, which Google ignores. Write `z.enum(['x'])` instead; the
library does not rewrite it for you. `z.discriminatedUnion` emits `oneOf`; use `z.union`, which
emits `anyOf`. `startsWith`, `endsWith` and `includes` emit a non-standard `format` next to a
`pattern`: chain `.meta({ format: undefined })` after the check, or write `z.string().regex(...)`.
To lint a schema against what both Gemini 3.x and xAI enforce, call `assertPortableJsonSchema`
from `@gullabs/core` (it does not cover Gemma's stricter profile).

## Strict model-config expectations

This adapter expects config that has already been parsed through the selected
descriptor boundary:

- `descriptor.configSchema` is the runtime source of truth.
- `descriptor.configJsonSchema` is the derived form/UI schema.
- `providerOptions.google` is not a caller-wins override lane for
  `serviceTier`, sampling, reasoning, or response schema.
- `priority` stays rejected even though Google documents it, because the
  library has not yet shipped the matching schema, pricing, served-tier
  recording, and tests.

The Developer API accepted structured JSON plus `googleSearch` on all registered
Gemini 3.x models in the 2026-09-26 live probes, but the structured responses did
not include `groundingMetadata` even when asked to search, and Flash-Lite often
skipped Search. An accepted request is not proof that Search ran, so
`structuredOutputWithTools` is `false` on every Gemini 3.x descriptor (and absent on the
others): the combination fails with `bad_request` before dispatch. Make two calls instead (grounded research, then
structured synthesis); see [`docs/grounded-structured.md`](../../docs/grounded-structured.md).
To send both in one call anyway, set `providerOptions.google.allowSchemaWithSearch: true`.
That also turns on `requireGrounding` (override with `requireGrounding: false`), because a
schema'd call can skip Search without saying so. The opt-in exists only for the Gemini 3.x models,
the only ones with a capture: on Gemini 2.5 Flash-Lite, Gemini 4 and Gemma the pair is rejected with or
without it (the Gemini 4 and Gemma schemas have no `allowSchemaWithSearch`).
The rule covers Search held by a cache too: `cachedContent: { cacheName, toolKinds: ['googleSearch'] }`
with a schema needs the same opt-in. A bare cache name is not blocked (its contents are unknown); if the
response of such a schema call reports search queries it is returned with a warning, priced as `estimated`.

### Search facts, grounding price and `requireGrounding`

A call that sends `googleSearch` reports two facts in `usage.details`:
`web_search_requested` (`1`) and `web_search_calls`, the number of queries in
`groundingMetadata.webSearchQueries` counted as occurrences (a repeated query counts each
time; absent when the response has no metadata or no query list). `tool_use_prompt` records
`toolUsePromptTokenCount` when Google reports it (Gemini 2.5). Those tokens are not priced: Google's
pricing page says retrieved search results are not charged as input tokens (read 2026-10), but no live billing reconciliation has confirmed it, so the total mismatch they cause still
marks the cost `'estimated'` (ADR-035).

Search counts as requested when the request sends `googleSearch` or the `cachedContent` handle lists
it in `toolKinds`. When neither says so (a bare cache name, or no cache at all) and the response
carries `groundingMetadata`, the response is the evidence: `web_search_requested` is `1`,
`web_search_calls` is the observed query count (left out when the metadata names none), the fee is
priced from those queries, the cost is `'estimated'` and a warning says the request did not declare
`googleSearch`. A grounded response is never priced `'exact'` just because the request was silent.

The pricing source puts the grounding fee on `cost.details.tools`: Gemini 3 and Gemini 4 bill per query
(`web_search_calls × $0.014`), Gemini 2.5 per grounded prompt (`$0.035`, once however many
queries ran), from Google's pricing page read 2026-10-03 (Gemini 4: read 2026-11-20). Gemini 4 also
bills grounding's internal tool instructions and function declarations as tokens, and nothing shows
which share of the reported counts they are: a grounded Gemini 4 call is `'estimated'` even when it ran
no query, with a warning. A call that ran Search is always
`cost.confidence: 'estimated'`: Google's free allowance (as read 2026-10, 5,000
requests per month shared across Gemini 3.x and 1,500 per day on Gemini 2.5) is shared across a
project, so no single call can know it was free, and every fee is charged in full. When Search was
requested but the count is unknown, the tools lane is `0`, the cost is estimated and a warning
says so. Google's billing of repeated queries and of tool-use tokens is not established.

### Audio input and cache storage

Gemini 2.5 Flash-Lite and 3.1 Flash-Lite bill audio input at a higher rate than text, image and
video (cached audio apart from cached text), on both the standard and the flex tier. The adapter records the
prompt's per-modality counts from `usageMetadata.promptTokensDetails` and `cacheTokensDetails` as
`usage.details.input_<modality>` and `cached_<modality>` (`input_audio`, `cached_audio`, ...), and the
pricing source bills the audio tokens at the audio rates and every other token at the text rate. The other
models list one rate for all modalities. The rates are from Google's pricing page, read 2026-10-03
(page last updated 2026-10-01). A request that carries audio but whose response reports no `AUDIO` tokens
(the entry is absent or `{ AUDIO, 0 }`) carries a warning, and on a model that prices audio apart its cost
is `'estimated'` (it can understate); the warning and the estimate read the same predicate. Cached tokens
are priced as text only when the audio share of the cache is known: a `cacheTokensDetails` that lists no
audio and covers every cached token records `cached_audio: 0` (a text cache beside new audio stays
`'exact'`), a listing that covers fewer tokens than were cached leaves it unknown, and cached tokens with
neither `promptTokensDetails` nor `cacheTokensDetails` cannot rule out audio in the cached content, so they
carry a warning and the cost is `'estimated'`. A reported cached `AUDIO` count is priced at the cached audio
rate even when `promptTokensDetails` is absent. Counts that contradict each other (cached audio above the
cache, prompt lanes above the prompt) are clamped, warned about and `'estimated'`.
There is no batch tier: `'batch'` is an unpriced tier.

`GoogleCacheStore.create` and `getOrCreate` return a handle with `totalTokenCount`, the create response's
`usageMetadata.totalTokenCount`. Cache storage is billed per token-hour and appears in no usage record;
price it from that count and the time you keep the cache. The handle also carries `toolKinds` (the kinds
of tool given to `create`, empty when none); pass `{ cacheName, toolKinds }` as `cachedContent` so a
cached `googleSearch` is priced as Search. `ttlSeconds` must be a positive integer (`bad_request`
otherwise, before any call); an `expireTime` Google sends that does not parse falls back to now plus
the TTL, so a live cache is reused; and `getOrCreate` drops an expired entry from its in-process map
when its key is asked for again.

`providerOptions.google.requireGrounding: true` fails the call unless the response proves Search
ran (`groundingMetadata` with at least one non-empty query): a `server` error with
`reason: 'grounding_missing'` and the attempt's usage attached, so the billed tokens reach the
ledger. It is `retryable: true` only when no response schema is attached (4 of 4 captured calls
grounded); with a schema the same request keeps missing, so it is `retryable: false` and a retry
middleware makes one billed attempt, not three. Use the two-call recipe, or override `shouldRetry`
and accept the spend. The check applies only to a candidate that finished with `STOP`: a filtered
candidate (`SAFETY`, `RECITATION`, `BLOCKLIST`, `PROHIBITED_CONTENT`, `IMAGE_SAFETY`) with no evidence
throws `content_filter` (not retryable), and a `MAX_TOKENS` or other abnormal finish with no evidence is
not judged: it returns, with `finishReason: 'length'` (or `other`), so "a response without proof throws"
holds only for a normally finished candidate. It needs
`googleSearch` in the same request. `result.cost` of a call that succeeded on a retry covers the
last attempt only; the earlier attempts' spend is in their ledger rows.

`result.citations` entries carry `cited` (a `groundingSupports` segment points at the source) and
`textRange` (the first supported span of `result.text`, UTF-16 offsets). Gemini measures its segment
offsets in UTF-8 bytes into the answer part (verified on a live Japanese and emoji answer), and its
`partIndex` does not count thought parts. Every range is checked against `segment.text`: when the
answer at the converted range is not exactly that text, the range is dropped, the source stays
`cited: true`, and the result carries a warning, so a `textRange` is never a guess.

Google requires a grounded answer to display its Search Suggestions: the widget is at
`result.providerMetadata.google.searchEntryPoint` and is stored only there (the raw
`providerMetadata.groundingMetadata` omits it, so persisted rows hold the HTML once). Its
`renderedContent` is HTML and CSS that Google generates around model-chosen query strings: treat it
as untrusted markup. Render it in a sandboxed `<iframe>` (for example `sandbox` with no
`allow-scripts` and `srcdoc`), never inject it into your page's DOM with `innerHTML`.

`countTokens` counts `messages`, `system` and `tools`. The SDK's Developer API method cannot carry
`system` or `tools`, so with either present the library calls the REST `countTokens` with a full
`generateContentRequest` (a messages-only count still goes through the SDK). The count covers
`messages`, `system` and `tools` only: it carries no response schema, thinking config, `toolConfig`,
safety settings or Search tool, which `generate()` also sends, so it is not the whole prompt `generate()`
bills (whether Google bills schema tokens as prompt tokens is unverified). Tool schemas are held to the
same JSON Schema profile as `generate()`. `cachedContent` is not part of a count. The SDK client and
the REST count both go to one pinned endpoint (`https://generativelanguage.googleapis.com`); the SDK's
`GOOGLE_GEMINI_BASE_URL` environment override is not honoured, and a count's timeout is the
`timeoutMs` of `client.countTokens` (the abort signal the adapter receives carries it).

## Registered models

| id                       | Efforts                          | SO + search | caching.minTokens    | Tiers          |
| ------------------------ | -------------------------------- | ----------- | -------------------- | -------------- |
| `gemini-2.5-flash-lite`  | `none`, `low`, `medium`, `high`  | no          | 2048                 | flex, standard |
| `gemini-3.1-pro-preview` | `low`, `medium`, `high`          | no          | 1024                 | flex, standard |
| `gemini-3.1-flash-lite`  | `none`, `low`, `medium`, `high`  | no          | 1024                 | flex, standard |
| `gemini-3.5-flash-lite`  | `none`, `low`, `medium`, `high`  | no          | 1024                 | flex, standard |
| `gemini-3.6-flash`       | `none`, `low`, `medium`, `high`  | no          | 1024                 | flex, standard |
| `gemini-3.8-flash`       | `low`, `medium`, `high`          | no          | 1024                 | flex, standard |
| `gemini-4-carbon`        | `low`, `medium`, `high`          | no          | implicit only (4096) | flex, standard |
| `gemini-4-argon`         | `low`, `medium`, `high`          | no          | implicit only (4096) | flex, standard |
| `gemini-4-neon`          | `low`, `medium`, `high`, `xhigh` | no          | implicit only (4096) | flex, standard |
| `gemini-4-hydrogen`      | `low`, `medium`, `high`, `xhigh` | no          | implicit only (4096) | flex, standard |
| `gemma-4-31b-it`         | `none`, `high`                   | no          | n/a                  | none           |
| `gemma-4-26b-a4b-it`     | `none`, `high`                   | no          | n/a                  | none           |

The Gemini 3.x cache-create minimums above were live checked on 2026-09-26 (on the 3.x models then
registered): 103 tokens returned `min_total_token_count=1024`; exactly 1024 tokens succeeded.
Google's 4096-token table in the caching guide describes **implicit** caching;
this column is the **explicit cache-create** floor, except on Gemini 4, which has no explicit caching
and lists its implicit minimum.

`gemini-3.1-pro-preview`, `gemini-3.8-flash` and the Gemini 4 models never emit `thinkingLevel` MINIMAL.
`gemini-3-flash-preview` and `gemini-3.5-flash` are deleted and are not aliased.
Migrate both to `gemini-3.6-flash`. `servedServiceTier` reads the provider's
`usageMetadata.serviceTier` echo when present, then falls back to the tier
actually dispatched when the echo is absent.
An echo that differs from the requested tier emits a warning so callers can
see a provider-side remap. `flexFallback: false` disables the adapter's retry
at standard tier (it fires only on an HTTP 503; a Flex 429 is an ordinary rate limit and honours `RetryInfo`); it cannot prevent a provider-side remap after dispatch.
A candidate-less HTTP 200 without a safety block is a retryable provider error, except when it billed
reasoning tokens (not retryable: the cap was spent on thinking); its reported usage and snapshot cost are
saved on that failed attempt.

A 200 that carries no `usageMetadata` is unknown usage, not a free call: `usage.details.usage_missing`
is `1`, the usage is recorded as zero tokens, a warning says so, and the pricing source reports the cost
unpriced (`microUsd: null`, `confidence: 'estimated'`, with an `unpricedReason`), never an exact $0.

`providerOptions.google.httpOptions.timeout` is the SDK's own timer. It is rejected above 2147483647 ms
(a Node timer that long fires after 1 ms and the call would abort at once), and with `timeoutMs` set it
must be at least `timeoutMs + 5000`, because a shorter SDK timer would end the call before the engine's
deadline with a raw SDK abort instead of the clean `timeout`. A flex call the adapter sends again at the
standard tier (HTTP 503) carries a warning saying so; with no `timeoutMs` the standard attempt then
runs under the 300000 ms client-side ceiling (1200000 ms on Gemini 4), not the 25-minute flex one. A retry never gives a request
that named no `serviceTier` one: only a request that asked for a tier is pinned to the tier an attempt
was served at, and a failed attempt's ledger row keeps the tier it asked for (`serviceTier`) beside the
tier it was served at (`servedServiceTier`).

`providerMetadata.groundingMetadata` and `providerMetadata.promptFeedback` are copied with the same
bounds as `providerMetadata.google.candidate` (50 list entries, 2048 characters per string, 8 levels,
a warning when something is cut); the citations are built from the full response. `GEMINI_PRICING`
is deep-frozen.

## SDK 3, no automatic continuation, the request-level logging override

The peer is `@google/genai ^3.12.0`. The SDK client is built with the call's API key, `vertexai: false`,
`apiVersion: 'v1beta'` and the Developer API base URL, so no ambient setting moves a call:
`GOOGLE_GENAI_API_VERSION` (SDK 3.0.0 made `v1` the default, where explicit caching does not exist),
`GOOGLE_GENAI_USE_VERTEXAI` / `GOOGLE_GENAI_USE_ENTERPRISE`, `GOOGLE_GEMINI_BASE_URL` and the SDK's key
variables are all ignored (a wire test sets every one of them).

Every `generateContent` the adapter sends, the standard one after a flex capacity error included,
carries `store: false` (Google's request-level logging field, which "takes precedence over the
project-level logging config"; new paid-tier projects store requests by default since 2026-10-26) and
`automaticContinuation: false`. The SDK's default would answer a `CONTINUATION` finish by sending the
request again with the continuation token and summing the usage, several billed requests inside one
attempt. Here a `CONTINUATION` finish is returned as `finishReason: 'length'` with that response's usage
and a warning; a function call beside it is dropped like one beside `MAX_TOKENS`, and the token is not
replayed or kept. Every `FinishReason` member of the SDK is mapped explicitly: the safety and policy
blocks (`SAFETY`, `RECITATION`, `BLOCKLIST`, `PROHIBITED_CONTENT`, `SPII`, the `IMAGE_*` blocks,
`ESCALATION`, `PUP_LIMITED_DISABLED`, `MODEL_ARMOR`) are `content_filter`, `MAX_TOKENS` and
`CONTINUATION` are `length`, `STOP` is `stop`, and the rest is `other`.

So an attempt sends one request, or two when a flex call with `flexFallback` falls back to the standard
tier after a capacity error; neither is ever continued. `store: false` is a logging override for that
request, nothing more: this library makes no statement about what Google retains, and that the field is
accepted and honoured on every model is documented, not live-verified.

A request whose last non-empty turn is an assistant turn is `bad_request` before dispatch on
`gemini-3.5-flash-lite`, `gemini-3.6-flash`, `gemini-3.8-flash` and the Gemini 4 models (Google answers
400 there), and on `gemini-3.8-flash` so is a final user turn with no non-empty text, unless every part
of it is a tool result; a tool result beside an image still needs the text. Non-empty means a text part
of length greater than zero; whitespace is not examined, because the documentation does not speak to it.

## Gemini 4

`gemini-4-carbon`, `gemini-4-argon`, `gemini-4-neon` and `gemini-4-hydrogen` (GA). Everything here is
documented, not live-verified (model pages, thinking guide, migration notes, structured-output guide
and pricing page under `aistudio.google.com/docs`, read 2026-11-20; ADR-048).

- **Thinking.** Levels only: `low`, `medium`, `high` on all four, plus `xhigh` (`ThinkingLevel.XHIGH`)
  on Neon and Hydrogen. `none`, `max` and `budgetTokens` are `bad_request`. Google calls `thinkingLevel`
  required for Gemini 4 and documents a default per model (medium on Carbon and Argon, high on Neon and
  Hydrogen), so a call without an effort sends that default explicitly.
- **No sampling keys** (ADR-017; Google ignores them on Gemini 4), **no explicit caching**, **no schema
  with Search**, and **no Search with flex** (rejected before dispatch: nothing documents it, and the
  flex price tab has no grounding row).
- **Output cap** 32,768 on Carbon and Argon, 65,536 on Neon and Hydrogen (`maxOutputTokens`, thinking
  included). Resumable long decode is not offered (BACKLOG).
- **Deadline.** With no `timeoutMs`, an untiered or standard call gets a 20-minute client-side ceiling
  and SDK timeout (`GEMINI_4_DEFAULT_TIMEOUT_MS`; Google: "at least 20 minutes per call"), the standard
  dispatch after a flex capacity error included; flex keeps 25 minutes.
- **Pricing** (`gemini-2026-11-20`, per 1M tokens, flex half on every lane): Neon $3.00 input / $0.15
  cached / $15.00 output, Hydrogen $1.50 / $0.075 / $7.50, Carbon and Argon $4.00 / $0.20 / $20.00.
  Carbon and Argon carry the rates Google bills from 2026-12-01; through 2026-11-30 Google bills half,
  so their costs are `cost.confidence: 'estimated'` (an overstatement, never an under-charge) and every
  attempt that reports usage carries a warning saying why. Search is $14 per 1,000 queries and a grounded
  call is `'estimated'` even with no query (see "Search facts, grounding price and `requireGrounding`").

## Gemma 4

The default registry includes two API-verified Gemma 4 models: `gemma-4-31b-it`
and `gemma-4-26b-a4b-it`. Both route through this adapter and support:

- **Native structured output** — `responseMimeType` + verbatim `responseJsonSchema` are sent
  automatically when `output.jsonSchema` is set. Gemma ignored `format`, `minLength` and
  `maxLength` in live probes, so those three keywords are rejected for Gemma models. **Caveat:**
  Gemma wrapped 67 of 162 schema answers (41%) in a markdown ` ```json ` fence in the live probe
  (2026-10-03), which is not parseable JSON: `outputParsed` is `false` and `result.text` holds the fenced
  text. The adapter does not unwrap it (that would be repair, not rejection); it adds a warning
  `gemma_fenced_json` naming the cause. Hosts that use Gemma for structured output should expect
  about four in ten calls to need handling: call again, or strip a single enclosing fence from
  `result.text` themselves and parse it. Gemini models were not seen to fence.
- **Grounding** — `tools:[{googleSearch:{}}]` via `providerOptions.google`.
- **Vision** — `inline-media` and `file-uri` multimodal message parts.
- **Thinking** — `reasoning.effort` maps to `thinkingLevel` (`reasoningApi: 'level'`).
  Gemma 4 thinking is binary: only `effort: 'none'` (MINIMAL) and `effort: 'high'`
  (HIGH) are accepted. Passing `effort: 'low'` or `effort: 'medium'` is rejected at
  validation time with a `bad_request` error because the model only supports MINIMAL
  and HIGH `thinkingLevel` values. Note: `thinkingBudget` is **not** supported
  (rejected by the API with HTTP 400).
- **Tunable sampling** — `temperature`, `topP`, `topK` are accepted.

Gemma 4 has no caching capability: `providerOptions.google.cachedContent` is rejected for it, and
`allowSchemaWithSearch` is not in its schema (schema plus Search is rejected on Gemma with or
without it). Google's pricing page marks grounding "Not available" for Gemma 4 (read 2026-10); the `grounding: true` flag follows the live capture instead.

This follows the library-wide **reject, don't map** rule: unsupported or incorrect input throws a
typed `bad_request` `LlmError` at validation time rather than being silently clamped or coerced
into something the model happens to accept.

Gemma 4 models are intentionally unpriced (`cost.microUsd` will be `null`), and
the strict contract does not admit any `serviceTier` for them until the public
docs and live evidence line up on that field.

## Learn more

- [Monorepo root README](../../README.md) — full architecture, auth model, and package overview
- [`docs/grounded-structured.md`](../../docs/grounded-structured.md) — the recommended two-call Gemini grounding → structured-output recipe
- [`docs/multi-runtime.md`](../../docs/multi-runtime.md) — web route + Temporal worker integration pattern, auth, metadata, and retry ownership
- [`@gullabs/core` README](../core/README.md) — engine, ports, and the `LlmError` contract
