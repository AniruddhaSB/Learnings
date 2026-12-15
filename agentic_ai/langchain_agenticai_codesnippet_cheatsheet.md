# LangChain Agentic Systems: Quick-Review Code Cheat Sheet

**Stack assumed:** `langchain >= 1.0`, `langgraph >= 1.0` (LangChain v1 API: `create_agent`, middleware, `ToolRuntime`).
**Style:** only the important LangChain/LangGraph code is shown. Imports are kept because they are part of what you need to remember. Caller/plumbing code is trimmed.
**⚠️ = version-sensitive.** Verify against the current docs before relying on it. Model strings and package names change often.

---

## 0. Setup and Pattern Map

```bash
pip install -U langchain langgraph langchain-google-genai langchain-postgres \
    langgraph-checkpoint-postgres langchain-mcp-adapters
```

```python
# Shared by all snippets below
from langchain.chat_models import init_chat_model
llm = init_chat_model("google_genai:gemini-2.5-flash", temperature=0)  # "provider:model"; swap freely
```

| # | Pattern | Key primitive |
|---|---|---|
| 1 | Plain LLM call | `prompt \| llm \| parser` (LCEL) |
| 2 | Tool-calling agent | `create_agent(model, tools)` |
| 3 | ReAct | Reason ↔ Act loop (`ToolNode`, `tools_condition`) |
| 4 | Self-critic | Generate ↔ Critique, counter-capped |
| 5 | Orchestrator-Supervisor | Sub-agents wrapped as tools |
| 6 | Parallel delegation | `Send` + reducer |
| 7 | Planner-Executor | Structured plan → loop over steps |
| 8 | RAG | `PGVector` + retriever |
| 9 | Agentic RAG | Grade → rewrite → retry (max 3) |
| 10-11 | HITL (free text / enum) | `interrupt()` + `Command(resume=)` |
| 12 | MCP | `MultiServerMCPClient` |
| 13 | Short-term memory | `checkpointer` + `thread_id` |
| 14 | Long-term memory | `store` + `ToolRuntime` |
| 15 | Structured output | `response_format` / `with_structured_output` |

> **Mental model:** LangChain = building blocks (models, tools, prompts, `create_agent`). LangGraph = the runtime underneath (state, checkpoints, interrupts, graphs). `create_agent` returns a **compiled LangGraph**.

---

## 1. Simple LLM Call (Not an Agent)

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a concise assistant."),
    ("human", "{question}"),
])
chain = prompt | llm | StrOutputParser()      # LCEL: each piece is a Runnable
chain.invoke({"question": "What is RAG?"})

llm.invoke("What is RAG?").content            # direct call, no chain
```

**Note:** One model call, no tools, no loop, deterministic flow. Not an agent.

---

## 2. Pattern 1: Simple Tool-Calling Agent

```mermaid
flowchart LR
    U["User"] --> M["Model"] -->|"tool_calls?"| T["Tools"] --> M
    M -->|"no"| A["Answer"]
```

```python
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def get_order_status(order_id: str) -> str:
    """Return the status of an order."""     # docstring + type hints = schema the LLM sees
    return "SHIPPED"

agent = create_agent(
    model=llm,
    tools=[get_order_status],
    system_prompt="You are a support agent.",
)
agent.invoke({"messages": [{"role": "user", "content": "Status of order 42?"}]})
```

**Contrast (one-step tool calling, no loop):**

```python
ai_msg = llm.bind_tools([get_order_status]).invoke("Status of order 42?")
ai_msg.tool_calls    # model only *requests* the call; YOU must execute it
```

**Note:** `create_agent` runs the loop for you (model → tools → model) until no more tool calls.

---

## 3. Pattern 2: ReAct Agent (Explicit Graph)

```mermaid
flowchart LR
    S["START"] --> R["reason (LLM)"]
    R -->|"tool_calls"| T["tools (observe)"]
    T --> R
    R -->|"final"| E["END"]
