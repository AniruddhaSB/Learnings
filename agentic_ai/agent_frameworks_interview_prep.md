# Agent Frameworks Interview Prep: LangGraph vs OpenAI Agents SDK vs Google ADK

**Target roles:** Agentic AI Architect and Developer
**Format:** 55 questions. 🟢 = quick or one-word, 🔴 = tough or descriptive. Every question is answered for all 3 frameworks.
**Note:** Framework APIs evolve fast. Names below are from current docs, but verify version-specific details (flagged with ⚠️) before the interview.

**Legend:** **LG** = LangGraph, **OAI** = OpenAI Agents SDK, **ADK** = Google Agent Development Kit

---

## 0. One-Look Mental Model

```mermaid
flowchart LR
    subgraph LG["LangGraph"]
        direction TB
        L1["State"] --> L2["Nodes"] --> L3["Edges"] --> L4["Checkpointer"]
    end
    subgraph OAI["OpenAI Agents SDK"]
        direction TB
        O1["Agent"] --> O2["Runner loop"] --> O3["Handoffs / Tools"] --> O4["Guardrails + Tracing"]
    end
    subgraph ADK["Google ADK"]
        direction TB
        A1["Agent tree"] --> A2["Runner"] --> A3["Session + State"] --> A4["Memory / Artifacts"]
    end
```

| Aspect | LangGraph | OpenAI Agents SDK | Google ADK |
|---|---|---|---|
| Philosophy | Low-level **graph / state machine** | **Minimal primitives**, lightweight | **Batteries-included**, hierarchical agent tree |
| Control flow | You draw it (explicit) | LLM-driven loop + handoffs | Mix: workflow agents (deterministic) + LLM routing |
| State | Typed shared state + reducers | Context object + Session history | Session State (scoped prefixes) |
| Persistence | Built-in checkpointers | Sessions (history only) | Session / Memory / Artifact services |
| Best for | Complex, durable, branching workflows | Fast multi-agent apps, handoff patterns | GCP-native, enterprise, multi-agent + eval + deploy |
| Model support | Any | OpenAI default, other providers supported | Gemini-first, others via LiteLLM |

---

## Part A: Rapid-Fire (Q1 to Q20) 🟢

| # | Question | LangGraph | OpenAI Agents SDK | Google ADK |
|---|---|---|---|---|
| 1 | Pip package? | `langgraph` | `openai-agents` | `google-adk` |
| 2 | Core abstraction? | `StateGraph` | `Agent` + `Runner` | `LlmAgent` / agent tree |
| 3 | Unit of work? | Node | Agent turn / tool call | Agent / Event |
| 4 | Tool definition? | `@tool` (LangChain) | `@function_tool` | Plain Python function (auto-wrapped as `FunctionTool`) |
| 5 | Short-term memory? | Checkpointer (per `thread_id`) | Session (e.g. `SQLiteSession`) | Session + State |
| 6 | Long-term memory? | `Store` | Custom / external DB | `MemoryService` (e.g. Vertex AI Memory Bank) |
| 7 | Handoff primitive? | `Command(goto=...)` | `handoffs=[...]` | `sub_agents` (LLM transfer) |
| 8 | Agent as tool? | Wrap subgraph/agent in a tool | `agent.as_tool()` | `AgentTool` |
| 9 | Parallel execution? | Fan-out edges / `Send` | Parallel tool calls / `asyncio.gather` | `ParallelAgent` |
| 10 | Loop construct? | Cycle via conditional edge | Agent loop until final output | `LoopAgent` |
| 11 | Loop safety limit? | `recursion_limit` | `max_turns` | `max_iterations` (LoopAgent) |
| 12 | Human-in-the-loop? | `interrupt()` + `Command(resume=)` | Tool approval ⚠️ | Long-running tool / tool confirmation ⚠️ |
| 13 | Structured output? | Structured-output schema on model | `output_type` | `output_schema` |
| 14 | Guardrails? | Custom nodes / conditional edges | Input / output guardrails | Callbacks / plugins |
| 15 | Tracing? | LangSmith | Built-in tracing | Cloud Trace / OpenTelemetry + Dev UI |
| 16 | Dev UI? | LangGraph Studio | Traces dashboard | `adk web` |
| 17 | Run entry? | `graph.invoke()` / `.stream()` | `Runner.run()` | `Runner` / `adk run` |
| 18 | Tool protocol? | MCP adapters | MCP servers as tools | MCP toolset |
| 19 | Agent-to-agent protocol? | Via wrappers | Via wrappers | **A2A** (native support) |
| 20 | Deploy command / target? | LangSmith Deployment / container | Any container / serverless | `adk deploy` → Cloud Run, GKE, Agent Runtime (formerly Agent Engine) |

