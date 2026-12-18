# Security policy: ScienTwin AI for Jira

ScienTwin AI for Jira is an Atlassian Forge app published by Alvina, an independent developer. It runs entirely on Atlassian's infrastructure, has no servers of its own and makes no external network calls.

## Reporting a vulnerability

Please report security problems **privately**:
- **Email:** engr.alvina.arshad@gmail.com
- Use the subject line "ScienTwin security".

**Do not** open a public GitHub issue for a security problem.

Please include:
- what you found and why it is a security problem;
- the steps to reproduce it, on a test site with synthetic data;
- when you noticed it and your site type (Jira Cloud);
- your contact details, if you would like updates.

**Do not** include real personal data, patient data or confidential laboratory data in a report.

## Responsible disclosure

- Give us a reasonable time to fix the problem before any public disclosure. We will agree a date with you.
- Test only against your own sites and data. Do not access other customers' data, disrupt service or use social engineering.
- We will not take action against good-faith research that follows this policy.
- There is no paid bug bounty.

## What happens after you report

As a single independent developer, we can offer best effort only. These are targets, not guarantees:
1. **Acknowledge** the report. Our target is to acknowledge within **five business days**. This is a target for acknowledging receipt, not a guaranteed time to resolve the problem.
2. **Assess** its severity using the Atlassian Security Bug Fix Policy categories.
3. **Fix** it, aiming for the resolution time frames in Atlassian's Security Bug Fix Policy for Marketplace apps, and release the fix through the same tested process as every release. Resolution time depends on severity and complexity and is not guaranteed.
4. **Notify** Atlassian through its ecosystem support process when Atlassian requires it, for example for a security incident affecting customers.
5. **Tell you** when the fix is released. With your permission, we will credit you in the release notes.

## Security updates

- Fixes are delivered as Forge app updates. Updates that need no new permissions reach installations automatically.
- If a fix needs a new permission, a site admin must approve the update. We will explain why on the Marketplace listing and in the release notes.
- Security-relevant changes are summarised in the release notes on the Marketplace listing.

## Supported versions

Only the **latest released version** on the Atlassian Marketplace is supported. Forge delivers it to all installations. Older versions do not receive separate fixes.

## How the app is protected

- **Authentication and access:**
  - Authentication is handled by Atlassian; the app has no login or passwords of its own.
  - Calls to Jira and Teamwork Graph run with the current user's permissions.
  - Every write is authorized on the server. Plan approvals and integrity-review releases need the configured research roles.
  - Exporting all app data is limited to the app's administrators and checked on the server for every page of the export. Each export start is recorded in the audit trail.
- **AI and data storage:**
  - AI features (Rovo and MCP tools) are read-only. They cannot approve, release, create or delete anything.
  - Data stays in Atlassian's Forge storage, scoped to your installation.
  - The app uses no API tokens or other secrets.
- **Input and logging:**
  - All input is validated on the server.
  - Logs mask email addresses, account IDs and access tokens. Record identifiers are written only as one-way references, and error messages are not logged.
- **Dependencies** are installed at exact versions from a lockfile. Runtime dependencies are checked for known vulnerabilities (`npm audit`), and each finding is assessed for whether the affected code is part of the app as shipped. Known critical or high vulnerabilities in shipped code are fixed before a release.

## Contact

- **Security:** engr.alvina.arshad@gmail.com.
- **Everything else:** https://github.com/Alvina-Arshad/VitaTwin-AI-support/issues
