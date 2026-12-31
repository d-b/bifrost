- feat: openai-compatible - preserve prompt_progress prefill frames end to end: the return_progress opt-in flows to the upstream, PromptProgress survives parse and re-marshal verbatim, the frames pass through the chat-stream rebuild with regular emission bookkeeping (unique chunk indexes and per-frame timing), and they commit a held startup stream where they arrive instead of being withheld as Azure-style preamble metadata. Verified through a deployed gateway: TTFB 8.17s -> 1.08s with frames spread across the engine's 1s cadence.
- [fix]: replayed assistant `reasoning_details` on `/v1/chat/completions` reach the provider as reasoning instead of being dropped. `/v1/chat/completions` and `/openai/*` now pick the first non-empty of `reasoning_content`, `reasoning`, then a `reasoning.text` detail, so when both strings are sent `/v1/chat/completions` uses `reasoning_content`, and `/openai/*` no longer reads text from a detail of any other type (including `text` or none) (#5274) [@d-b](https://github.com/d-b)
- feat: `OpenAIConfig.ExcludeChatGPTPassthroughFromLimits` and the reserved `BifrostContextKeyUsageNotCharged` context key
- feat: agents on Amazon Bedrock AgentCore - `aws_sigv4` upstream auth signs the card fetch and every agent call; the query of a registered card URL is sent on calls too
  <Warning>
  `schemas.MCPAWSSigV4Config` is now `schemas.AWSSigV4Config`, and the signing helpers moved from `core/mcp/utils` to `core/providers/utils/awsauth`. Update the type name and import path.
  </Warning>
- feat: Vertex serves Gemini Decision models natively through `VertexProvider.Decision`
- feat: Azure Claude file storage - `x-bf-file-store` (`BifrostContextKeyFileStore`, `schemas.FileStore`) selects the Foundry Claude file store
- feat: custom tool call input streams incrementally on Responses and Chat streams
  <Warning>
  Clients now receive several `custom_tool_call_input.delta` events or custom tool-call deltas where they received one. The joined input is unchanged. `RewriteChatCustomTools`, `RewriteResponsesCustomTools` and `ResponsesAdditionalToolsNeedHoist` take an `allowsNative func() bool`.
  </Warning>
- feat: Gemini model listings carry the per-model `thinking` flag
- feat: safeguard score and report types for configurable review thresholds
- feat: Typesafe model listing returns the endpoint's native list; the pinned Jev catalog is removed
  <Warning>
  `/v1/models` on the default Typesafe endpoint lists only the upstream aliases, and a failed listing call returns an error. Versioned IDs still work in requests.
  </Warning>
- fix: every Claude host returns one reasoning item per thinking block on the Responses API, with the text in `summary` and the signature in `encrypted_content`
  <Warning>
  Clients that read `reasoning_text` content or expected one merged reasoning item must read `summary`.
  </Warning>
- fix: Bedrock redacted thinking survives replay on Converse, Chat and InvokeModel routes and across hosts
  <Warning>
  `BedrockConverseResponse.ToBifrostResponsesResponse` and `ConvertBedrockMessagesToBifrostMessages` take a model argument. Pass the Bedrock model id, or `""` for the old behaviour.
  </Warning>
- fix: Bedrock GPT models - custom tools sent as functions on Converse, `allowed_tools` filtered to surviving tools, structured output pinned with reasoning, custom tool input restored on truncation
- fix: Gemini requests in snake case on `/genai` keep tool schemas, schema constraints and `topK`
- fix: Vertex Claude keeps `tools[].strict` on keys with `use_native_structured_output`
  <Warning>
  `anthropic.StripUnsupportedFieldsFromRawBody` takes a `nativeStructuredOutput bool` argument.
  </Warning>
- fix: requests with a direct key or OAuth token are no longer checked against configured keys under a wildcard virtual key
- chore: moved to Go 1.27.5 and upgraded x/net, go-jose, pion and the mcp-go fork
  <Warning>
  Native `.so` plugins must be rebuilt with Go 1.27.5.
  </Warning>
