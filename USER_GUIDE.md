# ScienTwin AI for Jira: user guide

ScienTwin AI is a Jira Cloud app for research organizations. When a laboratory disruption happens, such as a freezer failure, an instrument outage or a dataset problem, ScienTwin:
- traces which studies, observations, datasets, analyses and deliverables depend on the affected material;
- calculates the statistical consequences;
- simulates and compares recovery options;
- coordinates human-approved corrective tasks in Jira.

Each investigation is recorded in a versioned, verifiable **Evidence Passport**.

> **Important.** ScienTwin is decision support for research operations.
> - It gives **no clinical diagnosis or treatment advice** and is **not a medical device**.
> - It holds **no regulatory certification** (for example HIPAA, GDPR or GxP).
> - Use it with **synthetic or de-identified operational research data** only. Never enter patient-identifiable or confidential laboratory data.

**Contents**
1. Requirements
2. Install
3. Get started
4. Find your way around
5. Research Catalog
6. Digital Twin
7. Incidents and the incident workspace
8. Integrity Analytics
9. Simulation Studio
10. Recovery Optimizer
11. Reviews and approvals
12. Jira corrective tasks
13. Evidence Passport
14. Rovo agents and MCP tools (optional, Preview)
15. Integrations and diagnostics
16. Permissions, data and privacy
17. Known limitations
18. Troubleshooting and support

---

## 1. Requirements

| You need | Why |
|---|---|
| A Jira Cloud site, and site administrator rights to install apps | ScienTwin is a Jira app. Confluence is not needed. |
| Rovo on the site (optional) | Only for the ScienTwin Research Sentinel agent. Every other feature works without Rovo. |
| An MCP-compatible client (optional) | Only for calling ScienTwin's read-only tools from outside Atlassian. |

## 2. Install

1. In Jira, open **Apps → Explore more apps** and search for **ScienTwin AI for Jira**. You can also open the Atlassian Marketplace listing directly.
2. Select **Get app** and review the permissions. Section 16 explains each one.
3. When the installation finishes, open **Apps → ScienTwin AI**.

The app runs entirely on Atlassian's infrastructure (Forge). It has no servers of its own and makes no calls outside Atlassian.

## 3. Get started

1. **Load data.** On **Overview**, choose **Load the synthetic demo organization**. A progress bar runs until the load is complete. The demo contains 7 studies, 2,529 synthetic specimens, 561 relationships and 3 incidents. You can import your own synthetic data instead (section 5.3).
2. **Assign research roles.** Approvals and review decisions are checked on the server against research roles.
   - Open **Settings → Access and roles** and assign people to roles such as *Incident coordinator*, *Biostatistician* and *Quality manager*.
   - The same tab sets workspace administrators and editors. Jira administrators are always workspace administrators. Everyone else can view, or edit if you allow all users to edit.
3. **Choose the review policy.** **Settings → Scientific policies** sets the thresholds that put research under review.
   - **Single-reviewer demonstration mode** lets one person approve a plan alone, for example when evaluating the app. Every such approval is labelled "separation of duties waived".
   - Leave it off for normal use.
4. **Take the guided walkthrough.** Select **Guided walkthrough** in the top bar. Ten steps take you through a synthetic freezer failure, from impact to Evidence Passport.
   - Each step opens the real screen.
   - **Back** and **Next** move between steps, and you can show or hide the instructions for each step.
   - **Exit** stops the walkthrough. **Resume walkthrough** returns you to the same step later.
   - The walkthrough never changes data or creates Jira work items by itself.

## 4. Find your way around

- **Top bar:**
  - the navigation toggle;
  - when you are working on an incident, that incident (select it to return to its workspace);
  - a reminder that the app is for synthetic data;
  - the walkthrough;
  - **Help**.
