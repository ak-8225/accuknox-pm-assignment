# Problem Statement and User Persona (Option 2: Alert Triage Workflow)

## Problem statement
Cloud security engineers drown in alerts. The same root cause fires dozens of alerts, severity labels ignore whether an asset is exposed or being exploited, and "resolving" means leaving the tool to find fix steps, file tickets and hope someone re-checks. Real risk sits unnoticed in the queue while engineers burn time on noise.

**Opportunity:** turn alerts into ranked, explainable *cases* with one guided path from "what is this?" to "fixed and verified".

## Persona: Priya, Cloud Security Engineer
- **Context:** mid-size SaaS company, 5 to 10 cloud accounts (AWS, GCP, Azure), Kubernetes in production. Team of 3 security engineers, many developers.
- **Day to day:** reviews the alert queue each morning, chases developers to fix issues, reports risk to her manager.
- **Goals:** fix what truly matters first; prove to leadership and auditors that issues are closed; spend less time on repeated, low-value alerts.
- **Pain points:** thousands of alerts a week; duplicates; no idea who owns an asset; fix steps scattered across docs; tickets closed without anyone confirming the fix worked.
- **What "resolved" means to her:** the risky condition is gone (verified), someone owns the follow-up, and there is an audit trail.
- **Success for her:** open the tool, see the 5 things that matter, resolve the top one in under 15 minutes.

*Secondary user:* Security manager, who needs trend and MTTR visibility and trusts that closed means fixed.
