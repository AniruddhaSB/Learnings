# OpenAI Agents SDK — Python Notes

> **Purpose:** Fast reference for building, running, streaming, tracing, guarding, and orchestrating AI agents.
>
> **Python:** 3.10+

![OpenAI Agents SDK orchestration diagram](https://cdn.openai.com/API/docs/images/orchestration.png)

*Image: official OpenAI Agents SDK image, [OpenAI Agents SDK repository](https://github.com/openai/openai-agents-python).*

---

## 1. Install

### Base package

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install openai-agents
```

### Optional extras

```bash
pip install "openai-agents[litellm]"   # Third-party LiteLLM adapter
pip install "openai-agents[any-llm]"   # Third-party Any-LLM adapter
pip install "openai-agents[voice]"
pip install "openai-agents[redis]"
pip install "openai-agents[docker]"
```

### API key

```bash
export OPENAI_API_KEY="sk-..."
```

PowerShell:

```powershell
$env:OPENAI_API_KEY = "sk-..."
```

**No OpenAI model needed:**

- Use an OpenAI-compatible provider.
- Use LiteLLM or Any-LLM.
- Set a tracing key separately when needed.
- Disable tracing if you do not want trace export.

---

## 2. Mental model

```mermaid
flowchart LR
    U[User input] --> R[Runner]
    R --> A[Agent]
    A --> M[LLM]
    A -->|Calls| T[Tools]
    A -->|Delegates| H[Handoff or agent tool]
    A --> G[Guardrails]
    R --> O[RunResult]
    R --> X[Traces and spans]
```

**Short flow**

1. Create an `Agent`.
2. Give it instructions.
3. Add tools, guardrails, and handoffs.
4. Run it with `Runner`.
5. Read `RunResult.final_output`.

---

## 3. Core vocabulary

| Term | What it is | Why it matters | Small example |
|---|---|---|---|
| **Agent** | Instructions plus model, tools, handoffs, and guardrails. | Defines a specialist or general assistant. | `Agent(name="Tutor", instructions="Teach clearly.")` |
| **Runner** | Executes the agent loop. | Calls the model, tools, and handoffs until completion or a limit. | `await Runner.run(agent, "Explain entropy")` |
| **RunResult** | Final result of a non-streaming run. | Gives final output and new run items. | `result.final_output` |
| **RunResultStreaming** | Live result object for streaming. | Lets the app consume events while work proceeds. | `Runner.run_streamed(agent, "Write a poem")` |
| **Tool** | Action an agent can invoke. | Lets agents read data or change systems. | `@tool` Python function |
| **Hosted tool** | Tool executed by OpenAI on OpenAI infrastructure. | Reduces application tool code. | Web search, file search |
| **Function tool** | Local Python function exposed to the model. | Best for APIs, databases, and app actions. | `@tool def lookup_order(id: str) -> str` |
| **Agent as tool** | Nested agent invoked as a normal tool. | Outer agent stays in control. | `specialist.as_tool(...)` |
| **Handoff** | Transfer of ownership to another agent. | Specialist takes over the conversation. | `triage_agent.handoffs = [refund_agent]` |
| **Handoff object** | Custom handoff configuration. | Overrides names, callbacks, schemas, filtering. | `handoff(refund_agent, on_handoff=log_handoff)` |
| **Input guardrail** | Checks initial user input. | Blocks unsafe or out-of-scope requests early. | Math-homework blocker |
| **Output guardrail** | Checks the final agent output. | Prevents unsafe or wrong final responses. | Reject sensitive output |
| **Tool guardrail** | Checks function-tool input or output. | Protects individual actions, including nested workflows. | Block API keys in tool arguments |
| **Tripwire** | Guardrail failure signal. | Raises a typed exception and stops work. | `InputGuardrailTripwireTriggered` |
| **Context** | Data and dependencies local to the app. | Shared with tools and hooks; not automatically sent to the LLM. | `RunContextWrapper[AppContext]` |
| **Instructions** | System/developer-level behavior text. | Defines role, rules, style, and output expectations. | `"Answer in 3 bullets."` |
| **Session** | SDK-managed conversation history. | Keeps multi-turn context automatically. | `session=SQLiteSession(...)` |
| **RunConfig** | Per-run settings. | Controls tracing, providers, tool execution, and limits. | `RunConfig(tracing_disabled=True)` |
| **Trace** | End-to-end run record. | Groups model calls, tools, handoffs, and guardrails. | One user task |
| **Span** | One timed operation inside a trace. | Gives timing and nested event details. | Agent span, generation span |
| **Hook** | Lifecycle callback. | Logs, observes usage, or prepares data at lifecycle points. | `on_agent_start`, `on_tool_end` |
| **MCP** | Model Context Protocol server. | Exposes external tools with standard protocols. | Database or ticket MCP server |
| **Structured output** | Pydantic or dataclass result shape. | Makes the agent output typed and validated. | `output_type=MyResult` |

---

## 4. First runnable agent

```python
import asyncio
from agents import Agent, Runner

agent = Agent(
    name="History tutor",
    instructions="Explain history clearly in 3 short bullets.",
)

async def main():
    result = await Runner.run(
        agent,
        "When did the Roman Empire fall?",
    )
    print(result.final_output)

asyncio.run(main())
```

### Run methods

| Method | Use | Result |
|---|---|---|
| `Runner.run()` | Normal async app | `RunResult` |
| `Runner.run_sync()` | Script or notebook | `RunResult` |
| `Runner.run_streamed()` | Live UI or progress | `RunResultStreaming` |

```python
from agents import Runner

result = Runner.run_sync(agent, "Explain Roman succession.")
print(result.final_output)
```

---

## 5. Tools

### Function tool

```python
from agents import Agent, Runner
from agents.decorators import tool

@tool
def weather(city: str) -> str:
    """Get the weather for a city."""
    return f"Sunny, 24C, in {city}"

agent = Agent(
    name="Travel agent",
    instructions="Use weather when the user asks about weather.",
    tools=[weather],
)

result = Runner.run_sync(agent, "Weather in Lisbon?")
print(result.final_output)
```

**Tool best practices**

- Write precise names.
- Write precise docstrings.
- Use typed parameters.
- Validate authorization inside tool code.
- Use tool guardrails for sensitive tool actions.

### Agent as tool

```python
from agents import Agent

spanish = Agent(
    name="Spanish translator",
    instructions="Translate text into natural Spanish.",
)

orchestrator = Agent(
    name="Translator",
    instructions="Delegate translations; keep the overall answer concise.",
    tools=[
        spanish.as_tool(
            tool_name="translate_to_spanish",
            tool_description="Translate the user's text into Spanish.",
        )
    ],
)
```

---

## 6. Streaming

### Responses-style streaming

```python
import asyncio
from agents import Agent, Runner
from openai.types.responses import ResponseTextDeltaEvent

agent = Agent(name="Joker", instructions="Tell short jokes.")

async def main():
    result = Runner.run_streamed(agent, "Tell me 3 jokes.")

    async for event in result.stream_events():
        if event.type == "raw_response_event":
            if isinstance(event.data, ResponseTextDeltaEvent):
                print(event.data.delta, end="", flush=True)

asyncio.run(main())
```

### High-level streaming events

```python
async for event in result.stream_events():
    if event.type == "agent_updated_stream_event":
        print("Agent:", event.new_agent.name)
    elif event.type == "run_item_stream_event":
        print("Item:", event.name)
```

**Raw events**

- Token-level.
- Provider-specific.
- Best for incremental text.

**High-level events**

- Agent changed.
- Tool called.
- Tool output produced.
- Message output produced.
- Best for progress UI.

**Important:** Keep consuming `stream_events()` until it finishes. The run may still be finalizing session state or approvals after visible tokens stop.

---

## 7. Chat and model clients

### Recommended: OpenAI Responses model

Use a model name string. The SDK chooses the Responses model path by default.

```python
from agents import Agent

agent = Agent(
    name="Assistant",
    model="gpt-5-mini",
)
```

### OpenAI Chat Completions client

```python
from agents import Agent, AsyncOpenAI, OpenAIChatCompletionsModel

client = AsyncOpenAI(
    api_key="sk-openai-...",
)

model = OpenAIChatCompletionsModel(
    model="gpt-5-mini",
    openai_client=client,
)

agent = Agent(name="Chat assistant", model=model)
```

### OpenAI-compatible custom provider

```python
from agents import Agent, AsyncOpenAI, OpenAIChatCompletionsModel

client = AsyncOpenAI(
    api_key="provider-key",
    base_url="https://provider.example/v1",
)

model = OpenAIChatCompletionsModel(
    model="provider-model-name",
    openai_client=client,
)

agent = Agent(name="Provider assistant", model=model)
```

### LiteLLM provider

```bash
pip install "openai-agents[litellm]"
```

```python
from agents import Agent
from agents.extensions.models.litellm_model import LitellmModel

agent = Agent(
    name="Claude assistant",
    model=LitellmModel(
        model="anthropic/claude-sonnet-4-5",
        api_key="provider-key",
    ),
)
```

> Adapter support is beta. Tool calling and structured outputs vary by provider.

---

## 8. Agent-to-agent orchestration

```mermaid
flowchart TD
    R[Your app] -->|Own control flow| O1[Run Agent A]
    O1 -->|Inspect result| D{Branch}
    D -->|Need B| O2[Run Agent B]
    D -->|Need C| O3[Run Agent C]
    O2 --> F[Merge outputs]
    O3 --> F

    L[Your app starts triage agent] -->|LLM decides| H{Delegation pattern}
    H -->|Agent stays in control| AT[Agent as tool]
    H -->|Specialist takes control| HO[Handoff]
```

## 8.1 App-owned orchestration

**What happens:** Python decides every step.

```python
from agents import Agent, Runner

classifier = Agent(
    name="Classifier",
    instructions="Return exactly billing or technical.",
)

billing = Agent(name="Billing", instructions="Resolve billing questions.")
technical = Agent(name="Technical", instructions="Resolve technical questions.")

classification = Runner.run_sync(classifier, "I was charged twice.")
category = classification.final_output.strip().lower()

if category == "billing":
    result = Runner.run_sync(billing, "I was charged twice.")
else:
    result = Runner.run_sync(technical, "I was charged twice.")

print(result.final_output)
```

**Use when**

- Fixed workflow.
- Strong audit needs.
- Explicit authorization.
- Predictable retry behavior.
- Known branches and data flow.

**Avoid when**

- Routing is highly dynamic.
- The LLM needs to choose tools repeatedly.

---

## 8.2 LLM-orchestrated agent as tool

**What happens:** Outer agent invokes nested agents.

**Control flow**

- Outer agent remains active.
- Nested agent performs one bounded task.
- Nested result returns to the outer agent.
- Outer agent can synthesize or call more tools.

**Use when**

- The user requests multiple specialist tasks.
- The orchestrator must combine answers.
- Ownership should remain with one agent.
- The nested agent should not take over the conversation.

---

## 8.3 LLM-orchestrated handoff

**What happens:** The specialist becomes the active agent.

```python
from agents import Agent

billing = Agent(
    name="Billing agent",
    handoff_description="For charges, invoices, and refunds.",
    instructions="Resolve billing cases.",
)

technical = Agent(
    name="Technical agent",
    handoff_description="For product errors and debugging.",
    instructions="Diagnose technical failures.",
)

triage = Agent(
    name="Triage",
    instructions="Route each request to the correct specialist.",
    handoffs=[billing, technical],
)
```

**Use when**

- Conversation ownership should move.
- Specialist prompts should replace the general prompt.
- The specialist should finish the conversation.
- Routing is one-time or domain-oriented.

**Handoff details**

- Handoffs are represented as model tool calls.
- Default transfer tool: `transfer_to_<agent_name>`.
- Add `handoff_description` to guide routing.
- Use `handoff(...)` for callback, input schema, filter, or name overrides.
- Input guardrails apply to the first agent in the chain.
- Output guardrails apply to the final agent.

---

## 8.4 Comparison

| Pattern | Who chooses | Who owns answer | State | Best use |
|---|---|---|---|---|
| **App-owned code** | Your Python | Your merge logic | Explicit variables | Deterministic pipelines |
| **Agent as tool** | Outer LLM | Outer agent | Tool result returns to outer agent | Delegated subtasks |
| **Handoff** | Triage LLM | Receiving specialist | Specialist becomes active | Domain takeover |

### Key similarities

- All support specialist agents.
- All can use tools and traces.
- All need clear prompt boundaries.
- All can be combined in one workflow.

### Key differences

- **App-owned:** least model flexibility, most control.
- **Agent tool:** nested execution, outer synthesis.
- **Handoff:** transfer ownership, specialist finish.

---

## 9. Guardrails

```mermaid
flowchart LR
    I[User input] --> IG{Input guardrail}
    IG -->|Allowed| A[Agent]
    IG -->|Tripwire| STOP1[Raise input exception]
    A -->|Calls| TG{Tool guardrails}
    TG -->|Allowed| TOOL[Execute tool]
    TG -->|Rejected| STOP2[Stop or replace]
    TOOL --> A
    A --> OG{Output guardrail}
    OG -->|Allowed| O[Final output]
    OG -->|Tripwire| STOP3[Raise output exception]
```

### Input guardrail example

```python
from pydantic import BaseModel
from agents import Agent, GuardrailFunctionOutput, RunContextWrapper
from agents.decorators import input_guardrail

class SafetyResult(BaseModel):
    unsafe: bool

guardrail_agent = Agent(
    name="Safety classifier",
    instructions="Return unsafe=true for requests enabling real harm.",
    output_type=SafetyResult,
)

@input_guardrail
async def safety_guardrail(
    ctx: RunContextWrapper,
    agent: Agent,
    input,
) -> GuardrailFunctionOutput:
    from agents import Runner
    result = await Runner.run(guardrail_agent, input, context=ctx.context)
    return GuardrailFunctionOutput(
        output_info=result.final_output,
        tripwire_triggered=result.final_output.unsafe,
    )
```

### Execution modes

| Mode | Behavior | When to use |
|---|---|---|
| Parallel input guardrail | Runs with the agent | Lower latency |
| Blocking input guardrail | Runs before the agent | Prevent side effects and token spend |
| Output guardrail | Runs after final output | Final response checks |
| Tool input guardrail | Runs before tool execution | Protect actions and arguments |
| Tool output guardrail | Runs after tool execution | Redact or reject tool results |

**Guardrail caveats**

- Parallel checks may allow some work before the tripwire completes.
- Blocking checks prevent the agent from starting.
- Input guardrails run only for the first agent.
- Output guardrails run only for the final agent.
- Tool guardrails wrap custom function tools.

---

## 10. Hooks and lifecycle events

### Run hooks

Observe the whole workflow.

```python
from agents import RunHooks

class LoggingHooks(RunHooks):
    async def on_agent_start(self, context, agent):
        print("Agent start:", agent.name)

    async def on_llm_end(self, context, agent, response):
        print("LLM end:", agent.name)

    async def on_agent_end(self, context, agent, output):
        print("Usage:", context.usage)
```

```python
from agents import Runner

result = await Runner.run(agent, "Hello", hooks=LoggingHooks())
```

### Agent hooks

Attached to one agent.

```python
agent = Agent(name="Assistant", hooks=LoggingHooks())
```

**Use hooks for**

- Metrics.
- Logs.
- Usage reporting.
- Prefetching.
- Event correlation.
- Human review notifications.

**Do not use hooks for**

- Main business branching.
- Security authorization.
- Replacing guardrails.
- Durable transaction guarantees.

---

## 11. Context

### Local context

Available to tools, hooks, and callbacks.

```python
from dataclasses import dataclass
from agents import Agent, RunContextWrapper, Runner
from agents.decorators import tool

@dataclass
class AppContext:
    user_id: str
    db: object

@tool
def get_profile(ctx: RunContextWrapper[AppContext]) -> str:
    """Return the profile for the current user."""
    return f"Profile for {ctx.context.user_id}"

agent = Agent(name="Support", tools=[get_profile])

result = await Runner.run(
    agent,
    "Get my profile",
    context=AppContext(user_id="u-123", db=object()),
)
```

**Local context**

- Not automatically sent to the LLM.
- Shared with tools and hooks.
- Keep dependencies and mutable app state here.

### LLM context

Send to the model through:

- `instructions`
- `Runner.run(input=...)`
- Function tools
- Retrieval or search tools
- Sessions or conversation continuation

---

## 12. Sessions and memory

### SDK session

```python
# from agents.extensions.memory import SQLiteSession
# session = SQLiteSession("support.db", session_id="user-123")

result = await Runner.run(
    agent,
    "My name is Ana.",
    # session=session,
)
```

### Manual history

```python
first = await Runner.run(agent, "My name is Ana.")

second = await Runner.run(
    agent,
    first.to_input_list() + [
        {"role": "user", "content": "What is my name?"}
    ],
)
```

**Memory choices**

| Choice | Use |
|---|---|
| Manual `to_input_list()` | Full app control |
| `Session` | SDK-managed local history |
| `conversation_id` / `previous_response_id` | OpenAI-managed server continuation |

Do not combine a `Session` with run-level OpenAI server continuation in the same run.

---

## 13. Tracing and observability

```mermaid
flowchart TD
    A[Runner run] --> T[Trace]
    T --> S1[Agent span]
    T --> S2[Generation span]
    T --> S3[Tool span]
    T --> S4[Guardrail span]
    T --> S5[Handoff span]
    S1 --> D[OpenAI Traces dashboard]
    S2 --> D
    S3 --> D
    S4 --> D
    S5 --> D
```

**Tracing facts**

- Built into the framework.
- Enabled by default.
- Records agent runs, model generations, tools, handoffs, guardrails, and custom spans.
- The trace dashboard view is described as free.
- Non-OpenAI models can export to the OpenAI trace dashboard.
- A tracing key can be used separately from model-provider billing.
- With a zero model balance, tracing itself should not require inference charges.
- Other model provider usage may still be billed by that provider.
- Tracing is unavailable for ZDR organizations.

### Disable tracing

```bash
export OPENAI_AGENTS_DISABLE_TRACING=1
```

```python
from agents import set_tracing_disabled

set_tracing_disabled(True)
```

### Protect sensitive trace data

```python
from agents import RunConfig

run_config = RunConfig(
    tracing={"include_sensitive_data": False},
)
```

Sensitive trace data is on by default. Generation spans and function spans may contain inputs and outputs.

### Custom trace name

```python
from agents import Agent, Runner, trace

agent = Agent(name="Assistant")

with trace("Customer support request", group_id="chat-123"):
    result = await Runner.run(agent, "Help me.")
```

### Non-OpenAI model plus tracing

```python
import os
from agents import Agent, set_tracing_export_api_key
from agents.extensions.models.litellm_model import LitellmModel

set_tracing_export_api_key(os.environ["OPENAI_API_KEY"])

agent = Agent(
    name="Third-party assistant",
    model=LitellmModel(
        model="anthropic/claude-sonnet-4-5",
        api_key=os.environ["ANTHROPIC_API_KEY"],
    ),
)
```

**Use other observability tools**

```python
from agents import add_trace_processor

# Add W&B, Phoenix, Langfuse, MLflow, or another processor.
# Replacement also available: set_trace_processors([...])
```

---

## 14. Open-source and provider agnostic

OpenAI Agents SDK Python is open source.

**Repository:** https://github.com/openai/openai-agents-python

**Three provider integration levels**

| Level | Mechanism | Use |
|---|---|---|
| OpenAI compatible | `AsyncOpenAI(base_url=...)` | Any API with compatible endpoint |
| SDK model adapter | `OpenAIChatCompletionsModel` or `OpenAIResponsesModel` | Per-agent or per-run models |
| Third-party adapter | LiteLLM or Any-LLM | Many providers and routers |

```mermaid
flowchart LR
    SDK[Agents SDK] --> O[OpenAI]
    SDK --> C[Chat Completions compatible]
    SDK --> L[LiteLLM]
    SDK --> A[Any-LLM]
    C --> P1[Groq-compatible provider]
    C --> P2[Custom gateway]
    L --> P3[Anthropic]
    L --> P4[Vertex AI]
    L --> P5[Bedrock]
    A --> P6[Other providers]
```

### Single client as global default

```python
from agents import (
    Agent,
    AsyncOpenAI,
    OpenAIChatCompletionsModel,
    set_default_openai_client,
)

client = AsyncOpenAI(
    api_key="provider-key",
    base_url="https://provider.example/v1",
)

set_default_openai_client(
    client,
    use_for_tracing=False,
)

model = OpenAIChatCompletionsModel(
    model="provider-model",
    openai_client=client,
)

agent = Agent(name="Custom provider agent", model=model)
```

### Per-agent model

```python
triage = Agent(name="Triage", model="gpt-5-mini")

specialist = Agent(
    name="Specialist",
    model=OpenAIChatCompletionsModel(
        model="provider-model",
        openai_client=client,
    ),
)
```

---

## 15. Framework hooks and app integration

| Surface | Purpose | Example |
|---|---|---|
| `Runner.run` | Main agent loop | API endpoint |
| `Runner.run_streamed` | Live event stream | WebSocket or SSE |
| `RunHooks` | Whole-run lifecycle | Metrics |
| `AgentHooks` | Per-agent lifecycle | Agent logging |
| `RunContextWrapper` | App dependencies | Database, identity |
| `guardrails` | Safety and validation | Policy checks |
| `trace()` | Group multiple runs | Conversation workflow |
| `custom_span()` | Add app-specific events | Billing lookup |
| `add_trace_processor()` | Send traces elsewhere | Langfuse, MLflow |

---

## 16. Structured output

```python
from pydantic import BaseModel
from agents import Agent, Runner

class TicketResult(BaseModel):
    category: str
    summary: str
    priority: int

agent = Agent(
    name="Ticket classifier",
    instructions="Classify support tickets.",
    output_type=TicketResult,
)

result = Runner.run_sync(agent, "Cannot log in after password reset.")
print(result.final_output.category)
print(result.final_output.priority)
```

---

## 17. Human-in-the-loop

Use approvals for consequential actions.

```python
# Pattern:
# 1. Runner returns result.interruptions.
# 2. Convert with result.to_state().
# 3. Approve or reject.
# 4. Resume Runner.run(...) or Runner.run_streamed(...).
```

Good for:

- Payments.
- Account deletion.
- External publishing.
- Production changes.
- Restricted database writes.

---

## 18. Architecture checklist

```mermaid
flowchart TD
    C1[Need deterministic branches?] -->|Yes| CODE[App-owned orchestration]
    C1 -->|No| C2[Need specialist answer to return?]
    C2 -->|Yes| TOOL[Agent as tool]
    C2 -->|No| HANDOFF[Handoff]

    C3[Need block unsafe work?] --> GR[Blocking input guardrail]
    C4[Need check side-effect tools?] --> TG[Tool guardrails]
    C5[Need observe workflow?] --> TR[Tracing]
    C6[Need memory?] --> MEM[Session or run history]
```

**Production defaults**

- Start with one agent.
- Add tools before adding agents.
- Add one specialist when ownership differs.
- Use handoffs for takeover.
- Use agent tools for synthesis.
- Use app code for critical branches.
- Add blocking guardrails to expensive or risky steps.
- Add tool guardrails to sensitive actions.
- Enable tracing.
- Redact sensitive trace fields.
- Set `max_turns`.
- Persist approval and session state.
- Test provider capability gaps.

---

## 19. Official references

- [Agents SDK overview](https://developers.openai.com/api/docs/guides/agents/sdk)
- [Python SDK repository](https://github.com/openai/openai-agents-python)
- [Quickstart](https://openai.github.io/openai-agents-python/quickstart/)
- [Agents](https://openai.github.io/openai-agents-python/agents/)
- [Running agents](https://openai.github.io/openai-agents-python/running_agents/)
- [Streaming](https://openai.github.io/openai-agents-python/streaming/)
- [Tools](https://openai.github.io/openai-agents-python/tools/)
- [Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
- [Guardrails](https://openai.github.io/openai-agents-python/guardrails/)
- [Lifecycle hooks](https://openai.github.io/openai-agents-python/agents/#lifecycle-events-hooks)
- [Tracing](https://openai.github.io/openai-agents-python/tracing/)
- [Models and providers](https://openai.github.io/openai-agents-python/models/)
- [LiteLLM adapter](https://openai.github.io/openai-agents-python/models/#litellm)
- [Sessions](https://openai.github.io/openai-agents-python/sessions/)
- [Context](https://openai.github.io/openai-agents-python/context/)

**Note:** SDK APIs evolve quickly. Pin versions for production. Validate provider-specific capabilities.