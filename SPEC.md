# any-llm — v1 Build Spec (the thing we implement)

> `DESIGN.md` is the explored north-star (multi-provider, streaming, tools, OSS contracts).
> **THIS** file is the lean, buildable contract for v1. When they disagree, SPEC wins for v1.
> Principle: **design the seams, build the slice.** We implement only the four goals below;
> the seams exist so future features drop in without a rewrite.

## v1 goals (the entire scope)

1. Call **provider-hosted models** through self-contained provider packages composed via
   `composeProviders` (ADR-023): `@gullabs/google` over `@google/genai` (Gemini with Flex where
   supported; Gemma without Gemini-only Flex assumptions), `@gullabs/xai` over the `openai`
   SDK's Responses API (grok-4.5, grok-4.6, grok-4.7), `@gullabs/openai` over the same SDK
   (gpt-6.2-astra, gpt-6.2-sol, gpt-6.1-terra, gpt-6-luna), plus the dev-only CLI providers (`@gullabs/claude-cli`,
   `@gullabs/codex-cli`). The core engine ships zero provider knowledge.
2. **Record token usage** (input / output / cached / **thinking**).
3. Capture **thinking** — thinking _token usage_ always; the provider-returned _thought-summary
   text_ when `reasoning.includeThoughts` is set — plus **postmortems** (per-call diagnostics on
   success and failure).
4. **Track cost** (provider-scoped pricing snapshots → micro-USD, frozen per record; each
   provider package ships its own `PricingSource`).

Everything else from DESIGN.md is OUT of scope for now (no streaming, no agent loop).
The function-calling **seam** shipped (ADR-029): `LlmRequest.tools` / `toolChoice` in,
`tool-call` / `tool-result` parts and `LlmResult.toolCalls` out — no tool execution. Every result
carries the ordered assistant `message` and `continuation` (`'history'` | `'state'`), so the host's own
loop follows the provider's rule; Gemini 3.x thought signatures travel as an overlay in
`transientProviderState` (ADR-029 addendum).
Seams are present; machinery is intentionally small.

## Non-negotiable invariants

- **Neither engine nor adapters validate output.** The engine forwards `output.jsonSchema` to the
  adapter as a generation hint; the adapter JSON.parses the response into `rawStructured`; the engine
  surfaces it as `output: unknown` + `outputParsed: boolean`. The caller owns all validation, retry, and acceptance policy.
- **Continuation state is provider-scoped and model-bound.** `transientProviderState` is keyed by
  provider (`google`, `xai`), bound to the exact `model` string the host sent (an alias is never
  rewritten), and each adapter rejects another provider's state, stale history and another model's
  state with `bad_request` before dispatch. An overlay is a view of the host's history, never a copy.
- **`AdapterResult.message` is required.** The engine never rebuilds the ordered assistant message
  from `text` and `toolCalls`; a result with nothing representable has `message.parts === []`, and an
  assistant message with no parts is `bad_request` on the next request.
- **GROSS token convention:** `cachedInputTokens` is a SUBSET of `inputTokens`;
  `thinkingTokens` is a SUBSET of `outputTokens`. Cost math must not double-count.
- **Cost is frozen at write time:** integer micro-USD + `pricingVersion` on every record.
- **Side effects fail-open; the call fails-closed.** A broken sink/telemetry/cost never fails
  the LLM call (a hook or logger that throws, or returns a promise that rejects, is absorbed and logged once as
  `llm.hook.failed`; a billed attempt always gets its row, host JSON that cannot be stored is replaced by a
  marker and a row warning, ADR-021 Amendment A), and a sink that hangs is abandoned after `sinkTimeoutMs` (default 5 s), or 100 ms after
  an abort or the call deadline; a payload that cannot be built (a throwing redactor, a wait that ended first)
  is dropped with a warning and never fails the call (ADR-038); a broken call
  throws a typed `LlmError`. `generate`, `runStructured` and `countTokens` reject only with
  `LlmError`; whatever else is thrown on the way is classified and kept as `cause`.
- **No real network in tests.** Provider SDKs are mocked via structural fakes
  (`makeFakeGemini`, `makeFakeXai`); we stress the surface, not the providers.

---

## Packages (pnpm workspace monorepo — the seam for optional deps)

```
packages/
  core/       @gullabs/core       # types, ports, engine, callsite, computeCost, errors, record  (no provider deps)
  google/     @gullabs/google     # googleProvider: geminiAdapter over @google/genai + model configs + pricing  (peerDep @google/genai)
  xai/        @gullabs/xai        # xaiProvider: grok-4.5 / grok-4.6 / grok-4.7 over the openai SDK's Responses API  (peerDep openai)
  openai/     @gullabs/openai     # openaiProvider: gpt-6.2-astra / gpt-6.2-sol / gpt-6.1-terra / gpt-6-luna over the openai SDK  (peerDep openai ^7.60.0)
  claude-cli/ @gullabs/claude-cli # dev-only: claude-fable-5-2, claude-opus-5-5, claude-sonnet-5-5, claude-haiku-5-5
  codex-cli/  @gullabs/codex-cli  # dev-only: gpt-6.2-sol, gpt-6.2-astra, gpt-6.1-terra, gpt-6-luna
  any-llm/    @gullabs/any-llm    # batteries-included facade: re-exports core + google
  drizzle/    @gullabs/drizzle    # reference llm_calls schema + drizzleUsageSink  (peerDep drizzle-orm)
  quota/      @gullabs/quota      # provider quota: rpm / rpd (day boundary) / tpm, presets, in-memory + Upstash stores
  testing/    @gullabs/testing    # FakeClock (clock + scheduler), FakeIds, RecordingSink, FakeClient, fakeLlmResult, error factories, makeFakeGemini, makeFakeXai, fake stores, FakeCliRunner, assertRegistryInvariants
```

Each provider package is a self-contained plugin (ADR-023): adapter + model descriptors +
strict per-model Zod config schemas + pricing source + typed provider options, wired via
`composeProviders([...])` with zero `@gullabs/core` edits.

