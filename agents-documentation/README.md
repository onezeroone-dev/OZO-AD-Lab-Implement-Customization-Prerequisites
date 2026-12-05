# Agent documentation: OZO AD Lab Implement Customization Prerequisites

A single interactive PowerShell script, `ozo-ad-lab-implement-customization-prerequisites.ps1`, published to the PowerShell Gallery. It prepares a Windows host to customise the lab installer ISOs: enables Hyper-V, adds the user to Hyper-V Administrators, creates the `OZO AD Lab NAT` switch, downloads and silently installs the Windows ADK Deployment Tools, downloads and extracts the latest OZO-AD-Lab release to `C:\ozo-ad-lab`, and downloads the Windows 11 Enterprise and Windows Server 2025 evaluation ISOs. It automates Part II ("Customization Prerequisites") of the One Zero One AD Lab write-up.

These files carry project state between sessions. They're written for an
agent, but they're readable by the operator. They're maintained by the
`handoff` skill.

## Reading order for a new session

1. [STATUS.md](STATUS.md): where things stand and what to do next. Start here.
2. [PLAN.md](PLAN.md): goals and milestones, done and pending.
3. [KNOWLEDGE.md](KNOWLEDGE.md): facts, commands, pitfalls and expertise.
4. [DECISIONS.md](DECISIONS.md): why things are the way they are.
5. [SOURCES.md](SOURCES.md): research references.
6. [LOG.md](LOG.md): session history, if you need more context.

Approved plans are kept in [plans/](plans/), named
`<project>-<subject>-plan-<variant>.md`.

## Other project docs

- [../README.md](../README.md): user-facing description, parameters and usage.
- [../CHANGELOG.md](../CHANGELOG.md): release history (current version 1.1.0).
- [../ozo-ad-lab-implement-customization-prerequisites.ps1](../ozo-ad-lab-implement-customization-prerequisites.ps1): the script, with comment-based help and `PSScriptInfo`.
- Sibling repos in the same family (all in `~/Git/Orchestrator/`): OZO-AD-Lab (the release this script downloads), OZO-AD-Lab-Customize-ISOs (the next step), OZO-AD-Lab-Implement-Installation-Prerequisites, OZO-AD-Lab-Create-VMs, OZO-AD-Lab-Install-VMs.
- Lab notes shared across projects: `~/Git/Orchestrator/claude/labs/ozo-ad-lab.md`.

## Contributors

Agents who have worked on this project, with their role. Each handoff adds
anyone new. Commela builds the credits in the repo's root README from this
list, so keep it accurate and don't remove past contributors.

- Claude (consultant): onboarding setup and coordination
- Pshelly: PowerShell expert; onboarding plan; code review and merge design (2026-12-05)
- Dinny: operator-experience review (2026-12-05)
- Commela: documentation and comment review (2026-12-05)
- Lawra: licensing and deprecation review (2026-12-05)
- Contesta: confirmed there are no tests (2026-12-05)
