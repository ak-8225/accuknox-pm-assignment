# Dev Action Items (Bonus): points to discuss with the development team

| # | Item | Why | Question for dev |
|---|------|-----|------------------|
| 1 | **Alert grouping service:** cluster alerts by asset + root-cause key (rule family, resource, change event) | Enables F1; biggest noise reduction | Do we already have a stable root-cause or fingerprint field per finding? |
| 2 | **Risk scoring service v1 (rules-based):** severity x exposure x asset criticality x runtime evidence; store score + reasons | Enables F2 and the "why ranked here" chip | Can CSPM findings be joined with runtime (KubeArmor) events on asset ID? |
| 3 | **Asset context API:** owner, tags, data sensitivity, internet exposure, blast radius | Powers investigation view and owner assignment | Which of these exist in the asset inventory today? Gaps? |
| 4 | **Attack path data:** expose existing graph/relationship data as a simple path for one finding | Attack path visual on Screen 2 | Is there a relationship graph we can query per finding? |
| 5 | **Ticketing integration (Jira first) plus generic webhook** with pre-filled templates | F4 one-click ticket | Existing integration framework to reuse? |
| 6 | **Verify-after-fix:** trigger targeted re-scan of a single resource and update the case state | F5; makes "resolved" trustworthy | Can the scanner re-check one resource on demand, and how fast? |
| 7 | **Remediation catalog:** fix steps (Console/CLI/Terraform) per rule | F4 guided fix | Do rule docs already include remediation text we can structure? |
| 8 | **Case state model and audit log:** Open, Fix applied, Verifying, Verified, Reopened, Risk accepted (with expiry) | Workflow backbone and compliance | Any existing status model to extend? |
| 9 | **Event instrumentation:** time to first action, time to resolve, overrides, reopen, dismissals | Measure success metrics from day one | Which analytics stack do we use? |
| 10 | **AI summary (later):** LLM summary from structured case data only, editable, with sources shown | Faster understanding | Data-privacy constraints on sending findings to an LLM? Self-hosted option? |

**Suggested build order:** 8 + 1 + 3 (foundation), then 2 + 6 + 5, then 4 + 7, then 10. Instrument (9) from the start.
