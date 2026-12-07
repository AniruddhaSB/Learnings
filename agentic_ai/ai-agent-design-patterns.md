# Common Design Patterns for AI Agents (Python)

Quick visual reference. The diagrams show common building blocks; real systems often combine several patterns.

| Pattern | One-liner | Example system |
|---|---|---|
| ReAct | Choose an action, observe the result, and decide what to do next. | Customer service returns bot |
| Tool use / function calling | Let the model select from validated application functions. | AI email assistant |
| Planner–executor | Break a goal into steps, then carry them out and check progress. | Project management agent |
| Router / specialist selection | Send each request to the best-suited agent or workflow. | Support chatbot routing to specialists |
| Retrieval-augmented generation (RAG) / memory | Find relevant information and use it to ground the response. | Internal documentation chatbot |
| Reflection / critic | Check a draft, revise issues, and return a reviewed result. | AI code reviewer |
| Multi-agent delegation | Split work among focused agents and combine their findings. | Market research report system |
| Human approval / guarded actions | Require human confirmation before consequential actions. | HR offer approval assistant |

## 1. ReAct: reason, act, observe

The agent alternates between choosing an action and using its result to decide what to do next.

```mermaid
flowchart LR
    U[User request] --> A[Agent]
    A -->|tool call| T[Tool]
    T -->|observation| A
    A -->|final response| U
```

```text
Python shape: while not done: action = agent.decide(state); state = execute(action)
```

**Real-world example:** A customer service bot receives "I want to return my order." It searches for the order (action), reads the return policy (observes), then decides whether to offer a refund or exchange (reason again). After the customer chooses, it confirms the action and updates inventory. Each step informs the next decision, creating a natural conversation flow.

## 2. Tool use / function calling

Expose a small set of typed functions. The model selects a tool; application code validates and executes it.

```mermaid
flowchart LR
    M[Model] -->|name + arguments| V[Validate]
    V --> X[Execute tool]
    X --> R[Return result to model]
```

```text
Python shape: tools = {"search": search, "lookup": lookup}
```

**Real-world example:** An AI email assistant has tools like `send_email`, `check_calendar`, and `create_draft`. When a user says "Send a meeting recap to the team," the model selects `send_email`, validates recipients and content, then executes it. By restricting to a predefined toolset with type checking, you prevent the model from making unauthorized API calls or malformed requests.

## 3. Planner–executor

Separate deciding the steps from carrying them out. Useful for multi-step work; keep plans bounded and re-check results.

```mermaid
flowchart LR
    G[Goal] --> P[Planner]
    P -->|steps| E[Executor]
    E -->|progress / result| P
    E --> O[Outcome]
```

```text
Python shape: plan = planner(goal); results = [executor(step) for step in plan]
```

**Real-world example:** A project management agent receives "Build a landing page by Friday." The planner breaks this into steps: design mockup, write copy, set up hosting, deploy to production. The executor tackles each step, reporting back. If the design step fails, the planner re-evaluates—possibly moving the launch date or changing the approach. This separation keeps long workflows organized and adaptable.

## 4. Router / specialist selection

Route each request to the best prompt, model, or specialized agent instead of using one general path.

```mermaid
flowchart TD
    I[Input] --> R{Router}
    R -->|coding| C[Coding agent]
    R -->|research| S[Research agent]
    R -->|other| G[General agent]
    C --> O[Response]
    S --> O
    G --> O
```

```text
Python shape: handler = routes[classify(request)]; return handler(request)
```

**Real-world example:** A support chatbot detects request type: technical issues go to a coding specialist with debugging tools, billing questions route to an accounting expert with access to transaction data, and general inquiries use a standard agent. This ensures each request gets handled by the most capable path, reducing errors and improving response quality compared to one generic handler.

## 5. Retrieval-augmented generation (RAG) / memory

Retrieve relevant documents or saved context, then provide that context to the agent. Treat retrieved content as untrusted input.

```mermaid
flowchart LR
    Q[Question] --> E[Embed / search]
    K[(Knowledge store)] --> E
    E --> D[Relevant context]
    D --> A[Agent]
    Q --> A
    A --> R[Grounded response]
```

```text
Python shape: context = retriever.search(query); answer = agent.respond(query, context)
```

**Real-world example:** An internal documentation chatbot receives "What's our refund policy?" It searches a knowledge base for relevant docs, retrieves the company's refund procedures, and provides that context to the agent. The agent grounds its answer in real company data, avoiding hallucinated policies. Without retrieval, the agent might invent plausible-sounding rules that contradict actual policy.

## 6. Reflection / critic

Use a separate check to find omissions or errors before returning an answer. Add a retry limit to avoid endless loops.

```mermaid
flowchart LR
    A[Agent draft] --> C[Critic / checks]
    C -->|revise| A
    C -->|pass| F[Final response]
```

```text
Python shape: for _ in range(max_revisions): draft = revise(draft, critique(draft))
```

**Real-world example:** An AI code reviewer generates a code review comment, then a critic checks: "Does this feedback reference a specific line? Is the suggestion correct? Does it misunderstand the architecture?" If checks fail, the agent revises its comment. After 3 passes or a full review pass, it's sent. This ensures your agents catch their own mistakes before users see incomplete or incorrect advice.

## 7. Multi-agent delegation

Split a task among focused agents and combine their outputs. Define ownership and a merge step to reduce duplicated or conflicting work.

```mermaid
flowchart TD
    T[Task] --> O[Orchestrator]
    O --> A[Agent A]
    O --> B[Agent B]
    O --> C[Agent C]
    A --> M[Merge / synthesize]
    B --> M
    C --> M
    M --> R[Result]
```

```text
Python shape: findings = await gather(*(agent.run(task) for agent in agents))
```

**Real-world example:** A content research task is split among specialists: one agent researches market trends, another gathers competitor data, and a third checks recent regulations. All run in parallel, then results merge into a single report with clear sections for each topic. This is faster and reduces duplication compared to one agent trying to cover everything.

## 8. Human approval / guarded actions

Pause for confirmation before consequential actions. Keep permissions, validation, and audit logging outside the model.

```mermaid
flowchart LR
    A[Agent proposes action] --> G[Policy / validation]
    G --> H{Approval needed?}
    H -->|yes| U[Human review]
    U -->|approve| X[Execute]
    U -->|reject| A
    H -->|no| X
    X --> L[Audit result]
```

```text
Python shape: if policy.requires_approval(action): await approval.request(action)
```

**Real-world example:** An HR bot identifies a candidate and proposes an offer letter, but policy flags offers over $150k as requiring manager approval. The bot pauses, sends the draft to the hiring manager for review, then executes only after approval. If rejected, the bot refines the offer or asks for more information. All decisions are logged for compliance auditing.

## Putting patterns together

```mermaid
flowchart LR
    Q[Request] --> R[Router]
    R --> P[Planner]
    P --> A[ReAct agent]
    A <--> T[Tools]
    A <--> K[(RAG / memory)]
    A --> C[Critic]
    C -->|revise| A
    C -->|pass| H[Approval gate]
    H --> O[Response / action]
```

**Practical defaults:** start with one agent and a few typed tools; add retrieval for knowledge grounding, approval for consequential actions, and planning or delegation only when simpler flows are insufficient.