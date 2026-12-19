<p align="center">
  <img src="docs/banner.png" alt="ScienTwin AI for Jira — Protect the integrity of scientific evidence when lab operations fail" width="900" />
</p>

# ScienTwin AI

**Biomedical Research Integrity & Resilience Platform**  
*Protecting the integrity of scientific evidence.*

![Forge](https://img.shields.io/badge/Atlassian-Forge-0052CC) ![Production](https://img.shields.io/badge/Production-Forge%203.3.0-0F766E) ![Tests](https://img.shields.io/badge/Tests-372%20passed-0F766E) ![Data](https://img.shields.io/badge/Data-synthetic%20only-5F6F84)

**A Jira incident tells you what failed. ScienTwin tells you which scientific evidence is at risk, what can be recovered, and how the decision was made.**

Built for research operations managers, biostatisticians, principal investigators and quality teams in biomedical research, biobanks and pharmaceutical research. Entered in Atlassian Codegeist 2026 — Apps for Specialized Industries.

[Evaluation guide](JUDGE_GUIDE.md) · [User guide](USER_GUIDE.md) · [MCP toolkit](mcp-toolkit/README.md) · [Support](SUPPORT.md)

> This is the public product showcase and support repository. The application source code remains private. The demo uses synthetic research data only. ScienTwin is decision support for experts, not clinical or regulatory decision-making software.

## Why it exists

When a freezer fails, a mass spectrometer stops working or a dataset is compromised, the damage is not limited to equipment downtime. Research groups may lose independent observations, a study may fall below its planned power, and downstream analyses or milestones may be affected. A normal incident ticket does not calculate those scientific consequences.

ScienTwin connects research dependencies, statistical consequences, recovery planning and accountable execution in one Jira workflow.

![ScienTwin overview in the production Jira app](docs/screens/overview.png)

*Production installation (Forge 3.2.0), 18 December 2026; this screen is unchanged in 3.3.0. Synthetic organization: 7 studies, 2,529 specimens, 561 scientific relationships and three seeded incidents.*

## One investigation, six capabilities

| Capability | What it delivers |
| --- | --- |
| **Scientific Blast Radius** | Trace direct, indirect and cascading effects with provenance; distinguish confirmed, potential and exposure records. Count independent observations, not aliquots. |
| **Statistical Integrity Engine** | Calculate planned-design power, differential loss, minimum detectable effect, sample-size requirements and sensitivity to missing-data assumptions. |
| **Research Stress Testing** | Seeded Monte Carlo (100–10,000 iterations) and discrete-event simulation of lab queues, equipment and backup resources. |
| **Counterfactual Recovery Optimizer** | Compare generated candidates against budget, capacity, time, power and deadline constraints; compare shortlisted plans under shared simulated scenarios. |
| **Scientific Circuit Breaker** | Place affected research records under integrity review and bind authorized human approval to an exact plan version. Holds apply inside ScienTwin, not Jira workflows. |
| **Reproducible Evidence Passport** | Record analysis inputs, seeds, engine versions, approvals and fingerprints. Verify integrity and replay where supported; trace approved work in Jira. |

## Demonstrated scientific impact

### A. Freezer excursion — a scientific integrity problem

![Dependency graph tracing the affected freezer](docs/screens/highlight-1-digital-twin.png)

*Production installation (Forge 3.1.0), before the display-name rename. The calculation logic is unchanged through 3.3.0.*

A freezer incident reaches **28 confirmed, 0 potential and 5 exposure records** across two studies. For the tracked oncology study, group A falls from 200 to 180 observations and group B from 200 to 140. The 20-percentage-point differential loss triggers expert review; it is not proof of bias.

| Assumption | Estimated statistical power |
| --- | ---: |
| Before incident | 85.1% |
| Confirmed losses only | 75.9% |
| All at-risk observations also lost; no recovery | 72.1% |
| Highest-ranked feasible recovery plan | 74.1% |

The 80% target is not restored by the illustrated recovery plan. The 74.1% estimate is compared with the **72.1% no-recovery case**, not with the optimistic 75.9% confirmed-loss estimate. A 1,000-iteration seeded simulation yields median power of 72.1% (P5–P95: 71.3–75.9%). Six of 16 generated recovery plans are feasible.

![Recovery candidates plotted against expected power and incremental cost](docs/screens/highlight-2-recovery-plans.png)

*Production installation (Forge 3.1.0). Ranking is among generated candidates, not a global optimum.*

### B. Instrument outage — a different decision under uncertainty

Power remains **87.3%** for the tracked study. The risk is operational. Three plans are compared using the same 500 seeded scenarios:

| Plan | Simulated probability of missing a milestone | 95% interval |
| --- | ---: | --- |
| Wait for repair | 40.4% | 36.2–44.8% |
| Activate backup MS-02 | 12.6% | 10.0–15.8% |
| Wait + protocol review | 55.4% | 51.0–59.7% |

The backup plan was chosen and human-approved in the demo because of its uncertainty result, rather than automatically taking the deterministic highest-ranked plan. These are assumption-dependent synthetic simulation results, not validated forecasts.

### C. Dataset defect — a data-quality problem

Read-only live calculations found 43 invalid observations, an 18-percentage-point differential loss and power declining from 73.8% to 66.7%. Ten of 24 generated plans were feasible. This incident was not advanced through governance and no passport was generated.

## From decision to evidence

In the completed freezer demonstration, eight approved Jira corrective tasks were created and completed, and the Jira board showed exactly those eight items, without duplicates. Evidence Passport v3 verified its stored fingerprint and all five referenced runs. The independent audit returned **supported with two caveats**: a documented single-reviewer demo waiver and an older optimizer engine version. Four of five runs reproduced; the engine-version difference was reported rather than hidden.

![Verified Evidence Passport in the deployed demo installation](docs/screens/highlight-3-evidence-passport.png)

*Authenticated development installation, release application logic. A verified fingerprint demonstrates content integrity, not a digital signature, scientific validity or regulatory certification.*

## Your data, exportable (new in 3.3.0)

Site administrators can download everything ScienTwin stores for their site as one JSON file: **Settings → Export → Export all app data (JSON)**. The file holds the research records and relationships, incidents, saved runs, incident workflow records with approvals, integrity holds, Evidence Passports exactly as issued, the audit trail, access settings, role assignments, scientific policies and the personal-data inventory.

- Use it for your own records, for data-protection requests (search the file for a person's account ID) or before uninstalling. It is a record, not a backup: it cannot be imported back.
- The download goes straight to the administrator's device. ScienTwin keeps no copy and logs none of its content; the audit trail records who started the export.
- Passports in the file keep their content fingerprints, so they can still be verified.
- The file can contain Atlassian account IDs. Store it securely and share it only with authorized people.

## Native Atlassian integrations

| Integration | Purpose and live evidence |
| --- | --- |
| **Rovo** | Research Sentinel investigates; Evidence Auditor independently checks recorded decisions. 16 read-only actions across the app, five native skills, seven of 22 prepared benchmark prompts run live and passed. |
| **Atlassian MCP** | Same 16 read-only tools exposed to authorized external clients. Claude Code demonstrated a full decision chain with numbers matching the app. Uncertainty-comparison parameters were not visible in the tested MCP client schema; that path is UI-verified only. |
| **Teamwork Graph** | Discovers teams linked to Jira projects holding corrective work. Live demo distinguished a human-confirmed team from an automatically discovered candidate, with ownership gaps and query provenance. |
| **Jira** | Human-approved, duplicate-safe corrective tasks and an issue-view evidence trace. AI channels cannot approve, release holds, create work or edit evidence. |

<p align="center"><img src="docs/screens/rovo-sentinel.png" alt="ScienTwin Research Sentinel in the live Rovo gallery" width="500" /></p>
<p align="center"><img src="docs/screens/rovo-auditor.png" alt="ScienTwin Evidence Auditor in the live Rovo agent list" width="500" /></p>

*Authenticated Rovo-enabled demo site, 18 December 2026. Agent-gallery screenshots demonstrate registration, not benchmark answers.*

## Architecture

![ScienTwin architecture: Jira, Rovo and MCP use a shared TypeScript core on Forge](docs/architecture.svg)

- **One scientific core:** shared TypeScript graph, statistics, simulation, optimization and governance logic for UI, Rovo and MCP. Identical inputs are tested for identical outputs across channels.
- **Forge-native:** Node.js 24, React 19, TypeScript, Vite, React Flow; Forge hosted storage scoped to each installation. The app has no external server or outbound network egress. Optional external MCP clients process authorized responses under their own arrangements.
- **Reproducibility:** explicit seeds, input hashes, versioned engines and output fingerprints; changed versions or missing evidence are reported, not silently accepted.
- **Quality:** 372 automated tests passed (one opt-in benchmark skipped), Forge lint clean, and 68 keyboard/overlay checks passed in each light and dark preview theme. Numerical tests compare with independent Python reference values. These are software checks, not clinical or regulatory validation.

## Installation and evaluation

- **Codegeist judges:** use the controlled installation link and configuration details in the submission, then follow the [evaluation guide](JUDGE_GUIDE.md).
- **Marketplace:** "ScienTwin AI for Jira", a separate registration of the same release (Forge 3.3.0), was **submitted for Marketplace review** on 18 December 2026. It is not listed until Atlassian approves it; this page will link to the listing then.
- **External MCP:** administrator enablement and individual Atlassian authorization are required. See the [client toolkit](mcp-toolkit/README.md).

## Responsible use and limitations

The supported statistical design is two independent groups with a continuous outcome using a normal approximation. Other designs return unsupported. Simulations depend on explicit assumptions; differential-loss warnings do not diagnose bias. The demo uses synthetic research data and a recorded single-reviewer waiver. No clinical, diagnostic or regulatory claims, scientific validation, full accessibility conformance or real-world impact study are claimed, and no HIPAA, GDPR or GxP certification is claimed. Rovo, MCP and Teamwork Graph availability depends on the Atlassian site and its preview-feature configuration.

Previously named VitaTwin AI. Historical records and internal identifiers retain that name intentionally to preserve evidence integrity.

## Documentation, policies and licence

[User guide](USER_GUIDE.md) · [Evaluation guide](JUDGE_GUIDE.md) · [MCP toolkit](mcp-toolkit/README.md) · [Support](SUPPORT.md)

[Privacy policy](PRIVACY.md) · [End-user terms](TERMS.md) · [Data Processing Agreement](DPA.md) · [Security policy](SECURITY.md) · [Legal notice / Impressum](LEGAL_NOTICE.md)

The MIT licence applies only to the [public MCP toolkit](mcp-toolkit/LICENSE), not to the private application or its scientific engine source code.
