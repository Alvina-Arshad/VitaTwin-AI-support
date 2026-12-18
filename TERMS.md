# ScienTwin AI for Jira: end-user terms (Provider-Specific Terms)

**Version 1.0 · Effective date:** 2026-12-18

The end-user agreement for **ScienTwin AI for Jira** is the **Bonterms Standard End User Agreement (Version 1.0)** ("Standard Agreement", https://www.atlassian.com/licensing/marketplace/end-user-agreement-v1), together with these Provider-Specific Terms. If they conflict, these Provider-Specific Terms prevail (Standard Agreement, Section 1.4). Section numbers below in the form "SA x" refer to the Standard Agreement.

## 1. Provider, Product and Documentation
- **Provider:** Alvina Arshad, a private individual (Atlassian Marketplace partner name "Alvina"). Email: engr.alvina.arshad@gmail.com. Postal address: see the legal notice at https://github.com/Alvina-Arshad/VitaTwin-AI-support/blob/main/LEGAL_NOTICE.md.
- **Product:** the ScienTwin AI for Jira cloud app (Atlassian Forge) listed on the Atlassian Marketplace.
- **Documentation** (support repository https://github.com/Alvina-Arshad/VitaTwin-AI-support):
  - the user guide;
  - the privacy policy (PRIVACY.md);
  - the security policy (SECURITY.md);
  - the Data Processing Agreement (DPA.md).

## 2. Business use
The Product is offered to businesses and public bodies for their professional activities. It is not offered to consumers. Evaluation of the Product, including by competition judges and reviewers, is a permitted use.

## 3. Free of charge; discontinuation
- **No fees.** The Product is provided free of charge (SA 10). The Provider will not charge for use that started free of charge unless the Customer agrees to a new Order.
- **Discontinuation.** The Provider may discontinue the Product, or end this Agreement, by giving at least 30 days' notice (section 17). Shorter notice is allowed where a change by Atlassian, a legal requirement or a security risk makes continued operation impossible or unreasonable.

## 4. Free use and Trials and Betas (SA 18)
SA 18 defines free access as "Trials and Betas". It applies to the Product **only** in the following respects:
- there is no SLA;
- the Provider has no Support obligation, but offers Support under section 5;
- the Provider's indemnity (SA 15.1) does not apply (section 13).

The following parts of SA 18 do **not** apply:
- **the use restriction:** the Customer may use the Product for its internal business purposes **without time limit**, not only for internal evaluation for 30 days;
- **the liability limit of US$1,000:** liability is governed by section 12.

The Performance Warranty (SA 6.2) does not apply to the free Product. Section 12 governs liability for defects.

## 5. Support (SA 5)
- **Channels:** GitHub issues in the support repository, and email.
- **Level:** Support is given on a best-effort basis. There are no guaranteed response or resolution times and no SLA.
- **Security reports:** handled under SECURITY.md, with a target of acknowledging them within five business days. This is a target, not a guarantee of resolution.

## 6. Permitted data (supplements SA 7.1 and 7.2)
- **Permitted research content.** The Customer will enter only synthetic, de-identified or otherwise non-confidential operational research data. The Product includes synthetic demonstration data for this purpose.
- **Prohibited data.** The Customer will **not** enter:
  - data about patients or study participants;
  - health, genetic or biometric data, or any other special category of personal data (Articles 9 and 10 GDPR);
  - Sensitive Data (SA 20);
  - confidential laboratory data;
  - credentials.
- **Researcher records.** These are designed for fictional personas. If the Customer enters real names of its own staff, it does so on its own lawful basis, and the DPA (section 15) applies.
- **Account IDs.** The Product necessarily stores the Atlassian account IDs of the Customer's users to provide roles, approvals and the audit trail. The DPA applies to this processing.

## 7. No medical or clinical use
- The Product is **not a medical device**. It is not intended for any medical purpose: not for the diagnosis, prevention, monitoring, prediction, prognosis, treatment or alleviation of disease, nor for decisions about individual patients or study participants.
- Such uses are High-Risk Activities under SA 7.2.

## 8. No guarantee of scientific or regulatory outcomes
- **Decision support only.** Analyses, simulations, rankings, recovery plans, integrity reviews and Evidence Passports are decision support. They are computed from the Customer's inputs under the stated model assumptions, and support only the study designs described in the Documentation.
- **No outcome guarantee.** The Provider does not guarantee:
  - scientific validity;
  - the outcome of any study;
  - acceptance by any regulator, ethics committee, journal or sponsor;
  - compliance with any standard, such as GCP, GLP, 21 CFR Part 11 or EU GMP Annex 11.
- **Fingerprints.** Evidence Passport fingerprints detect changes to stored content. They are not digital signatures and not a certification.
- **The Customer decides.** Plans take effect only after human approval, and the Customer remains responsible for its decisions.

## 9. Atlassian Forge quotas, limits and availability
- **The platform sets limits.** The Product runs on Atlassian's Forge platform. It is subject to Forge platform quotas and limits, such as function run time, memory, storage and invocation limits, and to Atlassian Platform rate limits. Atlassian may change these limits.
- **What the Customer may notice.** When a limit is reached, an operation may fail, take longer or need to be repeated. Large imports run as resumable jobs in steps. Simulations and automated investigations are capped in size, for example in the number of iterations.
- **No guarantee of availability.** The Product's availability depends on Atlassian's services. The Provider does not guarantee availability, throughput or performance beyond what the platform allows.

## 10. Preview features and integrations (SA 8)
- **Preview features.** Some features use Atlassian services that Atlassian labels as Preview:
  - Teamwork Graph;
  - the external MCP server (`rovo:mcp`);
  - Rovo skills.

  Atlassian may change, limit or withdraw them.
- **Incomplete results.** Teamwork Graph can return empty or incomplete results, for example when permissions or data are missing. The Product shows this, but cannot verify completeness.
- **No duty to maintain.** The Provider may change or switch off features that depend on Atlassian services and has no obligation to keep them working when Atlassian changes them.

## 11. External AI clients (MCP)
- **Off by default.** External access through MCP clients is off until the Customer's administrators enable it. Each user then authorises their own client on Atlassian's consent screen.
- **The Customer's arrangements govern.** Data that the Customer's users send to an MCP client, and to the AI provider behind it, is governed by the Customer's agreements with those providers. Those providers are Third-Party Platforms (SA 8). The Provider does not receive this data and is not responsible for those providers.
- **Read-only tools; AI text is not verified.** The Product's AI tools are read-only. AI-generated text can be inaccurate, and the Customer must verify it before relying on it.

## 12. Liability (replaces SA 14, the liability limit in SA 18 and SA 6.2)
**(a) Unlimited liability.** The Provider is liable without limitation:
- for damage caused intentionally or by gross negligence;
- for injury to life, body or health;
- under the German Product Liability Act (Produkthaftungsgesetz);
- for defects the Provider fraudulently concealed;
- under any guarantee the Provider has expressly given;
- wherever liability cannot be limited by law.

**(b) Slight negligence.** For slight negligence, the Provider is liable only for breach of an obligation whose performance is essential to the proper performance of this Agreement and on which the Customer may regularly rely. Even then, liability is limited to the damage that is foreseeable and typical for this type of contract.

**(c) Other liability excluded.** Otherwise, the Provider's liability is excluded. Where the statutory privileges for gratuitous contracts (§§ 521, 599 BGB) apply because the Product is free, they remain unaffected.

**(d) Loss of data.** For loss of data, liability under (b) is limited to the effort that would have been needed to restore the data from copies the Customer should reasonably have kept with the Product's export functions.

**(e) Representatives and data subjects.** These rules also apply to the Provider's representatives and assistants. They do not limit the rights of data subjects under the GDPR.

**(f) The Customer's liability** follows the statutory rules, subject to SA 15.2.

## 13. Indemnification (SA 15)
- **The Provider gives no indemnity.** SA 15.1 (Indemnification by Provider) does not apply.
- **The Customer's indemnity applies.** SA 15.2 (Indemnification by Customer) applies, for third-party claims arising from the Customer's breach of SA 7.1, SA 7.2 or section 6.

## 14. Security Measures and Usage Data (SA 3.2, SA 3.4)
- **Security Measures** under SA 3.2 are the technical and organisational measures in Annex 2 of the DPA.
- **Usage Data.** Instead of SA 3.4: the Provider collects no Usage Data other than the Forge platform logs described in the privacy policy. It uses them only for troubleshooting, security and legal compliance, not for benchmarking, reports or other business purposes, and does not disclose them.

## 15. Data Processing Agreement (SA 3.3)
- **When it applies.** Where the GDPR applies to personal data that the Product processes for the Customer, the parties will adhere to the **ScienTwin AI for Jira Data Processing Agreement** (https://github.com/Alvina-Arshad/VitaTwin-AI-support/blob/main/DPA.md, version in force on the Effective Date). It is an individually drafted agreement under Article 28(3), (4) and (9) GDPR.
- **Conclusion.** By accepting this Agreement, the Customer also concludes the DPA (DPA, section 1.3(a)).
- **Signed copy.** Before installing, the Customer may instead ask for a separately signed copy (DPA, section 1.3(b)).
- **Precedence.** For the processing of personal data, the DPA prevails over this Agreement.

## 16. Data export and deletion (SA 12.4)
- **Export.** The Customer can export:
  - research records as JSON or CSV;
  - Evidence Passports as JSON or Markdown.

  Administrators can also export all app data as one JSON file, including the audit trail, access settings, role assignments, workflow records, saved runs and Evidence Passports. It cannot be imported back into the Product.
- **Deletion.** Customer Data is deleted by uninstalling the Product. Atlassian then deletes it as described in the privacy policy and the DPA (28-day deletion period; recovery can be requested within 21 days).
- **No Provider copies.** The Provider has no direct access to Customer Data and keeps no copies of it, apart from support correspondence. It confirms this in writing on request. SA 12.4(b) is fulfilled in this way.

## 17. Notices (SA 19.3)
- **Notices to the Provider:** by email to the address in section 1, or by post to the address in the legal notice.
- **Notices to the Customer:** to the notice contact the Customer registers (DPA, section 1.4), by email.
- **General notices:** notices that concern all customers (such as changes to these terms, discontinuation or new sub-processors) are also published in the support repository.
- **No U.S. mail requirement.** Certified or registered U.S. mail is not required.

## 18. Intellectual property (SA 13)
- **The Provider's rights.** The Provider and its licensors own the Product, including its scientific engines, Documentation and the name "ScienTwin AI".
- **The MCP toolkit.** The documentation in the public `mcp-toolkit` folder is licensed under the MIT licence stated there.
- **The Customer's rights.** As between the parties, the Customer owns Customer Data, including the analysis results and Evidence Passports the Product generates from it.

## 19. Governing law and courts (SA 19.2)
- **Governing law:** the law of the Federal Republic of Germany. The UN Convention on Contracts for the International Sale of Goods does not apply.
- **Courts:** the courts at the Provider's place of residence in Germany, if the Customer is a merchant (Kaufmann), a legal entity under public law or a special fund under public law, or has no general place of jurisdiction in Germany.
- **Mandatory law.** Mandatory statutory rules on governing law and jurisdiction remain unaffected.

## 20. Changes to these Provider-Specific Terms
- **How changes are made.** The Provider may update these Provider-Specific Terms for new versions of the Product. It gives notice under section 17.
- **Limits.** Changes do not apply retroactively. A change that materially reduces the Provider's obligations applies to an existing Customer only if the Customer agrees. The Customer can always end this Agreement by uninstalling the Product.

## 21. Language
These terms are written in English. Translations are for convenience only.
