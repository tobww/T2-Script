# CCL Tier 2 Recording Policy

PowerShell-based system inspection and live-monitoring tool developed for the CCL Tier 2 Recording Policy verification process.

## Overview

CCL Tier 2 is an extended verification that runs eight steps in order:

| Step | Content |
|---|---|
| 1/8 | **System Check:** PowerShell modules, CPU/GPU, OS, virtual machine indicators, Windows Defender (status, exclusions, allowed threats), Memory Integrity, NVIDIA ShadowPlay indicators, processes, KeyAuth directories, Windhawk, PowerShell binary signature, MuiCache and UserAssist |
| 2/8 | **BAM/DAM viewer:** recent executions with last execution time and digital signature status |
| 3/8 | **Prefetch viewer:** Prefetch files with size, last access time and last run time |
| 4/8 | **Process Explorer** (Microsoft Sysinternals) |
| 5/8 | **Last Activity Viewer** (NirSoft) |
| 6/8 | **WinObj** (Microsoft Sysinternals) |
| 7/8 | **Autoruns** (Microsoft Sysinternals) |
| 8/8 | **Live Monitor:** USB devices, Defender exclusions and registry, cursor scheme, process changes, new suspicious folders, BAM and Prefetch changes, event-log clearing |

The monitoring window must remain open throughout the match and be presented again afterward, in accordance with CCL instructions.

The script only reads system information. It does not modify the inspected system; it downloads the tools listed below to a temporary folder and writes the Live Monitor log.

## Requirements

- Windows 10 or Windows 11.
- Windows PowerShell 5.1 (included with Windows) or PowerShell 7.
- **Administrator privileges are required.** The script stops at startup if it is not elevated.
- Internet connection for downloading the external tools used in steps 4 to 7.

The script restarts itself in STA mode when needed (required for the WinForms viewers).

## Usage

### Option 1 — Direct execution

Run the following command in Windows PowerShell **as Administrator**:

```powershell
irm "https://raw.githubusercontent.com/tobww/<REPO>/<COMMIT_SHA>/CCL.T2.Recording.Policy.ps1" | iex
```

The URL points to a specific commit, so the content it serves can never change.

### Option 2 — Manual execution with hash verification

1. Download `CCL.T2.Recording.Policy.ps1` from this repository.
2. Open Windows PowerShell as Administrator.
3. Verify the file (see [SHA-256 Checksum](#sha-256-checksum)).
4. Execute:

```powershell
powershell -STA -ExecutionPolicy Bypass -File ".\CCL.T2.Recording.Policy.ps1"
```

5. Follow the on-screen instructions.
6. Keep the monitoring window open during the match.

## External Tools

The script does not download or run code from any other repository. It only downloads the tools below over HTTPS from the vendor's official site, into a new temporary folder on every run, and it will not run a tool unless its verification passes:

| Tool | Official source | Verification before running |
|---|---|---|
| Process Explorer | `download.sysinternals.com` | Valid Authenticode signature by *Microsoft Corporation* |
| WinObj | `download.sysinternals.com` | Valid Authenticode signature by *Microsoft Corporation* |
| Autoruns | `download.sysinternals.com` | Valid Authenticode signature by *Microsoft Corporation* |
| Last Activity Viewer | `www.nirsoft.net` | Pinned SHA-256 of the ZIP (NirSoft does not sign its tools) |

If a check fails, the script prints `FAILED`, does not run that tool, and continues with the next step. Archives containing paths that escape the extraction folder are rejected. If NirSoft publishes a new version of Last Activity Viewer, step 5 stops with `SHA-256 mismatch` until the pinned hash is updated in a new script version.

## Log Files

The Live Monitor writes its event log to:

```text
%ProgramData%\loc_tier2_security_events.log
```

If that location is unavailable, the script attempts to use:

```text
%TEMP%\loc_tier2_security_events.log
```

## SHA-256 Checksum

The SHA-256 checksum for the current script is provided in [`SHA256SUMS.txt`](./SHA256SUMS.txt).

To calculate the checksum of a downloaded copy manually:

```powershell
Get-FileHash ".\CCL.T2.Recording.Policy.ps1" -Algorithm SHA256
```

Compare the resulting hash with the value recorded in `SHA256SUMS.txt`. If they differ, do not run the file.

## Important Notes

- This script is an inspection and monitoring aid. Its output is not, by itself, a definitive determination that a system is clean or that a policy violation occurred.
- Detected indicators may have legitimate explanations and can require additional manual review.
- Known sources of false indicators: Windows Defender appears as disabled when another antivirus is the active one; any service with "vmware" in its name is reported as a virtual machine, including on a physical PC with VMware Workstation installed; Memory Integrity turned off is reported as a failure; the PowerShell module check expects the Windows PowerShell 5.1 modules.
- Generic keywords (`loader`, `matrix`, `clarity`, `photon`, `severe`, `evolve`, `monolith`, `atlanta`, `bypass`, `map`) only match as a whole word, so names such as `downloader` or `bitmap` are not flagged. Specific keywords still match partially.
- The Live Monitor periodically scans several user folders and can be noticeable on slow systems.
- A successful check does not guarantee that every possible violation or bypass method has been detected.

## License and Attribution

This script is a derivative work of the CMVS Tier 2 script by **nys** (`Nyssssss/CMVS-Recording-Policies`), which is itself derived from **LOC Tier 2** (`Loc_Tier_2.ps1`, repository `LOCJDUPDATER/LOCT2UPDATER`). Credits to nys. Managed by CCL Staff. No license is currently defined for this script.

## Version

**Script Version:** 2.7.0
