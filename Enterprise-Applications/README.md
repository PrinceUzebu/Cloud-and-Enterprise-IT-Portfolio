# Enterprise Applications

Enterprise SaaS administration, platform ownership, and line-of-business application support in a healthcare environment. Partner organization names are generalized in line with employer data-handling policy.

---

## Platform Ownership

**Internal administrator for Monday.com and an in-house AI platform, held alongside my IT Support Specialist role** (July 2026 to present)

My title is IT Support Specialist. Platform administration is added scope on top of that role rather than a role change, and it's the first work where I'm the accountable owner of a platform rather than one contributor among several.

### Monday.com (Enterprise Work Management Platform)

**→ Full write-up: [Monday.com Platform Administration](./Monday-Platform-Administration.md)**

I'm Hummingbird's internal Monday.com IT Administrator and the first point of contact for the platform company-wide. The work covers platform administration, board and workflow build, forms and dashboards, requirements translation, and user support. I work under the mentorship of an external Monday.com consultant, with the arrangement structured so I take on increasing independent ownership over time.

Both Monday.com certifications are complete as of October 2026: **Admin Certified** and **Work Management Core Certified**, covering account administration and the build side respectively. I was already administering the platform before sitting either exam.

### In-House AI Platform

Internal administrator for the organization's internally developed AI assistant. This is where my **Azure AI Fundamentals (AI-900)** credential moves from certification into applied administration.

- Access administration and user provisioning
- Front-line support and troubleshooting for end users
- End-user enablement across a platform most staff are encountering for the first time

Supporting an internal AI tool is a genuinely different support problem from supporting a conventional application. With Outlook, a user reporting that something is broken usually means something is broken. With an AI assistant, the same report often means the output was unexpected rather than wrong, and the work is establishing which of the two you're dealing with before troubleshooting anything. Knowing where model behavior ends and platform misconfiguration begins is the skill this role is building.

---

## Internally Deployed Applications

**Active development project:** [Enterprise Work Management Platform — Internal Application Development](../Experience-Journal/Cloud-Projects/Enterprise-Work-Management-Platform.md) — requirements discovery and planned application enhancements through Azure DevOps.

The organization builds and deploys internal web applications to cloud-hosted static app infrastructure through an internal deployment pipeline. Supporting that has become a recurring part of the role:

- Access and collaborator management for internal application source repositories
- Supporting application owners through deployment issues, including custom domain and certificate provisioning
- Coordinating handover of application ownership when the original owner goes on extended leave, which is a continuity problem more than a technical one
- Escalating deployment failures that the automated pipeline could not resolve on its own

This work sits at the seam between end-user support and cloud infrastructure, and it's the closest thing in my current role to day-to-day platform engineering.

---

## Healthcare Clinical Systems

**Credentialed Epic Trainer**, see [Certifications](../Certifications/)

Delivering end-user training and enablement on a major healthcare EHR platform. The relevant skill here isn't the application, it's translating technical change into language a clinician under time pressure can actually act on. That's a distinct competency from knowing the system, and it's the reason the [AppLocker project documentation](../Experience-Journal/Cloud-Projects/AppLocker-Isolation.md) could serve a security engineering audience and an IT leadership audience in the same document.

- EHR application training delivery and end-user enablement at scale
- Access and account troubleshooting for clinical staff, including application load and performance issues
- Coordinating access into **partner health system platforms**, where staff work inside an external organization's environment via VDI/Citrix, including issues where the resolution lived entirely with the partner's help desk and the job was accurate diagnosis plus a clean handoff

---

## Other Business Platforms Supported

Generalized by category rather than product name:

| Category | Support Provided |
|---|---|
| **CRM / sales platform** | User provisioning following an IT-owned provisioning process |
| **Workforce management / QA** | Access provisioning for contact center staff |
| **Compliance & security posture platform** | Elevated access provisioning for policy administrators |
| **HRIS / timekeeping** | Access provisioning, authentication troubleshooting, and role-change coordination |
| **Contact center platform** | Client installation, configuration, and audio/connectivity troubleshooting for client-facing staff |
| **BI / analytics tooling** | Access provisioning and report-availability troubleshooting |
| **Credential management** | Enrollment support and recovery workflows |
| **Training authoring tools** | Software approval review and managed installation |

---

## Roadmap

- [ ] Document a Monday.com permission model design end to end
- [ ] Document AI platform enablement work: what the common support patterns turn out to be, and what actually reduces them
- [ ] Document an application integration or SSO configuration project end to end
- [ ] Write up an application access review cycle end to end