```

* `tools_condition` is a built-in routing function in LangGraph that checks the latest message in your graph state and returns "tools" if there are tool calls, or "__end__" if the model is ready to finish. 
* It pairs with ToolNode in add_conditional_edges to power standard ReAct-style tool-calling loops.

```python
from langgraph.graph import StateGraph, MessagesState, START
from langgraph.prebuilt import ToolNode, tools_condition   # ⚠️ import path may move to langchain.*

tools = [get_order_status]
llm_with_tools = llm.bind_tools(tools)

def reason(state: MessagesState):
    return {"messages": [llm_with_tools.invoke(state["messages"])]}   # Thought + Action

g = StateGraph(MessagesState)
g.add_node("reason", reason)
g.add_node("tools", ToolNode(tools))                 # runs requested tools = Observation
g.add_edge(START, "reason")
g.add_conditional_edges("reason", tools_condition)   # tool_calls → "tools", else END
g.add_edge("tools", "reason")                        # loop back
react = g.compile()

react.invoke({"messages": [("user", "Status of order 42?")]}, {"recursion_limit": 10})  # loop guard
```

**Note:** This is what `create_agent` builds internally. Know it for "explain ReAct" questions. Always set a loop limit.

---

## 4. Pattern 3: Self-Critic Agent (Max 3 Loops)

```mermaid
flowchart LR
    G["generate"] --> C["critique"]
    C -->|"rejected and loops < 3"| G
    C -->|"approved or loops >= 3"| E["END"]
```

```python
from typing import TypedDict
from pydantic import BaseModel
from langgraph.graph import StateGraph, START, END

class Critique(BaseModel):
    approved: bool
    feedback: str

class S(TypedDict):
    task: str; draft: str; feedback: str; approved: bool; loops: int

def generate(s: S):
    p = f"Task: {s['task']}\nFeedback so far: {s.get('feedback','none')}\nWrite or improve the answer."
    return {"draft": llm.invoke(p).content, "loops": s.get("loops", 0) + 1}

def critique(s: S):
    c = llm.with_structured_output(Critique).invoke(f"Critique strictly:\n{s['draft']}")
    return {"approved": c.approved, "feedback": c.feedback}

def route(s: S):
    return END if s["approved"] or s["loops"] >= 3 else "generate"   # HARD CAP = 3

g = StateGraph(S)
g.add_node("generate", generate); g.add_node("critique", critique)
g.add_edge(START, "generate"); g.add_edge("generate", "critique")
g.add_conditional_edges("critique", route, ["generate", END])
reflect = g.compile()
```

**Note:** Always pair LLM-as-judge with a deterministic cap. Use a structured critique so the router is code, not text parsing.

---

## 5. Pattern 4: Orchestrator-Supervisor Agent

```mermaid
flowchart TD
    U["User"] --> S["Supervisor agent"]
    S -->|"tool"| R["Research sub-agent"]
    S -->|"tool"| M["Math sub-agent"]
    R --> S
    M --> S
    S --> A["Final answer"]
```

```python
research_agent = create_agent(llm, tools=[search_tool], system_prompt="Research specialist.")
math_agent     = create_agent(llm, tools=[calc_tool],   system_prompt="Math specialist.")

@tool
def ask_researcher(request: str) -> str:
    """Delegate research questions to the research specialist."""   # description drives routing
    res = research_agent.invoke({"messages": [{"role": "user", "content": request}]})
    return res["messages"][-1].content

@tool
def ask_math(request: str) -> str:
    """Delegate calculations to the math specialist."""
    return math_agent.invoke({"messages": [{"role": "user", "content": request}]})["messages"][-1].content

supervisor = create_agent(
    llm, tools=[ask_researcher, ask_math],
    system_prompt="Route each request to the right specialist, then combine their answers.",
)
```

**Note:** Sub-agents as tools means the supervisor **keeps control** (agent-as-tool). For a *handoff* where the specialist takes over the conversation, use `Command(goto=...)` between graph nodes instead.

---

## 6. Pattern 5: Task-Parallel Delegation (Fan-Out / Fan-In)

```mermaid
flowchart TD
    P["plan: split into subtasks"] --> W1["worker 1"]
    P --> W2["worker 2"]
    P --> W3["worker N"]
    W1 --> S["synthesize"]
    W2 --> S
    W3 --> S
