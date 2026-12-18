# ScienTwin AI: installation and evaluation guide for judges

ScienTwin AI is a Jira app for biomedical research organizations. When a lab disruption happens (a freezer failure, an instrument outage, a dataset problem), it traces which studies are affected, calculates the statistical consequences, simulates and ranks recovery options, and coordinates human-approved corrective tasks in Jira. It records everything in a reproducible Evidence Passport.

> **Synthetic data only.** ScienTwin is a research decision-support prototype. It gives no diagnosis or treatment advice and is not a validated medical device.

> **Previously named VitaTwin AI.** Records created before the rename (Evidence Passports, Jira tasks, demo data) keep the original name, and the Jira label is still `vitatwin`. This is intentional: rewriting stored evidence would change its fingerprints.

## 1. Requirements

| Need | Why |
|---|---|
| An Atlassian Cloud site with **Jira** where you are a site admin | ScienTwin is a Jira-only app (no Confluence needed) |
| **Rovo** enabled on the site (optional) | Only needed to chat with the ScienTwin Research Sentinel agent. Every other feature works without Rovo |
| An MCP client such as Claude Code (optional) | Only needed to call ScienTwin's tools from outside Atlassian |

## 2. Install

1. Open the installation link given in the Codegeist 2026 Devpost submission.
2. Choose your site, select **Jira**, and accept the permissions. The permissions list is in §6.
3. In Jira, open **Apps → ScienTwin AI**.

## 3. First run (2 minutes)

1. On **Overview**, click **Load the synthetic demo organization**. This loads 7 studies, 2,529 synthetic specimens and 3 incidents.
2. **Settings → Access and roles**: add yourself to **incident-coordinator**, **biostatistician** and **quality-manager**. Approvals are role-checked on the server.
3. **Settings → Scientific policies**: tick **Single-reviewer demonstration mode** and save. This lets one person approve a plan, and every such approval is labelled "separation of duties waived". Leave it off for normal use.

## 4. A 10-minute evaluation path

Click **Guided walkthrough** in the top bar. It opens each real screen in order and never changes data or creates Jira tasks by itself.

| Step | Where | What to look for |
|---|---|---|
| 1 | Incidents → INC-A-FRZ-02 (Scenario A, freezer failure) | 3 seeded incidents; open the incident workspace |
| 2 | Digital Twin | dependency graph with minimap; click a record for its explained path; **Full screen** |
| 3 | Incident workspace → **Impact analysis** tab | 28 confirmed affected records; STUDY-ONC-01 power **85.1% → 75.9%**; unequal loss flagged for review |
| 4 | **Simulation** tab | seeded Monte Carlo (try seed 42 twice: identical results); Scenario B lab operations (backup 9.0 d vs repair 11.4 d) |
| 5 | **Recovery** tab → Compare recovery plans | 16 candidate plans, 6 feasible; the baseline (85.1% before, 72.1% with no recovery); set the budget to 0 and you get "no feasible plan" with reasons |
| 6 | **Governance** tab | **Evaluate circuit breaker** (mandatory review on STUDY-ONC-01); submit and approve a plan |
| 7 | **Jira tasks** tab | preview tasks, choose **a test project**, create; click create again: no duplicates |
| 8 | Any created Jira task | the issue view shows the **ScienTwin evidence trace** panel (incident, plan, reviews, passport) |
| 9 | **Evidence** tab, then Evidence Passport | generate and **verify** the Evidence Passport; export JSON or Markdown |
| 10 | Rovo (if available) | Ask Rovo → ScienTwin Research Sentinel → "Investigate INC-A-FRZ-02 end to end" |

The standalone Integrity Analytics, Simulation Studio and Recovery Optimizer pages show the same engines for any incident, or for several at once.

Try your own inputs: change effect size, budget, repair time, iterations or seed. Or import your own synthetic dataset in **Settings → Import** (JSON or CSV; an example file is provided).

## 5. Optional: call ScienTwin from an external MCP client

A site admin must allow external tools first: **admin.atlassian.com → Apps → Sites → your site → Connected apps → ScienTwin AI → Expose tools to MCP-compatible apps**.

```bash
claude mcp add --transport http vitatwin https://mcp.atlassian.com/forge/<app-id>
```

In the client, type `/mcp`, choose **vitatwin** and authenticate with your Atlassian account. Then ask: *"Use vitatwin investigate_incident for INC-A-FRZ-02."* Full guide: [`mcp-toolkit/SKILL.md`](mcp-toolkit/SKILL.md).

## 6. Permissions and data

| Scope | Used for |
|---|---|
| `storage:app` | ScienTwin's records, stored in this installation only |
| `read:jira-work`, `write:jira-work` | listing projects and issue types; creating corrective tasks **only after a person confirms**; reading their status |
| `read:jira-user` | role assignment (user search) and display names |
| `report:personal-data` | weekly report to Atlassian of the account IDs ScienTwin stores (roles, approvals, reviews), as Atlassian requires; closed accounts are erased automatically |
| `read:graph:user:atlassian`, `read:graph:team:atlassian`, `read:graph:issue:jira`, `read:graph:project:jira` | Teamwork Graph: your Atlassian teams and related work (Preview API) |

ScienTwin stores Atlassian account IDs (never names or emails) for roles, approvals and the audit trail; Evidence Passports record people as pseudonyms. The app has no external servers and makes no outbound network calls; it runs on Atlassian (Forge).

## 7. Troubleshooting

| Symptom | Fix |
|---|---|
| Overview shows no data | Click **Load the synthetic demo organization** and wait for "Completed" |
| "You have: none" when approving | Add yourself to the roles in step 3.2 |
| Agent not listed in Rovo | Rovo must be enabled on the site; open Ask Rovo → View all agents |
| Teamwork Graph shows no teams | You are in no Atlassian team, or an admin has not granted the graph permissions. The app shows this instead of inventing teams |
| Safari doesn't show a change | Reload with **Option + Cmd + R** |

Known limitations: [SUPPORT.md](SUPPORT.md#known-limitations).
