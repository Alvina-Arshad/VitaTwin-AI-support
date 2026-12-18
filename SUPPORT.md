# Support

**Publisher:** Alvina (independent developer)

## How to get help
- **Questions and bug reports:** open an issue in this repository: https://github.com/Alvina-Arshad/VitaTwin-AI-support/issues
- **Email:** engr.alvina.arshad@gmail.com
- **Response:** best effort by a single independent developer. No guaranteed response time is offered.

## Documentation
- [User guide](USER_GUIDE.md): every screen, the roles and the workflow from incident to Evidence Passport.
- [Evaluation guide](JUDGE_GUIDE.md): install, load the synthetic demo organization and follow a 10-minute path.
- [MCP client toolkit](mcp-toolkit/README.md): connect an external AI client to the read-only tools.
- The app's own **Help** page, in the left navigation.

## Legal and privacy
- [Privacy policy](PRIVACY.md)
- [End-user terms](TERMS.md) (Provider-Specific Terms to the Bonterms Standard End User Agreement)
- [Data Processing Agreement](DPA.md)
- [Legal notice / Impressum](LEGAL_NOTICE.md)
- [Security policy](SECURITY.md)

## Reporting a security problem
Please do **not** open a public issue. Follow the [security policy](SECURITY.md).

## Before you report
- ScienTwin is designed for **synthetic or de-identified operational research data only**. Never put patient-identifiable information into the app, and do not include such data in an issue.
- Include your Jira site type (Cloud), what you clicked, and what you expected to see. Screenshots help; please remove names and email addresses first.
- Do not attach an "Export all app data" file or other app data: support never needs it. If you send it anyway, it is deleted and you are told.

## Known limitations
- The statistical engine supports two independent groups with a continuous outcome (normal approximation). Other study designs return an explicit "unsupported" result.
- Simulation results are synthetic estimates, not validated risk predictions.
- Recovery plans are ranked only among the plans ScienTwin generates; no global optimum is claimed, and every plan needs expert review.
- Evidence Passport fingerprints are SHA-256 checksums for detecting changes. They are not digital signatures.
- The account ID of a person whose Atlassian account is still active cannot be removed individually from the audit trail. The user guide (section 16) describes how administrators handle deletion requests.
- ScienTwin is decision support, not a medical device. It provides no clinical diagnosis or treatment advice.
- Rovo, Atlassian MCP and Teamwork Graph features depend on Atlassian Preview capabilities and on your site having them enabled.