- **Sidebar:**
  - **Workspace:** Overview, Research Catalog, Digital Twin, Incidents, Integrity Review Queue.
  - **Scientific Intelligence:** Integrity Analytics, Simulation Studio, Recovery Optimizer, Evidence Passport.
  - **Platform:** Research Agent, Integrations, Settings, Help.
  - Collapse the sidebar to icons with the toggle. Labels then appear as tooltips.
- **Overview:** every figure is computed from your stored records. You see:
  - studies, specimens, relationships and incidents;
  - the active incidents with their severity, stage and scientific impact;
  - the latest saved integrity analysis: power before and after for each study, the change in percentage points, the target, and whether the analysis is still current;
  - recovery progress, items needing attention, recent activity and integration health.
- Truncated text and icon-only buttons show a tooltip on hover or keyboard focus. Press **Escape** to close menus, dialogs and tooltips.

## 5. Research Catalog

### 5.1 Records
The catalog holds studies, cohorts and groups, laboratories, equipment, specimen batches, people (synthetic research roles), datasets, analyses and deliverables. You can:
- search and filter by record type;
- open a record to see its **Details**, **Relationships**, **Atlassian links** and **Audit** history.

### 5.2 Editing
Editors can create, edit, archive and delete records.
- Every change is validated on the server, raises the record's revision number and is written to the audit trail.
- Relationships connect records, for example specimen batch → group → study → dataset → analysis → deliverable. The app uses them to trace impact.

### 5.3 Import, export and reset
In **Settings**:
- **Import:** load synthetic data as JSON or CSV tables.
  1. **Validate and preview** checks everything first and writes nothing.
  2. Review the counts, errors and warnings.
  3. Choose **Import** and confirm. The import must match exactly what you previewed.
  - A single error blocks the whole import.
  - Imports never overwrite demo records or records you created by hand.
  - Fields that look like personal identifiers are rejected (for example patient, names, date of birth, record numbers, email, phone and address).
  - Limits: 2 MB per import, 3,000 records, 9,000 relationships.
- **Export:** download the catalog as JSON (the `vitatwin-catalog` format, which can be imported again) or one table as CSV.
- **Export all app data (administrators only):** **Settings → Export → Export all app data (JSON)** downloads one file with everything ScienTwin stores for this site: research records, relationships, incidents, saved runs, incident workflow records with approvals, integrity holds, Evidence Passports exactly as issued, the audit trail, access settings, role assignments, scientific policies and the personal-data inventory.
  - Use it for your records, for data-protection requests (find a person by their account ID) or before uninstalling. It cannot be imported back.
  - **The file can contain personal data** (Atlassian account IDs). Store it securely, share it only with authorized people and delete it when you no longer need it.
  - The download goes straight to your device. ScienTwin keeps no copy and logs none of its content; the audit trail records who started the export.
  - Evidence Passports in the file keep their content fingerprints, so they can still be verified.
- **Data management:** load or re-apply the demo organization, or reset the demo data. Reset asks for confirmation and removes only demo records. If your own records refer to demo records, it stops and lists them.

## 6. Digital Twin

![Digital Twin: impact paths of the freezer failure INC-A-FRZ-02 through specimen batches to study groups, experiments and datasets](docs/screens/highlight-1-digital-twin.png)

The Digital Twin draws your research dependencies as a graph that is generated from stored records.
- **Scope and direction:** choose what the graph shows and which way dependencies are traced.
- **Find a record:** search for a record and select it.
- **Explain a path:** select an affected record to highlight the path that connects it to the disruption. The inspector explains why the record is affected.
- **Controls:** zoom, fit to view, full screen, a minimap and a legend.
- **Canvas:** light by default; switch to a dark canvas if you prefer.

## 7. Incidents and the incident workspace

**Incidents** lists laboratory disruptions with their severity, lifecycle stage, integrity reviews and Jira tasks. A severity that has not been set shows as "Not assessed". You can also **record a custom incident** with synthetic data.

Open an incident to work on it in its **workspace**. The tabs follow the investigation:

| Tab | What you do there |
|---|---|
| **Overview** | Lifecycle stage, timeline, notes, ownership (research team, people, and Atlassian teams where available), and, first on the tab, **Teams and coordination**: link responsible Atlassian teams and check the response network (section 15) |
| **Impact analysis** | Scientific blast radius and statistical power for this incident (section 8) |
| **Simulation** | Uncertainty and laboratory operations for this incident (section 9) |
| **Recovery** | Compare plans and submit one for approval (section 10) |
| **Governance** | Integrity reviews and the approval decision (section 11) |
| **Jira tasks** | Preview, confirm and create corrective work items (section 12) |
| **Evidence** | Saved analysis runs, the Evidence Passport and the **Independent evidence audit** (section 13) |

An incident moves through these stages:
- Reported
- Under investigation
- Impact assessed
- Recovery planning
- Awaiting approval
- Approved
- Recovery in progress
- Verification required
- Resolved
- Closed

It can also be **Reopened** or **Cancelled**. Some moves need evidence first. For example, *Impact assessed* requires a linked analysis run.

## 8. Integrity Analytics

Integrity Analytics shows, for one incident or several at once:
- **Blast radius:** confirmed, potential and exposure-only records, plus independent observations lost or at risk. Each observation is counted once.
- **Statistical power:** power before and after the loss for each affected study, with the change and the target.
- **Missingness:** whether loss is unequal between groups. A flag means expert review is required; it is not a diagnosis of bias.
- **Sensitivity:** how results change under less favourable assumptions about the missing data.
- **Sample size:** the minimum detectable effect and the extra observations needed to restore power.
- **Assumptions:** the model and its limits.

**Supported designs:** two independent groups with a continuous outcome (normal approximation). Other designs are reported as unsupported; they are never estimated.

**Save run** stores a reproducible analysis, with its inputs, seed, engine version, catalog revision and a content fingerprint.

## 9. Simulation Studio

- **Monte Carlo uncertainty:** a seeded simulation over repair time, at-risk failures, extra loss, backups, capacity, cost and delay, with up to 10,000 iterations.
  - Results come as distributions, threshold-exceedance probabilities, drivers and a convergence check.
  - The same seed gives identical results.
- **Laboratory operations:** a discrete-event simulation of queues, repairs and backup equipment.
  - It shows milestones, a resource timeline, utilization and backlog, and work packages.
  - You can compare policies such as *activate backup* and *wait for repair*.
- **Saved runs and replay:** open a saved run and replay it. ScienTwin reports whether the replay reproduces the stored fingerprint, or which engine version or input changed.

Simulation results are estimates from synthetic models, not validated risk predictions.

## 10. Recovery Optimizer

![Recovery Optimizer, Compare plans: expected power against incremental cost, highest-ranked feasible plan circled](docs/screens/highlight-2-recovery-plans.png)

- **Compare plans:**
  - ScienTwin generates recovery plans from your stored resources (backups, transfers, retests, reprocessing, recruitment, protocol review).
  - It checks each plan against budget, time, power and deadline limits.
  - It shows feasible plans, the trade-off set and **rejected plans with their reasons**, always next to a **no-recovery baseline**.
  - If no plan fits your limits, ScienTwin says so and explains why.
- **Test your own plan:** check a plan you put together yourself against the same limits.
- **Method and assumptions:** how plans are generated and scored.

Plans are proposals for expert review. ScienTwin never approves a plan by itself.

## 11. Reviews and approvals

**Scientific Circuit Breaker.** In the incident workspace, **Governance → Evaluate circuit breaker** applies the scientific policy to the impact results.
- Affected studies or groups are placed under **mandatory review**, or get an **advisory warning**.
- Each review lists its causes, for example observation loss, power below target or unequal loss between groups.
- The **Integrity Review Queue** collects open reviews across incidents.
- Only an authorized reviewer can release a review, and a written justification is required. AI agents cannot release reviews.
- The circuit breaker is a review status inside ScienTwin; it does not block Jira workflow transitions.

