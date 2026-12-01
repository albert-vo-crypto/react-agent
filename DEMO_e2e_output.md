# DEMO End-to-End Live Execution Output (`demo_e2e_scr1`)

This document captures the exact terminal execution trace of the end-to-end zero-trust architecture demonstration:
- **SPIFFE/SPIRE Non-Human Workload Attestation (SVIDs)**
- **Keycloak 26 OIDC/OAuth STS & Inbound Subject Authentication**
- **RFC 8693 Token Exchange (Delegated Authorization)**
- **Agentgateway MCP Streamable-HTTP Gateway Routing**
- **SurrealDB MCP Execution & Row-Level Security (RLS) Query Evaluation**

---

## 1. Live Terminal Output (Colorized High-Fidelity Rendering)

The block below replicates the exact color-coded visual output from the terminal execution:

<div style="background-color: #0d1117; color: #c9d1d9; padding: 20px; border-radius: 8px; font-family: 'JetBrains Mono', 'Fira Code', 'Courier New', monospace; font-size: 13px; line-height: 1.5; overflow-x: auto; border: 1px solid #30363d; box-shadow: 0 4px 12px rgba(0,0,0,0.5);">
<pre style="margin: 0; white-space: pre-wrap; word-break: break-all; background: transparent; color: inherit; border: none; padding: 0;">
<span style="color: #38B2AC; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #48BB78; font-weight: bold;"> PHASE 0: ORCHESTRATING &amp; VERIFYING ALL DEMO INFRASTRUCTURE COMPONENTS </span>
<span style="color: #38B2AC; font-weight: bold;">================================================================================</span>

<span style="font-weight: bold;"></span><span style="color: #ECC94B; font-weight: bold;">&gt;&gt;&gt; [1/4] Checking SPIFFE/SPIRE Attestation Engine... </span>
  <span style="color: #48BB78; font-weight: bold;">✓</span> SPIRE Server is healthy.
  <span style="color: #48BB78; font-weight: bold;">✓</span> SPIRE Agent Workload API is healthy at /tmp/spire-agent/public/api.sock.
  <span style="color: #48BB78; font-weight: bold;">✓</span> Workload registration entry verified: spiffe://example.org/workload/react-agent

<span style="font-weight: bold;"></span><span style="color: #ECC94B; font-weight: bold;">&gt;&gt;&gt; [2/4] Checking Keycloak 26 Identity &amp; Token Exchange STS (:8082)... </span>
  <span style="color: #48BB78; font-weight: bold;">✓</span> Keycloak 26 STS is ready at http://localhost:8082/realms/myrealm

<span style="font-weight: bold;"></span><span style="color: #ECC94B; font-weight: bold;">&gt;&gt;&gt; [3/4] Checking SurrealDB Engine (:8000)... </span>
  <span style="color: #48BB78; font-weight: bold;">✓</span> SurrealDB instance is active (version: surrealdb-4.0.1)
  <span style="color: #48BB78; font-weight: bold;">✓</span> SurrealDB schema, DEFINE ACCESS keycloak_jwt and Row-Level Security rules synced.

<span style="font-weight: bold;"></span><span style="color: #ECC94B; font-weight: bold;">&gt;&gt;&gt; [4/4] Checking Agentgateway MCP Gateway (:8088)... </span>
  <span style="color: #48BB78; font-weight: bold;">✓</span> Agentgateway MCP Gateway listening on port 8088 (/mcp)

<span style="color: #48BB78; font-weight: bold;">✓ All infrastructure components active and communicating!</span>

