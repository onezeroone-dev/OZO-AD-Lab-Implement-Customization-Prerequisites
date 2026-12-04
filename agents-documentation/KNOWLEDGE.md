# Knowledge

Labels: **Verified** (observed or tested, with evidence) · **Inferred**
(reasoned, not tested) · **Hypothesis** (to be tested)

## Environment and commands

- **No automated test suite exists.** No `tests/` folder and no Pester file. **Verified** (2026-12-04, repo listing).
- Lint: `Invoke-ScriptAnalyzer -Path .\ozo-ad-lab-implement-customization-prerequisites.ps1`. On 2026-12-04: 3 Information-level `PSAvoidTrailingWhitespace`, nothing at Warning or Error. **Verified** (PSScriptAnalyzer 1.25.0, PowerShell 7.6.10). PSScriptAnalyzer inspects little inside class methods, so this is weak evidence. **Inferred**.
- The script parses without errors. **Verified** (2026-12-04, PowerShell parser).
- Local tooling: Pester 6.2.0, PSScriptAnalyzer 1.25.0, OZO 1.7.0, OZOLogger 1.1.0. **Verified** (2026-12-04).
- A real run downloads several GB, installs the ADK, enables Hyper-V and creates `C:\ozo-ad-lab`. Never run it on the workstation as a test. **Inferred** from the code.

## Architecture and key facts

- Version 1.1.0 (`PSScriptInfo` and CHANGELOG agree). `#Requires -Modules @{ModuleName="OZO"; ModuleVersion="1.7.0"},OZOLogger -RunAsAdministrator`; no `#Requires -Version`. **Verified**.
- All logic runs in the `Main` class constructor; the last line is `[Main]::new(...) | Out-Null`. Order: validate environment, enable feature, offer restart, add user to group, create switch and NAT, install ADK, download and extract the OZO-AD-Lab release, download ISOs. **Verified**.
- Download sources (defaults): ADK `https://go.microsoft.com/fwlink/?linkid=2128854` to `%USERPROFILE%\Downloads\adksetup.exe`; lab release via the GitHub API `releases/latest` `zipball_url` to `%USERPROFILE%\Downloads\ozo-ad-lab-latest.zip`, extracted to `%TEMP%` then moved to `C:\ozo-ad-lab`; ISOs from `software-static.download.prss.microsoft.com` to `C:\ozo-ad-lab\ISO\microsoft-windows-{client,server}-evaluation.iso`. **Verified** (lines 67-80, 264, 294-300, 318-325).
- `ValidateEnvironment` deletes everything in `%TEMP%` matching `onezeroone-dev-OZO-AD-Lab*` (line 145). **Verified**.
- On success it logs a pointer to the next step; on partial failure it logs nothing summarising (lines 118-121), and it has no "Process starting/complete" messages unlike its siblings. **Verified**.
- `InstallFeature`, `RestartRequired`, `ManageLocalGroup` and `CreateVMSwitch` are near-copies of those in OZO-AD-Lab-Implement-Installation-Prerequisites. **Verified**.

## Pitfalls and fixes

- **Infinite wait:** after starting `adksetup.exe`, lines 269-271 poll every second until `oscdimg.exe` and `imgmgr.exe` exist, with no timeout. A failed or cancelled ADK install hangs the script forever. Fix: a deadline plus the installer's exit code (`Start-Process -Wait -PassThru`). **Verified** (reading).
- **Re-run trap:** `ValidateEnvironment` refuses to continue if `C:\ozo-ad-lab` exists (line 138), but the first run creates it, and the Hyper-V path tells the user to restart and "run this script again". The second run would then stop at validation. **Inferred**; confirm the intended flow with the human.
- **Hyper-V check:** `[Boolean](Get-WindowsOptionalFeature ...)` (line 160) is true for a feature that exists but is disabled. **Inferred** (high confidence); same issue in the sibling scripts.
- **No integrity checks:** `adksetup.exe` is downloaded and run elevated, and the release zip and ISOs are used, without a hash or signature check. **Verified** (reading). Risk assessment is PaulBlart's call.
- **Slow downloads under 5.1:** `Invoke-WebRequest` with the progress bar on is very slow for multi-GB files in Windows PowerShell 5.1; set `$ProgressPreference = 'SilentlyContinue'` around the download. **Inferred** (well-known 5.1 behaviour).
- Lines 298 and 300 (`Remove-Item`, `Move-Item`) lack `-ErrorAction Stop`, so a failure there isn't caught by the surrounding `Try`. **Verified** (reading).
- Error messages are swapped: the outer `Catch` (download failure, line 279) says "Error attempting to install" and the inner one (install failure, line 274) says "Error attempting to download". **Verified** (reading).

## Developed expertise

- None yet beyond the observations above.

## Hypotheses to test

- The hard-coded ISO URLs (build 26100.1742) still resolve. **Hypothesis**: `Invoke-WebRequest -Method Head` on each, in M1.
- The next-step URL logged on success (`active-directory-lab-customize-the-windows-installer-isos`, line 120) differs from the Part II URLs in the README and may be dead. **Hypothesis**: check in M3.
