# AGENTIC NHI DEMO with RFC 8693 Token Exchange

## End-to-End Zero-Trust Delegation Architecture

This document details the end-to-end execution of an enterprise-grade agentic workflow demonstrating **Non-Human Identity (NHI) Attestation (SPIFFE/SPIRE)**, **Human-Delegated Authorization via RFC 8693 OAuth 2.0 Token Exchange (Keycloak 26 STS)**, **Traffic Routing & Policy Enforcement via Agentgateway (MCP Gateway)**, and **Downstream Database Execution with Row-Level Security (SurrealDB)**.

---

## 1. Architectural Architecture & Sequence Flow

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Human User ("alice")
    participant ReactAgent as React AI Agent (Non-Human Workload)
    participant SPIRE as SPIRE Workload API (/tmp/spire-agent/public/api.sock)
    participant Keycloak as Keycloak 26 STS (/realms/myrealm)
    participant Gateway as Agentgateway (MCP Gateway :8088/mcp)
    participant MCPBridge as SurrealDB MCP Tool Server (stdio)
    participant SurrealDB as Hardened SurrealDB (:8000)

    Note over ReactAgent,SPIRE: Phase 1: Zero-Trust NHI Attestation
    ReactAgent->>SPIRE: Fetch X.509 SVID (Kernel UID Selector unix:uid:1000)
    SPIRE-->>ReactAgent: Minted X.509 SVID (spiffe://example.org/workload/react-agent)

    Note over Alice,Keycloak: Phase 2: User Inbound Authentication
    Alice->>ReactAgent: Trigger task on database
    ReactAgent->>Keycloak: Authenticate user ("alice") via react-agent-client
    Keycloak-->>ReactAgent: Inbound Subject Token (aud: ["agentgateway", "account"], azp: "react-agent-client")

    Note over ReactAgent,Gateway: Phase 3: Tool Invocation through Agentgateway
    ReactAgent->>Gateway: POST /mcp (Tools/Call: surrealdb_surrealdb_query)
    Note right of ReactAgent: Header: Authorization: Bearer <Subject_Token><br/>mcp-protocol-version: 2026-07-28
    Gateway->>Gateway: Validate Subject JWT Signature via Keycloak JWKS<br/>Verify Audience ("agentgateway") & CEL policy

    Note over Gateway,MCPBridge: Phase 4: Stdio Tool Call & RFC 8693 Token Exchange
    Gateway->>MCPBridge: Invoke tool with argument: { query, inbound_token }
    MCPBridge->>Keycloak: POST /protocol/openid-connect/token (RFC 8693 Token Exchange)
    Note over MCPBridge,Keycloak: grant_type=urn:ietf:params:oauth:grant-type:token-exchange<br/>subject_token=<Subject_Token><br/>client_id=agentgateway<br/>audience=api://surrealdb<br/>scope=surrealdb:query
    Keycloak->>Keycloak: Evaluate Client Delegation Grants<br/>Inject act.sub: "react-agent"<br/>Inject ns: "main", db: "main", ac: "keycloak_jwt"
    Keycloak-->>MCPBridge: Exchanged Downstream Token (aud: "api://surrealdb")

    Note over MCPBridge,SurrealDB: Phase 5: Downstream RLS Query Execution
    MCPBridge->>SurrealDB: POST /sql with Authorization: Bearer <Downstream_Token>
    SurrealDB->>SurrealDB: Verify JWT against Keycloak JWKS<br/>Validate aud: "api://surrealdb", ac: "keycloak_jwt"<br/>Authenticate record $auth -> type::record("user", $token.sub)<br/>Enforce RLS: SELECT * FROM user WHERE id = $auth
    SurrealDB-->>MCPBridge: Return user row matching alice
    MCPBridge-->>Gateway: Tool Result JSON-RPC Response
    Gateway-->>ReactAgent: MCP SSE/JSON Response
    ReactAgent-->>Alice: Rendered Response
```

---

## 2. Cryptographic Hop Tracing & Token Evolution

### Hop 1: SPIFFE/SPIRE Non-Human Workload Attestation
- **Transport**: Unix Domain Socket `/tmp/spire-agent/public/api.sock`
- **Mechanism**: Linux POSIX kernel attestation via `SO_PEERCRED` inspecting caller PID/UID (`unix:uid:1000`).
- **Identity Result**:
  - **SPIFFE ID**: `spiffe://example.org/workload/react-agent`
  - **SVID X.509 Certificate**: `/tmp/svid.0.pem` (Valid SAN URI: `URI:spiffe://example.org/workload/react-agent`)

### Hop 2: Inbound Human Subject Token
Acquired upon user authentication against Keycloak `myrealm` under `react-agent-client`:
```json
{
  "iss": "http://localhost:8082/realms/myrealm",
  "sub": "08d72b02-60d9-4979-894b-e430d3fb2b44",
  "aud": [
    "agentgateway",
    "account"
  ],
  "azp": "react-agent-client",
  "scope": "email profile",
  "email": "alice@example.com"
}
```

### Hop 3: Downstream Target Token (RFC 8693 Token Exchange)
Exchanged by `agentgateway` with Keycloak STS requesting audience `api://surrealdb` and scope `surrealdb:query`:
```json
{
  "iss": "http://localhost:8082/realms/myrealm",
  "sub": "08d72b02-60d9-4979-894b-e430d3fb2b44",
  "aud": "api://surrealdb",
  "azp": "agentgateway",
  "scope": "email profile surrealdb:query",
  "act": {
    "sub": "react-agent"
  },
  "actor_sub": "react-agent",
  "ns": "main",
  "db": "main",
  "ac": "keycloak_jwt",
  "email": "alice@example.com"
}
```

#### Delegation & Security Attributes Injected:
1. **Audience Confinement**: Audience narrowed down strictly from `["agentgateway", "account"]` to `api://surrealdb`.
2. **Actor Delegation Audit (`act`)**: Keycloak appends RFC 8693 Actor claim `{"sub": "react-agent"}` and flattened claim `actor_sub: "react-agent"` preserving the audit trail of the calling non-human workload.
3. **SurrealDB Access Claims**: Keycloak Protocol Mappers inject `ns: "main"`, `db: "main"`, and `ac: "keycloak_jwt"` directly into token claims, allowing SurrealDB to route queries to the correct namespace and access definition.

---

## 3. End-to-End Execution Trace

Running `PYTHONPATH=. python demo_e2e_flow.py` verifies all five steps live:

```text
================================================================================
 🚀 END-TO-END DELEGATION FLOW: REACT-AGENT -> AGENTGATEWAY -> KEYCLOAK -> SURREALDB
================================================================================

[STEP 1] Workload Attestation via SPIRE Workload API (/tmp/spire-agent/public/api.sock)
  ✓ Process attested via POSIX UID (SO_PEERCRED)
  ✓ SPIFFE ID: spiffe://example.org/workload/react-agent
  ✓ X.509 SVID Certificate Validated: /tmp/svid.0.pem

[STEP 2] End-User Authenticates with Keycloak (react-agent-client)
  ✓ Subject Token Acquired for user 'alice'

---------------------------------------- JWT BEFORE TOKEN EXCHANGE (Subject Token) ----------------------------------------
{
  "iss": "http://localhost:8082/realms/myrealm",
  "sub": "08d72b02-60d9-4979-894b-e430d3fb2b44",
  "aud": [
    "agentgateway",
    "account"
  ],
  "azp": "react-agent-client",
  "scope": "email profile",
  "email": "alice@example.com"
}
---------------------------------------------------------------------------------------------------------

[STEP 3] React Agent Calls Tool 'surrealdb_surrealdb_query' via Agentgateway MCP
  -> Dispatched to Agentgateway on port 8088 (/mcp)
  -> Protocol: Modern Streamable-HTTP (mcp-protocol-version: 2026-07-28)
  -> Authorization: Bearer <Subject_Token>

[STEP 4] RFC 8693 Token Exchange (agentgateway acts on behalf of alice)
  ✓ Keycloak validated caller credentials & user subject token
  ✓ Minted audience-confined token for 'api://surrealdb'
  ✓ Injected SurrealDB routing claims (ns, db, ac) and delegation audit (act.sub)

---------------------------------------- JWT AFTER TOKEN EXCHANGE (Downstream Token) ----------------------------------------
{
  "iss": "http://localhost:8082/realms/myrealm",
  "sub": "08d72b02-60d9-4979-894b-e430d3fb2b44",
  "aud": "api://surrealdb",
  "azp": "agentgateway",
  "scope": "email profile surrealdb:query",
  "act": {
    "sub": "react-agent"
  },
  "actor_sub": "react-agent",
  "ns": "main",
  "db": "main",
  "ac": "keycloak_jwt",
  "email": "alice@example.com"
}
---------------------------------------------------------------------------------------------------------

[STEP 5] Downstream Execution on Hardened SurrealDB (Port 8000)
  ✓ SurrealDB validated Keycloak JWKS signature, aud='api://surrealdb', ac='keycloak_jwt'
  ✓ User record matched $auth ($token.sub)
  ✓ Query Result Received via Agentgateway:
    [{"result": [{"email": "alice@example.com", "id": "user:`08d72b02-60d9-4979-894b-e430d3fb2b44`", "original_actor": "react-agent"}], "status": "OK", "time": "5.013876ms", "type": null}]

================================================================================
 ✅ ALL FLOW HOPS AND SECURITY CRITERIA VERIFIED CLEANLY
================================================================================
```

---

## 4. Hardened SurrealDB Schema & Row-Level Security (RLS)

SurrealDB establishes cryptographic federation using `DEFINE ACCESS ... TYPE RECORD WITH JWT`:

```surql
USE NS main DB main;

-- User table with Row-Level Security
DEFINE TABLE OVERWRITE user SCHEMAFULL
    PERMISSIONS
        FOR select WHERE id = $auth OR $token.roles CONTAINS "admin"
        FOR update, delete WHERE id = $auth
        FOR create NONE;

DEFINE FIELD OVERWRITE email ON TABLE user TYPE string;
DEFINE FIELD OVERWRITE original_actor ON TABLE user TYPE string;

-- Cryptographic JWT Authentication & JIT User Record Mapping
DEFINE ACCESS OVERWRITE keycloak_jwt ON DATABASE TYPE RECORD
    WITH JWT 
        URL "http://127.0.0.1:8082/realms/myrealm/protocol/openid-connect/certs"
        AUDIENCE "api://surrealdb"
    AUTHENTICATE {
        IF (
            $token.iss = "http://localhost:8082/realms/myrealm"
            AND $token.aud CONTAINS "api://surrealdb"
            AND $token.email_verified = true
        ) {
            LET $record_id = type::record("user", $token.sub);
            
            IF !record::exists($record_id) {
                CREATE $record_id SET 
                    email = $token.email,
                    original_actor = $token.actor_sub;
            };
            
            RETURN $record_id;
        } ELSE {
            THROW "Unauthorized: Issuer, audience mismatch, or unverified token";
        }
    }
    DURATION FOR SESSION 1h;

-- Non-Human Identity Audited Memory Table
DEFINE TABLE OVERWRITE agent_memory SCHEMAFULL
    PERMISSIONS
        FOR select, create, update WHERE $auth != NONE AND $token.actor_sub = "react-agent";

DEFINE FIELD OVERWRITE user_ref ON TABLE agent_memory TYPE record<user> VALUE $auth;
DEFINE FIELD OVERWRITE prompt_log ON TABLE agent_memory TYPE string;
DEFINE FIELD OVERWRITE response_data ON TABLE agent_memory TYPE string;
```

---

## 5. Security Regression & Invalidation Test Suite

The automated test suite (`tests/test_keycloak_spire_surrealdb_e2e.py`) verifies core positive execution and enforces 5 critical security controls:

```bash
$ PYTHONPATH=. pytest -v tests/test_keycloak_spire_surrealdb_e2e.py
```

```text
tests/test_keycloak_spire_surrealdb_e2e.py::TestKeycloakSpireSurrealDBE2E::test_01_spire_workload_attestation PASSED [ 14%]
tests/test_keycloak_spire_surrealdb_e2e.py::TestKeycloakSpireSurrealDBE2E::test_02_unauthorized_svid_fetch PASSED [ 28%]
tests/test_keycloak_spire_surrealdb_e2e.py::TestKeycloakSpireSurrealDBE2E::test_03_keycloak_rfc8693_token_exchange PASSED [ 42%]
tests/test_keycloak_spire_surrealdb_e2e.py::TestKeycloakSpireSurrealDBE2E::test_04_downstream_mcp_surrealdb_execution PASSED [ 57%]
tests/test_keycloak_spire_surrealdb_e2e.py::TestKeycloakSpireSurrealDBE2E::test_05_security_regression_audience_mismatch PASSED [ 71%]
tests/test_keycloak_spire_surrealdb_e2e.py::TestKeycloakSpireSurrealDBE2E::test_06_security_regression_actor_delegation_enforcement PASSED [ 85%]
tests/test_keycloak_spire_surrealdb_e2e.py::TestKeycloakSpireSurrealDBE2E::test_07_security_regression_session_logout_coupling PASSED [100%]

============================== 7 passed in 1.55s ===============================
```

### Security Properties Tested:
1. **Workload Attestation (`test_01`)**: Workload API issues SVID matching `spiffe://example.org/workload/react-agent`.
2. **Negative Attestation (`test_02`)**: Workload API rejects calls lacking authorized UID/PID registration.
3. **Audience Confinement & Actor Claims (`test_03`)**: Token exchange produces single audience `api://surrealdb` with nested `act` and flat `actor_sub`.
4. **End-to-End MCP Routing (`test_04`)**: `agentgateway` handles streamable-HTTP MCP transport, proxies to SurrealDB MCP tool, and returns scoped records.
5. **Audience Mismatch Rejection (`test_05`)**: SurrealDB immediately rejects subject tokens or tokens without `aud: "api://surrealdb"`.
6. **Actor Delegation Policy (`test_06`)**: Database permits table operations on `agent_memory` only when `$token.actor_sub == "react-agent"`.
7. **Session Invalidation Coupling (`test_07`)**: When user logs out of Keycloak (`/protocol/openid-connect/logout`), subsequent token exchanges are rejected (`invalid_grant`).
