# Performance review: Allow NES to use language context providers registered for completion

[PR #351849](https://github.com/microsoft/vscode/pull/351849) at `ea3dcffd4bd578b78440e3730862dd893658dcd6`

## Findings

No high-confidence performance findings.

<details>
<summary>Reviewer scenario analysis</summary>

**Relevant issue families:** boundary-fanout, concurrency-burst, missing-coalescing, cache-lifecycle, cleanup-lifecycle, serialization-allocation, repeated-work

### Scenario 1: Normal completions, provider registration/disposal, and NES with no additional provider IDs

- Critical path: Registration stores a provider reference. Normal completions obtain providers through the unchanged getAllProviders(\[Completions\]) path. NES selection additionally reads local configuration/cached treatments and parses the configured string; with its empty default it selects the same providers as before. When language context and recording are both disabled, XtabProvider does not collect context.
- Scaling input: Number of registered providers and configured IDs; selection scans registrations and checks exact IDs. Repeating an ID does not repeat a registration's resolution. Realistic allowlists contain a few language-provider IDs.
- Effective concurrency: Selection and registry mutation are synchronous. Registration disposal still removes the provider, and service disposal clears the registry. The normal completions resolver path is unchanged.
- Cache behavior: Configuration is read from the VS Code configuration snapshot and experimentation's synchronous treatment accessor, not fetched over the network for each selection. Treatment tracking uses fixed setting-name keys. No new provider-result cache or negative-cache state is introduced.
- Mechanism confidence: High: complete production and test diffs, registry API, completions registry caller, configuration implementation, and experimentation accessor were inspected.
- Magnitude uncertainty: Provider counts and setting lengths vary; no evidence establishes meaningful latency from the small string parsing and membership checks.
- Expensive boundaries: none found
- Verdict: No reportable regression. Default eligibility and completion boundary-call counts are unchanged; the extra NES selection work is small and does not cross an expensive boundary.

### Scenario 2: Generate NES with explicitly configured completion-only language providers, including successful resolution, timeout fallback, and cancellation

- Critical path: XtabProvider awaits language-context gathering before prompt construction and the existing model request. Matching providers resolve concurrently. The asynchronous collection is raced against the existing debounce time budget and cancellation; synchronous fallback callbacks and their snippet-ignore checks follow unless cancelled. Context recording alone can start this work without awaiting it on the prompt path.
- Scaling input: One resolve invocation per matching provider registration, including explicitly selected completion-only providers. Providers already registered for NES are not invoked twice merely because their ID is configured. Returned snippet count and each snippet's primary/additional URIs control ignore checks; distinct missing remote URLs control policy requests after grouping.
- Effective concurrency: Provider resolutions use Promise.allSettled without a new limiter. Context entries and fallback entries are consumed serially, but URI checks within a snippet start concurrently. Policy requests batch up to ten unique missing remote URLs with a 50 ms collection window and a global limit of five batches; regex file reads have a limit of ten. Timeout racing does not itself cancel the producer, but this scheduling behavior is unchanged by the diff.
- Cache behavior: The language-context service has no cross-request result cache; external providers may implement their own, which is not visible here. Ignore initialization shares a workspace-scan promise and retries failed initialization after five seconds. Repository metadata, ignore verdicts, and rules are cached. Missing or expired rules join in-flight work per remote URL, with successful empty rules cached and failures retried through existing backoff. Rule TTL is 30 minutes.
- Mechanism confidence: High for selection cardinality, callback invocation, critical-path ordering, timeout behavior, and the inspected exclusion cache/batching implementation. Provider-internal cost is deliberately not inferred from provider names.
- Magnitude uncertainty: External Pylance/C++ resolver implementations and runtime timings are unavailable, so their internal I/O, cancellation responsiveness, and cache hit rates cannot be established. The number of returned snippets and distinct repositories depends on the provider and workspace.
- Expensive boundaries:
  - other at <code>extensions/copilot/src/extension/languageContextProvider/vscode-node/languageContextProviderService.ts:getContextItems and getContextItemsOnTimeout</code>: Invoke selected extension providers' resolve and optional resolveOnTimeout callbacks.; cardinality: One resolve and at most one fallback call per selected registration per NES collection, not per configured-ID occurrence or returned context item.
    - Introduced by diff: true; previous behavior: Completion-only registrations could not be selected for NES. Existing NES registrations had the same resolution and fallback behavior. The diff intentionally enables the configured additional callbacks but does not duplicate existing NES registrations.; critical-path effect: Asynchronous resolution is covered by the existing time-budget race. Synchronous callback work and fallback processing can run on the collection path.
  - filesystem at <code>extensions/copilot/src/platform/ignore/node/ignoreServiceImpl.ts:BaseIgnoreService.init/addWorkspace</code>: Discover local .copilotignore files and read their contents before enforcing snippet exclusions.; cardinality: One shared initialization pass over workspace folders while cold, with reads for discovered ignore files; warm checks reuse initialization. Failed scans have the existing five-second retry interval.
    - Introduced by diff: true; previous behavior: The same shared scan already served existing snippet consumers and NES providers. Newly selected completion-only providers can now cause their snippets to reach this path; they do not cause a scan per snippet.; critical-path effect: Awaited by snippet checks; regular collection is time-budget raced, while fallback checks are awaited after that race.
  - filesystem at <code>extensions/copilot/src/platform/ignore/node/remoteContentExclusion.ts:isIgnored; extensions/copilot/src/platform/git/vscode-node/gitServiceImpl.ts:getRepositoryFetchUrls/getRepositoryRoot</code>: On metadata misses, stat resources, query the Git extension for repository ownership, and potentially read .git/config. Regex exclusions may read up to 1 KB of file contents when not available in an open text buffer.; cardinality: Metadata misses can occur for cold URIs until a containing repository is cached; later files in that repository reuse metadata. Concurrent fallback root discovery joins per folder and non-repository roots have a negative cache. Regex reads are conditional on applicable rules and may recur when fresh contents must be checked.
    - Introduced by diff: true; previous behavior: Identical lookup, caching, and file-read behavior existed for previously eligible NES snippets. Additional configured providers can supply new URIs; the diff does not change repository grouping or file-read limits.; critical-path effect: Awaited by snippet exclusion checks, subject to the regular collection race or the existing fallback processing path.
  - network at <code>extensions/copilot/src/platform/ignore/node/remoteContentExclusion.ts:ensureRulesLoaded/enqueueRepo/drainPendingRepos/fetchRulesForBatch</code>: Fetch content-exclusion rules through the CAPI client for missing or expired repository/global rule keys.; cardinality: Requests contain up to ten unique missing remote keys per dispatched batch, including the shared non-git/global key; same-key callers join queued or in-flight requests. Warm valid rules cause no policy request. Sequential arrivals can form separate batches.
    - Introduced by diff: true; previous behavior: Existing NES providers already used the same batched, cached, concurrency-limited policy path. This change only allows explicitly configured additional providers' snippets to reach it.; critical-path effect: Cold snippet exclusion checks await their own rule keys, not unrelated outstanding batches; fallback checks can await these after the regular collection timeout.
  - network at <code>extensions/copilot/src/extension/xtab/node/xtabProvider.ts:streamEdits endpoint.makeChatRequest2</code>: Send the existing model request with the constructed NES prompt.; cardinality: The existing model request count per attempt is unchanged. Additional snippets contribute within existing language-context token budgets and the existing final prompt-size guard.
    - Introduced by diff: false; previous behavior: The same request boundary and ordering existed; only the explicitly enabled provider context can change the prompt content.; critical-path effect: Issued after context gathering, prompt construction, and debounce; its response supplies the next edit.
- Verdict: No high-confidence actionable regression. Additional provider work is the explicitly configured feature, with no demonstrated duplicate resolution or defeated cache/coalescing. Existing timeout/fallback scheduling concerns cannot independently be attributed to this diff without evidence of a concrete new expensive provider behavior.

### Scenario 3: Convert diagnostic bags and capture language context for optional context recordings

- Critical path: Diagnostic conversion now creates a DiagnosticBagContext wrapper instead of treating the bag as a snippet. The values array is passed through by reference. Prompt snippet/trait consumers skip diagnostic bags. If context recording is enabled, the existing completion callback stores the response and later toJSON serializes its items; recording-only gathering is off the prompt critical path.
- Scaling input: Returned context entries and the number of diagnostics in each bag. Conversion is constant work per bag; optional serialization traverses its diagnostics linearly.
- Effective concurrency: Per-item conversion and later serialization are synchronous; underlying provider resolution uses the concurrency described in the NES scenario. No per-diagnostic asynchronous task or external request is introduced.
- Cache behavior: No diagnostic cache is added. The bag retains its existing values array rather than cloning it. Log-context ownership and serialization triggers are unchanged.
- Mechanism confidence: High: conversion, prompt consumers, recording gating, log-context storage, and serializer were inspected.
- Magnitude uncertainty: Diagnostic counts and recording usage are unknown. No measured memory or serialization duration is available; richer preserved metadata alone does not establish a regression.
- Expensive boundaries:
  - serialization at <code>extensions/copilot/src/platform/inlineEdits/common/dataTypes/languageContext.ts:serializeLanguageContext/serializeDiagnosticBagContext; extensions/copilot/src/platform/inlineEdits/common/inlineEditLogContext.ts:toJSON</code>: Serialize recorded context, including diagnostic severity, message, source, code, and range.; cardinality: One serialized entry per recorded context item and one serialized object per diagnostic whenever the existing log-context serializer is invoked. Conversion itself does not traverse diagnostic values.
    - Introduced by diff: false; previous behavior: The serializer already handled diagnostic contexts. This diff preserves diagnostic bags so they can be represented there; it does not add a serialization trigger, increase its frequency, or clone diagnostic arrays during conversion.; critical-path effect: Not called by diagnostic conversion or prompt generation; reached through the existing optional recording/log serialization path.
- Verdict: No reportable performance regression. The change fixes representation of diagnostic bags without introducing repeated serialization, per-diagnostic boundary calls, or a new retention lifecycle.

**Summary:** Completed the performance-review pass against base d76a3664042b538ba7fc4a5949d539f7cdbf75c6. Inspected all three inventory entries and every diff page, including the full added tests. Traced provider selection through NES gathering, fallback/cancellation, exclusion filesystem/Git/network boundaries, prompt construction/model dispatch, and optional diagnostic recording. No high-confidence diff-introduced performance finding or concrete performance-regression fix qualified. External provider implementations and measured costs remain unavailable; review was read-only and static.

</details>

<details>
<summary>Review statistics</summary>

- Model: `gpt-6.1-sol`
- Actual model calls: `gpt-6.1-sol`
- Reasoning effort: `high`
- Actual reasoning effort: `high`
- Model API endpoint: `ws:/responses`
- Wall-clock time: 2m22.662s
- Model calls: 14
- Tokens: 556686 input, 6097 output, 562783 total; 1482 reasoning; 490060 cache read, 66584 cache write
- Aggregate model API time: 1m55.247s
- Model-returned tool calls: 52
- Copilot usage: 27652000000.000 nano-AI units; model billing multiplier: 1.000
- USD cost: unavailable; the Copilot SDK does not expose a dollar conversion.

</details>
