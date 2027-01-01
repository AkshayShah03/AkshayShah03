# Hi, I'm Akshay Shah

I work on AI and data infrastructure, and I spend a lot of my time fixing bugs in the open-source tools I build on: agent frameworks, on-device ML runtimes, model servers and cloud SDKs. Every fix starts with a reproduction and ships with a regression test.

📍 Bryan, Texas · ✉️ akshayhiteshshah@gmail.com

## Open-source contributions

**36 merged PRs** · **74 under review** · **70 issues filed**, across 12 open-source projects from Google, Apple MLX, AWS, NVIDIA, Tesla, Ollama and Anthropic.

### Merged

| Project | PR | What it fixed |
|---|---|---|
| **Google ADK** | [#8369](https://github.com/google/adk-python/pull/8369) ([c59d01d](https://github.com/google/adk-python/commit/c59d01d)) | fix(workflow): handle finished replays before scheduling new runs |
|  | [#7992](https://github.com/google/adk-python/pull/7992) ([cf99e9f](https://github.com/google/adk-python/commit/cf99e9f)) | fix: keep the results of finished parallel tool calls on abort |
|  | [#8561](https://github.com/google/adk-python/pull/8561) ([42151c7](https://github.com/google/adk-python/commit/42151c7)) | fix(sessions): keep a workflow LLM node's input out of the buffered session version |
|  | [#7991](https://github.com/google/adk-python/pull/7991) ([ba142cf](https://github.com/google/adk-python/commit/ba142cf)) | Resuming a workflow re-ran a node that was still waiting for output |
|  | [#7729](https://github.com/google/adk-python/pull/7729) ([cbe786b](https://github.com/google/adk-python/commit/cbe786b)) | An expired OAuth2 token with no refresh token crashed the tool |
|  | [#7663](https://github.com/google/adk-python/pull/7663) ([b981250](https://github.com/google/adk-python/commit/b981250)) | `FirestoreSessionService` returned every user's sessions for an empty user id |
|  | [#7665](https://github.com/google/adk-python/pull/7665) ([37b1ab3](https://github.com/google/adk-python/commit/37b1ab3)) | Failed MCP tool results reached Claude marked as successes |
|  | [#7499](https://github.com/google/adk-python/pull/7499) ([a6ed859](https://github.com/google/adk-python/commit/a6ed859)) | A workflow `JoinNode` inside a loop fired with the previous iteration's outputs |
|  | [#7479](https://github.com/google/adk-python/pull/7479) ([019387c](https://github.com/google/adk-python/commit/019387c)) | Artifacts saved in agent callbacks were never recorded |
|  | [#7476](https://github.com/google/adk-python/pull/7476) ([f5db310](https://github.com/google/adk-python/commit/f5db310)) | `ApigeeLlm` dropped text sent alongside a function response |
| **Apple MLX** | [#4663](https://github.com/ml-explore/mlx/pull/4663) | `layer_norm` and SDPA fallbacks ignored the caller's stream (C++ core) |
| **MLX-VLM** | [#2473](https://github.com/Neywa-Labs/mlx-vlm/pull/2473) | The Eagle3 speculative-decoding drafter failed without its own embeddings |
|  | [#2486](https://github.com/Neywa-Labs/mlx-vlm/pull/2486) | The Anthropic-compatible stream sent text past `stop_sequences` |
|  | [#2476](https://github.com/Neywa-Labs/mlx-vlm/pull/2476) | PaddleOCR-VL LoRA training didn't freeze the vision encoder and rejected packed patches |
|  | [#2492](https://github.com/Neywa-Labs/mlx-vlm/pull/2492) | Multi-turn Phi-3-vision / Phi-4-MM chats with images crashed |
|  | [#2484](https://github.com/Neywa-Labs/mlx-vlm/pull/2484) | The OpenAI-compatible server ignored `max_completion_tokens` |
|  | [#2479](https://github.com/Neywa-Labs/mlx-vlm/pull/2479) | Documented video input for `apply_chat_template` |
| **AWS Strands Agents** | [#5016](https://github.com/strands-agents/harness-sdk/pull/5016) | Warnings were logged for every earlier message on every request (N² log lines) |
| **NVIDIA** | [#2476](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2476) | MCP service-account tokens had a timezone-naive expiry, so no credentials were sent |
| **microsoft/PyRIT** | [#5219](https://github.com/microsoft/PyRIT/pull/5219) | FIX: Read hosts of internal URLs written as Markdown links or with emphasis in SSRFOutputScorer |
|  | [#5167](https://github.com/microsoft/PyRIT/pull/5167) | FIX: Detect redirect parameters with quoted keys in OpenRedirectOutputScorer |
|  | [#5136](https://github.com/microsoft/PyRIT/pull/5136) | FIX: Keep a letter with a combining mark whole in the character substitution converters |
|  | [#4973](https://github.com/microsoft/PyRIT/pull/4973) | FIX: Read Markdown emphasis around each word of the snowball openings |
|  | [#4972](https://github.com/microsoft/PyRIT/pull/4972) | FIX: Keep '#', '?' and ';' in a local file's name for OpenAI file inputs |
|  | [#4974](https://github.com/microsoft/PyRIT/pull/4974) | FIX: Defer Jinja filters and tests on a missing parameter in the silent template render |
|  | [#4814](https://github.com/microsoft/PyRIT/pull/4814) | FIX: PuzzledConverter masks every copy of a chosen word in unspaced scripts |
|  | [#4792](https://github.com/microsoft/PyRIT/pull/4792) | FIX: Match SQLite metadata filters on the value's JSON kind |
|  | [#4765](https://github.com/microsoft/PyRIT/pull/4765) | [BREAKING] FIX: Reject re-executing an attack context that already ran |
|  | [#4793](https://github.com/microsoft/PyRIT/pull/4793) | MAINT: Deprecate n on chat and completion targets |
|  | [#4795](https://github.com/microsoft/PyRIT/pull/4795) | FIX: Keep hierarchy child cursors valid when the parent attack is updated |
|  | [#4746](https://github.com/microsoft/PyRIT/pull/4746) | FIX: Reject conflicting legacy attribution labels in attack result updates before committing |
|  | [#4745](https://github.com/microsoft/PyRIT/pull/4745) | FIX: Convert each word once when WordIndexSelectionStrategy gets a repeated index |
|  | [#4804](https://github.com/microsoft/PyRIT/pull/4804) | FIX: RealtimeTarget converts mixed-case HTTPS:// endpoints to wss:// |
|  | [#4620](https://github.com/microsoft/PyRIT/pull/4620) | FIX: Don't treat blocked/error responses as text in LLM converters and response converters |
|  | [#4744](https://github.com/microsoft/PyRIT/pull/4744) | FIX: Save float-mode images as 16-bit PNG in image resizing and compression converters |
| **anthropics/buffa** | [#818](https://github.com/anthropics/buffa/pull/818) | descriptor: resolve a name shared by two fields deterministically |

Google ADK merges through Copybara, so those PRs show as "Closed" on GitHub. The commit links point to the merged change.

### Under review

| Project | PRs | Highlights |
|---|---|---|
| **AWS SageMaker Python SDK** | [39](https://github.com/search?q=is%3Apr+is%3Aopen+repo%3Aaws%2Fsagemaker-python-sdk+author%3AAkshayShah03&type=pullrequests) | Bugs in the v3 SDK across training, serving, pipelines and core, such as a KMS key sent as a customer encryption key, `mpirun -np` given the wrong rank count, and `AsyncPredictor` hanging instead of timing out |
| **Ollama** | [10](https://github.com/search?q=is%3Apr+is%3Aopen+repo%3Aollama%2Follama+author%3AAkshayShah03&type=pullrequests) | Responses API text dropped next to tool calls, blobs not pruned after pull or copy, a race in blob-download cancellation |
| **Tesla** | [6](https://github.com/search?q=is%3Apr+is%3Aopen+org%3Ateslamotors+author%3AAkshayShah03&type=pullrequests) | Vehicle wake-up polling, cabin overheat protection level, Kafka client errors, statsd tags, `FixedBitset` construction |
| **Google ADK** | [5](https://github.com/search?q=is%3Apr+is%3Aopen+repo%3Agoogle%2Fadk-docs+repo%3Agoogle%2Fadk-python+author%3AAkshayShah03&type=pullrequests) | Workflow resume replay, keeping finished parallel tool results on abort |
| **MLX-VLM** | [4](https://github.com/search?q=is%3Apr+is%3Aopen+repo%3ANeywa-Labs%2Fmlx-vlm+author%3AAkshayShah03&type=pullrequests) | Qwen3-VL embedding position IDs, GLM-OCR image input, pooling options |
| **microsoft/PyRIT** | [3](https://github.com/search?q=is%3Apr+is%3Aopen+repo%3Amicrosoft%2FPyRIT+author%3AAkshayShah03&type=pullrequests) |  |
| **AWS Strands Agents** | [2](https://github.com/search?q=is%3Apr+is%3Aopen+repo%3Astrands-agents%2Fharness-sdk+author%3AAkshayShah03&type=pullrequests) | Contributor setup docs |
| **NVIDIA** | [2](https://github.com/search?q=is%3Apr+is%3Aopen+org%3ANVIDIA+author%3AAkshayShah03&type=pullrequests) | Reproducible seeded prompts in garak, empty trailing slices in Warp |
| **Anthropic Claude Agent SDK** | [2](https://github.com/search?q=is%3Apr+is%3Aopen+repo%3Aanthropics%2Fclaude-agent-sdk-python+author%3AAkshayShah03&type=pullrequests) | A client disconnect race, recursive TypedDict schemas for MCP tools |
| **pytorch/pytorch** | [1](https://github.com/search?q=is%3Apr+is%3Aopen+repo%3Apytorch%2Fpytorch+author%3AAkshayShah03&type=pullrequests) |  |

### Issues and triage

- Filed 70 issues (bug reports with reproductions, and proposals): [Google ADK](https://github.com/search?q=is%3Aissue+repo%3Agoogle%2Fadk-docs+repo%3Agoogle%2Fadk-python+author%3AAkshayShah03&type=issues) (25), [microsoft/PyRIT](https://github.com/search?q=is%3Aissue+repo%3Amicrosoft%2FPyRIT+author%3AAkshayShah03&type=issues) (21), [MLX-VLM](https://github.com/search?q=is%3Aissue+repo%3ANeywa-Labs%2Fmlx-vlm+author%3AAkshayShah03&type=issues) (4), [NVIDIA](https://github.com/search?q=is%3Aissue+org%3ANVIDIA+author%3AAkshayShah03&type=issues) (4), [AWS Strands Agents](https://github.com/search?q=is%3Aissue+repo%3Astrands-agents%2Fharness-sdk+author%3AAkshayShah03&type=issues) (3), [Tesla](https://github.com/search?q=is%3Aissue+org%3Ateslamotors+author%3AAkshayShah03&type=issues) (3), [Ollama](https://github.com/search?q=is%3Aissue+repo%3Aollama%2Follama+author%3AAkshayShah03&type=issues) (3), [microsoft/agent-framework](https://github.com/search?q=is%3Aissue+repo%3Amicrosoft%2Fagent-framework+author%3AAkshayShah03&type=issues) (3), [Anthropic Claude Agent SDK](https://github.com/search?q=is%3Aissue+repo%3Aanthropics%2Fclaude-agent-sdk-python+author%3AAkshayShah03&type=issues) (2), [MCP Python SDK](https://github.com/search?q=is%3Aissue+repo%3Amodelcontextprotocol%2Fpython-sdk+author%3AAkshayShah03&type=issues) (1), [anthropics/buffa](https://github.com/search?q=is%3Aissue+repo%3Aanthropics%2Fbuffa+author%3AAkshayShah03&type=issues) (1).
- Reproduced and triaged auth bugs in the [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk), and reviewed a maintainer PR there.

## Projects

| Project | What it is |
|---|---|
| [**leash**](https://github.com/AkshayShah03/leash) · [live demo](https://leash-y39h.onrender.com) · [video](https://youtu.be/QmP6ZTWWyb8) | A trust layer between AI shopping agents and PayPal: rules the agent can't override, an AI check that can only tighten, owner approvals and an audit ledger (TypeScript) |
| [**local-llm-eval**](https://github.com/AkshayShah03/local-llm-eval) | An evaluation harness and fallback gateway for choosing locally hosted LLMs (Qwen, Llama, Mistral on Ollama) for RAG and tool calling |
| [**meridian**](https://github.com/AkshayShah03/meridian) | A real-time AI backend on Kafka, FastAPI and pgvector, with a ReAct agent loop, multi-layer memory and multi-model routing |
| [**sentinel**](https://github.com/AkshayShah03/sentinel) | FastAPI services that sit in front of any LLM: PII detection, prompt-injection blocking, async evals and CUSUM drift detection |
| [**forge**](https://github.com/AkshayShah03/forge) | A multi-agent incident responder that turns a production alert into a structured postmortem |
| [**realtime-feature-platform**](https://github.com/AkshayShah03/realtime-feature-platform) | A feature platform that prevents training-serving skew: a shared compute path, point-in-time joins and PSI skew detection |
| [**streaming-lakehouse-optimizer**](https://github.com/AkshayShah03/streaming-lakehouse-optimizer) | Postgres → Debezium → Kafka → Flink → Iceberg, with a learned layout optimizer |
| [**incremental-vector-pipeline**](https://github.com/AkshayShah03/incremental-vector-pipeline) | CDC-driven re-embedding of only the chunks that changed, with a versioned store and instant model rollback |

<sub>Updated automatically from GitHub on January 1, 2027.</sub>
