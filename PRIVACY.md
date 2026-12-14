# VitaTwin AI for Jira: privacy policy

**Publisher:** Alvina (independent developer) · **Contact:** see section 9 · **Effective date:** 14 December 2026 · **Last updated:** 14 December 2026

## 1. What VitaTwin is
VitaTwin AI for Jira ("the app") is an Atlassian Forge app. It runs entirely on Atlassian's infrastructure ("Runs on Atlassian"). The publisher operates **no servers**, and the app sends **no data outside Atlassian**.

## 2. Data the app stores
All data is stored in Atlassian Forge storage, **scoped to the installation (your site)**. The publisher cannot access it.
- Research records you create or import (studies, specimens as batch counts, equipment, datasets, incidents, relationships). The app is designed for **synthetic or de-identified operational research data**. Do not store patient-identifiable information. The importer rejects common personal-data patterns, but no pattern check can guarantee their absence.
- Analysis results, saved runs, approvals, review decisions, Evidence Passports and an audit trail. These reference Atlassian **account IDs** (never names or email addresses). Display names are fetched from Atlassian when shown. Evidence Passports record people only as pseudonyms.
- Role assignments that you configure (which Atlassian accounts hold which research role).
- Free-text fields you write (comments, justifications, notes). Do not enter personal or patient information.

## 2a. Personal data reporting and closed accounts
The app reports the account IDs it stores to Atlassian every week through Atlassian's Personal data reporting API. When Atlassian reports that an account was closed, the app removes that account from role assignments and replaces it with "erased-account" in its records; Evidence Passports then show "Erased user" and remain verifiable.

## 3. Data the app reads from Atlassian
Using your own permissions: Jira projects, issue types and the status of work items the app created; user search for role assignment; and Teamwork Graph information about your Atlassian teams and related Jira work (Preview API).

## 4. Data the app writes to Atlassian
Jira work items, created **only after an authorized user previews and confirms them**, with labels, links and a description that references the VitaTwin incident.

## 5. AI features
The Rovo agent and MCP tools are read-only. They return results that VitaTwin's deterministic engines computed. Rovo and MCP are operated by Atlassian under Atlassian's terms; the app sends no data to any other AI provider.

## 6. Retention and deletion
Data remains in your site's Forge storage until you delete it in the app (records, demo data reset) or uninstall the app. Forge storage retention after uninstall follows Atlassian's Forge platform policy.

## 7. Sharing
The publisher does not receive, sell or share your data. No analytics, tracking or advertising.

## 8. Security
Server-side authorization on every write, installation-scoped storage, least-privilege scopes, no secrets in code. 

## 9. Contact
Questions or requests about privacy: open an issue at https://github.com/Alvina-Arshad/VitaTwin-AI-support/issues (do not include personal data), or email the support contact shown on the app's installation page or Marketplace listing.
