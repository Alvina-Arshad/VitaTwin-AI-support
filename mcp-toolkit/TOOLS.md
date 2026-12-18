# ScienTwin AI MCP tools: reference

## 1. Module

`rovo:mcp` module `vitatwin-mcp` ("ScienTwin AI Research Tools") exposes the same 16 actions the Rovo agents use. Each tool is a Forge action with `actionVerb: GET`, so every tool is read-only. `app.rovo` metadata is declared (tag `vitatwin`). `rovo:mcp` is Preview.

## 2. Connecting a client

| Item | Value |
|---|---|
| Endpoint | `https://mcp.atlassian.com/forge/<app-id>` |
| Transport | HTTP |
| Authentication | OAuth via Atlassian's MCP gateway. The user picks the site and approves. The consent page lists Atlassian's standard MCP scopes, which are broader than ScienTwin's own; ScienTwin's tools still only read. |
| Site enablement | admin.atlassian.com → Apps → Sites → *site* → Connected apps → ScienTwin AI → **Expose tools to MCP-compatible apps: Enabled**. One switch; there are no per-tool switches. |
| Tool list refresh | After a deploy that adds tools, reconnect the client (Claude Code: `/mcp` → vitatwin → Reconnect). |

Claude Code example:

```bash
claude mcp add --transport http vitatwin https://mcp.atlassian.com/forge/<app-id>
# then in Claude Code: /mcp → vitatwin → Authenticate
```

## 3. Tools (generated from `manifest.yml`)

Inputs are scalars only (Forge action limit). Lists are comma-separated strings. `?` marks an optional input.

| Tool | Description | Inputs |
|---|---|---|
| `calculate_statistical_power` | Read-only. Deterministically calculates power of a two-sided two-group comparison (continuous outcome, normal approximation). Optionally compares baseline vs retained group sizes: loss rates, power change and a review flag. | retainedA: integer, retainedB: integer, effectSize: number, alpha?: number, baselineA?: integer, baselineB?: integer |
| `get_study_context` | Read-only. Returns what the ScienTwin research catalog stores about a study: groups and independent-observation counts, specimen storage, equipment, datasets, analyses, deliverables, synthetic owners and open incidents. Without studyId it lists studies. | studyId?: string |
| `analyze_blast_radius` | Read-only. Traces which studies, groups, datasets, analyses and deliverables depend on incident sources. Returns confirmed, potential and exposure counts (no double counting), lost and at-risk independent observations and backups. | incidentIds: string |
| `assess_missingness` | Read-only. For affected two-group studies: power before/after, imbalance, differential missingness test, minimum detectable effect, extra sample size and missing-not-at-random sensitivity. Unsupported designs return an explicit status. | incidentIds?: string, studyId?: string, effectSize?: number, alpha?: number |
| `simulate_disruption` | Read-only, not saved. Seeded Monte Carlo over repair time, at-risk failures, extra loss, backups, capacity, cost and delays, each iteration running a discrete-event lab simulation. Returns percentiles, exceedance probabilities, drivers. | incidentIds: string, iterations?: integer, seed?: integer, policy?: string, repairDaysMostLikely?: number, repairDaysMax?: number, atRiskFailureProbability?: number |
| `compare_recovery_plans` | Read-only. Generates recovery plans from stored resources, checks budget, time, power and deadline constraints, returns Pareto-efficient and rejected plans with reasons. Optional: compares top plans under the same uncertain scenarios. | incidentIds: string, priority?: string, maxBudget?: number, maxDays?: number, minPower?: number, respectDeadlines?: boolean, uncertaintyScenarios?: number, uncertaintyPlans?: number, uncertaintySeed?: number |
| `validate_recovery_plan` | Read-only. Checks one proposed recovery plan (action IDs from compare_recovery_plans) against constraints and reports cost, delay, expected and worst-case power, missed milestones and reasons. It never approves the plan. | incidentIds: string, actions: string, maxBudget?: number, maxDays?: number, minPower?: number |
| `get_simulation_results` | Read-only. Lists recent saved, reproducible ScienTwin analysis runs (optionally for one incident) or returns one run by ID with headline, seed, engine versions, catalog revision and SHA-256 fingerprint. | runId?: string, incidentId?: string |
| `investigate_incident` | Read-only, one bounded call: blast radius, power and missingness, seeded uncertainty, recovery options vs baseline, live Teamwork Graph response network, integrity holds, approval status and next steps. Saves no results. | incidentId: string, iterations?: integer, seed?: integer |
| `get_incident_context` | Read-only. Lifecycle state, severity, linked evidence runs, submitted recovery plan, approval validity (exact plan version, evidence check), integrity holds, Jira task status and next steps for one incident. | incidentId: string |
| `get_integrity_holds` | Read-only. Scientific Circuit Breaker holds on research assets: mandatory reviews versus advisory warnings, causes per incident, policy version and release conditions. Agents cannot release holds. | incidentId?: string |
| `prepare_corrective_actions` | Read-only DRAFT of the Jira corrective tasks ScienTwin would generate from an incident's submitted plan and holds. Creates nothing; a person creates tasks in the app after approval and confirmation. | incidentId: string |
| `get_evidence_passport` | Read-only. Summarizes a versioned Evidence Passport: blast radius, power change, plan and decisions by role, completeness gaps, referenced runs and content fingerprint (integrity check, not a signature). | incidentId: string, version?: integer |
| `verify_evidence_passport` | Read-only. Recomputes an Evidence Passport's SHA-256 content fingerprint and checks that every referenced saved run still matches its fingerprint. Reports verified or which part changed. | incidentId: string, version?: integer |
| `get_response_network` | Read-only. Live Teamwork Graph: Atlassian teams linked to the Jira projects holding an incident's corrective work, with relationship paths, confirmed vs candidate responsibility and ownership gaps. Stores no graph data. | incidentId: string |
| `audit_decision_evidence` | Read-only independent audit: replays the runs behind an incident's recovery decision, checks approval binding and evidence freshness, verifies the Evidence Passport and returns supported / caveats / not supported. | incidentId: string |

