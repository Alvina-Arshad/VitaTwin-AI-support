# ScienTwin AI for Jira: privacy policy

**Publisher:** Alvina Arshad, a private individual based in Germany (Marketplace partner name "Alvina"); legal notice: https://github.com/Alvina-Arshad/VitaTwin-AI-support/blob/main/LEGAL_NOTICE.md · **Contact:** see section 10 · **Effective date:** 2026-12-18 · **Last updated:** 2026-12-18

This privacy policy, the end-user terms (TERMS.md) and the Data Processing Agreement (DPA.md) are separate documents.

## 1. What ScienTwin is
- **A Forge app.** ScienTwin AI for Jira ("the app") is an Atlassian Forge app. Its code runs on Atlassian's Forge platform, and its data is stored in Atlassian's Forge hosted storage.
- **Runs on Atlassian.** Atlassian's Forge eligibility check reported on 18 December 2026 that the app's production version 3.2.0 is eligible for Atlassian's "Runs on Atlassian" program.
- **No backend of its own.** The publisher operates **no servers**. The app's code makes **no calls outside Atlassian** and contains no analytics or tracking.
- **The one way data leaves Atlassian.** Data leaves Atlassian through the app only if your organization's administrators turn on external AI-client (MCP) access and your users connect such a client (section 6).
- **Former name.** ScienTwin AI was previously named VitaTwin AI. The change of name does not change what data the app processes.

## 2. Data the app stores
All data is stored in Atlassian's Forge hosted storage, **scoped to your installation**. The publisher has no direct access to this storage.
- **Research records** that you create or import: studies, groups, laboratories, equipment, storage, specimen batches (as counts, not individuals), datasets, analyses, deliverables, teams and **researcher records** (name, research role, team).
  - The app is designed for **synthetic or de-identified operational research data**, and researcher records are meant for fictional personas.
  - **Researcher records and free-text fields can nevertheless contain real names.** If your users enter real people's names, the app stores them.
  - Do not enter patient information, data about study participants or confidential laboratory data.
  - The app rejects email addresses, phone numbers, dates of birth and identifier-like fields in research records, but it cannot detect every personal detail, such as a real name.
- **Incidents and their workflow:** timeline, notes, recovery plans, approvals, integrity reviews, references to the Jira work items the app created (key, summary, status, assignee) and Evidence Passports.
- **Saved analysis runs** (inputs, results, fingerprints) and an **audit trail** of changes.
- **Workspace settings:** administrators, editors and research-role assignments.
- **Atlassian team names** that a user links to an incident from Teamwork Graph.
- **A short technical log of AI tool calls:** the last 20 calls per tool, with tool name, time, success or failure and a short result summary (for example a count or a verdict). It holds no inputs and no user identities.

**Personal data.** The app stores **Atlassian account IDs**, never email addresses, for:
- role assignments and access settings;
- incident owners;
- approvals and review decisions;
- assignees of created Jira work items;
- the person who started a saved run;
- the audit trail.

Display names are fetched from Atlassian only when shown. Evidence Passports record people as pseudonyms. Free-text fields (notes, justifications, comments) store whatever users type, which can include names.

## 3. Personal data reporting and closed accounts
- **Weekly report.** Every week, the app reports the account IDs it stores to Atlassian through Atlassian's Personal data reporting API.
- **Closed accounts.** When Atlassian reports that an account has been closed, the app replaces that account ID with "erased-account" everywhere it is stored, including the audit trail, role assignments, workflow records, saved runs and bulk-operation history. Evidence Passports keep the person's pseudonym, which the app can then no longer link to the account: they show "Erased user" and remain verifiable.

## 4. Data the app reads from Atlassian
The app reads only with the permissions of the person using it:
- Jira projects and work types;
- your Jira permissions;
- the status and assignee of work items the app created;
- user search and display names for role assignment;
- Teamwork Graph information (an Atlassian Preview API):
  - your own Atlassian teams, to link a team to an incident;
  - the Atlassian teams linked to the Jira projects that hold an incident's corrective work, and the Jira projects of teams already linked to the incident (the *response network*).
  - Team names and IDs from the response network are **retrieved live each time and not stored**. The app never reads team members.

## 5. Data the app writes to Atlassian
Jira work items and links. They are created **only after an authorized person has approved the plan and confirmed a preview**.

## 6. AI features (Rovo and MCP)
- **Read-only.** ScienTwin's AI tools are **read-only**: using them never creates, changes or deletes research records, analyses, approvals, holds, Jira work items or Evidence Passports.
- **What each call leaves behind:**
  - one entry in the short technical call log described in section 2 (tool name, time, success or failure, short result summary);
  - the platform log lines described in section 8.