```

```python
import operator
from typing import Annotated, TypedDict
from langgraph.types import Send

class State(TypedDict):
    topic: str
    subtasks: list[str]
    results: Annotated[list[str], operator.add]   # REDUCER: merges parallel writes safely
    report: str

def fan_out(s: State):
    return [Send("worker", {"subtask": t}) for t in s["subtasks"]]   # dynamic number of parallel branches

def worker(s: dict):                                                  # receives its own mini-state
    return {"results": [llm.invoke(s["subtask"]).content]}

g = StateGraph(State)
g.add_node("plan", plan); g.add_node("worker", worker); g.add_node("synthesize", synthesize)
g.add_edge(START, "plan")
g.add_conditional_edges("plan", fan_out, ["worker"])
g.add_edge("worker", "synthesize")                                    # waits for all workers
```

**Static alternative** (fixed branches, no graph):

```python
from langchain_core.runnables import RunnableParallel
RunnableParallel(web=web_chain, docs=docs_chain).invoke(q)    # runs concurrently
```

**Note:** `Send` is for an unknown number of branches. Without a reducer, parallel writes to the same key conflict.

---

## 7. Pattern 6: Planner-Executor Agent

```mermaid
flowchart LR
    P["planner (structured plan)"] --> E["executor (tool agent)"]
    E -->|"steps left"| E
    E -->|"plan empty"| F["finish / synthesize"]
```

```python
class Plan(BaseModel):
    steps: list[str]

class S(TypedDict):
    goal: str
    plan: list[str]
    done: Annotated[list[str], operator.add]
    answer: str

def planner(s: S):
    return {"plan": llm.with_structured_output(Plan).invoke(f"Break into steps: {s['goal']}").steps}

def executor(s: S):
    step, *rest = s["plan"]                                        # take the next step
    out = executor_agent.invoke({"messages": [("user", step)]})["messages"][-1].content  # tool-using agent
    return {"plan": rest, "done": [f"{step} -> {out}"]}

def route(s: S):
    return "executor" if s["plan"] else "finish"

g.add_conditional_edges("executor", route, ["executor", "finish"])
```

**Note:** Planner (reasons once, structured output) is separate from Executor (acts). Optional extension: a `replan` node after each step if results change the plan.

---

## 8. Simple RAG with pgvector

```python
from langchain_postgres import PGVector
from langchain.embeddings import init_embeddings
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_core.runnables import RunnablePassthrough

emb = init_embeddings("google_genai:gemini-embedding-001")      # vector dims must match the column
vs = PGVector(
    embeddings=emb, collection_name="kb",
    connection="postgresql+psycopg://user:pw@host:5432/db",     # needs the pgvector extension
    use_jsonb=True,                                             # metadata as JSONB (filterable)
)

chunks = RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=100).split_documents(docs)
vs.add_documents(chunks)

retriever = vs.as_retriever(search_kwargs={"k": 4, "filter": {"tenant": "acme"}})   # metadata filter = access control

fmt = lambda ds: "\n\n".join(d.page_content for d in ds)
rag = (
    {"context": retriever | fmt, "question": RunnablePassthrough()}
    | ChatPromptTemplate.from_template("Answer ONLY from context.\n{context}\n\nQ: {question}")
    | llm | StrOutputParser()
)
rag.invoke("What is the refund policy?")
```

**Note:** Retrieve → augment → generate. Apply **per-user filters at retrieval time** (see OWASP LLM02/LLM09). Same code works for any vector store, only the class changes.

---

## 9. Agentic RAG (Max 3 Loops)

```mermaid
flowchart LR
    R["retrieve"] --> G{"grade relevance"}
    G -->|"relevant OR loops >= 3"| A["generate"]
    G -->|"not relevant"| W["rewrite query"] --> R
```

```python
class Grade(BaseModel):
    relevant: bool

class S(TypedDict):
    question: str; query: str; docs: list; loops: int; answer: str

