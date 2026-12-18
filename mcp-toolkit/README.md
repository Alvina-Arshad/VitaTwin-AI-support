# ScienTwin AI: client skill and tool reference for MCP clients

ScienTwin AI is a Forge app for Jira that traces how a lab disruption (a freezer failure, an instrument outage, a compromised dataset) reaches studies, datasets, analyses and deadlines, and what that means statistically. It exposes 16 **read-only** tools to AI clients through Atlassian's MCP gateway (`rovo:mcp`, Preview).

| File | What it is |
|---|---|
| `SKILL.md` | An Agent Skill for MCP clients: when to call which tool, expected values on the synthetic demo data, and reporting rules (uncertainty, "not a digital signature", no invented numbers) |
| `TOOLS.md` | Tool reference: the 16 tools with their inputs, connection steps, workflows, cost and limits, security |

**Requirements**
- ScienTwin AI installed on your Jira Cloud site.
- A site administrator has enabled *Expose tools to MCP-compatible apps* for the app (off by default).
- Each user authorizes the client through Atlassian's OAuth consent; tools run with that user's own permissions.

**What the tools do not do:** approve plans, release integrity holds, close incidents, create Jira work items or edit research data. Those stay with authorized people in the app. Each call adds one entry to a small technical log of tool calls (time, success or failure, a short outcome; no inputs, no user identity).

**Data:** the demo organization is synthetic. ScienTwin is decision support for research operations; it gives no clinical, diagnostic or regulatory advice.

**Licence:** MIT (see `LICENSE`), © 2026 Alvina Arshad. The licence covers only the files in this toolkit, not the ScienTwin AI app or its source code.

