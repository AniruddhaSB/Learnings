# MCP Authorization: Quick Notes

> Source: 10 min YouTube Video - [
What Is MCP Authorization? MCP Auth 101 for Developers](https://www.youtube.com/watch?v=m-za1tPErGk)

Authorization is **optional** in the MCP spec, but when used it is built on **OAuth 2.1**.

---

## 1. The Three Players

```mermaid
flowchart LR
    subgraph Host["Host App (Claude, VS Code, Cursor)"]
        C["MCP Client"]
    end
    AS["Authorization Server (e.g. Descope)"]
    S["MCP Server (exposes tools)"]

    C -- "1. request + token" --> S
    C -- "2. get token" --> AS
    S -. "trusts tokens from" .-> AS
```

| Role | One-liner |
|---|---|
| **MCP Client** | Makes the request; the "hand" reaching for tools. Lives inside a host app. |
| **MCP Server** | Exposes tools (e.g. wrap a DB with query/read/write tools). |
| **Authorization Server** | Registers clients and issues OAuth tokens. |


---

## 2. Authorization Flow

```mermaid
sequenceDiagram
    participant C as MCP Client
    participant S as MCP Server
    participant A as Authorization Server

    C->>S: Call tool (no token)
    S-->>C: 401 (unauthorized) + WWW-Authenticate (points to PRM)
    C->>S: Fetch Protected Resource Metadata (PRM)
    S-->>C: PRM JSON (auth server, scopes, token types)
    C->>A: Auth request + scopes + code_challenge (PKCE) + resource
    A->>A: Login, consent
    A-->>C: Access token (JWT)
    C->>S: Call tool + Bearer token
    S->>S: Validate token
    S-->>C: Tool access granted
```

### Step 1: Client call tool without token.
![alt text](mcp-flow1.png)

### Step 2: Server respond with Unauthorized + Auth Server info
![alt text](mcp-flow2.png)

### Step 3: Client request Protected Resource Metadata (PRM) JSON
Basically a request to get JSON about the OAuth Server which will provide access toekn to call the tool.
![alt text](mcp-flow3.png)

### Step 4: Server returns PRM JSON
![alt text](mcp-flow4.png)

### Step 5: Client send OAuth Request to Auth Server
![alt text](mcp-flow5.png)

### Step 6: Auth Server runs login flow
![alt text](mcp-flow6.png)

If user is involved then screens are presented for user input and concent in browser opend on client machine / host appication.

This is a rare case with agentic AI.

If Agent (with no human user) is connecting to an MCP server, it uses the OAuth 2.1 Client Credentials Grant `(grant_type=client_credentials)`. In this case no interrupt / human inputs are required. This is for Machine 2 Machine Authorization.

### Step 7: Auth server return Token to Client
Its a valid JWT token with audience = mcp server
![alt text](mcp-flow7.png)

### Step 8: Cleint now call the tool with token
Same as step 1, but this time with valid token in header - so no 401 (unauthorized)
![alt text](mcp-flow8.png)

### Step 9: Tools call Successful.

**Key points**
- Server replies **401** with a `WWW-Authenticate` header pointing to the **PRM**.
- **PRM** = small JSON hosted by the MCP server: which auth server, supported scopes, accepted token types.
- Client asks for **only the scopes it needs** (least privilege).
- Auth request **must** include:
  - `code_challenge` → **PKCE** (same client that started the flow finishes it)
  - `resource` → **Resource Indicator** (the MCP server's URI)

📸 **Screenshot idea:** the 401 / PRM exchange `[~02:41]` and the auth request parameters `[~03:42]`

---

## 3. Token and Validation

```mermaid
flowchart LR
    T["JWT Access Token"] --> V{"MCP Server checks"}
    V --> V1["Signature valid"]
    V --> V2["Not expired"]
    V --> V3["Scopes sufficient"]
    V --> V4["Audience = this server"]
    V1 & V2 & V3 & V4 --> OK["Allow request"]
```

- **Resource indicator** binds the token to one server, so a token for Server A **can't be replayed** on Server B.
- JWT bundles: **audience, expiration, granted scopes**.

---

## 4. Client Registration

*How does the auth server recognize a client?* Three options:

```mermaid
flowchart TD
    Q["How does the client get registered?"] --> P["Pre-registration (manual)"]
    Q --> D["DCR (Dynamic Client Registration)"]
    Q --> M["CIMD (Client ID Metadata Document)"]
    M --> DEF["Default since Nov 2025"]
```

| Method | How it works | Pros | Cons |
|---|---|---|---|
| **Pre-registration** | Human creates client ID/secret in the auth server dashboard | Explicit approval, predictable, audit trail | Doesn't scale to hundreds of servers |
| **DCR** | Client POSTs metadata to a registration endpoint, gets a new client ID | No human step, works anywhere | Open endpoint = abuse risk (mass registrations, misconfigured apps) |
| **CIMD** | Client uses an HTTPS URL as its client ID and hosts its own metadata there | Less server state, easy updates, built-in domain trust | Needs a public HTTPS origin |

### DCR flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth Server
    C->>A: POST metadata to registration endpoint
    A->>A: Validate
    A-->>C: New client_id
```

> 🔒 Harden DCR with **allow lists, rate limits, or reverse proxies**.

> 🔒 Big risk **API to register client on a fly - can be attacked to register malecious clients.**

> 🔒 Less popular / Less secure / Clinet ID Metadata Document (CIMD) is more secure and latest way to go forward.


### CIMD flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth Server
    participant H as Client's HTTPS URL
    C->>A: OAuth request with client_id = https URL
    A->>H: Fetch metadata document
    H-->>A: JSON metadata
    A->>A: Validate, then cache
    A-->>C: Continue OAuth flow
```

**Auth server validates:** redirect URI matches, URL is HTTPS, resolves to a public IP.

**Typical CIMD fields**
- `client_id` (the URL itself)
- `redirect_uris`
- `grant_types` → `authorization_code`
- `response_types` → `code`
- `token_endpoint_auth_method` → often `none` (public clients)
- Optional: `client_name`, `logo_uri`, `jwks_uri`

📸 **Screenshot idea:** the Claude.ai CIMD example `[~08:50]`

---

## 5. Which Method to Pick?

```mermaid
flowchart TD
    A["New MCP client or server"] --> B{"Client can host a public HTTPS metadata URL?"}
    B -- Yes --> C["Use CIMD (default)"]
    B -- "No (e.g. desktop app, no public origin)" --> D["Use DCR (add rate limits and allow list)"]
    A --> E{"Need strict manual approval of every client?"}
    E -- Yes --> F["Pre-registration"]
```

---

## 6. Glossary

| Term | Meaning |
|---|---|
| **MCP** | Model Context Protocol: standard for AI agents to connect to tools and data |
| **MCP Client** | Component (inside a host app) that calls MCP servers |
| **MCP Server** | Exposes tools to clients |
| **Host application** | App containing the client (Claude, Cursor, VS Code plugin) |
| **Authorization Server (AS)** | Issues tokens, manages client registration |
| **OAuth 2.1** | Authorization standard MCP enforces |
| **Access Token** | Credential the client presents to the MCP server |
| **JWT** | JSON Web Token ("jot"): signed token carrying audience, expiry, scopes |
| **PRM** | Protected Resource Metadata: JSON from the MCP server describing how to get authorized |
| **`WWW-Authenticate`** | 401 response header that points the client to the PRM |
| **Scopes** | Permissions requested or granted |
| **Least Privilege** | Request only the scopes needed right now |
| **PKCE** | Proof Key for Code Exchange ("pixie"): ensures the code redeemer is the original requester |
| **Code Challenge** | PKCE value sent in the auth request |
| **Resource Indicator** | `resource` parameter naming the target MCP server URI |
| **Audience (`aud`)** | The server a token is intended for |
| **Client Registration** | How an AS learns about and recognizes a client |
| **Pre-registration** | Manual client creation in an AS dashboard |
| **DCR** | Dynamic Client Registration: client self-registers via an endpoint |
| **CIMD** | Client ID Metadata Document: HTTPS URL acts as client ID and hosts metadata |
| **Redirect URI** | Allowed destination after authorization |
| **Public client** | Client that can't keep a secret (`token_endpoint_auth_method = none`) |

---

## 7. TL;DR

1. Client calls server and gets a **401** with a pointer to the **PRM**.
2. Client reads the PRM and goes to the **auth server** with **PKCE** and a **resource indicator**.
3. Client gets a **JWT** and the server validates signature, expiry, scopes, and audience.
4. Register clients with **CIMD by default**, **DCR** for special cases, **pre-registration** for tight control.
