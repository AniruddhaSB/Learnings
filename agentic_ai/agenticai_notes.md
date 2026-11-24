# What is an AI Agent & Agentic Design Patterns

Ref: Week 1 Day 2.

## 1. Three Definitions of an AI Agent
* **Autonomous Worker (Early/Broad):** AI systems that act independently on your behalf. Very `open ended` definition. (e.g., OpenAI Operator / GPT Agent booking a restaurant in a browser).
* **LLM-Controlled Workflow (Early 2025 – Anthropic / Hugging Face):** Instead of hardcoding `A → B → C`, an LLM outputs which step to take next, and surrounding code executes that decision.
* **LLM + Tools in a Loop (Late 2025 – Simon Willison / Industry Standard):** Calling an LLM repeatedly in a loop with access to external tools to achieve a goal(e.g., reading/writing Google Sheets, fetching market data) until a goal is achieved.

## 2. Key Engineering Mental Model
* **LLMs only predict tokens:** An LLM is just a statistical model predicting the next likely text—it cannot take actions on its own.
* **Your code is the agent:** The "agent" is the wrapper code you write to parse LLM outputs, trigger tools, and check if the goal is complete.

## 3. Agentic Systems: Workflows vs. Agents (Anthropic Framework)

| Feature | Agentic Workflows | Autonomous Agents |
| :--- | :--- | :--- |
| **Control Flow** | Predefined, chained code paths <br/> `LLM Controls the predefined worflow execution` | Open-ended, continuous LLM decisions `LLM Defines the process workflow and controls the execution` |
| **Predictability** | High; repeatable and easy to test in advance | Lower; dynamic loops (may need iteration caps - max 5 loops) |
| **Examples** | ChatGPT / Claude Deep Research (`clarify → search → synthesize`) Conversational Analytics / NLQ / Agentic RAG Systems | GPT Agent (Operator), Claude Code, Codex |
| **Best Use Case** | **Production / commercial systems** needing reliability | Complex, open-ended tasks where paths aren't fixed |

* **Practical Reality:** Many real-world systems sit in the gray area—mostly following a structured workflow with bounded agentic loops (e.g., max 5 iterations).


# Agentic AI Risks, Traps & Best Practices

Week 1, Day 2

## 1. Core Risk & How to Mitigate It
* **The Achilles' Heel (Unpredictability):** Agentic AI is `non-deterministic`—execution paths, final outputs, and API costs can vary on every run.
* **Mitigation 1 — Monitoring (Dev & Production):**
  * **Observability:** Capture detailed traces to inspect every LLM call and step.
  * **Business Evals:** Measure real-world commercial outcomes (e.g., leads generated, revenue closed).
  * **LLM-as-a-Judge:** Use an evaluator LLM pattern to score output quality automatically.
* **Mitigation 2 — Guardrails:** Wrapper/scaffolding code that validates agent inputs and outputs against rules before accepting results.

## 2. Two Common Agentic Traps to Avoid

| Trap | What It Looks Like | How to Fix It |
| :--- | :--- | :--- |
| **1. Solution-First Hype** | Saying *"I need a strategy/culture agent"* without defining a clear goal, resulting in believable but useless text. | **Start with a measurable business problem** (e.g., reducing employee attrition) and iterate against that metric. |
| **2. Anthropomorphizing** | Designing complex org-charts of agents (*Manager, Researcher, Trader*) because it mimics human teams. | **Start simple:** Use 1 LLM + 1 prompt + 1 goal. Split into multiple agents *only* if metrics prove better performance. |

## 3. Key Takeaways & Terminology
* **Don't Blame Hallucinations — Code for Them:** LLMs are statistical engines trained to generate *plausible* tokens, not guaranteed facts. An AI engineer's job is wrapping them in guardrails and evaluations to align predictions with business ROI.
* **"Agentic Engineer" (2 Meanings — Be Explicit):**
  1. An engineer who **uses coding agents** (e.g., Claude Code) to build software.
  2. An AI engineer who **builds AI agents** using code.

# The AI Agent Landscape & Agent Frameworks

Week 1, Day 4

## 1. The 4 Categories of the AI Agent Landscape
* **1. AI Builders:** Drag-and-drop platforms for technical and non-technical users to assemble agent workflows (e.g., `n8n, OpenAI AgentBuilder, CrewAI Studio, EleventLabs` for voice).
* **2. Agent Products:** End-user applications powered by built-in agent loops (e.g., `Claude Code, Anthropic Cowork, Claude Design, OpenClaw`).
* **3. Agent Runtimes:** Infrastructure platforms where agents are deployed, hosted, and interact in production:
  * *General Cloud:* `AWS Lambda / GCP Cloud Functions / Cloud Run` (since agents are ultimately just (containerized) code calling LLMs).
  * *Specialized Runtimes:* `AWS Bedrock AgentCore, Vertex AI Agent Engine`.
* **4. Agent Frameworks:** Code libraries and abstraction layers for developers to build agents fast (e.g., `OpenAI Agents SDK, CrewAI, LangGraph / LangChain, Google ADK, AWS Strands Agents`).

