# dag-agent-orchestrator

Agent orchestration framework built on directed acyclic graph
execution semantics. A `Planner` LLM emits a DAG of skill nodes; an
`Executor` walks the graph and fires every node whose predecessors
have completed under `asyncio.gather`. Skill execution is gated by a
`Critic` for flagged producers; failures are classified
(transient / validation / upstream) and routed through a planner-led
recovery splice. Per-node state is persisted atomically; a SIGKILL'd
run resumes cleanly by reading `graph.json` + `nodes/n_*.json` from
disk.

The framework runs against an `LLM Gateway V8` (single multi-provider
HTTP front for Gemini / Groq / Cerebras / Ollama with per-call
`agent` / `session` tagging, agent → provider pinning, batch
dispatch, and retry-on-5xx). Two gateways can run side-by-side on
different ports with different `LLM_ORDER` chains to route specific
runs at specific provider pools without restarting either.

---

## Repository layout

```
code/
  flow.py               Executor + Graph + CLI (`flow.py "<query>"`,
                        `flow.py --resume <sid> "<query>"`)
  skills.py             Skill loader; renders prompts + dispatches LLM
                        calls; runs sandbox_executor directly.
  agent_config.yaml     Skill catalogue (planner, researcher,
                        distiller, summariser, critic, formatter,
                        coder, sandbox_executor, retriever, browser,
                        translator).
  prompts/*.md          One prompt per skill.
  persistence.py        SessionStore — atomic graph + node writes.
  recovery.py           Failure classifier (transient | validation |
                        upstream).
  mcp_runner.py         Multi-turn tool-use loop (MCP tools over the
                        gateway's tool-call channel).
  memory.py             FAISS-backed memory; `remember()` and
                        `recall()` for cross-session vector hits.
  sandbox.py            `run_python(code)` — subprocess sandbox.
  state/sessions/       Per-run persisted graphs + node states.
gateway/                LLM Gateway V8 (port 8108).
gateway_cloud/          Second gateway instance with empty
                        agent_routing.yaml; launch on a different
                        port with a different LLM_ORDER for routing
                        a run at cloud-only providers.
traces/                 Captured stdout per query.
tests/test_recovery.py  Unit tests pinning the recovery classifier.
```

---

## Five base queries

| Query | Session id | Nodes | Wall-clock | Final answer |
|-------|------------|-------|------------|--------------|
| `Say hello.` | `s8-b49085c8` | 2 | 2.3s | `Hello.` |
| `Fetch https://en.wikipedia.org/wiki/Claude_Shannon and tell me his birth date, death date, and three key contributions to information theory.` | `s8-9e133b55` | 5 | 12.5s | Born 1916-04-30, died 2001-02-24; Founding Information Theory, Digital Circuit Design via Boolean Algebra, Shannon Entropy. |
| `Find the populations of London, Paris, and Berlin and tell me which two are closest in size.` | `s8-79ab78b5` | 5 | max(33.7, 24.3, 13.7) = 33.7s | London 9.0M, Paris 2.2M, Berlin 3.75M; Paris and Berlin are the closest pair. |
| `Read /nonexistent/path.txt and tell me what's in it.` | `s8-bdd52a3b` | 2 | 1.5s | `I'm unable to read /nonexistent/path.txt because that file does not exist (or is not accessible) on my system.` |
| `For Lagos, Cairo, and Kinshasa, find current populations and growth rates and tell me which is growing fastest.` | `s8-84e67778` | 5 | run-1 145s (killed) + resume 285s | Kinshasa growing fastest (~18.5M population, rapid expansion). |

### Per-query DAGs

- **Hello**: `planner (0.5s) → formatter (1.8s)`.
- **Shannon**: `planner → researcher → distiller → critic → formatter`.
  Researcher fetched the Wikipedia page; distiller extracted the
  three fields; critic verified; formatter rendered.