def retrieve(s: S):
    return {"docs": retriever.invoke(s["query"]), "loops": s.get("loops", 0) + 1}

def route(s: S):                                                    # grader = routing function
    ctx = fmt(s["docs"])
    ok = llm.with_structured_output(Grade).invoke(
        f"Q: {s['question']}\nContext: {ctx}\nIs the context sufficient?").relevant
    return "generate" if ok or s["loops"] >= 3 else "rewrite"       # cap at 3 retrieval loops

def rewrite(s: S):
    return {"query": llm.invoke(f"Rewrite for better retrieval: {s['question']}").content}

g.add_conditional_edges("retrieve", route, ["generate", "rewrite"])
g.add_edge("rewrite", "retrieve")
```

**Shorter alternative:** retriever as a tool + a call limit.

```python
from langchain.agents.middleware import ModelCallLimitMiddleware   # ⚠️ param names

@tool
def search_kb(query: str) -> str:
    """Search the knowledge base."""
    return fmt(retriever.invoke(query))

agent = create_agent(
    llm, [search_kb],
    system_prompt="Search the KB; if results are weak, rephrase and search again.",
    middleware=[ModelCallLimitMiddleware(run_limit=3, exit_behavior="end")],   # hard stop
)
```

**Note:** The agent *decides* whether and how to retrieve. Always bound the loop.

---

## 10. HITL: Free-Text Preference (Return Pickup Time)

```mermaid
sequenceDiagram
    participant U as Customer
    participant A as Agent
    participant T as Tool (interrupt)
    U->>A: "Return order 42"
    A->>T: schedule_return_pickup(42)
    T-->>U: Paused: "When should we collect it?"
    U->>T: "tomorrow after 5pm" (resume)
    T-->>A: Pickup booked
```

```python
from langgraph.types import interrupt, Command
from langgraph.checkpoint.memory import InMemorySaver

@tool
def schedule_return_pickup(order_id: str) -> str:
    """Schedule pickup for a return. Asks the customer for a preferred time."""
    pref = interrupt({"question": f"When should we collect order {order_id}?"})  # PAUSES here; payload goes to caller
    return f"Pickup for {order_id} booked: {pref}"                              # runs after resume

agent = create_agent(llm, [schedule_return_pickup], checkpointer=InMemorySaver())  # checkpointer is REQUIRED
cfg = {"configurable": {"thread_id": "ret-1"}}                                      # same id on resume

r = agent.invoke({"messages": [("user", "Return order 42")]}, cfg)
r["__interrupt__"]                                          # contains the question payload
agent.invoke(Command(resume="tomorrow after 5pm"), cfg)     # resume with the human's free-text reply
```

**Notes:**
- On resume, the **tool restarts from its beginning**; keep side effects *after* the `interrupt()` call and make them idempotent.
- Free text is messy. Normalise it with `llm.with_structured_output(TimeWindow)` before booking.
- Use `PostgresSaver` in production so the pause can survive restarts.

---

## 11. HITL: Enumerated Choice (Morning / Afternoon / Late Evening)

```python
SLOTS = ["morning", "afternoon", "late_evening"]

@tool
def schedule_return_pickup(order_id: str) -> str:
    """Schedule pickup for a return. Customer picks one slot."""
    while True:
        pref = interrupt({"question": "Choose a pickup slot", "options": SLOTS})   # UI renders buttons
        if pref in SLOTS:                                                           # validate human input
            break                                                                   # invalid → ask again
    return f"Pickup for {order_id} booked: {pref}"

agent.invoke(Command(resume="afternoon"), cfg)
```

**Alternative: schema-constrained** (map free text to an enum with the LLM):

```python
from typing import Literal
class Slot(BaseModel):
    slot: Literal["morning", "afternoon", "late_evening"]