**Approval.** Submit a recovery plan from the **Recovery** tab.
- Reviewers with the required research roles approve or reject **the exact plan version**. Each plan version has its own fingerprint.
- If the catalog changes so that the plan's cost, duration, power, feasibility or missed milestones differ, the approval no longer applies.
- People without the required role are refused, and the reason is shown.

## 12. Jira corrective tasks

After approval, open the **Jira tasks** tab:
1. **Preview** the corrective tasks ScienTwin drafts from the approved plan and the open reviews.
2. Choose a Jira project and work type.
3. Confirm to create the tasks.

Rules for created tasks:
- Tasks are created **once**. Creating again does not make duplicates.
- Tasks are labelled `vitatwin` and link back to the incident.
- **Refresh status from Jira** shows the current status and assignee of each task.

**Evidence trace in Jira.** On work items that ScienTwin created (label `vitatwin`), the Jira issue view shows a read-only **ScienTwin evidence trace**. It lists:
- the incident;
- the approved plan and whether its approval is still valid;
- the integrity reviews;
- the Evidence Passport.

A link opens the incident in ScienTwin.

## 13. Evidence Passport

![Evidence Passport version 3 for INC-A-FRZ-02, verified: content intact and every referenced run intact](docs/screens/highlight-3-evidence-passport.png)

The Evidence Passport is a versioned record of an investigation. It contains:
- the blast radius and the power change;
- the analysis runs used, with their engine versions and seeds;
- the plan and the decisions made on it, by role;
- the Jira actions;
- any sections that are still incomplete.

Using the passport:
- Generate a new version from the incident's **Evidence** tab or the **Evidence Passport** page.
- **Verify** recomputes the passport's content fingerprint (SHA-256) and checks every referenced analysis run against its own fingerprint. The result is either *verified* or the name of the part that changed.
- **Export JSON**, **Export Markdown** or **Print**.

People appear in the passport as pseudonyms, never as names. The content fingerprint is an integrity check; it is **not** a digital signature or a certification.

**Independent evidence audit.** On the **Evidence** tab, **Audit the decision**:
- replays the saved analysis runs behind the approved recovery plan;
- checks that the approval still matches the current evidence;
- verifies the latest passport.

The result is a verdict:
- *supported*;
- *supported with caveats*;
- *not supported*;
- *no decision* (nothing approved yet).

Blockers are listed first, then caveats. "Supported" means consistent with the recorded evidence. It does not mean the science is correct. The audit changes nothing; only authorized people can change a decision.

## 14. Rovo agents and MCP tools (optional, Preview)

ScienTwin adds two Rovo agents. In Rovo chat, open the agent list and choose one.
- **ScienTwin Research Sentinel** investigates. It can:
  - investigate an incident;
  - calculate power, simulate a disruption and compare plans;
  - show which teams are connected to the incident's Jira work;
  - read reviews, workflow state or the Evidence Passport.
  - It uses 16 **read-only** tools and five reusable Rovo skills: impact investigation, statistical integrity, recovery evaluation, evidence audit and response coordination.
- **ScienTwin Evidence Auditor** reviews independently. It checks whether an approved recovery decision is supported by the recorded evidence: it replays the runs, verifies the passport and lists blockers and caveats. It doesn't propose plans. It shares the evidence-audit and statistical-integrity skills with the Sentinel.
- Both agents use the same engines as the app, so they give the same numbers.
- **Neither agent can** approve plans, release reviews, create Jira work items, close incidents or change evidence. They say so when asked.

**Atlassian MCP.** The same 16 tools are available to MCP-compatible clients.
1. A site admin first enables them: **Atlassian Administration → Apps → Sites → your site → Connected apps → ScienTwin AI → Expose tools to MCP-compatible apps**.
2. Add the server in your client:
   ```bash
   claude mcp add --transport http vitatwin https://mcp.atlassian.com/forge/<app-id>
   ```