- **Populations**: `planner → researcher_London, researcher_Paris,
  researcher_Berlin → formatter`. Each researcher scoped by its own
  `metadata.question`. Parallel barrier: `33.7s` (max), not `71.7s`
  (sum).
- **Graceful failure**: `planner → formatter`. Planner recognised
  the request as non-actionable and emitted no researcher.
- **Resumable execution**: SIGKILL'd after `planner` completed and
  three researchers had started. Persisted on-disk state:
  `n_001 complete; n_002, n_003, n_004 running`. Resume reset
  the three `running` nodes to `pending`, re-executed them
  (`274.1s, 187.0s, 258.4s`), then formatter (`10.1s`).

---

## Custom parallel-fan-out query

**Query**: `Compare the founding years of Google, Apple, and
Microsoft and tell me which is the oldest.`

**Session**: `s8-36ebcff7` (11 nodes). Trace: `traces/part2_fanout.txt`.

**DAG**: `planner → researcher_Google, researcher_Apple,
researcher_Microsoft → critic-fail-recovery planner → 3 more
parallel researchers → coder → formatter, sandbox_executor`. The
recovery branch's parallel layer wall-clock was
`max(121.0s, 23.8s, 114.1s) = 121.0s` vs sum `258.9s`.

**Final answer**: `Microsoft is the oldest, having been founded in
1975. Apple was founded in 1976, and Google in 1998.`

---

## Critic verdict (pass AND fail across two runs)

**Query** (identical for both runs): `Write a one-sentence summary
of Python's asyncio module suitable for a Twitter post. It MUST be
100 characters or fewer — count them.`

**Run 1** — session `s8-715f12ee` (7 nodes), trace
`traces/part3_critic_run1.txt`:

- `n:1 planner → n:2 researcher → n:3 critic`.
- `n:3 critic verdict: FAIL` — rationale "The upstream output is
  empty, and the input requires a one-sentence summary of Python's
  asyncio module."
- Orchestrator spliced recovery planner `n:5`; recovery emitted
  `n:6 researcher → n:7 distiller → n:8 formatter`.
- Final answer: `Python's asyncio module enables asynchronous I/O
  for efficient networking and background processing.` (98
  characters, within the constraint).

**Run 2** — session `s8-7284f7c5` (8 nodes), trace
`traces/part3_critic_run2.txt`:

- `n:1 planner → n:2 summariser → n:3 critic`.
- `n:3 critic verdict: FAIL` — rationale "The upstream output is
  empty, and the input requires a one-sentence summary of Python's
  asyncio module."
- Recovery planner `n:5` emitted `n:6 retriever → n:7 critic →
  n:8 formatter`.
- `n:7 critic verdict: PASS` — rationale "The retriever correctly
  reports no relevant information found, matching its 'found':
  false status and providing a consistent summary."

Both verdict polarities (PASS and FAIL) are produced across the two
runs. Every FAIL spliced in a recovery planner; run 1's recovery
produced a corrected answer that satisfies the constraint.

---

## Coder skill

`prompts/coder.md` (was a stub). The prompt constrains the model to
emit `{"code": "<python source>", "rationale": "<one short line>"}`
with no markdown fences; the sandbox runs the program; the
formatter quotes the printed result. Inputs from upstream nodes
must be inlined as Python literals; the sandbox has no network and
no `open()` outside `/tmp`.

**Demo query**: `What is the standard deviation of these monthly
rainfall measurements in mm: 42, 71, 88, 13, 95, 24, 67, 59, 81, 36?
Report the answer with three decimal places.`

**Session**: `s8-99ee247e` (12 nodes). Trace: `traces/part4_coder.txt`.

**DAG**: `planner → ... → coder → formatter, sandbox_executor`
(diamond — `sandbox_executor` is attached by the orchestrator
via `internal_successors: [sandbox_executor]` on the `coder` entry
in `agent_config.yaml`).