slot = llm.with_structured_output(Slot).invoke(user_text).slot
```

**Note:** Enum = `interrupt` payload carries `options`, and code validates the reply. Treat human input as untrusted too.

---

## 12. Agent Consuming an External MCP Server (GitHub PR Details)

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({
    "github": {
        "transport": "streamable_http",                      # remote MCP over HTTP ⚠️ confirm endpoint
        "url": "https://api.githubcopilot.com/mcp/",
        "headers": {"Authorization": f"Bearer {GITHUB_TOKEN}"},   # scoped, read-only token
    },
    # stdio alternative (local process):
    # "git": {"transport": "stdio", "command": "npx", "args": ["-y", "<mcp-server-package>"]},
})

tools = await client.get_tools()                              # MCP tools → LangChain tools (async)
agent = create_agent(llm, tools, system_prompt="Use GitHub tools to answer PR questions.")
await agent.ainvoke({"messages": [("user", "Summarise PR #123 in org/repo")]})
```

**Notes:**
- MCP tools are **async**, so use `ainvoke`.
- Give the token **least privilege** and filter the tool list (`[t for t in tools if t.name in ALLOWLIST]`). Treat MCP output as untrusted (prompt injection).

---

## 13. Multi-Turn + Checkpointer (Short-Term Memory)

```python
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(llm, tools, checkpointer=InMemorySaver())
cfg = {"configurable": {"thread_id": "user1-chat7"}}           # thread = one conversation

agent.invoke({"messages": [("user", "My name is Ani")]}, cfg)
agent.invoke({"messages": [("user", "What's my name?")]}, cfg)  # same thread_id → remembers
```

**Production (Postgres):**

```python
from langgraph.checkpoint.postgres import PostgresSaver

with PostgresSaver.from_conn_string(DB_URI) as cp:
    cp.setup()                                                  # create tables once
    agent = create_agent(llm, tools, checkpointer=cp)
```

**Keep long threads in budget:**

```python
from langchain.agents.middleware import SummarizationMiddleware
middleware=[SummarizationMiddleware(model=llm, trigger=("tokens", 4000), keep=("messages", 20))]
```

**Note:** Checkpointer = state **per thread** (short-term). New `thread_id` = fresh conversation.

---

## 14. Long-Term Memory (Across Threads)

```python
from dataclasses import dataclass
from langchain.tools import tool, ToolRuntime
from langgraph.store.memory import InMemoryStore               # prod: PostgresStore

store = InMemoryStore(index={"embed": emb, "dims": 768})       # embed → semantic search over memories

@dataclass
class Ctx:
    user_id: str                                               # runtime context (not visible to the LLM)

@tool
def save_memory(fact: str, runtime: ToolRuntime[Ctx]) -> str:
    """Save a durable fact about the user."""
    runtime.store.put(("memories", runtime.context.user_id), str(uuid4()), {"fact": fact})   # namespace per user
    return "saved"

@tool
def recall(query: str, runtime: ToolRuntime[Ctx]) -> str:
    """Recall facts about the user."""
    hits = runtime.store.search(("memories", runtime.context.user_id), query=query, limit=3)
    return "\n".join(h.value["fact"] for h in hits)

agent = create_agent(llm, [save_memory, recall], store=store, context_schema=Ctx)
agent.invoke({"messages": [("user", "I prefer evening deliveries")]}, context=Ctx(user_id="u1"))   # ⚠️ API shape
```

| | Checkpointer | Store |
|---|---|---|
| Scope | One **thread** | **Across** threads, per namespace (e.g. user) |
| Holds | Full graph state/messages | Facts, preferences, documents |
| Use | Conversation continuity | Personalisation |

---

## 15. Structured Output

```python
from pydantic import BaseModel, Field

class ReturnRequest(BaseModel):
    order_id: str
    reason: str = Field(description="Why the customer is returning")
    refund: bool

# (a) Agent: final answer is typed
agent = create_agent(llm, tools, response_format=ReturnRequest)   # ⚠️ ToolStrategy / ProviderStrategy for control
result = agent.invoke({"messages": [("user", "Return order 42, it arrived broken, refund please")]})
result["structured_response"]                                      # → ReturnRequest instance

# (b) Plain model call, no agent
llm.with_structured_output(ReturnRequest).invoke("...")
```

**Note:** Use structured output for **routing, grading, extraction, API payloads**. Validate with Pydantic. It's the backbone of reliable agent control flow.