Tooling: TypeScript (strict, `exactOptionalPropertyTypes`), **vitest**, **tsup** (ESM+CJS+d.ts),
Node ≥22.12 (every package's `engines`; CI runs 22.12.0 and 24). Provider SDKs are **peerDependencies** (a host that only uses Gemini never pulls others). The provider-neutral and
provider packages (`core`, `google`, `xai`, `openai`, `quota`, `drizzle`, `any-llm`) import no Node built-in, `Buffer` or `process` (README, "Runtimes"); the CLI providers and `@gullabs/testing` are Node only.

> Naming note (decide before publish): "any-llm" collides with mozilla-ai/any-llm on npm; the
> `@gullabs/*` scope is a working placeholder. Not a blocker for local build.

---

## Core types (`@gullabs/core`)

```ts no-check
export type JsonValue =
  null | boolean | number | string | JsonValue[] | { [k: string]: JsonValue }

// ---- request ----
export interface LlmRequest {
  provider: string // explicit routing key; must match a configured adapter id
  model: string // bare provider-native string; identity is the (provider, model) pair
  system?: string
  messages: Message[] // multimodal parts; adapters reject media kinds/constraints they can't honor
  output?: { jsonSchema: JsonValue } // standard JSON Schema (ADR-034); adapter checks and forwards it, engine never validates the result
  config?: GenConfig
  metadata?: CallMetadata // host anchors: tenantId, runId, callSiteId, traceId…
}
export type Message = { role: 'user' | 'assistant'; parts: Part[] }
export type Part = TextPart | InlineMediaPart | FileUriPart // reject-don't-map per adapter
export type TextPart = { kind: 'text'; text: string }
export type InlineMediaPart = {
  kind: 'inline-media'
  mimeType: string
  data: string /* base64 */
}
export type FileUriPart = { kind: 'file-uri'; mimeType: string; uri: string } // provider-hosted or public URL

// ---- config (typed common knobs + quarantined raw passthrough) ----
export interface GenConfig {
  temperature?: number
  topP?: number
  topK?: number
  maxOutputTokens?: number
  stopSequences?: string[]
  reasoning?: ReasoningIntent // best-effort intent; adapter maps + may warn (not a guarantee)
  serviceTier?: string // opaque provider-defined tier vocabulary; per-model strict schemas constrain admitted values (Gemini: 'flex' | 'standard'); omitted stays omitted
  timeoutMs?: number
  providerOptions?: ProviderOptionsMap // open interface; each provider package augments it via declaration merging and enforces its own strict per-model allowlist (not a raw SDK passthrough)
}
export interface ReasoningIntent {
  effort?: 'none' | 'low' | 'medium' | 'high' | 'xhigh' | 'max' // admitted values are per model (descriptor `admittedReasoningEfforts`); gemini-2.5 → thinkingBudget; gemini-3/4 → thinkingLevel; xAI and OpenAI → reasoning.effort
  budgetTokens?: number
  includeThoughts?: boolean
}

// ---- result ----
export interface LlmResult {
  output?: unknown // present iff request had output.jsonSchema and JSON.parse succeeded; ALWAYS unknown, never validated
  outputParsed?: boolean // present iff output.jsonSchema was requested; true iff JSON.parse succeeded (NOT validated)
  message: Message // assistant output in provider order (thought parts omitted); indices are over message.parts
  continuation: 'history' | 'state' // how the next tool-loop turn is sent (descriptor capabilities.continuation)
  text?: string
  toolCalls?: Array<{ toolCallId: string; toolName: string; args: JsonValue }> // derived from message
  transientProviderState?: JsonValue // provider-scoped, bound to the requested model string; never persisted
  reasoningText?: string // provider thought-summary, present iff includeThoughts requested
  usage: Usage
  cost?: Cost // null model-unpriced; tokens still captured
  model: string // the id the provider returned; do not route on it
  modelVersion?: string
  finishReason?: FinishReason
  responseId?: string
  servedServiceTier?: string // service tier actually served by the provider
  latencyMs: number
  queueDelayMs?: number // time spent waiting in RateLimiter.acquire before provider dispatch
  warnings: Warning[] // never silently drop a setting
  citations?: Citation[] // normalised sources, absent when the provider produced none
  providerMetadata?: JsonValue // raw provider metadata (grounding/safety/etc.)
}
export type FinishReason = 'stop' | 'length' | 'content_filter' | 'other'
export type Warning =
  | { type: 'other'; message: string }
  | { type: 'shutdown'; message: string; shutdownDate: string } // ModelDescriptor.shutdownDate advisory (ADR-043)

// ---- usage: typed core + open map + raw (forward-compat without migration) ----
export interface Usage {
  inputTokens: number // GROSS (includes cached)
  outputTokens: number // GROSS (includes thinking)
  cachedInputTokens?: number // SUBSET of inputTokens
  thinkingTokens?: number // SUBSET of outputTokens
  totalTokens?: number
  details: Record<string, number> // open token-type map; new types land here, costable
  raw: JsonValue // provider's entire usage object, verbatim
}
// Normalised search facts in `details`, same names on every provider (ADR-035):
//   web_search_requested  1 when the request enabled web search (Google: also when the cachedContent
//                         handle lists googleSearch, or the response carries grounding metadata the request
//                         did not declare: ADR-044), else absent
//   web_search_calls      observed number of searches; absent when the response does not say
//   usage_missing         1 on a Google 200 that carried no usageMetadata: the usage is unknown, the cost
//                         is unpriced (ADR-044), else absent
//   search_budget_exceeded  1 when an xAI `searchBudget` ceiling was exceeded (reported after the call), else absent
//   usage_estimated       1 on the usage an xAI or OpenAI adapter ESTIMATED for a stream that failed after
//                         output began (an estimate, priced 'estimated'; ADR-040 Amendments A and B), else absent
//   service_tier_missing  1 when an OpenAI response echoed no `service_tier`: the served tier is unknown and the
//                         cost is unpriced, never the requested tier's (ADR-047), else absent
//   usage_incomplete      1 when OpenAI usage lacks `cached_tokens` or `cache_write_tokens` (unpriced), else absent
//   usage_irreconcilable  1 when an OpenAI raw counter is malformed or contradicts another (unpriced), else absent
//   cache_write, cache_write_30m, cache_write_12h  OpenAI cache-write tokens and their TTL split, as reported
// `normalizeUsage` also warns, and the engine reports the cost as 'estimated', when totalTokens
// is larger than inputTokens + outputTokens (the provider counted tokens the fields omit).

// ---- citations ----
export interface Citation {
  url: string
  title?: string
  sourceName?: string
  cited?: boolean // the answer text cites this source (a span points at it); absent when the provider does not say (xAI never reports false)
  textRange?: { start: number; end: number } // first span of LlmResult.text tied to this source, UTF-16 offsets
}

// ---- cost: frozen, micro-USD, per-type breakdown ----
export interface Cost {
  microUsd: number | null
  pricingVersion: string
  confidence: 'exact' | 'estimated' // 'estimated' if any priced field had to be inferred, a known charge is not priced, a grounding fee was charged in full (a call that ran Search), or totalTokens exceeds inputTokens + outputTokens (ADR-035)
  details: { input: number; cached: number; output: number; tools: number }
  // MUST sum to microUsd: input + cached + output + tools.
  // NOTE: thinking tokens are inside outputTokens and billed at the output rate — NO separate
  // 'thinking' cost lane. thinkingTokens is usage-only. tools is 0 when the call had no priced tools.
}
```

### Errors (`errors.ts`)

```ts no-check
export type LlmErrorKind =
  | 'invalid_auth'
  | 'rate_limited'
  | 'server'
  | 'timeout'
  | 'aborted'
  | 'bad_request'
  | 'content_filter'
  | 'unknown'
// Closed on purpose: adapters cannot invent reasons; a new member is a core release (ADR-036).
export type LlmErrorReason =
  | 'transport_timeout'
  | 'quota_window'
  | 'daily_quota'
  | 'credits_exhausted'
  | 'spend_ceiling'
  | 'grounding_missing'
  | 'cache_not_found'
  | 'quota_store_unavailable' // a quota store failed or timed out; kind 'server', retryable false (ADR-041)
export class LlmError extends Error {
  kind: LlmErrorKind
  retryable: boolean
  reason?: LlmErrorReason // why, within `kind`; kind + retryable stay authoritative
  httpStatus?: number
  retryAfterMs?: number
  provider?: string
  cause?: unknown
  mayHaveBilled?: boolean // the provider had started work (an error event inside an open stream): even rate_limited / bad_request is an unpriced attempt, not known-free (ADR-040 Amendment A)
}
// adapters classify raw SDK errors → LlmError; engine surfaces it.
```

---

## Ports (`@gullabs/core` — host/companion implements)

```ts no-check
export interface ProviderAdapter {
  id: string // 'google'
  // returns the RAW result (the adapter JSON.parses structured output into rawStructured); the engine
  // computes cost and persists. Nobody validates it — the caller owns validation.
  run(req: ResolvedRequest, ctx: AdapterCtx): Promise<AdapterResult>
}
export interface ResolvedRequest {
  // engine-built: defaults merged, prompts rendered
  provider: string
  model: string
  system?: string
  messages: Message[]
  outputJsonSchema?: JsonValue // standard JSON Schema; adapter asserts its profile, then sends it verbatim (responseJsonSchema / text.format)
  config: GenConfig // serviceTier optional; when omitted, adapters preserve provider-default behavior
  signal?: AbortSignal
}
export interface AdapterCtx {
  auth: AuthMaterial
  signal?: AbortSignal
  logger: Logger
}
export interface AdapterResult {
  rawStructured?: unknown // the adapter's JSON.parse of the structured response; the engine passes it to LlmResult.output (unknown); never validated
  servedServiceTier?: string // service tier actually served by the provider
  message: Message // ordered assistant output; required, the engine never rebuilds it from text and toolCalls
  text?: string
  reasoningText?: string // thought summary if includeThoughts requested
  usage: Usage
  model: string
  modelVersion?: string
  finishReason?: FinishReason
  responseId?: string
  warnings: Warning[]
  providerMetadata?: JsonValue
}

export interface UsageSink {
  // true: this sink stores ctx.payload; ClientConfig.payloads builds payloads only for such a sink (ADR-038)
  readonly acceptsPayloads?: boolean
  // ctx is passed only when ClientConfig.payloads is on and a payload was built for the attempt (ADR-038)
  record(
    r: LlmCallRecord,
    ctx?: { payload?: LlmCallPayload; logger?: Logger },
  ): Promise<void>
} // host writes to its own DB
// Opt-in, off by default: ClientConfig.payloads = { redact?, maxChars?, include? } (ADR-038). One payload per
// attempt that entered the adapter (one the adapter rejected before the network included): { request: { system?, messages: { role, parts }[], tools?: { name,
// schemaSha256 }[] }, response: { text?, errorMessage? } }. Media parts carry a SHA-256 and a size, never bytes
// (over 20 MiB or invalid base64: a skipped marker); a file-uri keeps scheme, host and path only. The request is
// snapshotted at dispatch; the payload is built after the outcome, inside the sinkTimeoutMs wait. Order is fixed
// per string: strip U+0000, cut to maxChars + 256, core redactSecrets (linear time) and secret-named JSON keys,
// then the host's synchronous redact, then the caps (maxChars per string, default 200,000, minimum 1,000, and
// 4 x maxChars for the serialized payload). Per-call opt-out: storePayload: false on generate and runStructured.
// These options govern the payload table only: llm_calls always carries reasoning text, tool-call arguments
// (both redacted), the error message, citations and metadata (docs/ledger.md, ADR-038).
export interface PricingSource {
  version: string
  price(model: string, usage: Usage, tier?: string): Cost
  hasModel(model: string): boolean
  listModels(): readonly string[]
}
export type AuthMaterial = ApiKeyAuth | CliSessionAuth // { apiKey, keyId? } | { cliSession: true } (ADR-026)
export interface Clock {
  now(): number
}
export interface Scheduler {
  // every wait the engine owns; default is the platform's timers (ADR-041)
  setTimeout(callback: () => void, ms: number): unknown
  clearTimeout(handle: unknown): void
}
export type Release = (usage?: Usage) => void // called once per acquire; the attempt's usage when it has one
export interface RateLimiter {
  acquire(
    key: string,
    signal?: AbortSignal,
    hint?: RateLimitHint, // { estimatedInputTokens?, nowMs? }: the estimate, and the engine clock's reading
  ): Promise<Release>
}
export interface IdGenerator {
  callId(): string
  attemptId(): string
}
export interface Logger {
  info(o: object, m: string): void
  warn(o: object, m: string): void
  error(o: object, m: string): void
}
export interface Telemetry {
  // optional; host wires Sentry/PostHog/OTel
  onStart?(e: object): unknown
  onAttempt?(e: AttemptEvent, span?: unknown): void // once per provider attempt: usage, cost, error kind (ADR-039)
  onSuccess?(e: object, span?: unknown): void
  onError?(e: object, span?: unknown): void // carries usage, cost and callCost of the failing attempts when known; onSuccess carries callCost too
}
```

Seams deferred (designed, NOT in v1): `Redactor`, `BlobStore`, `ConfigSource`, `FileStore`,
streaming `stream()`. They can be added without changing the above.

---

## Engine pipeline (`engine.ts`) — written once

```
runStructured(callSite, vars?, opts?)  /  generate(request)
  1. resolve config   (lib defaults → call-site defaults → per-call opts; deep-merge; omitted serviceTier stays omitted)
  2. render prompts   (non-recursive interpolation; var values are NOT re-interpolated — anti-injection).
                      runStructured options: externalId, attachments (appended to the user message), history
                      (prepended), transientProviderState; an empty or whitespace-only rendered user message with no
                      attachments, a malformed part or message, or a tool part in attachments/history is 'bad_request'
  3. ids              callId; every attempt mints its own attemptId (ADR-031)
  4. telemetry.onStart + log 'llm.call.start'
  5. resolve adapter  (direct req.provider → adapter map; no derivation; unknown → LlmError 'bad_request')
  6. require per-call auth material ({ apiKey })
  7. rateLimiter.acquire("${provider}:${model}")  [once per attempt; queueDelayMs measured separately]
  8. adapter.run(resolved, ctx)   with timeout + AbortSignal
  9. normalize usage  (GROSS convention enforced; details map + raw populated by adapter)
 10. surface structured output  (adapter's rawStructured → output + outputParsed; caller validates)
 11. pricing.price()  → Cost (micro-USD, frozen)   [fail-open → cost absent on pricing error]
 12. build LlmCallRecord  + sink.record()           [fail-open: swallow+log sink errors; bounded by sinkTimeoutMs]
     (ClientConfig.payloads on: snapshot the request at dispatch; inside this bounded write build the redacted,
      capped payload of an attempt that entered the adapter and pass it as sink.record(r, { payload }); a payload
      that cannot be built is dropped with llm.call.payload.dropped)
     telemetry.onAttempt (per attempt, success or failure, fail-open)
 13. telemetry.onSuccess + log 'llm.call.success'
 14. return LlmResult
  (any throw → classify → telemetry.onError + log 'llm.call.error' + record status + rethrow LlmError)
  LlmResult.callCost = { microUsd, attempts, unpricedAttempts }: the priced amount of every attempt summed (retries and billed failures included); unpricedAttempts > 0 makes microUsd a lower bound (ADR-039 Amendment A)
```

Canonical log events (identical across hosts): `llm.call.start` / `.success` / `.error`.

Invariants of the middleware chain (ADR-037) and model resolution (ADR-033):

- Model ids resolve exactly: a descriptor's canonical `model` or one of its declared `aliases`.
  There is no prefix matching.
- `ModelRegistry` is `{ resolve(provider, model), findByModel(model), listDescriptors() }`, all required.
  `findByModel` returns every descriptor naming the string as canonical id or alias, across providers.
  `ModelDescriptor.configKeys` is the sorted top-level keys of `configSchema` across union branches
  (ADR-033, Amendment B).
- `ModelDescriptor.shutdownDate?: 'YYYY-MM-DD'` is the provider's announced end of service for the model (ADR-043). The first successful call per client and model within 90 days of it, or past it, carries a `{ type: 'shutdown', shutdownDate }` warning (once, not on every call); the call is never refused for it. An invalid date is `bad_request` at `createModelRegistry`.
- Every `ModelDescriptor` states `limits: { contextWindow, maxOutputTokens }` (required; `contextWindow` a
  positive integer, `maxOutputTokens` a positive integer `<= contextWindow` the provider documents, or
  `null` when it documents none, from the provider's documentation). A numeric limit caps the config
  schema's `maxOutputTokens`; `null` applies no cap. `capabilities.inputMimeTypes` lists the media types
  admitted in `inline-media` and `file-uri` parts as lower-case `type/subtype` or `type/*` (absent or
  empty: none; there are no separate `vision` / `audioInput` flags). Adapters reject any other type, and an
  empty one, with `bad_request` before dispatch; the match ignores case and `; parameters`, and the type
  is sent to the provider unchanged (ADR-033, Amendments A and C).
- `spendPreflightMiddleware` is advisory (ADR-036 amendment): at or above the host's ledger total it
  throws `rate_limited`, `retryable: false`, `reason: 'spend_ceiling'`; it sets no `role`. A ledger read
  that fails is `server`, `retryable: false`, with the error as `cause`.
- A call's `{ provider, requestedModel, descriptor }` is fixed at call start. A middleware whose
  `next` receives a request with a different `provider` or `model` is refused with `bad_request`
  (and a zero-usage refusal row: `attemptNumber: 0` when no attempt had run, otherwise the refused
  attempt's number); `runAttempt` never reads them from the request. The identity is captured
  synchronously at the top of `generate()` / `runStructured()`, before any `await`.
  Hosts route and fall back by making a new call.
- A quota middleware (`role: 'quota'`) must be inside a retry middleware (`role: 'retry'`);
  `createClient` rejects the other order.

### Config resolution & call sites (`callsite.ts`)

```ts no-check
defineCallSite({ id, provider, model, schema, system, userTemplate, config }) // (provider, model) — one-line swap
// resolution: libDefaults → callSite.config → opts.config  (deep-merge; per-call wins)
// v1 keeps this runtime-validated (no compile-time ConfigFor<M> — that machinery was cut).
```

---

## Cost model (`cost.ts`) — Gemini, correct by construction

```
billableInput  = inputTokens - (cachedInputTokens ?? 0)      // GROSS→net
output+thinking = outputTokens                                // thinking already inside outputTokens
microUsd = round( billableInput   * inputRate(model, inputTokens)     // inputRate honors >200k tier
                + (cachedInputTokens ?? 0) * cachedRate(model)
                + outputTokens     * outputRate(model) )
details = { input, cached, output, tools }   // thinking billed at output rate (folded into output); tools = server-tool fees, 0 for plain token pricing
```

- Pricing table is a frozen snapshot with a `pricingVersion` string (e.g. `gemini-2026-06-27`).
- Long-context tier: Gemini Pro charges a premium above 200k input tokens — `inputRate` selects by
  total `inputTokens`. (Flash-lite is flat; encode per-model.)
- Unknown model → `cost = { microUsd: null, … }`; tokens + raw still recorded for later backfill.
- Input is priced **per modality where the provider prices modalities apart**. Gemini 2.5 Flash-Lite
  and 3.1 Flash-Lite bill audio input above text, image and video (and cached audio apart from
  cached text); the adapter records `promptTokensDetails` / `cacheTokensDetails` as
  `details.input_<modality>` / `cached_<modality>` and the pricing source bills the audio tokens at the audio
  rates and the rest at the text rate. Every other model has one input rate for all modalities. An audio
  request whose response reports no audio tokens (absent or zero) is `estimated`, as are cached tokens
  whose audio share nothing in the response rules out (a prompt split that shows audio beside no cached
  split, a partial cache listing, no split at all) and counts that contradict each other (clamped); a cached
  AUDIO count is priced at the cached audio rate even without a prompt split, and a cache split that lists
  no audio and covers every cached token proves cached audio is zero and the call stays exact. Source: Google's pricing page, read
  2026-10-03 (ADR-039).
- Priced tiers are `standard` and `flex`; there is no Batch API path, so no batch rates are carried.
- Snapshot `gemini-2026-11-20` (ADR-048): Gemini 4 Carbon and Argon are priced at the rates billed from
  2026-12-01 and their cost is `estimated` until that date's re-snapshot (the reason is an adapter warning
  on every attempt that reports usage); there is no date logic. A grounded Gemini 4 call is `estimated`
  even with zero queries (grounding's internal instructions are billed as tokens in a share the usage does
  not isolate).
- `Cost.providerReported?: { microUsd }` is the total a provider itself reports billing (xAI
  `cost_in_usd_ticks`, 1 tick = 1e-10 USD, rounded like a lane). `microUsd` stays the snapshot price; the
  engine warns when the two totals differ by more than 1 µUSD per lane that can carry rounding (a non-zero amount or tokens for it; ADR-039 Amendment A).

---

## Persisted record (`record.ts`) + reference schema (`@gullabs/drizzle`)

```ts no-check
export interface LlmCallRecord {
  recordSchemaVersion: 2 // 2 added the three cost fields (ADR-039)
  callId: string
  attemptId: string // always minted by the engine, one per attempt (ADR-031)
  attemptNumber: number // 1-based ordinal within the logical call (1 = first attempt, 2 = first retry, …); 0 only on a refusal row written before any attempt ran
  callSiteId?: string
  externalId?: string // caller-owned correlation id; give every host retry of one operation the same value
  provider: string
  model: string
  modelVersion?: string
  responseId?: string
  serviceTier?: string
  servedServiceTier?: string // service tier actually served by the provider
  // status is a coarse outcome category: 'timeout' | 'aborted' | 'content_filter' map
  // 1:1 from LlmErrorKind, but 'invalid_auth' | 'rate_limited' | 'server' | 'bad_request'
  // | 'unknown' all collapse to 'api_error' here — the exact failure kind is preserved
  // separately in `errorKind` below, so postmortems don't lose it:
  status: 'ok' | 'api_error' | 'timeout' | 'aborted' | 'content_filter'
  finishReason?: FinishReason
  outputParsed?: boolean // whether JSON.parse succeeded for a structured-output request
  latencyMs: number
  queueDelayMs?: number
  // usage (typed hot fields)
  inputTokens?: number
  outputTokens?: number
  cachedInputTokens?: number
  thinkingTokens?: number
  totalTokens?: number
  // cost (frozen)
  costMicroUsd?: number | null
  pricingVersion?: string
  costConfidence?: 'exact' | 'estimated' // present whenever a Cost was computed (ADR-039)
  costDetails?: { input: number; cached: number; output: number; tools: number } // only when priced
  costUnpricedReason?: string // costMicroUsd null (an unpriced model, tier or counter), or costMicroUsd absent: `no_usage_reported`, a dispatched attempt that failed without usage
  // forward-compat lanes (jsonb)
  tokenDetails: JsonValue
  rawUsage: JsonValue
  providerMetadata?: JsonValue
  warnings?: JsonValue
  generationConfig: JsonValue // what we actually sent (transport keys stripped)
  // thinking capture (goal 3): summary text when includeThoughts was requested
  reasoningText?: string // capped at 16 KiB UTF-8 with a …[truncated] marker; absent when not requested/returned
  // postmortem
  errorKind?: LlmErrorKind
  errorReason?: LlmErrorReason // LlmError.reason; absent on success and when the error has none
  errorMessage?: string // redacted, then capped at 16 KiB like reasoningText; diagnostics on failure
  metadata: JsonValue // host anchors
  createdAt: string // Clock-stamped
}
```

`@gullabs/drizzle` ships the matching `pgTable('llm_calls', …)` (typed columns + jsonb lanes),
`drizzleUsageSink({ db, transaction? })`, and the SQL for it: `sql/install.sql` (fresh install) and
`sql/upgrades/*.sql`. A record without a payload is one INSERT on `db`; when the engine hands the sink a payload,
the write is one transaction that inserts the matching `llm_call_payloads` row (keyed by `attempt_id`, FK to
`llm_calls` ON DELETE CASCADE) in a nested transaction: a payload failure is logged as
`llm.call.payload.failed` and the ledger row commits (on every Drizzle Postgres driver), a ledger failure aborts
both and rejects with the database's message and SQLSTATE, never the SQL or its parameters (ADR-038, ADR-045). A
transaction handle is a valid `db`: writes then run one at a time, each in a nested transaction, and the host owns
the commit. A `db` without `transaction()` is `bad_request` at construction. `purgeLlmCallPayloads(db, { olderThan, batchSize? })` (batched)
and `deleteLlmCallPayloads(db, { callIds })` are the host's retention tools; there is no delete by `externalId`. `status` and `error_kind` carry CHECK constraints over the closed core unions;
`error_reason` is plain text with no CHECK constraint (ADR-036). The table has indexes on `call_id`,
`external_id`, `created_at` and `(call_site_id, created_at)`, and partial indexes on `error_reason` and
`auth_key_id`; `cost_micro_usd` is BIGINT. `assertLlmCallsSchema(db)` also rejects a NOT NULL column the sink
cannot satisfy. Insert is `onConflictDoNothing` on `attemptId`, which only absorbs an
at-least-once sink re-delivering the same record; every attempt has its own minted `attemptId`.
Core imports no ORM; a host with a different store implements `UsageSink` directly.

---

## Google adapter (`@gullabs/google`)

- `geminiAdapter(): ProviderAdapter` over `@google/genai` (peerDep `^3.12.0`), API-key auth only (`{ apiKey }`
  passed per call; no Vertex support in v1 — see DESIGN.md). The SDK client is built with `vertexai: false`,
  `apiVersion: 'v1beta'` and the pinned Developer API base URL, so no environment variable moves a call
  (ADR-048).
- No hidden continuation, and request logging switched off: every `generateContent` sends
  `automaticContinuation: false`, so the SDK never re-sends a request on its own, and `store: false`, Google's
  request-level logging override (it overrides the project's logging setting for that request; it is not a
  statement about any other retention at Google). An attempt is one dispatch, except that a flex call with
  `flexFallback` makes a second, standard dispatch after a flex capacity error; both carry the two fields. A `CONTINUATION`
  finish is `length` with that response's usage and a warning; calls beside it are dropped; the
  continuation token is never replayed. Every SDK `FinishReason` member is mapped explicitly (policy blocks
  → `content_filter`, `MAX_TOKENS`/`CONTINUATION` → `length`, the rest → `other`).
- Final turn, before dispatch: a last non-empty assistant turn is `bad_request` on 3.5 Flash-Lite, 3.6 Flash,
  3.8 Flash and Gemini 4; on 3.8 Flash so is a final user turn without non-empty text (a turn of tool
  results is exempt).
- Maps: `serviceTier:'flex'` → Gemini Flex only when the model descriptor supports it; `reasoning`
  → `thinkingConfig` (budget for 2.5, level for 3.x and 4; Gemini 4 sends its documented default level when
  no effort is set, and `xhigh` → `XHIGH` on Neon and Hydrogen); throws `LlmError('bad_request')` when the mapping cannot be applied;
  `output.jsonSchema` → `responseJsonSchema` (`responseMimeType:'application/json'`) only when native
  structured output is enabled, and a tool's `inputJsonSchema` → `parametersJsonSchema`, both
  verbatim and in the host's key order, never the OpenAPI `responseSchema` / `parameters`
  (ADR-034). A keyword Google does not enforce (`const`, `oneOf`, `allOf`, `exclusiveMinimum`,
  `multipleOf`, `uniqueItems`, …), a malformed schema, (on Gemma models) `format`, `minLength`
  and `maxLength`, and (on Gemini 4, whose profile is documentation-only) `pattern`, `minLength`,
  `maxLength`, `items: false` and any `format` but `date-time`, `date`, `time` are `bad_request` with the
  path before dispatch; `providerOptions.google.*` is a strict per-model allowlist mapped
  field-by-field onto the SDK call, not forwarded verbatim.
- Routes Gemini 2.5 (`gemini-2.5-flash-lite`), Gemini 3.x (`gemini-3.1-pro-preview`,
  `gemini-3.1-flash-lite`, `gemini-3.5-flash-lite`, `gemini-3.6-flash`, `gemini-3.8-flash`), Gemini 4
  (`gemini-4-carbon`, `gemini-4-argon`, `gemini-4-neon`, `gemini-4-hydrogen`; documented, not
  live-verified), and two API-verified Gemma 4 models (`gemma-4-31b-it`, `gemma-4-26b-a4b-it`).
  `gemini-3-flash-preview`, `gemini-3.5-flash` and the ids removed on 2026-11-20 (ADR-048) do not resolve.
  Gemini 4 has no explicit caching (`cachedContent` and `GoogleCacheStore.create` are rejected), no schema
  with Search, no Search with flex, output caps of 32,768 (Carbon, Argon) and 65,536 (Neon, Hydrogen), and
  a 20-minute default deadline on untiered and standard calls without `timeoutMs` (flex keeps 25). Both Gemma 4 descriptors support multimodal parts, native structured
  output, grounding, and thinking (thinkingLevel). They do not support Gemini Flex or pricing.
- Usage: read `usageMetadata` → `promptTokenCount`→inputTokens, `candidatesTokenCount`→outputTokens,
  `cachedContentTokenCount`→cachedInputTokens, `thoughtsTokenCount`→thinkingTokens; copy whole object
  to `usage.raw`; populate `details`. Enforce GROSS convention. A 200 with no `usageMetadata` is
  `details.usage_missing = 1` and an unpriced, `estimated` cost with a warning (ADR-044). A function call
  beside a finish other than `STOP` is not returned: `toolCalls` omits it, a warning names it, and
  `finishReason` is `length` / `content_filter` / `other` (ADR-044). `toolUsePromptTokenCount` is recorded
  as `details.tool_use_prompt` and not priced. Per-modality prompt counts are recorded as
  `details.input_<modality>` and `details.cached_<modality>`; audio is priced apart on the models that
  price it apart (ADR-039). `GoogleCacheHandle.totalTokenCount` is the create call's
  `usageMetadata.totalTokenCount`, for pricing cache storage.
- Grounding (ADR-013, ADR-035, ADR-044): `providerOptions.google.tools: [{ googleSearch: {} }]` (or a
  `cachedContent` handle whose `toolKinds` lists `googleSearch`) sets `details.web_search_requested`; so does
  grounding metadata the request did not declare (evidence: the fee is priced from the observed queries,
  `estimated`); `details.web_search_calls` is the number of `webSearchQueries` occurrences. The pricing source adds the fee to `Cost.details.tools` (Gemini 3 and 4: per query; Gemini 2.5:
  per grounded prompt) and a call that ran Search is `estimated`. `requireGrounding: true` throws a
  `server` error with reason `grounding_missing` (usage attached) unless metadata with at least one
  non-empty query is present; it is `retryable: true` only without an output schema, and is judged only on
  a `STOP` candidate (a filtered one throws `content_filter`). `allowSchemaWithSearch: true` admits
  `googleSearch` with `output.jsonSchema` on a model whose descriptor has `structuredOutputWithTools:
false` (measured; the Gemini 3.x models), and turns `requireGrounding` on unless set to `false`.
  `Citation.cited` / `textRange` come from `groundingSupports` (UTF-8 byte offsets converted to UTF-16,
  `partIndex` excluding thought parts, every range checked against `segment.text` and dropped with a
  warning on mismatch); `providerMetadata.google.searchEntryPoint` carries Google's required Search
  Suggestions widget, stored once (the raw `groundingMetadata` omits it) and to be rendered as untrusted
  HTML in a sandboxed iframe.
- Errors: classify 401→invalid_auth; 403→invalid_auth unless a provider overlay reclassifies;
  429→rate_limited(+retryAfter), 5xx→server, timeout→timeout, 400→bad_request;
  safety (HTTP or 200-path)→content_filter. Overlays read the structured body only (ADR-036):
  Google `RetryInfo` → `retryAfterMs`, per-day quota → `daily_quota` (not retryable), `API_KEY_*`
  → `invalid_auth`, stale `cachedContent` → `bad_request` / `cache_not_found`, an output filter stop
  with no text and no tool call → `content_filter`; xAI credits exhausted → `credits_exhausted`
  (not retryable, the message omits the team id), a failed 200 by its `error.code` (`server_error` →
  retryable `server`, `rate_limit_exceeded` → retryable `rate_limited`, policy codes →
  `content_filter`, `invalid_*` → `bad_request`, anything else → `unknown`, none of those retried) and
  a cancelled 200 → `unknown`, not retryable.
- **Never executes tools, never loops, never persists.** Pure request⇄response mapping.

---

## xAI adapter (`@gullabs/xai`)

- `xaiAdapter(): ProviderAdapter` over the `openai` SDK's Responses API pointed at
  `https://api.x.ai/v1` (peerDep `openai@^7`), API-key auth only. Ships `grok-4.5`,
  `grok-4.6`, and `grok-4.7` (level reasoning; all three admit `serviceTier: 'priority'`,
  while 4.6 and 4.7 also admit `xhigh`; native structured output via `text.format`, vision, automatic
  caching + `providerOptions.xai.promptCacheKey`, pricing incl. the ≥200k
  long-context tier). Same contract as the Google adapter: strict per-model schema,
  reject-don't-map, GROSS usage, never persists/loops. Full details in
  `packages/xai/README.md`.
- **Streaming, timeouts and transport (ADR-040, ADR-032).** `run()` always streams: the real client sends
  `stream: true`, reads the SSE events to the terminal one and returns one response object; public
  `stream()` stays on the ROADMAP. The final object's `output` is reconciled with the items rebuilt from
  the events (final object wins where both carry a field, the stream fills what it lacks, each correction
  is a warning; reconciliation is enrichment, never a gate: once the final event has a response object the
  call is answered). A stream that fails BEFORE any output event (a dropped connection, an empty body) is a
  retryable `server` error with no usage (an unpriced attempt); one that fails AFTER output began (a cut, an
  early end, a malformed body, an `error` event) is never retried (`retryable: false`) and carries a
  usage ESTIMATE (the whole wire input over 4, replayed state included, plus received output over 4;
  `usage.details.usage_estimated`, priced `'estimated'`; it also rides on an engine deadline or caller abort
  after output began, ADR-040 Amendment B); an `error` event and a `response.failed` set `mayHaveBilled`, so
  even `rate_limited` / `bad_request` is an unpriced attempt, not known-free, and a `response.failed` after
  output is never retried; `error` events and `response.failed` classify through the `error.code` table
  (`rate_limit_exceeded` mid-stream is not retried). `transport.fetch` must return the request's `text/event-stream` response (a buffered JSON
  body is a non-retryable `bad_request`). Each call has a whole-call deadline of
  `timeoutMs + 5 000`, or one hour when `timeoutMs` is unset: the SDK `timeout` for the header wait and
  the client's own timer for the rest of the stream (the SDK `timeout` alone does not bound a stream).
  `transport.idleTimeoutMs` (off by default) ends a stream that sends no bytes, heartbeats included, for that
  long. An idle timeout, an undici header or body timer, the SDK's own deadline and the adapter's deadline when
  `timeoutMs` is unset (one hour) are `kind: 'timeout'`, `retryable: false`, `reason: 'transport_timeout'`. When
  the caller sets `timeoutMs` the engine's own timer fires first (the adapter's deadline is `timeoutMs + 5 000`)
  and ends the call as `kind: 'timeout'`, `retryable: true`, no `reason`; `retryMiddleware` still does not retry
  it, because the call's budget is spent. Streaming keeps Node's 300 s body timer from firing on long reasoning
  calls (live: 17 to 28 minute runs, maximum 15 s between events); a tool-using call that itself runs past
  300 s with no streamed event is untested and needs `xaiAdapter({ transport })` with an undici `fetch` and
  `Agent({ headersTimeout, bodyTimeout })`. Search budgets are observed after the call, never enforced in
  flight.