- **Rovo:** ScienTwin's two Rovo agents (Research Sentinel and Evidence Auditor) use these tools. They return results computed by ScienTwin's deterministic engines and never include account IDs. Rovo is operated by Atlassian under Atlassian's terms.
- **External AI clients (MCP, Atlassian Preview feature):** the same read-only tools can be used from MCP-compatible AI clients, such as AI coding assistants. This is **off by default**.
  - A site or organization admin must turn it on in Atlassian Administration.
  - Each user must then sign in and approve access for their client through Atlassian's consent screen.
  - The client then receives the tool results the user asks for, within that user's own permissions. Results can include study and researcher names, incident and analysis results, Jira work item keys, summaries and statuses, and Atlassian team names. They never include account IDs.
  - **This is the one way data leaves Atlassian.** Data sent to such a client, and to the AI provider behind it, is handled under the terms between your organization and that client's provider, wherever they process it. ScienTwin and its publisher do not send this data, do not choose the client and do not receive the data.
  - Admins can leave external access off or turn it off at any time.

## 7. Retention, return and deletion
- **Getting a copy (return):** users can export:
  - research records as JSON (the `vitatwin-catalog` format) or CSV tables, from Settings → Export;
  - Evidence Passports as JSON or Markdown.

  Administrators can also export **all app data** as one JSON file (Settings → Export → Export all app data). It includes the audit trail with account IDs, access settings, role assignments, workflow records, saved runs and Evidence Passports exactly as issued. It leaves out only an internal pseudonymisation secret and a fixed synthetic self-test record. The file is downloaded to the administrator's device and can contain personal data, so store it securely. The app keeps no copy, logs none of its content and records in the audit trail who started each export. The publisher has no direct access to the stored data and cannot export it on your behalf.
- **Deleting in the app:**
  - Editors can delete records and incidents.
  - Administrators can reset demo data, reset an incident's workflow, or delete all research data, saved runs and Evidence Passports.
  - Saved runs, Evidence Passports and the audit trail do not expire automatically.
- **Audit-trail limits:**
  - The **audit trail cannot be deleted in the app**. It is kept, as an integrity record, until the app is uninstalled.
  - The account ID of an *active* Atlassian user cannot be removed individually from the audit trail, workflow timelines, approval records or bulk-operation history. Account IDs are erased automatically when the Atlassian account is closed (section 3).
  - Names typed into free-text fields (notes, rationales, comments) are not found by account-based erasure. Case notes, rationales and decision comments are append-only; they are removed by resetting the incident workflow, deleting all workspace data or uninstalling.
- **If you ask for your data to be deleted:** your organization decides on the request. Its administrators can follow the step-by-step procedure in the user guide (section 16) and in the DPA (section 8.4). Some entries, such as the audit trail, may remain until your Atlassian account is closed or the app is uninstalled, as described above.
  - Complete deletion, including of the audit trail, happens by uninstalling the app.
- **After uninstalling:** Atlassian's Forge platform soft-deletes the app's stored data and keeps it for **28 days**. During that time a recovery can be requested within **21 days**. After that, Atlassian deletes it under its data retention policy. The publisher cannot shorten or extend this period. Export anything you need before uninstalling.
- **Where the data is stored (data residency):**
  - **What it covers:** Atlassian's data residency applies to the app's **persistent data in Forge hosted storage** (the key-value store and custom entities the app uses). Atlassian keeps it in the same location as your Jira site's data and moves it with your site.
  - **What it does not cover:** Atlassian's documentation does not say that data residency covers where the app's code runs or where platform logs are kept. This policy makes no residency claim for them.

## 8. Logs and sharing
- **What the app logs:** short technical logs inside Atlassian's Forge platform, containing event names, counts and status values.
  - Record identifiers are never written: a short one-way reference (for example `ref-3f9a…`) stands in for them, so related log lines can be matched.
  - For unexpected errors, the log holds the error type and code location, never the error message.
  - Before writing, email addresses, account IDs and access tokens are masked.
- **What Atlassian adds:** technical details on every log line, such as the environment, an invocation ID and your site's name.
- **Why these logs count as End-User Data:** in Atlassian's broad definition they do, because they hold limited technical references derived from your records (one-way references, counts and status values) and the platform details above. They contain no record content, names, email addresses, account IDs or credentials.
- **Who can see them:** Atlassian makes these logs visible to the publisher in the Atlassian developer console for **30 days**, for troubleshooting. The publisher views them only from within the European Economic Area (EEA). Your site admin can turn off log access for the app in Atlassian Administration.
- **Who processes your data:**
  - **Atlassian**, which hosts and runs the app (section 11);
  - **the external AI clients your users connect**, only if your admins enable that (section 6).

  The publisher receives only the logs described above. It does **not sell** your data, does not share it with anyone else and uses no analytics, tracking or advertising.

