<p align="center">
  <img src="assets/header.jpg" width="100%" alt="Katsushika Hokusai: Fine Wind, Clear Morning (Red Fuji), public domain"/>
</p>
<p align="center"><sub><i>Katsushika Hokusai, &ldquo;Fine Wind, Clear Morning&rdquo; (c. 1831) &middot; public domain</i></sub></p>

# Mani R. Bajpai

**I work on the reliability layer: the part of a system that is expensive to get wrong.** By day that is payments and settlement. In open source it is how large-scale LLM inference is routed, scaled, and kept healthy on Kubernetes. I go looking for the bugs that actually bite, reproduce them on a real cluster, and land the fix in the project that owns it.

**vLLM AIBrix:** 7 pull requests merged &middot; 11 bug reports, 9 accepted by maintainers &middot; 1 fix open.
**vLLM Semantic Router:** 2 pull requests merged &middot; 1 fix open &middot; 4 bug reports, all accepted by maintainers.

<p>
  <a href="https://www.linkedin.com/in/manibajpai/">LinkedIn</a>&nbsp; &middot; &nbsp;<a href="https://x.com/mBinCrypto">X / Twitter</a>&nbsp; &middot; &nbsp;<a href="mailto:manicode22@gmail.com">Email</a>
</p>

---

## What I'm doing

By day I build payments and settlement at **WeSee** (Node.js, TypeScript, PostgreSQL), and before that at **GlueX Protocol**. That work is idempotency, row locking, retries with dead-lettering, reconciliation, and the race conditions that only surface under real concurrency.

I started contributing to inference infrastructure through **vLLM AIBrix**, working on the Kubernetes controllers, autoscaler, and gateway. In **vLLM Semantic Router**, I moved into CLI configuration, response caching, and service shutdown. I've since worked on benchmark correctness in **OpenVINO GenAI** and **LMCache**, inference-cost validation in **llm-d**, and reported bugs and submitted fixes in **Dreamshift** and **Supermemory**.

---

## Best work

### A client's trace header was quietly corrupting the gateway's load balancer