- `providerOptions.xai` is an allowlist; unknown keys are `bad_request`:

  | key                 | wire                  | rule                                                                                                                                                                     |
  | ------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
  | `promptCacheKey`    | `prompt_cache_key`    | non-empty string                                                                                                                                                         |
  | `tools`             | `tools`               | `web_search` / `x_search`, at most one of each; needs `capabilities.grounding`                                                                                           |
  | `parallelToolCalls` | `parallel_tool_calls` | boolean                                                                                                                                                                  |
  | `toolChoice`        | `tool_choice`         | `'auto' \| 'required' \| 'none'` for the search tools only; needs non-empty `tools`; rejected with function tools, file attachments or the request-level `toolChoice`    |
  | `maxTurns`          | `max_turns`           | integer ≥ 1; needs non-empty `tools`; caps agentic turns, not searches; enforcement is open (ADR-030)                                                                    |
  | `searchBudget`      | none (observed only)  | `{ maxWebSearchCalls?, maxXItems? }`, integers ≥ 1, at least one; needs the matching tool; over budget → warning + `details.search_budget_exceeded = 1`, result returned |

- xAI structured output and tool parameters take standard JSON Schema (ADR-034). A nullable
  field lists `'null'` in `type` (`type: ['string', 'null']`). The OpenAPI `nullable` keyword,
  uppercase type names (`STRING`, `OBJECT`) and any keyword xAI does not enforce (`oneOf`,
  `allOf`, `multipleOf`, `uniqueItems`, recursive `$ref`, an unlisted `format`, a limit above
  xAI's, a malformed schema, …) are `bad_request` before dispatch, naming the path; the adapter
  never rewrites a schema. (`claude-cli` forwards `output.jsonSchema` to the CLI untouched and
  `codex-cli` runs its own OpenAI-strict preflight; the checks are Google's and xAI's.)
- **Cost facts (ADR-039).** `cost_in_usd_ticks` is converted (1 tick = 1e-10 USD, rounded like a lane) to
  `Cost.providerReported.microUsd`; the snapshot stays the price and the engine warns on a total drift.
  Server-tool counters are classified by an explicit table (`XAI_SERVER_TOOL_COUNTERS`): a non-zero
  counter xAI bills per use with no rate here (`code_interpreter_calls`, `file_search_calls`,
  `document_search_calls`, `image_generation_calls`) or one the table does not know prices the call
  `estimated` and the adapter warns (an unknown counter beside enabled image or video understanding, which xAI
  prices by tokens only, does not claim it understates); token-only tools (`mcp_calls`) do not (ADR-039
  Amendment A, ADR-040 Amendment B). The response's `x-request-id` and `x-ratelimit-remaining-*`
  headers are on `providerMetadata.xai` as `requestId` and `rateLimitRemaining`
  (the real client reads them with the SDK's `.withResponse()`; a fake client reports none).
- **Output mapping (ADR-040 Amendment B).** A `function_call` is a tool call only on a `completed` response
  (an `incomplete` one drops every call, with a warning, and `finishReason` stays `length` / `content_filter` / `other`); a
  completed call with non-JSON arguments is a non-retryable `server` error with usage; a `refusal` content
  part is `content_filter` with no text; reasoning summary parts join with a blank line. `temperature` is 0 to 1 and
  `topP` 0 to 0.95 (xAI samples higher values at those caps while echoing the value sent, so the schema rejects them),
  an `incomplete` response's `incomplete_details.reason` maps `max_output_tokens` to `length`, `content_filter` to
  `content_filter`, and `max_prompt_tokens`, `max_time_limit` or any other value to `other` with a warning naming it,
  and a structured-output schema `title` must match `^[a-zA-Z0-9_-]{1,64}$` (else `bad_request`).
- Search tools plus `output.jsonSchema` is admitted on all three models
  (`structuredOutputWithTools`). A response reporting `num_server_side_tools_used: 0` and no
  `server_side_tool_usage_details` prices exactly with no tool fee. See ADR-030.

---

## OpenAI adapter (`@gullabs/openai`)

Documented, not live-verified (ADR-047; every page read 2026-11-20). Full details in `packages/openai/README.md`.

- `openaiAdapter(): ProviderAdapter` over the `openai` SDK's Responses API (peerDep `openai@^7.60.0`),
  per-call API key only. Ships `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna` (context
  1,050,000, `maxOutputTokens` up to 128,000). One strict schema per model: `maxOutputTokens`,
  `reasoning.effort` (6.2: `low | medium`; Terra and Luna: `none | low | medium | high | xhigh | max`),
  `serviceTier` (6.2: `fast`; Terra and Luna: `flex | fast`), `timeoutMs`. No sampling keys, no
  `providerOptions`, no `countTokens`.
- **Transport.** No SDK client is constructed (its constructor reads `OPENAI_*` variables, one of them with no
  opt-out). The adapter `POST`s `https://api.openai.com/v1/responses` itself with exactly `authorization`,
  `content-type` and `accept` headers through the injected or global `fetch` with `redirect: 'manual'` (any 3xx
  is a non-retryable error, never followed; a 200 that is not `text/event-stream` is refused), and uses only the SDK's
  environment-free `openai/error` (`APIError.generate`, the connection errors, built as the SDK's request path
  builds them) and `openai/streaming` (`Stream.fromSSEResponse`). One request per attempt; no environment
  variable changes the destination or the headers.
- **Request.** `store: false`; `system` is a leading `developer` input message; text and image input
  (PNG, JPEG, WebP, GIF as base64 or a fully qualified `http(s)` URL, `detail: 'auto'`, at most 1,500
  images and 512 MB inline per request; the URL is checked on the string sent and the data as padded standard
  base64); any other part kind, and a message that maps to no input item, is `bad_request`. `reasoning.context` and
  `parallel_tool_calls` are never sent. Structured output is `text.format` with `strict: true`; tools are
  strict function tools; the two cannot be combined (`structuredOutputWithTools: false`). Both schemas pass
  core's `assertJsonSchemaProfile(OPENAI_JSON_SCHEMA_PROFILE)` (`const` admitted) and the strict-mode structure
  (a root of exactly `type: "object"`, no root `anyOf`, every object typed, closed and with `required` equal to
  its properties, 5,000 properties, 10 levels, 1,000 enum values, 120,000 characters of names, enum and const
  values, and per enum 15,000 characters of values when it has more than 250).
- **Continuation `'state'` (ADR-029).** State is `{ openai: { model, input } }`: the request input plus every
  output item in order. It is accepted only with new messages, only for the same provider and model, only
  when its items pass the split check (the adapter's own request items exact, unknown keys rejected;
  provider `message`, `reasoning` and `function_call` items type-gated and replayed as returned, unknown keys
  tolerated, values only deferred features produce rejected), and a tool result must answer an unanswered call
  in it.
- **Streaming (ADR-036, ADR-040 rules).** `run()` decodes the event stream; a terminal event is required (an
  early clean end is `server`). One deadline (`timeoutMs + 5 000`, or one hour) covers the whole call from its
  start (`timeout`, `transport_timeout`, not retryable); caller aborts are re-thrown. A terminal item missing a
  key its `response.output_item.done` event carried, or carrying `null` for it (a reasoning item's
  `encrypted_content`), gets the completed item's value. An `error` event is an error whether it is a named
  frame or a data-only frame of `type: "error"`; terminal types are matched as own keys only. Output has begun once an event other than the lifecycle events and `error` arrives, or when
  the terminal snapshot itself lists output. Before
  that a transient failure is retryable with no usage; after it nothing is retried, the error is
  `mayHaveBilled` and carries a usage estimate. `response.failed` classifies through the `error.code` table
  and keeps the terminal usage and echoed tier; an `error` event uses the same table but only `server_error`
  before output retries (`rate_limit_exceeded` mid-stream never does).
- **Errors.** 401/403 `invalid_auth`, 400/404/422 `bad_request`, 429 retryable `rate_limited` with
  `Retry-After`, 5xx retryable `server`; a 429 billing, spend or usage-limit code is not retryable,
  `reason: 'credits_exhausted'`.
- **Cost (`openai-2026-11-20`).** Priced from the echoed `service_tier` (`default` standard, `flex` 50%,
  `fast` / `priority` 2×); a missing echo sets `usage.details.service_tier_missing = 1` and is unpriced, an
  unknown echo is an unpriced tier. Long context above 272,000 gross input tokens (2× input and cache, 1.5×
  output). Cache writes 1.25× (30 minutes) or 2.5× (12 hours) of input inside the `input` lane
  (`usage.details.cache_write`, `cache_write_30m`, `cache_write_12h`); a call with writes, or whose band the
  cached reads decide, is `estimated`; raw counters that do not reconcile
  (`usage.details.usage_irreconcilable`, checked before core normalises them) or usage that lacks its cache
  lanes (`usage.details.usage_incomplete`) is unpriced.

---

## Testing strategy (`@gullabs/testing` + per-package suites) — NO real provider calls

- **Fakes:** `FakeClock` (a `Clock` and a `Scheduler`: timeouts, deadlines and back-off advance with it),
  `FakeIds`, `RecordingSink` (captures records; `dedupeOn: 'attemptId'` mirrors the ledger),
  `RecordingTelemetry`, `RecordingLogger`, `fakeLlmResult`, `FakeClient`, error factories built from the real
  SDK error classes (`FakeAdapter` and `FakeClient` run them through the real provider classifier, so they
  throw what the real adapter throws, ADR-041 Amendment A), `FakeGoogleFileStore`, `FakeGoogleCacheStore`,
  `FakeCliRunner`, `makeFakeGemini` (a stub
  `@google/genai` client returning scripted responses incl. usageMetadata with thoughtsTokenCount),
  `makeFakeXai` (a structural `XaiClientLike` stub replaying Responses API payloads).
- **Unit:** cost math (GROSS/net, >200k tier, cached discount, unknown-model→null); error
  classification; config resolution/merge; usage normalization; record building; rawStructured→output/outputParsed.
- **The highest-risk test (codex-mandated, no network):** drive the engine with a fake adapter
  result of `inputTokens=250_000, cachedInputTokens=100_000, outputTokens=5_000, thinkingTokens=2_000`
  and assert in ONE test: gross/subset invariant preserved; `>200k` tier chosen on gross input;
  only 150_000 input billed at input rate; 100_000 at cached rate; 5_000 output billed once;
  thinkingTokens persisted but adds ZERO cost; `sum(cost.details)===cost.microUsd`; and the persisted
  record's cost === returned `LlmResult.cost` exactly.
- **Adapter contract tests:** drive `geminiAdapter` against `makeFakeGemini` scripted scenarios
  (flex tier set, thinking captured, structured output, each error kind, warnings emitted) and
  `xaiAdapter` against `makeFakeXai` replaying sanitized live-captured Responses API fixtures.
- **Engine integration (fakes):** end-to-end `generate()` → one record in `RecordingSink` with correct
  usage+cost+postmortem; success and every failure path.
- **Surface stress (no network):** property/fuzz the public surface — malformed usageMetadata, missing
  fields, huge token counts, cached>input (must clamp/warn not crash), timeouts/abort, schema mismatch,
  providerOptions passthrough, fail-open sink errors. Assert invariants hold and nothing throws except
  typed `LlmError`.
- Gate: typecheck + lint + vitest must pass; coverage on core ≥ the agreed bar.

---

## Build milestones (deliverables) — order validated by codex sign-off (testing pulled forward)

M0 scaffold · **M1** core types+errors+record · **M2** testing fakes (FakeClock/Ids/RecordingSink/
fakeGemini) · **M3** cost+pricing · **M4** engine+callsite · **M5** google adapter · **M6** drizzle
sink + surface-stress/fuzz · **M7** docs+example. Each code milestone: code + tests +
`/codex:adversarial-review` sign-off before the next.

### Codex sign-off (gpt-5.4, 2026-06-27) — addressed

Blocking issues fixed in this spec: (1) thinking _capture_ now explicit — usage always + thought
text when `includeThoughts` (`reasoningText` on result/adapter/record); (2) `Cost.details` is
`{input,cached,output}` and MUST sum to `microUsd` (thinking billed inside output, no separate lane);
(3) record `status` aligned to failure modes (+`content_filter`,`aborted`); (4) `responseId` persisted.
Pricing math verified against Google's live Gemini pricing page. Highest-risk bug to test:
double-counting cached/thinking tokens (see the explicit 250k/100k/5k/2k assertion in §Testing).