<span style="color: #38B2AC; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #48BB78; font-weight: bold;"> RUNNING LIVE END-TO-END DEMO EXECUTION (react-agent -&gt; agentgateway -&gt; SurrealDB) </span>
<span style="color: #38B2AC; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;"> STEP 1: SPIFFE/SPIRE ZERO-TRUST WORKLOAD IDENTITY ATTESTATION (NHI)            </span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Attestation Method:</span> Linux POSIX SO_PEERCRED kernel socket selector
<span style="color: #48BB78; font-weight: bold;">  ✓ Workload Socket:</span>    /tmp/spire-agent/public/api.sock
<span style="color: #48BB78; font-weight: bold;">  ✓ Attested SPIFFE ID:</span> <span style="font-weight: bold;">spiffe://example.org/workload/react-agent</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Minted X.509 SVID:</span>  /tmp/svid.0.pem
<span style="color: #4299E1; font-weight: bold;">--- [X.509 Certificate SAN &amp; Public Key Snippet] ---</span>
    -----BEGIN CERTIFICATE-----
    MIICHzCCAcagAwIBAgIQadFE8a+JIUP4BEhtbBIzCDAKBggqhkjOPQQDAjBOMQsw
    CQYDVQQGEwJVUzEPMA0GA1UEChMGU1BJRkZFMS4wLAYDVQQFEyUxMjE3NDMxNjM1
    NTg5NzExOTQ1MDQ1MzU4ODkzMjI5Nzk5NTkyMB4XDTI2MTIwMTAyMjI1MFoXDTI2
    MTIwMTAzMjMwMFowHTELMAkGA1UEBhMCVVMxDjAMBgNVBAoTBVNQSVJFMFkwEwYH
    KoZIzj0CAQYIKoZIzj0DAQcDQgAExkj7Xkzsp3bsbIDtaH2U8xFjCncnz2MHktfy
    ...
    YkQCMQCSQUx1zO05HekA0Y5lWUsJQJ/vXYA6rriId/xC9BANbHgqWWkgxTMmARh/
    Z3SOzj4=
    -----END CERTIFICATE-----

<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;"> STEP 2: USER INBOUND AUTHENTICATION (Human Principal &#x27;alice&#x27;)                 </span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Human user &#x27;alice&#x27; authenticated via Keycloak client &#x27;react-agent-client&#x27;</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Minted Inbound Subject Token (aud: agentgateway)</span>

<span style="color: #ECC94B; font-weight: bold;">----------------------- JWT BEFORE TOKEN EXCHANGE (Subject Token) -----------------------</span>
{
  &quot;iss&quot;: &quot;http://localhost:8082/realms/myrealm&quot;,
  &quot;sub&quot;: &quot;08d72b02-60d9-4979-894b-e430d3fb2b44&quot;,
  &quot;aud&quot;: [
    &quot;agentgateway&quot;,
    &quot;account&quot;
  ],
  &quot;azp&quot;: &quot;react-agent-client&quot;,
  &quot;scope&quot;: &quot;email profile&quot;,
  &quot;email&quot;: &quot;alice@example.com&quot;,
  &quot;email_verified&quot;: true
}
<span style="color: #ECC94B; font-weight: bold;">-----------------------------------------------------------------------------------------</span>

<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;"> STEP 3: DISPATCHING MCP TOOL CALL TO AGENTGATEWAY (:8088/mcp)                  </span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="color: #48BB78; font-weight: bold;">  -&gt; Destination:</span>          http://localhost:8088/mcp
<span style="color: #48BB78; font-weight: bold;">  -&gt; Transport Protocol:</span>   Modern MCP Streamable-HTTP (mcp-protocol-version: 2026-07-28)
<span style="color: #48BB78; font-weight: bold;">  -&gt; Target MCP Tool:</span>      surrealdb_surrealdb_query
<span style="color: #48BB78; font-weight: bold;">  -&gt; Inbound Bearer:</span>       Bearer &lt;Subject_Token&gt;
<span style="color: #48BB78; font-weight: bold;">  -&gt; SurrealQL Query:</span>      SELECT * FROM user;
<span style="color: #48BB78; font-weight: bold;">  ✓ Agentgateway verifies signature via Keycloak JWKS and validates CEL rules</span>

<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;"> STEP 4: RFC 8693 TOKEN EXCHANGE (Keycloak Delegated Authorization STS)         </span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Keycloak validated agentgateway client identity and alice subject token</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Audience Confinement: Narrowed strictly from [&#x27;agentgateway&#x27;] to &#x27;api://surrealdb&#x27;</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Injected RFC 8693 Actor Delegation Claim: act.sub = &#x27;react-agent&#x27;</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Injected SurrealDB Routing Claims: ns=&#x27;main&#x27;, db=&#x27;main&#x27;, ac=&#x27;keycloak_jwt&#x27;</span>

