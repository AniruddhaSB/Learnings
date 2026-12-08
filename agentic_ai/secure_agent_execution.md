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

* Zero Trust:
    * **Validate user input to metigate Prompt Injection** (hidden instructions to hijack system behaviour by manipulating LLM instructions) - e.g. Using Model armor.
    * Do not trust external user input like file / wepage url etc too. i.e. - metigate indirect prompt injection too.
    * Always authenticate the user request. e.g. OAuth 2.0 / JWT baed authentication.
    * Use Auth tokens with small TTL.
    * Do not rely on LLM to apply authorization. Use your own custom code / logic to authorize before LLM call. e.g. - Embed authorization details in chunks while embedding, store as metadata and filter at the time of retrieval. 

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
    * If HITL is not needed - then make sure to have rollback plan / strategy in place too.

* Avoid Security Misconfiguration (OWASP Web top 10)
    * Do not use system defaults, that a security risk e.g. - pgvector admin password / default SQL lite creds / Redis creds etc.

* Run Static Code Analyser:
    * Check and improve code maintainabiity index.
    * Low coupling high cohesion code.
    * Reduce cyclomatic complexity for large functions.
    * Add unit tests to moc the behaviours and test to ensure functional correctness.
    * Automate code redability improvements with black / git precommit hooks etc.

* Run Security scan:
    * Zap Scan - From OWASP
    * Security scan / hotspots by SonarQube
    * Snyk - for Ci-CD pipeline integratio

* Observability:
    * Log every major step / action / decision taken by AI Agents.
    * Have a unique key like thread_id/trace_id to trace the entire workflow execution steps.
    * Integrate with SIEM like Splunk to review logs / generate operational metrics and alerts.
    * Run RAGAS metrics to identify drift / performance degrade.
