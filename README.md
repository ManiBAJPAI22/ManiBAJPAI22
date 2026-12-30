<p align="center">
  <img src="assets/header.jpg" width="100%" alt="Katsushika Hokusai: Fine Wind, Clear Morning (Red Fuji), public domain"/>
</p>
<p align="center"><sub><i>Katsushika Hokusai, &ldquo;Fine Wind, Clear Morning&rdquo; (c. 1831) &middot; public domain</i></sub></p>

# Mani R. Bajpai

**I work on the reliability layer: the part of a system that is expensive to get wrong.** By day, payments and settlement at **WeSee** (previously **GlueX Protocol**). In open source, how LLM inference is routed, scaled and kept healthy on Kubernetes. I find the bugs that bite, reproduce them on a real cluster, and fix them upstream.

| Project | Merged PRs | Bug reports |
| --- | --- | --- |
| vLLM AIBrix | 8 (1 open) | 13 filed, 10 accepted |
| vLLM Semantic Router | 5 | 6 filed, all fixed |
| Dreamshift | 4 | 5 filed, all fixed |
| llm-d | 2 in review | 1 filed |
| Supermemory | 4 in review | 4 filed |

<p>
  <a href="https://www.linkedin.com/in/manibajpai/">LinkedIn</a>&nbsp; &middot; &nbsp;<a href="https://x.com/mBinCrypto">X / Twitter</a>&nbsp; &middot; &nbsp;<a href="mailto:manicode22@gmail.com">Email</a>
</p>

---

## Best work