<span style="color: #ECC94B; font-weight: bold;">----------------------- JWT AFTER TOKEN EXCHANGE (Downstream Token) ----------------------</span>
{
  &quot;iss&quot;: &quot;http://localhost:8082/realms/myrealm&quot;,
  &quot;sub&quot;: &quot;08d72b02-60d9-4979-894b-e430d3fb2b44&quot;,
  &quot;aud&quot;: &quot;api://surrealdb&quot;,
  &quot;azp&quot;: &quot;agentgateway&quot;,
  &quot;scope&quot;: &quot;email profile surrealdb:query&quot;,
  &quot;act&quot;: {
    &quot;sub&quot;: &quot;react-agent&quot;
  },
  &quot;actor_sub&quot;: &quot;react-agent&quot;,
  &quot;ns&quot;: &quot;main&quot;,
  &quot;db&quot;: &quot;main&quot;,
  &quot;ac&quot;: &quot;keycloak_jwt&quot;,
  &quot;email&quot;: &quot;alice@example.com&quot;,
  &quot;email_verified&quot;: true
}
<span style="color: #ECC94B; font-weight: bold;">------------------------------------------------------------------------------------------</span>

<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;"> STEP 5: DOWNSTREAM MCP EXECUTION ON HARDENED SURREALDB &amp; RLS DATA ACCESS        </span>
<span style="font-weight: bold;"></span><span style="color: #ED64A6; font-weight: bold;">================================================================================</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ SurrealDB validated Keycloak signature against JWKS certs</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Verified audience: &#x27;api://surrealdb&#x27;</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Row-Level Security Enforced: Record mapped $auth to $token.sub</span>
<span style="color: #48BB78; font-weight: bold;">  ✓ Query Result Received back through Agentgateway MCP Gateway:</span>
<span style="font-weight: bold;"></span><span style="color: #38B2AC; font-weight: bold;">    [{&quot;result&quot;: [{&quot;email&quot;: &quot;alice@example.com&quot;, &quot;id&quot;: &quot;user:`08d72b02-60d9-4979-894b-e430d3fb2b44`&quot;, &quot;original_actor&quot;: &quot;react-agent&quot;}], &quot;status&quot;: &quot;OK&quot;, &quot;time&quot;: &quot;572.327\u00b5s&quot;, &quot;type&quot;: null}]</span>

<span style="font-weight: bold;"></span><span style="color: #48BB78; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #48BB78; font-weight: bold;"> ✅ COMPLETE ZERO-TRUST DELEGATION PIPELINE EXECUTED SUCCESSFULLY               </span>
<span style="font-weight: bold;"></span><span style="color: #48BB78; font-weight: bold;">================================================================================</span>

<span style="font-weight: bold;"></span><span style="color: #ECC94B; font-weight: bold;">&gt;&gt;&gt; Inspecting Live Agentgateway MCP Access Log Trace (/tmp/agentgateway.log)... </span>
<span style="color: #38B2AC; font-weight: bold;">Recent Agentgateway MCP Access Log:</span>
2026-12-01T02:36:34.747783Z	info	request gateway=default/default listener=mcp route=internal/default src.addr=127.0.0.1:56372 http.method=POST http.host=localhost http.path=/mcp http.version=HTTP/1.1 http.status=200 jwt.sub=08d72b02-60d9-4979-894b-e430d3fb2b44 protocol=mcp mcp.method.name=tools/call mcp.target=surrealdb mcp.resource.type=tool gen_ai.tool.name=surrealdb_query duration=735ms

<span style="color: #38B2AC; font-weight: bold;">================================================================================</span>
<span style="font-weight: bold;"></span><span style="color: #48BB78; font-weight: bold;"> DEMO COMPLETE: All layers (SPIFFE -&gt; Keycloak -&gt; Agentgateway -&gt; SurrealDB) verified! </span>
<span style="color: #38B2AC; font-weight: bold;">================================================================================</span>

</pre>
</div>

---

## 2. Terminal Output (Raw Monospaced Plain Text)

For automated log parsers and standard text readers:

```text
================================================================================
 PHASE 0: ORCHESTRATING & VERIFYING ALL DEMO INFRASTRUCTURE COMPONENTS 
================================================================================

>>> [1/4] Checking SPIFFE/SPIRE Attestation Engine... 
  ✓ SPIRE Server is healthy.
  ✓ SPIRE Agent Workload API is healthy at /tmp/spire-agent/public/api.sock.
  ✓ Workload registration entry verified: spiffe://example.org/workload/react-agent

>>> [2/4] Checking Keycloak 26 Identity & Token Exchange STS (:8082)... 
  ✓ Keycloak 26 STS is ready at http://localhost:8082/realms/myrealm

>>> [3/4] Checking SurrealDB Engine (:8000)... 
  ✓ SurrealDB instance is active (version: surrealdb-4.0.1)
  ✓ SurrealDB schema, DEFINE ACCESS keycloak_jwt and Row-Level Security rules synced.

>>> [4/4] Checking Agentgateway MCP Gateway (:8088)... 
  ✓ Agentgateway MCP Gateway listening on port 8088 (/mcp)

✓ All infrastructure components active and communicating!

================================================================================
 RUNNING LIVE END-TO-END DEMO EXECUTION (react-agent -> agentgateway -> SurrealDB) 
================================================================================
================================================================================
 STEP 1: SPIFFE/SPIRE ZERO-TRUST WORKLOAD IDENTITY ATTESTATION (NHI)            
================================================================================
  ✓ Attestation Method: Linux POSIX SO_PEERCRED kernel socket selector
  ✓ Workload Socket:    /tmp/spire-agent/public/api.sock
  ✓ Attested SPIFFE ID: spiffe://example.org/workload/react-agent
  ✓ Minted X.509 SVID:  /tmp/svid.0.pem
--- [X.509 Certificate SAN & Public Key Snippet] ---
    -----BEGIN CERTIFICATE-----
    MIICHzCCAcagAwIBAgIQadFE8a+JIUP4BEhtbBIzCDAKBggqhkjOPQQDAjBOMQsw
    CQYDVQQGEwJVUzEPMA0GA1UEChMGU1BJRkZFMS4wLAYDVQQFEyUxMjE3NDMxNjM1
    NTg5NzExOTQ1MDQ1MzU4ODkzMjI5Nzk5NTkyMB4XDTI2MTIwMTAyMjI1MFoXDTI2
    MTIwMTAzMjMwMFowHTELMAkGA1UEBhMCVVMxDjAMBgNVBAoTBVNQSVJFMFkwEwYH
    KoZIzj0CAQYIKoZIzj0DAQcDQgAExkj7Xkzsp3bsbIDtaH2U8xFjCncnz2MHktfy
    ...
    YkQCMQCSQUx1zO05HekA0Y5lWUsJQJ/vXYA6rriId/xC9BANbHgqWWkgxTMmARh/
    Z3SOzj4=
    -----END CERTIFICATE-----

================================================================================
 STEP 2: USER INBOUND AUTHENTICATION (Human Principal 'alice')                 
================================================================================
  ✓ Human user 'alice' authenticated via Keycloak client 'react-agent-client'
  ✓ Minted Inbound Subject Token (aud: agentgateway)

----------------------- JWT BEFORE TOKEN EXCHANGE (Subject Token) -----------------------
{
  "iss": "http://localhost:8082/realms/myrealm",
  "sub": "08d72b02-60d9-4979-894b-e430d3fb2b44",
  "aud": [
    "agentgateway",
    "account"
  ],
  "azp": "react-agent-client",
  "scope": "email profile",
  "email": "alice@example.com",
  "email_verified": true
}
-----------------------------------------------------------------------------------------

================================================================================
 STEP 3: DISPATCHING MCP TOOL CALL TO AGENTGATEWAY (:8088/mcp)                  
================================================================================
  -> Destination:          http://localhost:8088/mcp
  -> Transport Protocol:   Modern MCP Streamable-HTTP (mcp-protocol-version: 2026-07-28)
  -> Target MCP Tool:      surrealdb_surrealdb_query
  -> Inbound Bearer:       Bearer <Subject_Token>
  -> SurrealQL Query:      SELECT * FROM user;
  ✓ Agentgateway verifies signature via Keycloak JWKS and validates CEL rules

================================================================================
 STEP 4: RFC 8693 TOKEN EXCHANGE (Keycloak Delegated Authorization STS)         
================================================================================
  ✓ Keycloak validated agentgateway client identity and alice subject token
  ✓ Audience Confinement: Narrowed strictly from ['agentgateway'] to 'api://surrealdb'
  ✓ Injected RFC 8693 Actor Delegation Claim: act.sub = 'react-agent'
  ✓ Injected SurrealDB Routing Claims: ns='main', db='main', ac='keycloak_jwt'

----------------------- JWT AFTER TOKEN EXCHANGE (Downstream Token) ----------------------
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
  "email": "alice@example.com",
  "email_verified": true
}
------------------------------------------------------------------------------------------

================================================================================
 STEP 5: DOWNSTREAM MCP EXECUTION ON HARDENED SURREALDB & RLS DATA ACCESS        
================================================================================
  ✓ SurrealDB validated Keycloak signature against JWKS certs
  ✓ Verified audience: 'api://surrealdb'
  ✓ Row-Level Security Enforced: Record mapped $auth to $token.sub
  ✓ Query Result Received back through Agentgateway MCP Gateway:
    [{"result": [{"email": "alice@example.com", "id": "user:`08d72b02-60d9-4979-894b-e430d3fb2b44`", "original_actor": "react-agent"}], "status": "OK", "time": "572.327\u00b5s", "type": null}]

================================================================================
 ✅ COMPLETE ZERO-TRUST DELEGATION PIPELINE EXECUTED SUCCESSFULLY               
================================================================================

>>> Inspecting Live Agentgateway MCP Access Log Trace (/tmp/agentgateway.log)... 
Recent Agentgateway MCP Access Log:
2026-12-01T02:36:34.747783Z	info	request gateway=default/default listener=mcp route=internal/default src.addr=127.0.0.1:56372 http.method=POST http.host=localhost http.path=/mcp http.version=HTTP/1.1 http.status=200 jwt.sub=08d72b02-60d9-4979-894b-e430d3fb2b44 protocol=mcp mcp.method.name=tools/call mcp.target=surrealdb mcp.resource.type=tool gen_ai.tool.name=surrealdb_query duration=735ms

================================================================================
 DEMO COMPLETE: All layers (SPIFFE -> Keycloak -> Agentgateway -> SurrealDB) verified! 
================================================================================
```