---

## Part B: Scenario-Based (Q21 to Q45) 🔴

### Q21. Customer-support triage: route to Billing / Tech / Sales specialists

```mermaid
flowchart TD
    U["User message"] --> T["Triage agent"]
    T -->|billing| B["Billing agent"]
    T -->|technical| X["Tech agent"]
    T -->|sales| S["Sales agent"]
    B --> R["Response"]
    X --> R
    S --> R
```

| Framework | How |
|---|---|
| LG | Supervisor node + conditional edges or `Command(goto=)` to specialist nodes |
| OAI | `Agent(handoffs=[billing, tech, sales])` on the triage agent |
| ADK | Root `LlmAgent` with `sub_agents=[...]`; LLM transfers using agent descriptions |

**Key point:** Routing quality depends on **clear descriptions** (ADK / OAI) or **explicit router logic** (LG).

---

### Q22. Deterministic ETL-style pipeline: Extract → Transform → Validate → Load (no LLM routing)

```mermaid
flowchart LR
    E["Extract"] --> T["Transform"] --> V["Validate"] --> L["Load"]
```

| Framework | How |
|---|---|
| LG | Linear nodes with `add_edge` |
| OAI | Chain `Runner.run` calls in code (or an agent per step); SDK doesn't enforce the order |
| ADK | `SequentialAgent(sub_agents=[...])` |

**Winner for this pattern:** ADK (native) or LG (explicit). OAI needs code glue.

---

### Q23. Parallel research: 3 agents search different sources, then a synthesizer merges

```mermaid
flowchart TD
    Q["Query"] --> A["Web agent"]
    Q --> B["Docs agent"]
    Q --> C["DB agent"]
    A --> M["Merge / Synthesizer"]
    B --> M
    C --> M
```

| Framework | How | Conflict handling |
|---|---|---|
| LG | Fan-out edges or `Send`, fan-in to merge node | **Reducers** on state keys |
| OAI | `asyncio.gather` over `Runner.run`, or agents-as-tools | You merge in code |
| ADK | `ParallelAgent` then `SequentialAgent` with a merger | Each sub-agent writes a **unique `output_key`** |

---

### Q24. Maker-checker: Writer drafts, Reviewer critiques, repeat until approved (max 3 rounds)

```mermaid
flowchart LR
    W["Writer"] --> R["Reviewer"]
    R -->|"rejected"| W
    R -->|"approved"| D["Done"]
```

| Framework | How | Exit |
|---|---|---|
| LG | Cycle: reviewer → conditional edge → writer or END | Conditional edge + `recursion_limit` |
| OAI | Python `while` loop over two agents (or reviewer as tool) | Your loop condition + `max_turns` |
| ADK | `LoopAgent([writer, reviewer], max_iterations=3)` | Reviewer tool sets `escalate` ⚠️ (via `tool_context.actions`) |

---

### Q25. Refund over $500 must be approved by a human before execution

```mermaid
sequenceDiagram
    participant A as Agent
    participant H as Human
    participant S as System
    A->>A: Decide refund 700
    A->>H: Pause and request approval
    H-->>A: Approve / Reject
    A->>S: Execute refund
```

| Framework | Mechanism | Requirement |
|---|---|---|
| LG | `interrupt()` inside node, resume with `Command(resume=...)` | **Checkpointer mandatory** |
| OAI | Human approval on sensitive tool calls ⚠️ | Handle approval in the run loop |
| ADK | Long-running tool or tool confirmation ⚠️ | Session service to persist state |