3. Authenticate with your Atlassian account.

**What an MCP client receives.** It gets the results of the tools the user calls, within that user's permissions. Results can include:
- study and researcher names;
- incident and analysis results;
- Jira work item keys, summaries and statuses;
- Atlassian team names.

They never include account IDs. Your client usually sends these results to its own AI provider, under your organization's agreement with that provider. ScienTwin does not send them anywhere itself. Leave external access off if you don't want this.

`rovo:skill`, Atlassian MCP for Forge apps and the Teamwork Graph API are **Preview** features from Atlassian. Their behaviour depends on Atlassian and on your site's settings.

The **Research Agent** page in ScienTwin lists the tools and suggested questions.

## 15. Integrations and diagnostics

**Integrations → Run live diagnostics** checks:
- the Forge back end and storage;
- Jira access;
- Teamwork Graph;
- Rovo and MCP configuration.

Each row shows a real result. For example, if Teamwork Graph returns no teams, the row says that no teams were returned; it does not show sample teams.

**Teamwork Graph.** ScienTwin reads your Atlassian teams and related Jira work, read-only, to show organizational context. Each piece of context is labelled with where it came from. If an administrator has not granted the graph permissions, or you belong to no team, you see an explicit message instead.

**Teams and coordination.** The first card on an incident's **Overview** tab:
- **Link teams** opens a list of your own Atlassian teams. Tick the responsible teams and choose **Save linked teams**. Each team is confirmed live by Teamwork Graph, with at most 5 per incident.
- **Check Teamwork Graph** shows which Atlassian teams are linked to the Jira projects holding the incident's corrective work, each with its path:
- **Confirmed:** a person linked the team to the incident.
- **Candidate:** Teamwork Graph links the team to the project. A candidate is not treated as responsible until a person links it.

Teams are matched by their Atlassian ID, never by name. Gaps are listed, for example a project with no team. An empty result can mean either that no team is linked to that Jira space or that a Teamwork Graph permission is missing; ScienTwin says both. The network is retrieved live and not stored.

After you link teams, the network refreshes automatically.

## 16. Permissions, data and privacy

| Permission | Used for |
|---|---|
| `storage:app` | Storing ScienTwin's records for this installation only |
| `read:jira-work` | Listing projects and work types; reading the status of tasks ScienTwin created |
| `write:jira-work` | Creating corrective work items and links, only after a person confirms |
| `read:jira-user` | Finding people for role assignment and showing display names |
| `report:personal-data` | Reporting the Atlassian account IDs ScienTwin stores to Atlassian each week, as Atlassian requires, and erasing closed accounts |
| `read:graph:user:atlassian` | Teamwork Graph: people (read-only) |
| `read:graph:team:atlassian` | Teamwork Graph: teams (read-only) |
| `read:graph:issue:jira` | Teamwork Graph: related Jira work items (read-only) |
| `read:graph:project:jira` | Teamwork Graph: related Jira projects (read-only) |

**Where data lives.** All ScienTwin data is stored in Atlassian's Forge hosted storage (the key-value store and Custom Entities) for your installation only.
- ScienTwin stores nothing outside Atlassian and itself makes no calls outside Atlassian. Data leaves Atlassian only if your site admin enables external MCP access and your users connect an AI client (section 14).
- **Data residency:** Forge hosted storage follows your site's data residency location, and ScienTwin keeps no data anywhere else. *In scope:* all ScienTwin records, analysis runs, governance records, Evidence Passports and the audit trail. *Not covered by Atlassian's documentation:* where the app's code runs and where platform logs are kept.

**Personal data.** ScienTwin stores **Atlassian account IDs**, never names or email addresses. It uses them for:
- role assignments;
- approvals and review decisions;
- the owner of an incident;
- the person who started a saved run;
- the audit trail.