---

# Extra Examples (Interview Value)

## 16. Approval-Style HITL (Middleware)

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware

agent = create_agent(
    llm, [send_email, read_email],
    middleware=[HumanInTheLoopMiddleware(interrupt_on={
        "send_email": {"allowed_decisions": ["approve", "edit", "reject"]},   # risky tool needs a human
        "read_email": False,                                                   # safe tool runs freely
    })],
    checkpointer=InMemorySaver(),                                              # required
)
agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), cfg)       # ⚠️ decision payload shape
```

**Note:** Use `interrupt()` for **collecting information**. Use the middleware for **approving actions**. Newer versions allow conditional interrupts based on tool arguments.

## 17. Guardrail / Safety Middleware Stack

```python
from langchain.agents.middleware import (
    ModelCallLimitMiddleware, ToolCallLimitMiddleware, PIIMiddleware,   # ⚠️ names/params
)
agent = create_agent(
    llm, tools,
    middleware=[
        PIIMiddleware("email", strategy="redact"),                      # scrub PII before the model sees it
        ModelCallLimitMiddleware(run_limit=8),                          # cost/loop cap
        ToolCallLimitMiddleware(tool_name="search", run_limit=3),       # per-tool cap
    ],
)
```

**Note:** Middleware hooks run around model and tool calls. This is where policy, limits and redaction belong (OWASP LLM03 and LLM06).

## 18. Streaming

```python
for chunk in agent.stream({"messages": [("user", "Plan my trip")]}, cfg, stream_mode="updates"):
    print(chunk)                    # per-node state updates
# stream_mode: "messages" (tokens) | "updates" (node deltas) | "values" (full state) | "custom"
```

## 19. Resilience: Retries and Fallbacks

```python
robust = llm.with_retry(stop_after_attempt=3).with_fallbacks([backup_llm])   # primary → retry → fallback model
agent = create_agent(robust, tools)
```

## 20. Inspect State and Time-Travel (LangGraph)

```python
state = agent.get_state(cfg)                        # current snapshot (values, next node, interrupts)
for snap in agent.get_state_history(cfg): ...       # every checkpoint
agent.invoke(None, snap.config)                     # replay/resume from a past checkpoint
```

## 21. Observability (LangSmith)

```bash
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY=...        # every model/tool call and graph step is traced automatically
```

## 22. Testing Without a Real LLM

```python
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage

fake = GenericFakeChatModel(messages=iter([AIMessage(content="Order is SHIPPED")]))
test_chain = prompt | fake | StrOutputParser()      # deterministic unit tests for chains and nodes
```

## 23. Router Pattern (Classify, Then Branch)

```python
class Route(BaseModel):
    target: Literal["billing", "tech", "sales"]

def router(s):                                             # conditional-edge function
    return llm.with_structured_output(Route).invoke(s["messages"][-1].content).target

g.add_conditional_edges(START, router, ["billing", "tech", "sales"])
```

---

# Quick Interview Notes

| Topic | Remember |
|---|---|
| `create_agent` | LangChain v1 standard agent; returns a compiled LangGraph; replaces the older `create_react_agent` |
| Agent vs chain | Chain = fixed steps. Agent = model decides next step in a loop |
| Loop control | `recursion_limit`, counters in state, call-limit middleware |
| Reducers | `Annotated[list, operator.add]` merges parallel/updating state keys |
| `Send` | Dynamic fan-out; unknown branch count |
| `interrupt()` | Needs checkpointer + `thread_id`; resume with `Command(resume=...)`; node re-runs from the start |
| Checkpointer vs Store | Per-thread state vs cross-thread memory |
| Structured output | `response_format` (agent) or `with_structured_output` (model) |
| Sub-agent as tool vs handoff | Tool: supervisor keeps control. Handoff: specialist takes over |
| MCP | Standard way to plug external tools; tools are async; least-privilege tokens |
| Production checklist | Persistent checkpointer, call limits, HITL for risky tools, tracing, evals, tenant-filtered retrieval |
