<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/intro-dark.svg">
  <img alt="hi, i'm ro10kie / building and measuring ML systems / LLM serving · distributed systems · performance" src="assets/intro-light.svg">
</picture>

## 🛠️ Projects

- **[aibrix-routing-fidelity](https://github.com/ro10kie/aibrix-routing-fidelity)**: does an LLM gateway's view of each engine's prefix cache stay correct when engines restart, evict or lose events?
  - A fault-injection harness compares the AIBrix gateway's view with real vLLM engines. It found three cases of stale routing state, one of them now fixed upstream.
  - On an L4 GPU, a request sent to the wrong pod waits 0.1 s longer for its first token with a 512-token prefix, and 2.4 s longer with 8,192 tokens.
- **[generative-vs-classical-retrieval](https://github.com/ro10kie/generative-vs-classical-retrieval)**: at e-commerce scale, what does semantic-ID generative retrieval gain and cost against well-tuned classical retrieval?
  - Classical pipeline on OTTO (217M events): co-visitation, a GBDT re-ranker and a two-tower retriever. The C++ retrieval service handles 9,000 requests/s at p99 under 10 ms on 3 cores, and Kafka + Flink keep the session features.
  - Generative retriever on Amazon Reviews 2023 (764K items): its lead over a content two-tower is too small to count, at almost 12× the decoding cost on an H100.
- **[leetcode-learning-system](https://github.com/ro10kie/leetcode-learning-system)**: an AI-assisted LeetCode coach built only from Claude Code skills and plain files. You name the pattern before writing any code, hints come in levels you ask for, and review is scheduled per pattern by spaced repetition.

## 🌐 Open Source

**[vllm-project/aibrix](https://github.com/vllm-project/aibrix)**, a Kubernetes control plane for LLM inference

- [#3774](https://github.com/vllm-project/aibrix/pull/3774) (merged): purge a pod's prefix-cache index when its engine container restarts in place, so requests are no longer routed on stale entries. Fixes [#3728](https://github.com/vllm-project/aibrix/issues/3728).
- [#3818](https://github.com/vllm-project/aibrix/issues/3818) (RFC, completed): remove repeated work from the gateway's pod metric scrapes, which run every 50 ms for each pod in the shipped configurations. All four changes are merged, and so is a final test cleanup, [#4082](https://github.com/vllm-project/aibrix/pull/4082).
  - [#3993](https://github.com/vllm-project/aibrix/pull/3993): skip parsing metric families that have not changed since the pod's last scrape. In a benchmark with 100 pods replaying metrics captured from a loaded vLLM engine, a scrape takes 52% less CPU, and the refresh loop keeps up with its 50 ms interval: 99.9% of the scrapes, up from 59%.
  - [#3828](https://github.com/vllm-project/aibrix/pull/3828), [#3893](https://github.com/vllm-project/aibrix/pull/3893) and [#3973](https://github.com/vllm-project/aibrix/pull/3973): parse histogram bucket bounds twice per export instead of four times, merge one-engine series without copying them, and build metric labels without a map. They take about 5%, 2% and 5.5% off the time of a scrape.

## 🤖 How I Build

I use Claude Code daily for vibe-coding, scaffolding, review and research.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/claude-code-tokens-dark.svg">
  <img alt="Claude Code tokens per day over the last year" src="assets/claude-code-tokens-light.svg">
</picture>