Display names are fetched from Atlassian only when they are shown. When Atlassian reports that an account has been closed, ScienTwin replaces that account ID everywhere it is stored; Evidence Passports then show "Erased user" and still verify. The account ID of a person whose account is still active cannot be removed individually from the audit trail or the workflow history. Free-text fields such as notes and justifications are stored as you write them, so do not enter personal or patient information.

**Retention.**
- Data stays until you delete it in the app or uninstall the app.
- **Delete all** in Settings removes research data, saved runs, workflow records and Evidence Passports. The **audit trail**, access settings and role assignments are kept until uninstall; the audit trail is an integrity record.
- To keep a copy before deleting or uninstalling, use **Export all app data** (§5.3).

**Handling a person's deletion request (administrators).** Your organization decides whether the data must be deleted and whether an exception applies; these steps are the tools the app offers:
1. **Export all app data** and search the file for the person's account ID and their name.
2. In **Access and roles**, remove the person from administrators, editors and research roles.
3. Change or delete research records and incidents that name them.
4. For each affected incident, open its incident workspace → **Evidence** tab → **Administration** → **Reset workflow…** (administrators). This removes the timeline, notes, plan, approvals and the Jira task list; issued Evidence Passports stay.
5. The audit trail, hold history of holds that other incidents still cause, bulk-operation history and issued Evidence Passports remain. They are removed when the person's Atlassian account is closed (automatically, after Atlassian reports it), by **Delete all workspace data** (except the audit trail), or by uninstalling. If that is not enough, contact the publisher (DPA section 8.4).
- After uninstallation, Atlassian's Forge platform keeps the soft-deleted data for 28 days. A recovery can be requested within 21 days. After that, Atlassian deletes it.

**Logs.** ScienTwin writes short technical logs inside Atlassian, with event names, counts and status values. Record identifiers such as incident IDs are replaced by short one-way references, error messages are not logged, and email addresses, account IDs and tokens are masked. Atlassian shows these logs to the app's publisher for 30 days for troubleshooting. Your site admin can turn off log access for the app in Atlassian Administration.

Privacy policy: https://github.com/Alvina-Arshad/VitaTwin-AI-support/blob/main/PRIVACY.md

## 17. Known limitations

- **Statistics:** two independent groups with a continuous outcome (normal approximation) only. Other designs return an explicit "unsupported" result.
- **Simulation** results are synthetic estimates, not validated risk predictions.
- **Reviews:** the circuit breaker is a review status inside ScienTwin. It does not block Jira workflow transitions.
- **Preview features:** Rovo skills, Atlassian MCP for Forge apps and the Teamwork Graph API are Preview features from Atlassian.
- **Teamwork Graph** reads the teams of the person using the app and, for the response network, the teams linked to the incident's Jira projects (at most three projects). It never reads team members or browses the whole team directory.
- **Jira tasks:** duplicate creation is prevented with a lock and label reconciliation. In a rare interruption during creation, re-running **Create** reconciles the existing tasks.

## 18. Troubleshooting and support

| Symptom | What to do |
|---|---|
| Overview shows no data | Choose **Load the synthetic demo organization** and wait until it completes |
| "You have: none" when approving | Assign yourself the required research roles in **Settings → Access and roles** |
| The agent is not listed in Rovo | Rovo must be enabled on your site. Open the agent list in Rovo chat |
| Teamwork Graph shows no teams | You belong to no Atlassian team, or an administrator has not granted the graph permissions |
| A change does not appear | Reload the page. In Safari, use **Option + Cmd + R** |

**Support:** open an issue at https://github.com/Alvina-Arshad/VitaTwin-AI-support/issues. Do not include personal data. For security problems, use the support contact on the Marketplace listing instead of a public issue. Support is best effort by an independent developer, with no guaranteed response time.
