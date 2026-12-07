# Risk

* AI agents need access to external APIs. 
* But simply giving an LLM direct API credentials leads to security risks like Excessinve Agency, System Prompt Leakage

# 4 pillars of Security

![alt text](Agentic_Security_4_pillars.png)

# Traditional setup (SaaS Apps) - 

* Your backend calls an API in a predictable, controlled flow.
* You decide which endpoint to call, in what order, and **with which credentials**. 
* The code path is deterministic.

# Agentic Systems

* Multiple AI agents.
* Each with differnet tools.
* Tools call APIs / External integrations to pull data etc.
* So tool calls have to be secured.
* Agent owns the tool. At the time of creation, we register tools available with the agent.
* LLM decide - 
    * which tool to call (based of tool description/doc string).
    * Tool inputs.
    * Handle output from tool (tool_result)
* So which tool will get callled is non deterministic.
* But tool => 
    * local python functions (@tool in LG / @function_tool in OAI SDK / @FunctionTool in Google ADK)
    * So we own it.

# Secure Agentic Workflow / Best practices - 

* Service Account:
    * Do not use 1 single service account for all agents having elevated access.
    * Instead use seperate Agent Identity

* Interface Segrigation (from SOLID)
    * Do not have a single agent with too many and irrelevant tools.
    * If agent is to get work item details it can consume multiple APIs like Rally, Confluence etc with differet tools.
    * But do not over burdon the agent to also looks at code repos like git. Better to have seperate agent for it.
    * More than 10 tools - prefer MCP Server.  

* Human In The Loop
    * HITL for costly / irreversible / consequncial decisions

* Have Rollback Strategy / Plan
    * As the anticipated actions by agent are well planned.
    * If HITL is not needed - then make sure to have rollback plan / strategy too.

* Run Static Code Analyser / Avoid Misconfiguration (OWASP Web top 10)
    * Do not use system default