# Status: resume here

Last handoff: 2026-12-04

Onboarding. The project was read for the first time with agents on 2026-12-04 and an onboarding plan was written ([plans/ozo-ad-lab-implement-customization-prerequisites-onboarding-plan-1.md](plans/ozo-ad-lab-implement-customization-prerequisites-onboarding-plan-1.md)). No code or project docs were changed. Early observations (unverified) are in [KNOWLEDGE.md](KNOWLEDGE.md). The most serious: the ADK install wait loop has no timeout, downloaded executables and ISOs are not integrity-checked before an elevated install, the Hyper-V check probably tests presence rather than state, and a re-run after the Hyper-V restart is likely blocked by the folder the first run created. There is no automated test suite, which is a critical gap.

## Blocker

None.

## Next steps

1. Finish M1: follow section (a) of the onboarding plan. Read the write-up Part II page (https://onezeroone.dev/active-directory-lab-part-ii-customization-prerequisites/) and confirm the intended first-run and re-run flow with the human (open questions below).
2. M2: Pshelly's code review, plan section (b), starting with the infinite wait loop and the re-run trap in KNOWLEDGE.md.
3. Ask the human whether PaulBlart should review the download-and-install chain before M2 fixes are designed (plan, Teammates).
4. M4: build the Pester suite, plan section (d). No test command exists yet.
5. M3: Commela's pass, plan section (c); the README's `OZOADLabZipPath` default already disagrees with the code.

## Done but unverified

- Nothing executable changed. PSScriptAnalyzer baseline in KNOWLEDGE.md was run 2026-12-04.

## Open questions

- Is the script meant to be re-run after the Hyper-V restart it asks for? If so, the "`C:\ozo-ad-lab` must not exist" check blocks it.
- Should downloads be verified (SHA-256 for the ISOs, Authenticode for `adksetup.exe`)? Microsoft publishes hashes for the evaluation ISOs on some pages; the GitHub release zip has no published hash.
- Is the duplication with OZO-AD-Lab-Implement-Installation-Prerequisites intended?
- Which editions must it support: 5.1, 7, or both?
