# Ahmed Negm

**AI Implementation & Automation | n8n, REST APIs and Webhooks**

I bring an operations manager’s perspective to AI automation: map the business process, connect the tools, decide what needs human review, and test what happens when a step fails. My background in facility operations and IT support informs the workflows I build.

[Portfolio & résumé](https://alive-paprika-ffc.notion.site/Ahmed-Negm-41979ae387808083b153e28e919d0919) · [Email](mailto:ahmednegm91@gmail.com) · Cairo, Egypt

## Selected implementations

These are portfolio demos. Each links to the workflow, a visual walkthrough, and evidence that distinguishes local or simulated tests from production validation.

| Project | What I built | What was verified |
| --- | --- | --- |
| [AI Customer Support & Message Triage](https://github.com/ahmednegm91/ai-customer-support-triage) | Arabic-first and English support triage with a shared intake flow, knowledge-based reply drafts, Gemini-to-Groq fallback, and escalation for sensitive or unsupported requests. | Documented local runs with fictional tickets and simulated sending; 72 checks in the offline suite. [Walkthrough](https://github.com/ahmednegm91/ai-customer-support-triage/blob/main/assets/video/P03_Demo_EN.mp4) · [Test results](https://github.com/ahmednegm91/ai-customer-support-triage/blob/main/DEMO_TEST_RESULTS.md) |
| [AI Lead-to-Cash Automation](https://github.com/ahmednegm91/ai-lead-to-cash-automation) | Six n8n workflows covering lead intake, qualification, proposal drafts, sales and finance approval, and a manual payment ledger. | 39 scenarios passed in a simulator with mocked integrations. Real payments and provider behavior were outside that test. [Walkthrough](https://github.com/ahmednegm91/ai-lead-to-cash-automation/blob/main/video_demo/P02_AI_Lead_to_Cash_Demo_1080p.mp4) · [QA report](https://github.com/ahmednegm91/ai-lead-to-cash-automation/blob/main/docs/QA_REPORT.md) |
| [Intelligent Invoice Processing](https://github.com/ahmednegm91/intelligent-invoice-processing) | Arabic and English invoice extraction with Gemini, independent arithmetic checks, duplicate lookup, and an invoice register that keeps new records pending review. | Local tests used synthetic invoices, and the public exports received static and offline checks. A fresh import needs credential and Data Table setup before testing. [Walkthrough](https://github.com/ahmednegm91/intelligent-invoice-processing/blob/main/demo/invoice-processing-visual-walkthrough.mp4) · [Technical review](https://github.com/ahmednegm91/intelligent-invoice-processing/blob/main/docs/technical-review.md) |

## How I approach implementation

- **Define the workflow:** Identify who owns each step, what data it needs, and which decisions stay with a person.
- **Connect and verify:** Build in n8n using APIs, webhooks, JSON and Data Tables. Check invalid inputs, duplicate events, provider failures and approval paths, not just the happy path.
- **Make handover practical:** Document setup, configuration, test cases and what still needs validation before going live.

**Tools:** n8n · REST APIs · HTTP and webhooks · JSON · Gemini · Groq · Docker · Git and GitHub

## Certifications

**OpenAI Academy:** [AI Foundations](https://oaiacademy.credential.net/4cd25516-30b1-4685-8b66-2c5b4f7bbb13?key=eb2e7ef3d13b5fbfdff68521fde865be70c571f3d4ae83734929ccc7eaff3119) · [Applied AI Foundations](https://oaiacademy.credential.net/9d825566-7f9e-4cc1-a0ee-2f64b38aeaa9?key=29186b9444bf4d27a1c3291df713dfb260f50199d182947ff634fe2b04479c85) · [Agents and Workflows](https://oaiacademy.credential.net/0c5fe408-310e-4ba3-9178-8ee3234da11d?key=668e052eb01ee5659c3d6fda36d8e1859582d95a012182ed9d560d199e982a3c)

**n8n Academy:** [Quickstart (QS101)](https://learn.n8n.io/certificates/3c18a9b10ed34cb0aab9144842f8f6f2) · [N8N101: Essentials](https://learn.n8n.io/certificates/230dc8ab01cd48bf9807840fdf39c5e3) · [N8N102: Integrations, APIs & Connected Workflows](https://learn.n8n.io/certificates/5a6e72d48ad3408c9a7f36c79fa40e93) · [N8N103: AI, Testing & Best Practices](https://learn.n8n.io/certificates/0aac25be25b7420b9ac8042e1071c97c) · [n8n Foundations Pathway Badge](https://badges.n8n.io/e2efb12e-e310-44f9-8568-171fc3affb8c)
