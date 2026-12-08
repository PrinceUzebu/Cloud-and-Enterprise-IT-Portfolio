# Endpoint Engineering

Device provisioning, management, and deployment work: Microsoft Intune, Windows Autopilot, and an enterprise endpoint management platform used for software deployment. This is the area where my responsibilities are growing fastest, so each item is labeled with its real status.

| Item | Status |
|---|---|
| [Intune & Autopilot onboarding reliability initiative](#1-intune--autopilot-onboarding-reliability-initiative) | 🔄 Ongoing |
| [Developer workstation provisioning](#2-developer-workstation-provisioning) | ✅ Completed |
| [Two management channels, one device](#3-two-management-channels-one-device) | 🤝 Contribution, owned by my manager |
| [Automation opportunities identified](#4-automation-opportunities-identified-not-yet-built) | 🗓️ Identified, not built |

---

## 1. Intune & Autopilot Onboarding Reliability Initiative

**Status:** 🔄 Ongoing. No root cause yet, and nothing below claims one.
**Domain:** Endpoint engineering · Microsoft Intune · Windows Autopilot

**Business problem.** New laptops provisioned through Windows Autopilot intermittently fail during setup, which turns a new hire's first day into a support ticket. The configuration is the same across devices, yet some provision cleanly and others don't. That "same input, different outcome" pattern is what makes it an investigation rather than a fix.

**How it started.** While working a failed provisioning with my manager and a senior infrastructure engineer, I volunteered to take ownership of finding out *why specific devices fail and others don't*, and to build the Intune depth the team needs internally. My manager supported it, and the Head of IT Operations responded positively, recognizing how central Intune is to onboarding.

**My contribution so far**
- Taking specific failed provisioning tickets and comparing them against successful ones, instead of retrying the same device until it works
- Learning per-device app install diagnostics, guided by the senior engineer and the Microsoft troubleshooting documentation he shared
- Building the knowledge base to become the team's go-to Intune resource, documented here as I go

**Investigation method**
1. **Compare, don't retry.** Line up a failed and a successful device: same profile? Same app assignments? Same network? Same hardware model?
2. **Find the failing step.** The Enrollment Status Page (ESP) tracks device setup, then user setup. Knowing which phase failed narrows the cause from "Autopilot is broken" to one app or policy.
3. **Read the per-device install status** for apps tracked by the ESP. A single app that fails or times out can block the whole setup.
4. **Check the client-side logs** on the device (the Intune Management Extension logs) to see what actually happened and when.
5. **Only then change anything**, and only through approved change control, because enrollment and ESP settings affect every new device.

**Outstanding.** Root cause not identified. Candidate areas include ESP-blocking app selection, app install ordering and dependencies, and timing on slower networks. All are hypotheses until the comparison data supports one.

**Proposed improvements (not implemented):** review which apps should block ESP, a read-only Microsoft Graph report of device-level app install failures to spot patterns across devices, and a written provisioning troubleshooting runbook for the desk.

**Success will look like:** fewer onboarding-related provisioning tickets and a runbook another technician can follow. Neither is claimed yet.

---

## 2. Developer Workstation Provisioning

**Status:** ✅ Completed
**Domain:** Software deployment · Developer tooling · Identity

A team member needed a full AI-assisted development setup: an editor with an AI coding assistant, Git, the GitHub CLI, and write access to a team repository.

- **Caught a gap before it reached the user.** The standard developer bundle in the endpoint management platform included the editor, a runtime, the GitHub CLI, and a TLS-inspection certificate step, but **not Git itself**. The editor's source control and the CLI both depend on Git, so the bundle as built would have shipped a setup that couldn't push code.
- **Fixed it through approved channels.** Deployed Git as a separate package from the managed catalog rather than a browser download, which would need local admin and bypass the approved, version-controlled package. Both deployments were scoped to the single device, not a group.
- **Anticipated the network layer.** Because the environment inspects TLS traffic, I noted the likely Git failure mode ("unable to get local issuer certificate") and the per-user fix that points Git at the Windows certificate store, applied only if the error appears.
- **Kept the repository out of synced cloud storage.** The repository went in a local folder, not a synced one, because file sync and Git's internal files conflict and can corrupt a repo. Git and the remote are already the sync.
- **Wrote a checklist** covering install verification, CLI sign-in, clone, and a test branch push, so the setup is repeatable for the next developer.

**Lesson:** a deployment bundle is a dependency graph. Check what each component *needs*, not just what's listed.

---

## 3. Two Management Channels, One Device

**Status:** 🤝 A contribution to an issue owned by my manager. It ended in a device replacement.

A device needed a remote wipe. The endpoint management agent showed the machine **online**, but Intune showed it **noncompliant** with a **last check-in more than six months old**.

The insight: those are two independent agents on two independent channels. "Online" in one tells you nothing about the other. An Intune wipe is a queued command that the device only receives when it checks in, so on a device whose MDM channel is broken, the wipe sits pending indefinitely. The read-only checks that separate the cases are a manual sync to see whether the check-in time moves, a search for a duplicate device record with the same serial, and the device's own join and MDM status.

**Lesson:** before issuing any remote action, confirm the channel that will deliver it is actually alive.

---

## 4. Automation Opportunities Identified (Not Yet Built)

Recurring device-level issues across individual tickets that point to a fleet fix rather than one-off repairs:

- A virtual desktop conferencing plugin missing on multiple devices
- A desktop emergency-alert client failing at startup on multiple devices
- Clock drift from a time sync that hadn't run in months on a newly issued device

The planned response is **report-only Intune detection scripts** first: measure how many devices are affected before proposing any remediation. Listed here as a gap I've identified, not work I've done.

---

## Learning Roadmap for This Area

Intune fundamentals and app deployment → Autopilot and ESP behavior → compliance and Conditional Access interaction → PowerShell detection and remediation scripts → Microsoft Graph reporting. **MD-102** is an optional later certification. See the [Roadmap](../ROADMAP.md).