**Why it matters:** The pause can last hours, so state must persist across processes.

---

### Q26. Server restarts mid-conversation. How do you resume?

| Framework | Resume mechanism | Durability level |
|---|---|---|
| LG | Checkpointer (Postgres / SQLite) + same `thread_id` | **Step-level** checkpoint (strongest) |
| OAI | Session (SQLite / Redis) replays **history** | Conversation-level only; no graph position. Use Temporal for durable workflows |
| ADK | `DatabaseSessionService` / `VertexAiSessionService` | Session events + state |

---

### Q27. Remember a user's preferences across different chats

```mermaid
flowchart LR
    S1["Session 1"] -->|"save"| M[("Long-term store")]
    M -->|"recall"| S2["Session 2"]
```

| Framework | How |
|---|---|
| LG | `Store` (namespaced by user id), accessible from nodes |
| OAI | No built-in long-term store; save and load from your DB via tools or custom Session |
| ADK | `MemoryService` (search across sessions); `user:` state prefix for simple prefs |

---

### Q28. ADK state scopes: what do the prefixes mean? 🟢

| Prefix | Scope |
|---|---|
| *(none)* | Current **session** |
| `user:` | **All sessions** of that user |
| `app:` | **All users** of the app |
| `temp:` | **Current invocation** only |

*(LG and OAI have no equivalent prefix system; scope comes from `thread_id` / session id / your store namespace.)*

---

### Q29. Block PII and prompt injection **before** the main agent runs

```mermaid
flowchart LR
    I["Input"] --> G{"Guard check"}
    G -->|"pass"| A["Agent"]
    G -->|"fail"| X["Reject"]
```

| Framework | How |
|---|---|
| LG | Guard node first; conditional edge to END on fail |
| OAI | `input_guardrails`; trigger raises a tripwire exception. Runs on the **first** agent in the chain |
| ADK | `before_model_callback` / `before_agent_callback` (or plugin); return a response to short-circuit |

---

### Q30. Moderate the final answer before the user sees it

| Framework | How |
|---|---|
| LG | Output-check node before END |
| OAI | `output_guardrails` (runs on the **last** agent) |
| ADK | `after_model_callback` / `after_agent_callback` |

---

### Q31. Tool-level safety: validate arguments before a DB-write tool runs

| Framework | How |
|---|---|
| LG | Validation inside tool node, or interception node before `ToolNode` |
| OAI | Validation inside `@function_tool`; tool-level guardrails ⚠️ in newer versions |
| ADK | `before_tool_callback` (can modify args or block the call) |

---

### Q32. The agent called the wrong tool. How do you debug? 🔴

```mermaid
flowchart LR
    T["Trace / events"] --> P["Inspect prompt + tool schema"]
    P --> F["Fix description / schema"]
    F --> E["Re-run eval set"]
```

| Framework | Debug tools |
|---|---|
| LG | LangSmith traces, Studio, **time-travel** (`get_state_history`, replay from checkpoint) |
| OAI | Built-in trace spans (agent, generation, tool, handoff) |
| ADK | `adk web` Dev UI: events, state deltas, tool calls |

**Common root causes (any framework):** vague tool docstring, overlapping tools, too many tools, ambiguous instructions.

---

### Q33. Stream tokens and intermediate steps to a UI

| Framework | How |
|---|---|
| LG | `stream()` with modes: `values`, `updates`, `messages`, `custom` |
| OAI | `Runner.run_streamed()` with stream events (text deltas, tool calls, agent updates) |
| ADK | Runner yields **Events** (partial + final); live/bidi streaming for audio and video |

---

### Q34. Agent needs 40 enterprise tools (Jira, Slack, DB). How do you manage them?

```mermaid
flowchart LR
    A["Agent"] --> M["MCP servers"]
    M --> J["Jira"]
    M --> S["Slack"]
    M --> D["DB"]
```