## 2. Under the Hood: What Agent Frameworks Actually Do
Frameworks are simply **helper utilities** that handle repetitive boilerplate so you can easily run an **agent loop** (`LLM + Tools in a loop to achieve a goal`):
* **Orchestration:** Gluing together and chaining multiple sequential or branching LLM calls.
* **Tool Calling & MCP:** Giving LLMs external capabilities (e.g., fetching stock prices) without manually wrestling with raw JSON schemas, plus **MCP (Model Context Protocol)** to easily plug in third-party tools.
* **Structured Outputs:** Prompting the LLM to emit formatted JSON and automatically parsing that text into clean **Python objects** your code can act on.

## 3. Choosing an Approach: The Framework Spectrum

| Approach | Examples | Pros & Cons |
| :--- | :--- | :--- |
| **No Framework (Raw Code)** | Pure Python + LLM API calls | **Best way to learn.** Hand-rolling your own agent loop exposes how simple (and slightly janky) the mechanics really are. |
| **Lightweight Frameworks** | **OpenAI Agents SDK**, **Google ADK**, **AWS Strands** | Minimal abstraction; gives developers maximum control over custom code and logic. |
| **Opinionated Frameworks** | **CrewAI** ("batteries-included"), **LangGraph** (enterprise structure) | Fast to build if you follow their prescribed patterns, but harder to fight against for custom edge cases. |

* **Key Takeaway:** Don't over-agonize over framework selection—they all solve the same core problem. Start without a framework to understand the fundamentals, then pick whichever library best fits your team's skills and control preferences.

# Tool Calling, Autonomy & Agent Loops
Week 1, Day 4 (Part 2)

## 1. Tool Calling (Function Calling): Illusion vs. Reality
* **The Illusion:** An LLM in the cloud magically connects to your computer and runs Python functions, SQL queries, or APIs on its own.
* **The Reality (Prompting + `if` Statements):**
  1. Your code sends the user's question + a list of available tool descriptions to the LLM.
  2. The LLM **does not run anything**—it simply outputs tokens requesting a tool (e.g., `"get_ticket_price Paris"`).
  3. **Your code** parses those tokens, executes the actual Python function/API locally, and sends the result back to the LLM in a follow-up call.
  4. The LLM generates the final answer for the user.

## 2. Why Do We Need an LLM for Tool Calling?
* **Natural Language → Discrete Actions:** Users don't speak in rigid function signatures.
* **Semantic Understanding:** The LLM bridges the gap by understanding intent—translating messy human phrasing (*"How much does it cost to go to Paris?"*) into an exact structured command (`get_ticket_price("Paris")`).

## 3. Demystifying "Autonomy" & The Agent Loop

| Concept | What It Sounds Like | What It Actually Is Under the Hood |
| :--- | :--- | :--- |
| **Autonomy** | Self-directed intelligence making independent choices (e.g., deciding to `move north`, then `move east`). | **Next-token prediction + code execution:** Prompting an LLM to pick from allowed options and having your code act on its text output. |
| **The Agent Loop** | An AI system continuously thinking and running tools by itself. | **A `while` loop in your code** that repeatedly calls the LLM, checks if it requested a tool, runs the tool, and feeds the output back until done. |

* **Core Takeaway:** There is no magic—LLMs only take **tokens in** and give **tokens out**. Your surrounding code is the loop, the tool runner, and the engine that turns token prediction into an agent.

## 4. Tool Call Demo
![alt text](02.tool_call.png)


# Context Engineering

## What it is?

* Replaces "prompt engineering" as the key skill Deciding all the information that goes into the LLM's context, 
* not just the prompt Includes tools and how outputs are interpreted
* Goal: best possible performance from the LLM

## Components of context

| Component | Meaning |
| :--- | :--- |
| System prompt / instructions | Overall framing of what the agent must do | 
| User prompt | Current message the LLM is responding to |
| Available tools |JSON descriptions of tools the LLM may call |
| Structured output | LLM must reply in a given JSON schema; code turns it into Python objects |
| RAG | Retrieve relevant info from a knowledge base and add it to the prompt |
| Short-term memory | Conversation history plus state (e.g. today's date) |
| Long-term memory| Info stored from prior conversations, usually accessed via tools

![alt text](03.context_engineering.png)

## Important Points about Context Components

* *Structured outputs*: will be used heavily for workflow manipulation using python code/objects
 * *RAG → Agentic RAG*: instead of one-time retrieval up front, give the agent tools to find info itself - Agentic RAG is becoming more popular now
* *Short-term memory* = just the user/assistant message history plus state
* *Long-term memory* = extra info from past interactions, typically via lookup tools (e.g. text search, user preferences)
* *Note:* Categories overlap; the boundaries are loose, not strict rules

# Tool Demo - 

## Progress tracking agent tool

* A Checklist tool to cause and track multiple tool calls
* Tool 1: checklist items - basically a list
* tool 2: completed items - basically a equivalent bool list to track progress for each step /item
* *System Prompt:* to build a checklist items (plan) first and then execute each step sequencially. 
* *tools:* Both checklist and completion are registered as tools while making LLM call.
* It help track visible progress of the execution.
* If checklist if fixed - Agentic Workflow.
* If LLM builds a checklist - Agentic AI.
* [Code](https://github.com/AniruddhaSB/AgenticAI/blob/main/1_foundations/5_extra.ipynb)