| Project | The bug | The fix |
| --- | --- | --- |
| AIBrix &middot; **P1** | One unauthenticated request could grow the gateway's memory without bound on a default install. [#3584](https://github.com/vllm-project/aibrix/issues/3584) | Cap the response buffer and reject oversized bodies. [#3592](https://github.com/vllm-project/aibrix/pull/3592) |
| AIBrix &middot; **P1** | A rollout drained 3 of 4 pods at once while the service still reported healthy. [#3571](https://github.com/vllm-project/aibrix/issues/3571) | Hold drains within `maxUnavailable`. [#3578](https://github.com/vllm-project/aibrix/pull/3578) |
| AIBrix &middot; **P1** | One hung pod could stop the autoscaler from scaling at all. [#3585](https://github.com/vllm-project/aibrix/issues/3585) | Scrape pods concurrently under a deadline. On a kind cluster: as few as 0 of 6 healthy pods read before, 6 of 6 after. [#3593](https://github.com/vllm-project/aibrix/pull/3593) |
| AIBrix | A client's `traceparent` header leaked the gateway's per-pod load counters and skewed routing. [#3586](https://github.com/vllm-project/aibrix/issues/3586) | Key the trackers by a server-minted id. [#3595](https://github.com/vllm-project/aibrix/pull/3595) |
| AIBrix | A prefix-cache node split could crash the gateway with a concurrent map write. [#4002](https://github.com/vllm-project/aibrix/issues/4002) | Lock the child node while it is copied. [#4017](https://github.com/vllm-project/aibrix/pull/4017) |
| Semantic Router | A cached response could count the provider charge twice. [#9189](https://github.com/vllm-project/semantic-router/issues/9189) by [Peterren](https://github.com/Peterren) | Make cache hits cost-neutral. [#9236](https://github.com/vllm-project/semantic-router/pull/9236) |
| Semantic Router | A log relay failure could leave shutdown stuck. [#5428](https://github.com/vllm-project/semantic-router/issues/5428) | Bound the shutdown and keep the final log, adapted from skygunner's patch. [#9285](https://github.com/vllm-project/semantic-router/pull/9285) |
| Semantic Router | A shared YAML anchor turned a numeric field into a string. [#9286](https://github.com/vllm-project/semantic-router/issues/9286) | Preserve types across anchors. [#9378](https://github.com/vllm-project/semantic-router/pull/9378) |
| Semantic Router | The config checker and the Router read numbers like `1e-1` differently. [#9910](https://github.com/vllm-project/semantic-router/issues/9910) | Read every typed field the way the Router does. [#9913](https://github.com/vllm-project/semantic-router/pull/9913) |
| Semantic Router | `keywords: [y, n]` silently loaded as `true` and `false`. [#9909](https://github.com/vllm-project/semantic-router/issues/9909) | Warn on each retyped value. [#9915](https://github.com/vllm-project/semantic-router/pull/9915) |

<sub>All fixes merged. Priority set by the project maintainer.</sub>

---

## Dreamshift

Background AI agents that run scheduled jobs and goals. My work is in the scheduler and the Bot runtime.

| The bug | Fix |
| --- | --- |
| Re-enabling Nightly care ran a missed job at a hardcoded 03:30, ignoring its schedule. [#5747](https://github.com/dreamshiftdev/dreamshift/issues/5747) | [#5753](https://github.com/dreamshiftdev/dreamshift/pull/5753) |
| A site report ticked during a send was overwritten and never sent. [#5748](https://github.com/dreamshiftdev/dreamshift/issues/5748) | [#5754](https://github.com/dreamshiftdev/dreamshift/pull/5754) |
| A Bot's `unschedule` tool also deleted its goal checks. [#5749](https://github.com/dreamshiftdev/dreamshift/issues/5749) | [#5755](https://github.com/dreamshiftdev/dreamshift/pull/5755) |
| A timing-based flaky test knocked fixes out of the merge queue. | [#6293](https://github.com/dreamshiftdev/dreamshift/pull/6293) |
| Moving a paused job into a Bot ran it at once. [#5444](https://github.com/dreamshiftdev/dreamshift/issues/5444) | [#5502](https://github.com/dreamshiftdev/dreamshift/pull/5502) by [onatozmenn](https://github.com/onatozmenn) |
| Bot tests started real agent sessions on the developer's own account. [#5458](https://github.com/dreamshiftdev/dreamshift/issues/5458) | [#5505](https://github.com/dreamshiftdev/dreamshift/pull/5505) by [onatozmenn](https://github.com/onatozmenn) |

---

## Open fixes

| Project | Change | Links |
| --- | --- | --- |
| llm-d-router | Revision affinity for completions and generate requests during a rollout (opt-in, ~40 ns when off). | [#3754](https://github.com/llm-d/llm-d-router/issues/3754) · [PR #5995](https://github.com/llm-d/llm-d-router/pull/5995) |
| AIBrix | Sweep the pods left behind when a role is removed from a StormService. | [#3587](https://github.com/vllm-project/aibrix/issues/3587) · [PR #3596](https://github.com/vllm-project/aibrix/pull/3596) |

---

**How I work:** reproduce before fixing &middot; measure, don't estimate &middot; say what a result does not prove &middot; fix it upstream.

---

<details>
<summary><b>AIBrix work &middot; 8 merged, 1 open, 13 bug reports</b></summary>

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
| [#4017](https://github.com/vllm-project/aibrix/pull/4017): lock the child node while splitNode copies it, to stop a concurrent map write | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/aibrix/4017?style=flat-square&label=) |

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
| [#3530](https://github.com/vllm-project/aibrix/issues/3530) | Controller manager crashes when controller selection omits an API group | - | Fixed in [#3540](https://github.com/vllm-project/aibrix/pull/3540) |
| [#3554](https://github.com/vllm-project/aibrix/issues/3554) | Standalone autoscaler cannot scale StormService because its API group is missing | - | Fixed in [#3558](https://github.com/vllm-project/aibrix/pull/3558) by [Paramveersingh-S](https://github.com/Paramveersingh-S) |
| [#3675](https://github.com/vllm-project/aibrix/issues/3675) | RoleSet scale-in picks an arbitrary pod when candidates share a creation timestamp | - | Closed with a maintainer-confirmed workaround |
| [#4002](https://github.com/vllm-project/aibrix/issues/4002) | prefix-cache-preble: a node split and the background pod sync can crash the gateway with a concurrent map write | - | Fixed in [#4017](https://github.com/vllm-project/aibrix/pull/4017) |
| [#4001](https://github.com/vllm-project/aibrix/issues/4001) | ModelAdapter retry backoff never applies when the pod name is 48 characters or longer | - | Open, awaiting triage |

<sub>Priority suggested by an AIBrix maintainer at triage. <b>Fixed</b> indicates a merged fix.</sub>

</details>

<details>
<summary><b>vLLM Semantic Router work &middot; 5 merged, 6 bug reports</b></summary>

<br/>

**Pull requests** (badges track live state)

| Pull request | State |
| --- | --- |
| [#9236](https://github.com/vllm-project/semantic-router/pull/9236): stop a response-cache hit re-charging the session and refreshing provider affinity | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/semantic-router/9236?style=flat-square&label=) |
| [#9285](https://github.com/vllm-project/semantic-router/pull/9285): bound log-spool shutdown after relay failure | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/semantic-router/9285?style=flat-square&label=) |
| [#9378](https://github.com/vllm-project/semantic-router/pull/9378): preserve numeric decision priority when it shares a YAML anchor with a context count | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/semantic-router/9378?style=flat-square&label=) |
| [#9913](https://github.com/vllm-project/semantic-router/pull/9913): read plain numbers in typed CLI config fields as the Router does | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/semantic-router/9913?style=flat-square&label=) |
| [#9915](https://github.com/vllm-project/semantic-router/pull/9915): warn in config validate when the Router retypes a plain string scalar | ![](https://img.shields.io/github/pulls/detail/state/vllm-project/semantic-router/9915?style=flat-square&label=) |

**Bug reports I filed**

| Issue | Summary | Status | Linked fix PRs |
| --- | --- | --- | --- |
| [#9251](https://github.com/vllm-project/semantic-router/issues/9251) | Two-pass structured output drops provider-reported charges from the combined response. | Fixed | [#9281](https://github.com/vllm-project/semantic-router/pull/9281) by [pgqihere](https://github.com/pgqihere) (merged) |
| [#9252](https://github.com/vllm-project/semantic-router/issues/9252) | The CLI rejects a `+3s` provider timeout that the Go router accepts. | Fixed | [#9275](https://github.com/vllm-project/semantic-router/pull/9275) by [KimGLee](https://github.com/KimGLee) (merged) |
| [#9286](https://github.com/vllm-project/semantic-router/issues/9286) | A shared YAML anchor turns a decision's numeric priority into a string in the CLI. | Fixed | My [#9378](https://github.com/vllm-project/semantic-router/pull/9378) (merged) |
| [#9287](https://github.com/vllm-project/semantic-router/issues/9287) | Response-cache hits add lookup time to the model-completion latency histogram. | Fixed | [#9348](https://github.com/vllm-project/semantic-router/pull/9348) by [shivasathishs-rp](https://github.com/shivasathishs-rp) (merged) |
| [#9909](https://github.com/vllm-project/semantic-router/issues/9909) | The Router turns plain keywords such as `y` and `n` into `"true"` and `"false"`. | Fixed | My [#9915](https://github.com/vllm-project/semantic-router/pull/9915) (merged) |
| [#9910](https://github.com/vllm-project/semantic-router/issues/9910) | The CLI and the Router read plain numbers such as `1e-1` and `1:22` differently. | Fixed | My [#9913](https://github.com/vllm-project/semantic-router/pull/9913) (merged) |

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
| Supermemory | [#2022](https://github.com/supermemoryai/supermemory/issues/2022), [#2023](https://github.com/supermemoryai/supermemory/issues/2023), [#2024](https://github.com/supermemoryai/supermemory/issues/2024), [#2025](https://github.com/supermemoryai/supermemory/issues/2025) | MCP server: hidden validation errors, pagination hints that drop the limit, and mislabeled document IDs. | Open · my fixes below |
| Haystack | [#14370](https://github.com/deepset-ai/haystack/issues/14370) | `XLSXToDocument` drops the destination of links to another sheet in the same workbook. | Closed by the maintainer as out of scope for the converter |

**Upstream pull requests** (badges track live state)

| Project | Change | PR | State |
| --- | --- | --- | --- |
| Supermemory | Carry the page limit into MCP pagination hints. | [#2027](https://github.com/supermemoryai/supermemory/pull/2027) | ![](https://img.shields.io/github/pulls/detail/state/supermemoryai/supermemory/2027?style=flat-square&label=) |
| Supermemory | Label the guided-save response ID as a document ID. | [#2028](https://github.com/supermemoryai/supermemory/pull/2028) | ![](https://img.shields.io/github/pulls/detail/state/supermemoryai/supermemory/2028?style=flat-square&label=) |
| Supermemory | Surface validation and connectivity errors from the MCP API. | [#2029](https://github.com/supermemoryai/supermemory/pull/2029) | ![](https://img.shields.io/github/pulls/detail/state/supermemoryai/supermemory/2029?style=flat-square&label=) |
| Supermemory | Correct the documented IDs returned by `list_memories`. | [#2030](https://github.com/supermemoryai/supermemory/pull/2030) | ![](https://img.shields.io/github/pulls/detail/state/supermemoryai/supermemory/2030?style=flat-square&label=) |

**Other work**

| Project | What | Links |
| --- | --- | --- |
| llm-d-router | Flow control returns 429 instead of 503 after a late scale-to-zero (reproduced). | [#4626](https://github.com/llm-d/llm-d-router/issues/4626) |
| llm-d | Installer check passes on an OpenCost metric; draft fixes the check and recipe. | [#3344](https://github.com/llm-d/llm-d/issues/3344) · [Draft #3364](https://github.com/llm-d/llm-d/pull/3364) |
| KServe docs | Migration checklist for the llm-d upgrade guide. | [Proposal](https://github.com/kserve/website/issues/731#issuecomment-7837441075) |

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
