# Cloud Projects

Production engineering work, not lab exercises. Each write-up covers the business problem, the design decisions and why I made them, the implementation log, and what I'd do differently.

| Project | Status | Domain | Summary |
|---|---|---|---|
| [A Reported Azure AD Failure That Was an Application Defect](./Static-Web-App-Save-Failure.md) | ✅ Resolved | Azure Static Web Apps · Azure Functions · Cosmos DB · Entra ID · Root Cause Analysis | Two save failures on internally built apps. The first was reported as an expired Entra ID client secret and was really an accumulating-state defect (a 1.2 MB document). The second was a client sending payloads Cosmos DB rejects; repository history proved the data had never been saved, and the fix shipped through a preview deployment and pull request |
| [Offshore Engineer Isolation & AppLocker Hardening](./AppLocker-Isolation.md) | ✅ Complete, pending final security sign-off | Endpoint Security · Application Control · Privileged Access Management · Endpoint Policy Enforcement | Designed and implemented a technically-enforced isolation boundary for a third-party contractor VM, enforced by policy rather than trust |
| [Dynamic Travel Access Provisioning](./Dynamic-Travel-Access-Provisioning.md) | 🔄 In Progress, design & feasibility | Identity & Access Management · Entra ID · Endpoint Policy | Designing a dynamic Entra ID group model to auto-provision and auto-revoke elevated device access for traveling employees |

| [Enterprise Work Management Platform — Internal Application Development](./Enterprise-Work-Management-Platform.md) | 🔄 In Progress, discovery & development planning | Application Development · Azure DevOps · Requirements Engineering | Stakeholder discovery, prioritized requirements, and planned feature enhancements and bug fixes |

---

## What These Have In Common

The first plausible answer is wrong in the three earlier cases, and in a different way each time.

On the **save failure**, the reported cause was specific, well evidenced, and incorrect. The fix was in the application, not the infrastructure the report pointed at.

On the **AppLocker isolation**, the obvious implementation was a dynamic group. I rejected it, because a boundary that re-evaluates its own membership can move without anyone deciding to move it.

On **travel access**, the obvious fix was to loosen the policy for anyone who might travel, which converts a temporary exception into a permanent one. That project also reaches the *opposite* conclusion about dynamic groups from the AppLocker project, and deliberately so: when silent drift is the main risk you remove automation, and when failure to revoke is the main risk automation is the control.

Two of these are about designing something. One is about refusing to accept a diagnosis. The common skill is the same either way, which is being willing to spend time on the answer that is less convenient than the one already on the table.
