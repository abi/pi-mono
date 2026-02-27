# Token Usage Tracking Across Providers

This document describes where each token field lives in the raw API response for every provider, and how it maps to the unified `Usage` type (`packages/ai/src/types.ts:147-160`).

---

## Unified `Usage` type

```typescript
interface Usage {
  input: number;        // Non-cached input tokens
  output: number;       // Output tokens (may include thinking/reasoning)
  cacheRead: number;    // Cached input tokens read
  cacheWrite: number;   // Cached input tokens written
  totalTokens: number;  // Total tokens
  cost: { input, output, cacheRead, cacheWrite, total }
}
```

---

## Anthropic (`providers/anthropic.ts`)

Usage arrives in **two** SSE events during streaming:

### 1. `message_start` event (line 247-257)
Response path: `event.message.usage`

| Response field path | Maps to | Notes |
|---|---|---|
| `event.message.usage.input_tokens` | `usage.input` | Available early, even if stream is aborted |
| `event.message.usage.output_tokens` | `usage.output` | |
| `event.message.usage.cache_read_input_tokens` | `usage.cacheRead` | |
| `event.message.usage.cache_creation_input_tokens` | `usage.cacheWrite` | |
| *(not provided)* | `usage.totalTokens` | **Computed**: `input + output + cacheRead + cacheWrite` |

### 2. `message_delta` event (line 366-387)
Response path: `event.usage`

| Response field path | Maps to | Notes |
|---|---|---|
| `event.usage.input_tokens` | `usage.input` | Only updated if non-null (preserves `message_start` value when proxies omit it) |
| `event.usage.output_tokens` | `usage.output` | |
| `event.usage.cache_read_input_tokens` | `usage.cacheRead` | |
| `event.usage.cache_creation_input_tokens` | `usage.cacheWrite` | |
| *(not provided)* | `usage.totalTokens` | **Computed**: `input + output + cacheRead + cacheWrite` |

**Thinking tokens**: Anthropic does not report thinking tokens as a separate count. They are included in `output_tokens`.

---

## OpenAI Completions (`providers/openai-completions.ts`)

Usage arrives in the **streaming chunk** object, typically the final chunk.

Response path: `chunk.usage` (line 145-168)

| Response field path | Maps to | Notes |
|---|---|---|
| `chunk.usage.prompt_tokens` minus `chunk.usage.prompt_tokens_details.cached_tokens` | `usage.input` | OpenAI **includes** cached tokens in `prompt_tokens`, so they are subtracted |
| `chunk.usage.prompt_tokens_details.cached_tokens` | `usage.cacheRead` | |
| `chunk.usage.completion_tokens` plus `chunk.usage.completion_tokens_details.reasoning_tokens` | `usage.output` | Reasoning tokens are explicitly added because some providers (Groq) don't include them in the total |
| *(always 0)* | `usage.cacheWrite` | OpenAI doesn't report cache writes in streaming |
| *(computed)* `input + output + cacheRead` | `usage.totalTokens` | **Computed** rather than using native `total_tokens`, because reasoning tokens are manually added |

**Thinking/reasoning tokens**: Found at `chunk.usage.completion_tokens_details.reasoning_tokens`. Folded into `usage.output`.

---

## OpenAI Responses (`providers/openai-responses-shared.ts`)

Usage arrives in the `response.completed` SSE event, at the very end of the stream.

Response path: `event.response.usage` (line 429-443)

| Response field path | Maps to | Notes |
|---|---|---|
| `response.usage.input_tokens` minus `response.usage.input_tokens_details.cached_tokens` | `usage.input` | Same subtraction pattern as Completions |
| `response.usage.input_tokens_details.cached_tokens` | `usage.cacheRead` | |
| `response.usage.output_tokens` | `usage.output` | |
| *(always 0)* | `usage.cacheWrite` | |
| `response.usage.total_tokens` | `usage.totalTokens` | **Native** value used directly |

---

## Google Gemini (`providers/google.ts`)

Usage arrives on **every streaming chunk** that has `usageMetadata`.

Response path: `chunk.usageMetadata` (line 206-223)

| Response field path | Maps to | Notes |
|---|---|---|
| `chunk.usageMetadata.promptTokenCount` | `usage.input` | |
| `chunk.usageMetadata.candidatesTokenCount` plus `chunk.usageMetadata.thoughtsTokenCount` | `usage.output` | Thinking tokens are reported **separately** and added to candidate tokens |
| `chunk.usageMetadata.cachedContentTokenCount` | `usage.cacheRead` | |
| *(always 0)* | `usage.cacheWrite` | |
| `chunk.usageMetadata.totalTokenCount` | `usage.totalTokens` | **Native** value used directly |

**Thinking tokens**: Uniquely, Google reports these as a distinct field `thoughtsTokenCount`. They are summed into `usage.output`.

---

## Amazon Bedrock (`providers/amazon-bedrock.ts`)

Usage arrives in a **metadata event** (`item.metadata`) at the end of the stream.

Response path: `event.usage` (line 332-345)

| Response field path | Maps to | Notes |
|---|---|---|
| `event.usage.inputTokens` | `usage.input` | |
| `event.usage.outputTokens` | `usage.output` | |
| `event.usage.cacheReadInputTokens` | `usage.cacheRead` | |
| `event.usage.cacheWriteInputTokens` | `usage.cacheWrite` | |
| `event.usage.totalTokens` | `usage.totalTokens` | **Native** if available, otherwise falls back to `input + output` |

---

## Summary: When in the stream does usage arrive?

| Provider | Event/location | Native `totalTokens`? |
|---|---|---|
| Anthropic | `message_start` (early), then updated in `message_delta` (end) | No — computed |
| OpenAI Completions | Final `chunk.usage` | No — computed (due to reasoning token adjustment) |
| OpenAI Responses | `response.completed` event (very end) | Yes |
| Google Gemini | `chunk.usageMetadata` on each chunk | Yes |
| Amazon Bedrock | `item.metadata` event (end) | Yes (with fallback) |