---

## 3. Detailed Cryptographic Hop Analysis

| Hop # | Component / Actor | Identity / Credential | Scope & Audience | Key Claims & Enforcement |
|:---|:---|:---|:---|:---|
| **Hop 1** | `react-agent` $	o$ SPIRE Agent | Kernel UID Attestation (`unix:uid:1000`) | Trust Domain: `example.org` | Issued X.509 SVID with SAN URI `spiffe://example.org/workload/react-agent` |
| **Hop 2** | User `alice` $	o$ Keycloak 26 | Password Grant (`react-agent-client`) | `aud: ["agentgateway", "account"]` | Inbound Subject Token with `sub: 08d72b02-60d9-4979-894b-e430d3fb2b44`, `email_verified: true` |
| **Hop 3** | `react-agent` $	o$ `agentgateway` | Bearer `<Subject_Token>` via HTTP/MCP | `http://localhost:8088/mcp` | Gateway validates Keycloak JWKS signature, verifies audience, evaluates CEL policies |
| **Hop 4** | `agentgateway` $	o$ Keycloak STS | RFC 8693 Token Exchange | `aud: api://surrealdb` | Injects `act: {"sub": "react-agent"}`, `actor_sub: "react-agent"`, `ns: "main"`, `db: "main"`, `ac: "keycloak_jwt"` |
| **Hop 5** | Stdio Tool Server $	o$ SurrealDB | Bearer `<Downstream_Token>` via HTTP POST | `http://127.0.0.1:8000/sql` | SurrealDB validates JWKS cert, confirms `aud: "api://surrealdb"`, maps `$auth` to `user:08d72b02-...`, executes RLS query |

---

## 4. How to Reproduce

You can run this demo at any time in any terminal session:

```bash
/home/dev1/demo_e2e_scr1
```