Every response has the same shape: `{ status: "ok", summary, data, disclaimer }` or `{ status: "error", summary, error: { code, message, fieldErrors? } }`. A validation problem names the field and the allowed range; the tool does not guess.

## 4. Recommended workflows

| Goal | Call |
|---|---|
| Full briefing on one incident | `investigate_incident` (one call, one catalog snapshot; about 4× fewer storage reads than four separate calls, see §6) |
| Power for given group sizes | `calculate_statistical_power` |
| Deeper statistics for a study | `get_study_context` → `assess_missingness` |
| What-if on recovery | `compare_recovery_plans` → `validate_recovery_plan` with chosen action IDs |
| How likely is each plan to work? | `compare_recovery_plans` with `uncertaintyScenarios: 500` (top 3 plans in shared scenarios; estimates, not guarantees), if your client exposes these optional inputs (some clients do not); otherwise the UI's **Recovery → Under uncertainty** tab |
| Governance status | `get_incident_context` → `get_integrity_holds` |
| Evidence audit | `audit_decision_evidence` (one call), or `get_evidence_passport` → `verify_evidence_passport` |
| Who must coordinate | `get_response_network` |

## 5. Consistency guarantee

All tools call the same core as the UI (`computeAnalysis`, governance services). With the same inputs, engine versions and seed, the numbers match the UI exactly. The Monte Carlo tools are seeded, and the seed is returned. Tests: `science-api.test.ts`, `governance.test.ts` (`investigate_incident` reproduces its uncertainty block exactly with the same seed).

## 6. Cost and limits

Measured in tests with the in-memory store that counts Forge storage traffic (the project documentation, Phase 5):

| Call | Storage read |
|---|---|
| Any tool on a cold function instance | ≈ 0.65 MB (one catalog snapshot load) |
| `investigate_incident`, warm instance | ≈ 22 KB |
| Old four-call briefing, cold | ≈ 4 × 0.65 MB |

External calls usually reach a cold instance, so prefer `investigate_incident` for briefings. The free Forge allowance (0.1 GB reads per month, shared by development, the demo and judges) covers roughly 150 cold calls a month.

Bounded execution:
- `investigate_incident`: 200–2,000 iterations;
- `simulate_disruption`: up to 10,000;
- the optimizer: at most the documented number of candidate plans.

## 7. Security

- Read-only by construction. No tool approves plans, releases holds, closes incidents, creates Jira work items or changes evidence; those need an authorized person in the ScienTwin UI.
- The only write a tool makes is one entry in a small technical log of tool calls (the last 20 per tool: time, success or failure, a short outcome such as a count or an error code; no inputs and no user identity). It feeds the Integration Hub diagnostics and is disclosed in the privacy policy. Research data, governance records, runs and passports are never written.
- Results contain synthetic research data, research roles and counts, never account IDs or personal data.
- Text stored in records is returned as data. Clients should treat it as untrusted, and the provided skill (`SKILL.md`) says so.

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Tool missing in the client | Reconnect the client after a deploy; check the admin switch |
| `study not found` / empty results | The demo data isn't loaded on that site (Settings → Load demo organization) |
| `VALIDATION_ERROR` | Read `fieldErrors`; inputs are scalars and lists are comma-separated |
| Slow first call | Cold start plus snapshot load; later calls are faster |
