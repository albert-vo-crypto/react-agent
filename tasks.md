# Execution Roadmap: Agentic NHI Penetration Test & Zero-Trust Stack

## Phase 1: Context Ingestion via MCP
- [x] Connect to NotebookLM MCP server (`Antigravity MCP Test` notebook)
- [x] Fetch `SPEC.md` and `SPEC_agentgateway.md`
- [ ] Generate execution roadmap in `tasks.md`

## Phase 2: Environment Scaffolding & Target Deployment
- [ ] Configure `.gitignore` (`.env`, `*.key`, `*.pem`, `*.secret`) and local `.env` secrets
- [ ] Launch SPIRE Server & Agent (`example.org`) and register `spiffe://example.org/workload/react-agent` for `unix:uid:$(id -u)`
- [ ] Boot Keycloak 26 on port 8080 (`token-exchange-standard:v2`) and configure `myrealm`, `react-agent-client`, `agentgateway`, and `api://surrealdb`
- [ ] Start `agentgateway` on port 8088 with JWT security policies and RFC 8693 token exchange
- [ ] Start SurrealDB (`surrealkv:///var/lib/surrealdb/data`) with `DEFINE ACCESS keycloak_jwt ON DATABASE TYPE RECORD WITH JWT`

## Phase 3: Build & Configure AgenticPentest Harness
- [ ] Clone `https://github.com/albert-vo-crypto/AgenticPentest` into `/workspace/AgenticPenTest` (or local workspace)
- [ ] Install dependencies (`npm ci`) and build static assets (`npm run build`)
- [ ] Initialize `.env` (`PUBLIC_ORIGIN="http://127.0.0.1:8765"`, `WORKBENCH_DATA="./data"`) and start `server.mjs`
- [ ] Configure and verify MCP stdio bridge (`scripts/mcp-stdio.mjs`) with `AP_MCP_TOKEN` and `personal` workspace

## Phase 4: Execute Agentic NHI Pen Test & Red Teaming Test Cases
- [ ] Test Vector 1: Confused Deputy & Scope Escalation (RFC 8693 `invalid_scope` / HTTP 400)
- [ ] Test Vector 2: Audience Confinement & Inbound Target Mismatch (`invalid_target` / HTTP 401/403)
- [ ] Test Vector 3: Actor Delegation Claim (`act`) Forgery & Stripping (SurrealDB RLS rejection)
- [ ] Test Vector 4: SPIFFE/SPIRE Machine Identity Spoofing (unmapped UID `9999` `SO_PEERCRED` rejection)
- [ ] Test Vector 5: Static Secret Sprawl & API Contract Audit (AgenticPentest Agents A5, A8, A10)

## Phase 5: Verification, Remediation & Report
- [ ] Verify terminal exit codes and log assertions (`pytest` and automated test scripts)
- [ ] Query AgenticPentest job logs via SQLite WAL / REST (`GET /jobs/logs`)
- [ ] Diagnose and remediate any failed assertions and re-run until all pass
- [ ] Output final summary markdown report
