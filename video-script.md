# 3-minute video script (about 420 words, speak calmly; screen-share the Figma/PDF screens)

**0:00-0:25 Problem and persona**
"Hi, I'm Akshay. I chose the Alert Triage Workflow. The core problem: security engineers like Priya get thousands of alerts a week, many duplicates, ranked by severity label and not real risk. Fixing means leaving the tool, and 'resolved' is often never verified. My goal: turn alert floods into a short ranked list of cases that can be closed, with proof, in minutes."

**0:25-1:50 Walkthrough (show the 3 screens)**
"Screen one is the triage queue. Alerts are grouped into cases by root cause, so 47 alerts become 6 cases. They're ranked by a contextual risk score: severity, internet exposure, asset criticality, and runtime evidence. Each row shows why it ranks there. The runtime-confirmed badge uses AccuKnox's strength, combining posture with runtime signals from KubeArmor.
Screen two is investigation. Priya sees an AI summary of why it matters, context like owner and blast radius, a simple attack path, and an evidence timeline. The 14 raw alerts are collapsed but available, so she can always check.
Screen three is resolution. She chooses fix steps in Console, CLI or Terraform, creates a pre-filled Jira ticket, auto-remediates after previewing the exact change, or accepts risk with a reason and expiry. Then the system re-scans, and the case closes only when the issue is verified gone."

**1:50-2:25 Prioritization and cuts**
"I scored features using RICE. Grouping, investigation, guided fix and verification go in the MVP; the risk score ships rules-based first. I deliberately cut auto-remediation autopilot and a chat assistant from version one, because users must first trust the ranking and the change preview before letting a tool touch production."

**2:25-3:00 Metrics and dev items**
"My north star is mean time to resolve critical cases, target minus 40 percent in 90 days. Supporting metrics: alerts per case, triage time, verified-fix rate and reopen rate. The guardrail is wrongly dismissed critical cases under 1 percent. In the bonus doc I list ten dev action items, starting with the case state model, alert grouping and asset context API, plus questions I'd bring to the engineering team. Thank you for your time."

**Recording tips:** Loom or Google Meet recording; open `figma-screens` and `writeup` in tabs; keep under 3:00; set Drive link to "Anyone with the link can view" and test in an incognito window.