| Framework | Approach |
|---|---|
| LG | MCP adapters; **split tools across specialist subgraphs** (avoid one agent with 40 tools) |
| OAI | MCP servers as tools; split by **handoff to specialist agents** |
| ADK | `MCPToolset`, `OpenAPIToolset`; specialists via `sub_agents` |

**Rule:** More than about 10 tools per agent degrades tool selection. Partition by domain.

---

### Q35. Handoff vs Agent-as-Tool: when to use which? 🔴

| Dimension | Handoff / Transfer | Agent-as-Tool |
|---|---|---|
| Who talks to the user next? | **Specialist** takes over | **Original** agent keeps control |
| Context | Passes conversation | Passes only the tool input |
| Use when | Conversation ownership changes | Sub-task result needed, orchestrator stays in charge |
| LG | `Command(goto)` | Subgraph called inside a node/tool |
| OAI | `handoffs=[]` | `agent.as_tool()` |
| ADK | `sub_agents` transfer | `AgentTool` |

---

### Q36. Return a typed JSON payload for a downstream REST API

| Framework | How |
|---|---|
| LG | Structured output on the model node (Pydantic) |
| OAI | `output_type=MyModel` (loop ends when output matches type) |
| ADK | `output_schema` (⚠️ limits tool use on that agent; use a final formatter agent) |

---

### Q37. Inject user_id and a DB connection into tools without exposing them to the LLM

| Framework | How |
|---|---|
| LG | `config["configurable"]` / runtime context |
| OAI | `RunContextWrapper[MyContext]` passed to tools |
| ADK | `ToolContext` (state, session, artifacts) + closures |

---

### Q38. Cut cost and latency in production 🔴

```mermaid
flowchart TD
    C["Cost / latency"] --> R["Route: small model for simple steps"]
    C --> L["Limit steps: max turns / recursion"]
    C --> P["Parallelize independent calls"]
    C --> K["Cache + trim context"]
```

| Lever | LG | OAI | ADK |
|---|---|---|---|
| Per-step model choice | Different model per node | Different `model=` per agent | Different model per sub-agent |
| Step cap | `recursion_limit` | `max_turns` | `max_iterations` |
| Parallelism | Fan-out | `asyncio.gather` | `ParallelAgent` |
| Context trimming | Trim messages in node | Session memory limits | Callbacks / state hygiene |

---

### Q39. Evaluate agent quality in CI

| Framework | Tooling |
|---|---|
| LG | LangSmith datasets and evaluators |
| OAI | Evals / trace grading |
| ADK | `adk eval` with evalsets; Vertex AI GenAI evaluation |

**Metrics:** task success, tool-call accuracy (right tool, right args), trajectory match, groundedness, latency, cost.

---

### Q40. Agent stuck in an infinite loop. Prevent and handle it

| Framework | Prevention | Behaviour on breach |
|---|---|---|
| LG | `recursion_limit` | Raises error |
| OAI | `max_turns` | Raises `MaxTurnsExceeded`-style error |
| ADK | `max_iterations` on LoopAgent; escalate to exit | Loop ends |

**Also:** add a fallback or escalate-to-human path, and log repeated identical tool calls.

---

### Q41. A task runs for hours (async, long-running)

| Framework | Approach |
|---|---|
| LG | Checkpointed graph on LangSmith Deployment (background runs) or your worker + Postgres checkpointer |
| OAI | No built-in durability; use **Temporal** integration or job queue |
| ADK | Long-running tools + persistent sessions; Agent Runtime for hosting |

---

### Q42. Multi-tenant isolation: tenant A must never see tenant B's data

| Layer | LG | OAI | ADK |
|---|---|---|---|
| Conversation isolation | `thread_id` per tenant/user | Session id per tenant/user | Session `user_id` + `app_name` |
| Long-term data | Store **namespace** per tenant | Per-tenant DB partition | `user:` / MemoryService scoped by user |
| Tool credentials | Per-request config | Per-request context | Per-request auth / credential service |

---

### Q43. Time-travel: replay from step 3 with edited state 🔴

| Framework | Support |
|---|---|
| LG | **Native**: `get_state_history`, `update_state`, resume from checkpoint |
| OAI | Not native; re-run from stored input or trace |
| ADK | Not native; inspect Events in Dev UI; re-run with seeded session |

