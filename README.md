# Process Explorer 17.21 Download for Windows (x64)

![version](https://img.shields.io/badge/version-17.21-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-3.7_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

Process Explorer is a portable Sysinternals tool that shows every running process as a tree, with the handles, DLLs and threads each one holds.

<p align="center">
  <a href="https://github.com/prosock/ProcessExplorer/releases/tag/17.21" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Process_Explorer_17.21_%C2%B7_3.7_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Process Explorer">
  </a>
</p>

| | |
|---|---|
| **Version** | 17.21 |
| **OS** | Windows 11, Windows Server 2019+ |
| **License** | Free (Microsoft Sysinternals EULA) |
| **Size** | 3.7 MB |
| **SHA-256** | published in the release assets (`SHA256SUMS.txt`) |

## Key Features

The main window lists processes in a parent-child tree, so a service host and the workers it spawned appear together. Colour coding marks new processes in green and terminating ones in red, which makes a spawn storm visible at a glance.

Selecting a process fills the lower pane. In handle mode it lists open files, registry keys, events and sections; in DLL mode it lists loaded modules with version and path. The Find → Find Handle or DLL command searches the whole system for a name, which answers "who has this file locked" without a reboot.

The process properties dialog adds tabs for threads, TCP/IP endpoints, .NET assemblies, GPU usage and environment variables. Thread stacks resolve against Microsoft's symbol server once configured, turning a hung process into a call stack with function names.

Options → VirusTotal.com submits file hashes for reputation lookup. The feature sends hashes, not files, but it does contact an external service; in restricted networks it stays off. Options → Replace Task Manager points the familiar shortcut at Process Explorer instead.

The tree view is also a history. When a process exits, it stays in the list as a red entry until the next refresh cycle, so a crash that happened seconds ago is still visible with its exit status. That is the main reason administrators keep the tool open during an incident instead of starting it after the fact.

Settings live under `HKCU\Software\Sysinternals\Process Explorer`, which is why two users on the same machine can have different symbol paths and colour rules. Nothing is written to Program Files, and removing the folder removes the tool.

Colour rules are configurable under Options → Configure Colors. On a terminal server, a rule that highlights processes started by a particular user makes a spawn storm readable without sorting the list by hand.

## Works with

| | |
|---|---|
| OS | Windows 11 (all supported builds), Windows Server 2019 and newer |
| Architecture | x64 and x86 binaries in the archive |
| Disk | ~30 MB unpacked |
| RAM | 100 MB typical |
| Rights | Administrator for full handle and thread data |
| Network | Optional; symbol server and VirusTotal need outbound HTTPS |

## Install

There is no installer. The archive contains two executables and a help file:

1. Download `ProcessExplorer.zip`.
2. Extract it to a folder such as `C:\Tools\ProcessExplorer`.
3. Run `procexp64.exe`. Accept the licence on first launch.
4. Optionally open Options → Replace Task Manager and Options → Configure Symbols.

Running as administrator is not required to start, but without elevation the handle list and some thread details are incomplete.

## Silent install

Deployment is a file copy plus a registry value that records licence acceptance:

```powershell
Expand-Archive .\ProcessExplorer.zip -DestinationPath C:\Tools\ProcessExplorer -Force
New-Item -Path "HKCU:\Software\Sysinternals\Process Explorer" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Sysinternals\Process Explorer" -Name EulaAccepted -Value 1
```

The per-user key avoids the licence dialog for the account that runs the tool. For a machine-wide rollout, apply the same value in the default user hive through Group Policy.

Symbols are configured per user under Options → Configure Symbols. The standard string is `srv*C:\Symbols*https://msdl.microsoft.com/download/symbols`; without it, thread stacks show addresses instead of function names.

## Verify the download

Compare the archive against the published checksum:

```powershell
Get-FileHash .\ProcessExplorer.zip -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

After extraction, check the signature on the executable:

```powershell
Get-AuthenticodeSignature .\procexp64.exe
```

A valid Microsoft signature and a matching archive hash together confirm the file was not altered.

## Troubleshooting

**Handle list is empty.** The tool is not elevated. Restart it with Run as administrator.

**Thread stacks show addresses only.** Symbols are not configured, or the symbol path is unreachable. Check the path under Options → Configure Symbols and confirm outbound access to the Microsoft symbol server.

**"Replace Task Manager" has no effect.** The setting is per user. Apply it under the account that actually opens Task Manager, or set it through policy.

**VirusTotal lookups fail.** The network blocks the API endpoint, or the feature is disabled. Hashes are sent, never file contents.

**The app refuses to start on Windows 10.** Version 17.x supports Windows 11 and Server 2019 and newer only. Older builds of the tool are available from Microsoft for legacy systems.

## FAQ

**Is Process Explorer free?** Yes. The Sysinternals licence covers personal and internal business use.

**Does it need installation?** No. It runs from the extracted folder and stores settings per user.

**Can it replace Task Manager?** Yes, through Options → Replace Task Manager, which redirects the shortcut and Ctrl+Shift+Esc.

**Does it upload my files to VirusTotal?** No. Only file hashes are submitted, and the feature can stay disabled.

Extract the archive, run `procexp64.exe` as administrator, and the process tree fills the window with live data.