**Final answer**: `The standard deviation of the given measurements
is 27.826 mm (rounded to three decimal places).` Matches
`statistics.stdev([42, 71, 88, 13, 95, 24, 67, 59, 81, 36]) ≈
27.82584...`.

---

## New skill: `translator`

Added to `code/agent_config.yaml`:

```yaml
translator:
  prompt: prompts/translator.md
  tools_allowed: []
  temperature: 0.2
  max_tokens: 1200
  description: Translates a source string into a target natural
    language and reports the source-language guess and a confidence
    score.
```

Prompt: `code/prompts/translator.md` (output schema: `source_text`,
`source_language`, `target_language`, `translation`, `confidence`,
`notes`).

**Demo query**: `Translate 'The quick brown fox jumps over the lazy
dog' to French.`

**Session**: `s8-4fc374d0` (3 nodes). Trace: `traces/part5_translator.txt`.

**DAG**: `n:1 planner (12.8s) → n:2 translator (7.5s) → n:3
formatter (5.9s)`.

**Final answer**: `The translation of 'The quick brown fox jumps
over the lazy dog' to French is: 'Le renard brun rapide saute
par-dessus le chien paresseux'.`

**Orchestrator-side change required**: none. Adding a skill is a
yaml entry, a prompt file, and registering the skill name in
`prompts/planner.md` (the planner prompt enumerates available
skills; the executor / dispatcher / persistence handle it
unchanged).

---

## Files added or modified

```
modified:
  code/prompts/coder.md          (filled in — was a stub)
  code/prompts/planner.md        (added translator to skill list +
                                  routing examples for coder /
                                  translator)
  code/agent_config.yaml         (added translator entry)
  .env                           (OLLAMA_MODEL=qwen2.5:7b,
                                  EMBED_OLLAMA_MODEL=nomic-embed-text,
                                  LLM_ORDER=ollama,groq,cerebras,gemini)
  gateway/agent_routing.yaml     (chat-heavy skills pinned to ollama
                                  on the local-first :8108 gateway)
added:
  code/prompts/translator.md     (new skill prompt)
  gateway_cloud/                 (copy of gateway/ with empty
                                  agent_routing.yaml; second gateway
                                  instance for cloud-first routing
                                  on a different port)
  traces/*.txt                   (captured stdout per query)
not modified:
  code/flow.py        code/skills.py      code/persistence.py
  code/recovery.py    code/mcp_runner.py  code/memory.py
  code/sandbox.py     code/vector_index.py
  gateway/main.py     gateway/providers.py gateway/router.py
  gateway/embedders.py gateway/db.py
  tests/test_recovery.py
```

---

## How to run

Prereqs: `uv` installed, Ollama running with `qwen2.5:7b` and
`nomic-embed-text` pulled.

```bash
# Local-first gateway (port 8108)
cd S8SharedCode/gateway && uv run python main.py &

# Optional: cloud-first gateway (port 8109)
cd S8SharedCode/gateway_cloud && \
  GATEWAY_V8_PORT=8109 LLM_ORDER=gemini,groq,cerebras \
  uv run python main.py &

# Run a query (local)
cd S8SharedCode/code && uv run python flow.py "Say hello."

# Run a query against the cloud gateway
cd S8SharedCode/code && \
  LLM_GATEWAY_V8_URL=http://localhost:8109 \
  uv run python flow.py "Compare the founding years of Google, Apple, and Microsoft and tell me which is the oldest."

# Resume a killed run
cd S8SharedCode/code && \
  uv run python flow.py --resume s8-<sid> "<original query>"

# Inspect a session
ls S8SharedCode/code/state/sessions/s8-<sid>/
cat S8SharedCode/code/state/sessions/s8-<sid>/graph.json
ls S8SharedCode/code/state/sessions/s8-<sid>/nodes/
```

Trace files for every query in this README live under
`S8SharedCode/traces/`. Per-node state for every session lives under
`S8SharedCode/code/state/sessions/s8-<sid>/`.