**Takeaway:** This is a strong differentiator for LangGraph in debugging and "what-if" analysis.

---

### Q44. Flaky external API: add retries and fallback

| Framework | How |
|---|---|
| LG | Node-level retry policy; fallback edge |
| OAI | Retry inside tool (e.g. tenacity); model settings for retries |
| ADK | Retry inside tool; `after_tool_callback` for fallback result |

---

### Q45. Test agent logic without calling real LLMs

| Framework | How |
|---|---|
| LG | Test nodes as pure functions; stub model in node |
| OAI | Mock the model/provider; test tools directly |
| ADK | Mock model / tools; `adk eval` for scripted scenarios |

---

## Part C: Architect-Level (Q46 to Q55) 🔴

### Q46. Which framework would you pick? Decision flow

```mermaid
flowchart TD
    S["Start"] --> Q1{"Need durable, step-level<br/>checkpoints and branching?"}
    Q1 -->|Yes| LG["LangGraph"]
    Q1 -->|No| Q2{"GCP / Gemini / Agent Runtime<br/>is the target platform?"}
    Q2 -->|Yes| ADK["Google ADK"]
    Q2 -->|No| Q3{"Need fastest path to a<br/>multi-agent prototype?"}
    Q3 -->|Yes| OAI["OpenAI Agents SDK"]
    Q3 -->|No| LG
```

---

### Q47. Compare the three on production-readiness

| Concern | LangGraph | OpenAI Agents SDK | Google ADK |
|---|---|---|---|
| Durability | ✅ Checkpointers | ⚠️ History only | ✅ Session services |
| Observability | LangSmith | Built-in tracing | Cloud Trace / OTel |
| Guardrails | DIY nodes | ✅ First-class | Callbacks / plugins |
| Evaluation | LangSmith | Evals | ✅ `adk eval` built-in |
| Managed hosting | LangSmith Deployment | None (BYO) | Agent Runtime / Cloud Run |
| Learning curve | Steeper | Gentlest | Moderate |
| Control over flow | Highest | Lowest | Medium-high |

---

### Q48. Reference architecture for ADK on GCP

```mermaid
flowchart LR
    U["Client / Gemini Enterprise"] --> GW["API Gateway / Apigee"]
    GW --> RT["Agent Runtime or Cloud Run<br/>ADK agents"]
    RT --> M["Gemini on Agent Platform"]
    RT --> DB[("Session store")]
    RT --> MB[("Memory Bank")]
    RT --> BQ[("BigQuery")]
    RT --> T["MCP / API tools"]
    RT --> OBS["Cloud Trace + Logging"]
    IAM["IAM + VPC-SC"] -.-> RT
```

---

### Q49. Map governance requirements to each framework

| Requirement | LG | OAI | ADK |
|---|---|---|---|
| Audit trail | Checkpoints + LangSmith | Traces | Events + Cloud Logging |
| Policy enforcement | Guard nodes | Guardrails | Callbacks / plugins |
| Least-privilege tools | Tool allowlists per node | Tool lists per agent | Tool lists per agent + IAM |
| Human approval | `interrupt()` | Tool approval ⚠️ | Tool confirmation ⚠️ |
| Central agent inventory | DIY | DIY | Google's agent registry / identity / gateway (Gemini Enterprise) |

---

### Q50. Portability: how do you avoid framework lock-in?

```mermaid
flowchart TD
    B["Business logic + tools"] --> I["Framework-agnostic layer<br/>APIs / MCP servers"]
    I --> LG["LangGraph"]
    I --> OAI["OAI SDK"]
    I --> ADK["ADK"]
```

| Tactic | Detail |
|---|---|
| Tools via **MCP / REST** | Same tools reused in all 3 |
| Agents via **A2A** | Cross-framework agent calls |
| Thin orchestration layer | Keep prompts and domain logic separate from framework glue |
| Own eval datasets | Re-run against any framework |

---

### Q51. Cross-framework scenario: an ADK agent and a LangGraph agent must collaborate

