# Cloud Engineering Development

How I'm building from AZ-104 toward infrastructure and cloud engineering work. This page is about **training and development**, and it's labeled that way on purpose. Production Azure work I've actually done lives in [Cloud Projects](../Experience-Journal/Cloud-Projects/).

---

## Learning Path

**AZ-104 foundation → Azure Resource Manager → Bicep → PowerShell → Git → Azure DevOps → CI/CD → infrastructure automation**

Terraform is deliberately **deferred**. The direction I'm developing in prioritizes Azure-native tooling, so Bicep is the infrastructure-as-code language I'm learning first. Git came first in practice, because every step after it depends on version control.

---

## Engineering Mentorship

**Status:** ✅ Ongoing since November 2026, with a senior infrastructure and cloud engineer, now as **weekly shadowing sessions**.

| Session | Topics introduced | Type |
|---|---|---|
| **Nov 2026: Azure foundations** | Resource groups, virtual machines, Azure Resource Manager and its JSON templates, portal versus terminal workflows, PowerShell and Azure CLI in VS Code, cleanup and cost awareness, researching from official documentation, and using AI as an assistant rather than a substitute for understanding | Training |
| **Nov 2026: Git & storage accounts** | Git commands and version control, Azure Storage accounts, Azure DevOps, how infrastructure repositories are organized, pipelines, and shared technical ownership | Training |
| **Weekly, ongoing: shadowing** | Sitting in on the senior engineer's real work as it happens, so I see how engineering problems are scoped, researched, and changed safely, not just the finished result | Shadowing |

What I took from the first session: the engineer approached an unfamiliar assignment by going straight to the documentation and the terminal, not by guessing in the portal. That's the workflow I'm adopting.

**Proposed next:** adding real engineering assignments between the weekly sessions, backed by an approved Azure training environment where I can create resources and practice tagging, cost reporting, storage, Azure Policy, and deployments. **This environment is proposed, not approved or built.** Nothing in it is listed as completed until it exists.

---

## How I Work: Terminal-First

| Principle | What it looks like in practice |
|---|---|
| **Read-only first** | Check the active subscription, list what exists, and check locks before any change. Most expensive mistakes are the right command in the wrong subscription |
| **Understand before automating** | Know what each command does and why, rather than pasting what an AI suggested |
| **Approval for anything that costs, deletes, or changes access** | The exact command and target are written down and approved before they run |
| **Repeatable over clever** | A script in Git is its own record of what changed. A portal click isn't |
| **Clean up** | Every lab ends with deletion and a check that it's actually gone, so practice never becomes a surprise bill |

**Where these already show up in production work:** the [Static Web App case](../Experience-Journal/Cloud-Projects/Static-Web-App-Save-Failure.md) shipped through a preview deployment and pull request instead of a direct change to production. On a custom-domain request, I identified that an Entra directory role can't grant write access to an Azure resource, and that the correct path is just-in-time resource RBAC at the narrowest scope.

---

## Practice Labs

Built with fictional resources in a personal subscription, never the employer tenant.

| Lab | Concepts | Status |
|---|---|---|
| **Resource group lifecycle** | Create with tags, apply a CanNotDelete lock, prove the lock blocks deletion even for an Owner, remove it, delete, and verify with `az group exists` | 🗓️ Planned, run in Azure Cloud Shell with both Azure CLI and Az PowerShell |
| **Bicep: deploy a tagged storage account** | Declarative templates, parameters, what-if previews before deploying | 🗓️ Planned |
| **Azure DevOps pipeline** | Deploy the Bicep template from a repository through a pipeline | 🗓️ Planned |

Each lab gets a short write-up covering purpose, prerequisites, commands, why they work, verification, and cleanup, once it's actually been run.