Reported in [#3586](https://github.com/vllm-project/aibrix/issues/3586), fixed in [#3595](https://github.com/vllm-project/aibrix/pull/3595) (merged). The gateway reused the client-supplied `traceparent` header as its own internal request id, then used that id as the key in the per-pod prefill/decode load-accounting trackers, which assume the key is unique. Two requests carrying the same `traceparent`, or one client that retries with the same one, collide: the second overwrites the first's request-to-pod mapping, so when the first completes it decrements the wrong pod and the original pod's active-prefill counter never comes back down. It leaks for the life of the process and skews every later routing decision toward the wrong pods. The fix keys the internal trackers by a server-minted id and keeps `traceparent` for tracing only.

### On a default install, one unauthenticated request could grow the gateway's memory without bound

[#3584](https://github.com/vllm-project/aibrix/issues/3584), fixed in [#3592](https://github.com/vllm-project/aibrix/pull/3592) (merged), rated **P1** by the maintainer. For a non-streamed response the gateway accumulated the entire upstream body in a process-wide in-memory buffer with no size cap, and the default router runs Envoy in streamed mode, so nothing else bounded it either. A few concurrent large responses (a high `max_tokens`, a large embeddings batch) hold that many full bodies in memory at once and push the gateway toward OOM, reachable without authentication on the stock manifests. The fix caps the buffer and rejects an oversized response with a clear error.

### A rollout drained 3 of 4 pods at once, and the service still reported healthy

[#3571](https://github.com/vllm-project/aibrix/issues/3571), fixed in [#3578](https://github.com/vllm-project/aibrix/pull/3578) (merged), rated **P1**. With draining configured, the rollout's delete budget counted a draining pod as Ready, so marking one never spent the budget and the next pass began with a full budget again; each pass could also pick a different pod. On a four-replica role with the default budget (`maxUnavailable` resolves to 1), three of the four pods drained at once for two minutes, leaving a single routable pod while the RoleSet and StormService still reported Ready. The fix holds drains within `maxUnavailable` and prefers the pod that is already draining.

### An autoscaler stopped scaling at the exact moment a pod became unreachable

[#3585](https://github.com/vllm-project/aibrix/issues/3585), fixed in [#3593](https://github.com/vllm-project/aibrix/pull/3593) (merged), rated **P1**. The PodAutoscaler scraped every matched pod one after another under a single ten-second reconcile budget, with no readiness filter and an HTTP client that retries with backoff. A single blackholed or hung pod could burn the whole budget before any healthy pod was read, so the pass collected no metrics and applied no scaling, precisely during the scale-ups and incidents when scaling matters most. The fix scrapes ready pods concurrently under a shorter collection deadline, so the healthy pods are always read, and holds scale-down only when a ready pod's sample is genuinely dropped rather than merely answered with an error. I reproduced it on a kind cluster with healthy pods beside blackholed ones: on `main` the collector spent the full budget and read as few as zero of six healthy pods per pass, while the fixed build read all six every pass and kept scaling. The change was reviewed as AI-assisted, so I attached the cluster measurements before it was merged.

### A cached response could count the original provider charge twice

[Peterren](https://github.com/Peterren) reported this in [#9189](https://github.com/vllm-project/semantic-router/issues/9189). My fix in [#9236](https://github.com/vllm-project/semantic-router/pull/9236) (merged) makes response-cache hits cost-neutral for the routing session and preserves the last provider model associated with the prompt-cache key. Regression tests cover both behaviors.

### A log relay failure could leave Semantic Router stuck during shutdown

I adapted skygunner's patch and verified in Docker that the wrapper exits after a relay failure, gives the service time to shut down gracefully, and preserves its final log. [Issue #5428](https://github.com/vllm-project/semantic-router/issues/5428) · [Merged PR #9285](https://github.com/vllm-project/semantic-router/pull/9285)

---

## Open fixes

- **Semantic Router YAML anchors.** The CLI rejected numeric fields that shared an anchor with a context token count. My fix preserves types for fields such as decision priority, tier, and listener port, while keeping existing string aliases compatible. I verified the regression fixtures with the CLI and the Go config loader. The PR has reviewer approvals, with a follow-up discussion open about skipping the schema walk when a count has no shared alias. [Issue #9286](https://github.com/vllm-project/semantic-router/issues/9286) · [PR #9378](https://github.com/vllm-project/semantic-router/pull/9378) · [Review thread](https://github.com/vllm-project/semantic-router/pull/9378#discussion_r4992191032)
- **RoleSet stale-role sweep.** Removing a role from a StormService on the in-place path leaves the old role's pods running until the whole service is deleted. The fix sweeps the pods and PodSets whose role is no longer in the spec, through the same drain path as scale-in. The PR is open with the `triage/needs-information` label. [Issue #3587](https://github.com/vllm-project/aibrix/issues/3587) · [PR #3596](https://github.com/vllm-project/aibrix/pull/3596)

---

## How I work

- **Reproduce the failure before fixing it.** I use a local Kubernetes cluster for controller behavior and focused tests for protocol and process behavior.
- **Measure, do not estimate.** The pod counts and the timing numbers come from runs, not from reading the code.
- **Say what a result does not prove.** My reports carry their own severity and limits: "wasted capacity while the service lives, not a permanent leak"; "it bites when unreachable pods dominate, not every pass".
- **Send it upstream.** Every fix lives in the project that owns the bug and is reviewed by that project's maintainers.

---

<details>
<summary><b>AIBrix work &middot; 7 merged, 1 open, 11 bug reports</b></summary>

<br/>

**Pull requests** (badges track live state)

| Pull request | State |
| --- | --- |
| [#3540](https://github.com/vllm-project/aibrix/pull/3540): register a webhook only when its API group is in the scheme | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3540?style=flat-square&label=) |
| [#3568](https://github.com/vllm-project/aibrix/pull/3568): document the `aibrix-system` namespace step | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3568?style=flat-square&label=) |
| [#3570](https://github.com/vllm-project/aibrix/pull/3570): resolve webhook object names for prefixed installs | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3570?style=flat-square&label=) |
| [#3578](https://github.com/vllm-project/aibrix/pull/3578): keep a rollout's drains within `maxUnavailable` | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3578?style=flat-square&label=) |
| [#3579](https://github.com/vllm-project/aibrix/pull/3579): cancel a rollout drain when the template is reverted | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3579?style=flat-square&label=) |
| [#3592](https://github.com/vllm-project/aibrix/pull/3592): cap the non-streamed gateway response buffer | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3592?style=flat-square&label=) |
| [#3593](https://github.com/vllm-project/aibrix/pull/3593): collect PodAutoscaler metrics concurrently under per-pod deadlines | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3593?style=flat-square&label=) |
| [#3595](https://github.com/vllm-project/aibrix/pull/3595): key PD load trackers by a unique id, not the client `traceparent` | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3595?style=flat-square&label=) |
| [#3596](https://github.com/vllm-project/aibrix/pull/3596): sweep the pods and podsets of a role removed from a RoleSet | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/3596?style=flat-square&label=) |

**Reported bugs**

| Issue | Summary | Priority | Status |
| --- | --- | --- | --- |
| [#3584](https://github.com/vllm-project/aibrix/issues/3584) | Gateway buffers the entire non-streamed response with no size limit | P1 | Fixed |
| [#3585](https://github.com/vllm-project/aibrix/issues/3585) | PodAutoscaler reconcile starved by unreachable pods, so scaling is skipped | P1 | Fixed |
| [#3571](https://github.com/vllm-project/aibrix/issues/3571) | A rollout drains more pods than `maxUnavailable` allows | P1 | Fixed |
| [#3586](https://github.com/vllm-project/aibrix/issues/3586) | Client `traceparent` reused as the gateway request id, colliding PD load-accounting | P2 | Fixed |
| [#3572](https://github.com/vllm-project/aibrix/issues/3572) | A rollout's drain mark survives a rollback | P2 | Fixed |
| [#3587](https://github.com/vllm-project/aibrix/issues/3587) | Removing a role (Pooled / InPlaceUpdate) leaks the old role's pods | P2 | Fix open, needs information |
| [#3565](https://github.com/vllm-project/aibrix/issues/3565) | Standalone model-adapter overlay crash-loops on a renamed webhook | P2 | Closed as not planned |
| [#3566](https://github.com/vllm-project/aibrix/issues/3566) | Standalone overlays route to each other's pods via a shared selector | P2 | Closed as not planned |
| [#3530](https://github.com/vllm-project/aibrix/issues/3530) | Controller manager crashes when controller selection omits an API group | — | Fixed in [#3540](https://github.com/vllm-project/aibrix/pull/3540) |
| [#3554](https://github.com/vllm-project/aibrix/issues/3554) | Standalone autoscaler cannot scale StormService because its API group is missing | — | Fixed in [#3558](https://github.com/vllm-project/aibrix/pull/3558) by [Paramveersingh-S](https://github.com/Paramveersingh-S) |
| [#3675](https://github.com/vllm-project/aibrix/issues/3675) | RoleSet scale-in picks an arbitrary pod when candidates share a creation timestamp | — | Closed with a maintainer-confirmed workaround |

<sub>Priority suggested by an AIBrix maintainer at triage. <b>Fixed</b> indicates a merged fix.</sub>

</details>

<details>
<summary><b>vLLM Semantic Router work &middot; 4 accepted bug reports</b></summary>

<br/>

**Pull requests** (badges track live state)

| Pull request | State |
| --- | --- |
| [#9236](https://github.com/vllm-project/semantic-router/pull/9236): stop a response-cache hit re-charging the session and refreshing provider affinity | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/semantic-router/9236?style=flat-square&label=) |
| [#9285](https://github.com/vllm-project/semantic-router/pull/9285): bound log-spool shutdown after relay failure | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/semantic-router/9285?style=flat-square&label=) |
| [#9378](https://github.com/vllm-project/semantic-router/pull/9378): preserve numeric decision priority when it shares a YAML anchor with a context count | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/semantic-router/9378?style=flat-square&label=) |

**Bug reports I filed**

| Issue | Summary | Status | Linked fix PRs |
| --- | --- | --- | --- |
| [#9251](https://github.com/vllm-project/semantic-router/issues/9251) | Two-pass structured output drops provider-reported charges from the combined response. | Accepted, fix open | [#9281](https://github.com/vllm-project/semantic-router/pull/9281) |
| [#9252](https://github.com/vllm-project/semantic-router/issues/9252) | The CLI rejects a `+3s` provider timeout that the Go router accepts. | Fixed | [#9275](https://github.com/vllm-project/semantic-router/pull/9275) by [KimGLee](https://github.com/KimGLee) (merged), [#9280](https://github.com/vllm-project/semantic-router/pull/9280) (open) |
| [#9286](https://github.com/vllm-project/semantic-router/issues/9286) | A shared YAML anchor turns a decision's numeric priority into a string in the CLI. | Accepted, my fix open with approvals and one unresolved review thread | [#9378](https://github.com/vllm-project/semantic-router/pull/9378) |
| [#9287](https://github.com/vllm-project/semantic-router/issues/9287) | Response-cache hits add lookup time to the model-completion latency histogram. | Accepted, fix open | [#9348](https://github.com/vllm-project/semantic-router/pull/9348) by [shivasathishs-rp](https://github.com/shivasathishs-rp) |

</details>

<details>
<summary><b>Other open source</b></summary>

<br/>

**Bug reports I filed**

| Project | Issue | Summary | Status |
| --- | --- | --- | --- |
| OpenVINO GenAI | [#5356](https://github.com/openvinotoolkit/openvino.genai/issues/5356) | The embedding benchmark crashes on JSONL image or video lists. | Open · [Draft fix #5360](https://github.com/openvinotoolkit/openvino.genai/pull/5360) by [anujbolewar](https://github.com/anujbolewar) |
| OpenVINO GenAI | [#5357](https://github.com/openvinotoolkit/openvino.genai/issues/5357) | The Optimum video benchmark saves one video and crashes at batch size 2. | Open · [My draft fix #5361](https://github.com/openvinotoolkit/openvino.genai/pull/5361), verified on CPU with batch sizes 1 and 2 |
| LMCache | [#7631](https://github.com/LMCache/LMCache/issues/7631) | The engine benchmark counts prematurely ended SSE responses as successful. | Open · [Independently reproduced](https://github.com/LMCache/LMCache/issues/7631#issuecomment-7863824603) |
| GitNexus | [#4188](https://github.com/abhigyanpatwari/GitNexus/issues/4188) | Same-name nested types can collapse into a single graph node. | Fixed in [#4202](https://github.com/abhigyanpatwari/GitNexus/pull/4202) by [DevChiniwala](https://github.com/DevChiniwala) |
| Dreamshift | [#5444](https://github.com/dreamshiftdev/dreamshift/issues/5444) | Moving a paused job into a bot runs it immediately. | Fixed in [#5502](https://github.com/dreamshiftdev/dreamshift/pull/5502) by [onatozmenn](https://github.com/onatozmenn) |
| Dreamshift | [#5458](https://github.com/dreamshiftdev/dreamshift/issues/5458) | Bot tests start real Claude Code sessions with the developer's local account and home directory. | Fixed in [#5505](https://github.com/dreamshiftdev/dreamshift/pull/5505) by [onatozmenn](https://github.com/onatozmenn) |

**Open upstream PRs**

| Project | Change | PR |
| --- | --- | --- |
| Dreamshift | Schedule a missed nightly care run using the job's configured time. | [#5753](https://github.com/dreamshiftdev/dreamshift/pull/5753) |
| Dreamshift | Keep a site report scheduled when a previous send is waiting. | [#5754](https://github.com/dreamshiftdev/dreamshift/pull/5754) |
| Dreamshift | Preserve goal checks when a bot unschedules a routine. | [#5755](https://github.com/dreamshiftdev/dreamshift/pull/5755) |
| Supermemory | Carry the page limit into MCP pagination hints. | [#2027](https://github.com/supermemoryai/supermemory/pull/2027) |
| Supermemory | Label the guided-save response ID as a document ID. | [#2028](https://github.com/supermemoryai/supermemory/pull/2028) |
| Supermemory | Surface validation and connectivity errors from the MCP API. | [#2029](https://github.com/supermemoryai/supermemory/pull/2029) |
| Supermemory | Correct the documented IDs returned by `list_memories`. | [#2030](https://github.com/supermemoryai/supermemory/pull/2030) |

- **llm-d-router.** I filed and reproduced a flow-control bug where a late scale-to-zero causes the router to return 429 for a queued request that should receive 503. The issue is assigned to me and awaiting triage. [Issue #4626](https://github.com/llm-d/llm-d-router/issues/4626) · [Related PR #3922](https://github.com/llm-d/llm-d-router/pull/3922)
- **llm-d observability.** I used `promtool` to confirm that the inference-cost installer's kube-state-metrics check passes when the matching metric comes from OpenCost. My draft updates the check and recipe to describe the metric Prometheus actually observed. The DCO and signed-commit checks passed. [Issue #3344](https://github.com/llm-d/llm-d/issues/3344) · [Draft PR #3364](https://github.com/llm-d/llm-d/pull/3364)
- **KServe documentation.** I proposed a migration checklist for operators on the existing llm-d upgrade-guide issue. [Proposal on issue #731](https://github.com/kserve/website/issues/731#issuecomment-7837441075)

</details>

<details>
<summary><b>Selected projects</b></summary>

<br/>

| Project | What it is | Stack |
| --- | --- | --- |
| [degenOS](https://github.com/ManiBAJPAI22/degenOS) | Winner, ETHGlobal Bangkok | TypeScript |
| [hl-bot](https://github.com/ManiBAJPAI22/hl-bot) | Autonomous Hyperliquid perpetuals trading agent: FastAPI plus scheduled cron routines, SQLite-backed state, and a risk-managed strategy (atomic stop-loss/take-profit, funding-aware entries, weekly self-review) | Python |
| [nomi](https://github.com/ManiBAJPAI22/nomi) | AI nutrition MVP: photograph your groceries, get a 7-day meal plan, track intake, and reorder missing items (live via Instamart) | TypeScript |
| [Cross_Chain_Swap](https://github.com/ManiBAJPAI22/Cross_Chain_Swap) | Cross-chain swap DApp on the Velora SDK: gasless swaps across Ethereum, Optimism, Polygon and Arbitrum | TypeScript |
| [sift-cli](https://github.com/ManiBAJPAI22/sift-cli) | One-command Solidity audit pipeline (Slither, Aderyn, fuzzing) with LLM triage to cut false positives | Python |

</details>

---

### Tech

**Languages**: TypeScript, JavaScript, SQL, Go, Python, Rust, Solidity
**Backend & data**: Node.js (Express, Fastify, NestJS), PostgreSQL, Redis, TypeORM, BullMQ
**Cloud & infra**: AWS, Docker, Kubernetes, Prometheus

### Activity

<p align="center">
  <img src="./github-metrics.svg" alt="GitHub metrics"/>
</p>