## 9. Security
- **Access control:** every write is authorized on the server.
- **Isolation and least privilege:** storage is scoped to the installation, scopes follow least privilege, and the app holds no secrets in code.
- **Encryption:** Atlassian encrypts the app's data in transit and at rest.
- **Details and reporting:** the technical and organisational measures are listed in Annex 2 of the DPA. To report a security problem, see the security policy: https://github.com/Alvina-Arshad/VitaTwin-AI-support/blob/main/SECURITY.md

## 10. Contact
Questions or requests about privacy:
- open an issue at https://github.com/Alvina-Arshad/VitaTwin-AI-support/issues (do not include personal data); or
- email engr.alvina.arshad@gmail.com; or
- write to the postal address in the legal notice.

## 11. Roles under data protection law
- **Data in the app.** Your organization decides what data to enter and why, so it is the **controller**. The publisher provides the app and acts as a **processor** on your organization's behalf. **The publisher, not Atlassian, is responsible for the app's processing of this data.**
- **Atlassian as sub-processor.** Atlassian Pty Ltd hosts and processes the app's data for the publisher under Atlassian's Forge Data Processing Addendum. Atlassian's own sub-processors are listed at https://www.atlassian.com/legal/sub-processors.
- **Data processing agreement (DPA).** Article 28(3) GDPR requires processing by a processor to be governed by a binding contract. For ScienTwin AI for Jira, that contract is the publisher's **Data Processing Agreement** (https://github.com/Alvina-Arshad/VitaTwin-AI-support/blob/main/DPA.md), an individually drafted agreement under Article 28 GDPR.
  - **How it is concluded:** it forms part of the app's end-user terms, so a customer accepts it when installing the app from the Atlassian Marketplace. A customer can also ask for a separately signed copy before installing.
  - **This policy is not a contract.** It only describes how data is handled. The binding commitments are in the DPA.
  - **Register a notice contact.** Customers should register one as described in the DPA (section 1.4), so that the publisher can reach them.
- **International transfers.**
  - App data is kept in Atlassian's Forge hosted storage (section 7).
  - Where Atlassian processes it outside the EEA, the EU Standard Contractual Clauses and the EU-U.S. Data Privacy Framework in Atlassian's Forge Data Processing Addendum apply.
  - The publisher itself does not transfer app data, and views the app's logs only from within the EEA (section 8).
  - Data your users send to an external AI client (section 6) is transferred under your organization's arrangements with that client's provider.
- **Requests about data in the app** (access, correction, deletion): please contact your organization's administrators, who control that data and can use the app's tools (section 7). The publisher forwards requests it receives to your organization and helps where it can, within the limits in section 7.
- **California (CCPA):** the publisher does not meet the thresholds of a "business" under the California Consumer Privacy Act, has no contract as a "service provider" for any such business, and does not sell or share personal information.
- **No certification.** No GDPR, CCPA, HIPAA or other compliance certification is claimed.

## 12. Support requests
When you open a GitHub issue or email the publisher, the publisher receives what you send, for example your name, email address or GitHub user name and your message. For this data the publisher is the **controller**.
- **Purpose and legal basis:** only to answer and track your request (Art. 6(1)(b) GDPR where the request concerns your use of the app, otherwise Art. 6(1)(f) GDPR, the legitimate interest in answering requests).
- **Recipients and transfers:**
  - **GitHub, Inc.**, for issues. GitHub processes data in the United States and states that it is certified under the EU-U.S. Data Privacy Framework (GitHub Privacy Statement).
  - **Google Ireland Limited (Gmail)**, for emails. Google provides the email service under its own terms and privacy policy. Google may process data in the United States; Google states that Google LLC is certified under the EU-U.S. Data Privacy Framework and that it uses standard contractual clauses for other transfers (Google, "Legal frameworks for data transfers").
- **Please do not send app data** (for example an exported file or screenshots showing people's data) with a support request; support never needs it. If the publisher receives such data anyway, it deletes it and tells you.
- **Retention:**
  - Support emails are deleted 12 months after the request is closed, unless a longer period is required by law or they are needed to establish, exercise or defend legal claims.
  - GitHub issues are public and are processed by GitHub under its own privacy statement. You can ask the publisher to delete an issue you opened.
- **Your rights:** access, rectification, erasure, restriction of processing, objection and data portability (Art. 15–21 GDPR), and the right to lodge a complaint with a data protection supervisory authority (Art. 77 GDPR).
- **Contact:** see section 10.