```mermaid
sequenceDiagram
    participant LG as LangGraph agent
    participant A2A as A2A protocol
    participant ADK as ADK agent
    LG->>A2A: Task request
    A2A->>ADK: Forward task
    ADK-->>A2A: Result
    A2A-->>LG: Response
```

Expose one agent as an **A2A server** and have the other consume it (ADK supports remote agents via A2A). The same pattern works with MCP for tools.

---

### Q52. When should you NOT use an agent?

| Use deterministic code / workflow when | Use an agent when |
|---|---|
| Steps are known and fixed | Path depends on context |
| Latency / cost tightly bounded | Open-ended reasoning needed |
| High-risk, must be auditable | Many tools, flexible selection |

**Hybrid:** ADK `SequentialAgent` or LG fixed edges for the skeleton, LLM only at decision points.

---

### Q53. Multi-agent pattern catalogue: name and map

| Pattern | Shape | LG | OAI | ADK |
|---|---|---|---|---|
| Supervisor / router | Hub and spoke | Supervisor node | Triage + handoffs | Root + sub_agents |
| Pipeline | Linear | Edges | Code chain | SequentialAgent |
| Fan-out / fan-in | Parallel | `Send` | `gather` | ParallelAgent |
| Maker-checker | Loop | Cycle | While loop | LoopAgent |
| Swarm / peer handoff | Mesh | Swarm pattern | Handoffs between peers | Transfer between agents |
| Hierarchical | Tree | Nested subgraphs | Nested agents-as-tools | Nested sub_agents |

---

### Q54. Threat model: top 5 agent risks and mitigation

```mermaid
flowchart LR
    R1["Prompt injection"] --> M1["Input guard + untrusted-content isolation"]
    R2["Tool abuse"] --> M2["Least-privilege + arg validation"]
    R3["Data leakage"] --> M3["DLP, tenant scoping"]
    R4["Runaway loops / cost"] --> M4["Step caps + budgets"]
    R5["Hallucinated actions"] --> M5["Human approval + evals"]
```

Mitigation hooks: LG = guard nodes and `interrupt`; OAI = guardrails and approvals; ADK = callbacks, plugins, IAM.

---

### Q55. Production-readiness checklist (all frameworks)

```mermaid
flowchart LR
    A["Persisted state"] --> B["Step / cost caps"] --> C["Guardrails"] --> D["Tracing + logs"] --> E["Eval gate in CI"] --> F["HITL for risky actions"] --> G["Scoped identity + secrets"]
```

---

## Cheat Sheet: Memorize These

| If asked... | Say |
|---|---|
| "Graph with explicit state and checkpoints?" | **LangGraph** |
| "Handoffs + guardrails + tracing, minimal code?" | **OpenAI Agents SDK** |
| "Workflow agents + eval + GCP deployment?" | **Google ADK** |
| "How does ADK do parallel / loop / sequence?" | `ParallelAgent` / `LoopAgent` / `SequentialAgent` |
| "How does LG merge parallel writes?" | **Reducers** |
| "How does OAI stop a bad input?" | **Input guardrail tripwire** |
| "Short-term vs long-term memory?" | LG: Checkpointer vs Store · OAI: Session vs custom · ADK: Session State vs MemoryService |
| "Pause for human?" | LG `interrupt()` · OAI approvals ⚠️ · ADK long-running tools / confirmation ⚠️ |
| "Cross-framework interop?" | **MCP** (tools), **A2A** (agents) |

---

## Self-Test: Say These Aloud in 30 Seconds

1. Draw the triage → specialist flow in all 3 frameworks (Q21).
2. Explain how a refund approval survives a server restart (Q25 + Q26).
3. Justify a framework choice for a GCP bank client (Q46 + Q48 + Q49).
4. Explain handoff vs agent-as-tool with a real example (Q35).
5. Name five agent risks and where each framework enforces the fix (Q54).

> **Tie to your resume:** Genius AI (ADK on Cloud Run, agentic RAG) and Bodh (LangGraph workflows on Vertex AI). Be ready to say **why** you chose each framework for each project.
