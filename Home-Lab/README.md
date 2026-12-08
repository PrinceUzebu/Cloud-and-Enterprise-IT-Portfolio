# Home Lab

**Status: ⏳ Pending. The build is starting.** Nothing is configured or running yet, so nothing below is claimed as done. This page is the design I'm working toward, and it gets real build notes as each piece actually exists.

A personal learning project, separate from any employer environment. Personal equipment only.

---

## Goal

Run a small multi-node environment at home where I can practice what infrastructure engineers do at work: virtualization, separate production and test environments, networking, backups that have actually been restored, and automation, without any risk to real systems. It also gives me full control of my own network, which is the part of infrastructure that production work rarely lets a support technician touch.

## Planned Hardware

One GPU-capable laptop and three mini PCs, depending on what hardware is available and in good condition.

## Planned Architecture

| Area | What I want to learn | First milestone |
|---|---|---|
| **Virtualization & clustering** | A hypervisor cluster (evaluating Proxmox VE), Linux and Windows VMs, containers, spreading workloads across nodes | Two-node cluster running one VM of each OS |
| **PROD vs LAB** | Physically and logically separated environments, with changes tested in LAB and promoted to PROD with a rollback plan | Separate VLANs and a written change process |
| **Networking & security** | Firewall and gateway, VLAN segmentation, internal DNS, network-wide ad blocking, secure remote access without opening ports | Segmented network with internal DNS |
| **Storage & recovery** | Centralized storage, scheduled backups, and **restore tests**, because a backup that's never been restored is a guess | One documented, successful restore |
| **Self-hosted services** | Containerized apps, a media server, game servers, monitoring and alerting | Monitoring dashboard for all nodes |
| **Offline AI** | A local LLM on the GPU node, document retrieval over my own notes, answers grounded in sources, resource monitoring | A local assistant answering from my own documentation |
| **Automation** | Configuration in Git, PowerShell and infrastructure-as-code builds, rebuilding a node from scratch | Rebuild one node entirely from code |

## Why It's Worth Doing

The environments I support at work are production, so the safe answer there is always "don't experiment." A home lab is where I can break things on purpose, practice recovery, and build the same habits, including change control, testing, documentation, and cost and resource awareness, on systems where the only person affected is me.
