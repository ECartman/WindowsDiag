# WindowsDiag (Restored Version)

Suite of Windows Diagnostics, Data Collection and Analysis tools

> **This is a restored version of the tools.**
> On March 1, 2021, most of the tools were deleted from the original project, [CSS-Windows/WindowsDiag](https://github.com/CSS-Windows/WindowsDiag).
> This fork brings them back from the project's public Git history. It is not an official Microsoft project, and it is not maintained or supported by Microsoft.

## What was restored

| Content | Restored from |
|---|---|
| All tools | [`0ee1987`](../../commit/0ee19878d82b18f6a48f027dd6d3c55bc5a25bcd), February 28, 2021 |
| `ALL/TSS/TTD/tss_tools_ttt.zip` | [`9c6c1a7`](../../commit/9c6c1a7a6512daa724dbbf48071a9563b15d5228), February 11, 2020 |
| `ALL/psSDP/PartnerTTDRecorder_x86_x64.zip` | Last version before it was deleted on June 4, 2020 |
| `NET/Containernet/containernet.zip` | Last version before it was deleted on January 13, 2021 |

## Before you use the tools

- **They are old.** The tools date from 2021 or earlier, and may not work correctly on newer versions of Windows. Some links in their readme files no longer work, or only worked inside Microsoft.
- **Check the output before you share it.** Logs, traces and memory dumps can contain personal or sensitive data, such as user names, IP addresses and passwords.
- **Try them on a test machine first.** Most tools need administrator rights, and some change system settings.
- **Start with [TSS](ALL/TSS)** if you don't know which tool you need. It collects most kinds of data, and includes psSDP and xray.

## Tree of the tools

```
WindowsDiag
├── ALL    General tools, for any kind of problem
│   ├── TSS                      Collects traces, logs and dumps with one command
│   │   └── TTD                  TSS package with Time Travel Debugging
│   ├── psSDP                    Support Diagnostic Package reports, and the TTD recorder
│   ├── xray                     Detects known issues
│   ├── Trace-process            Time travel traces and memory leak checks for a process
│   ├── Norepad                  Opens very large text files
│   ├── DNS_SUFFIX_RESET         Fixes the local DNS suffix list
│   ├── UCSlogTool               Pointer to Microsoft's UCS log collection tool
│   ├── MISC/KB4528577_REG       Registry files for KB4528577
│   ├── psScripts                Decodes Disk Event ID 153
│   └── tools                    Memory dump scripts and a screen recorder
├── ADS    Active Directory, authentication and certificates
│   ├── ADS_DatabaseAnalyzer_public
│   ├── AD_ESR
│   ├── AD_GetRemoteToken
│   ├── AD_NAT
│   ├── AD_PERF
│   ├── AD_Replfix
│   ├── AD_Utils
│   ├── AD_usnmon
│   ├── AUTH
│   ├── IDNA_LSASS
│   ├── PKI_CA
│   ├── PKI_CEP_CES
│   ├── PKI_CertificateEnrollment_Client
│   ├── PKI_Credential_Roaming
│   ├── PKI_CRUtil
│   ├── PKI_EFS
│   ├── PKI_Scard
│   └── PKI_Tools
├── NET    Networking
│   ├── CheckPCI
│   ├── Containernet
│   ├── Firewall
│   ├── FixIt
│   ├── HyperV
│   ├── MessageAnalyzer
│   ├── NetworkMonitor_Parsers_Internal_03_04_2990
│   ├── offline-SDPcheck
│   ├── psScripts
│   ├── SDN
│   ├── TSS-olderBackup
│   ├── UCSlogTool
│   ├── VMLtrace
│   └── winhttpDiag
├── SHA    Storage, failover clusters and Hyper-V
│   ├── ChaseEvents
│   ├── ClusterHiveReaderFromClusterLog
│   ├── GetLogs
│   ├── Hyper-V_Tracing_Using_Channels
│   ├── MergeEvents
│   ├── ShaCollector
│   ├── StorPortPacman
│   ├── TraceLiveMigrationLargeBlackout
│   └── vm2dmp
├── UEX    Remote Desktop, printing, apps and management
│   ├── Desired_State_Configuration
│   ├── EventLog
│   ├── GetFarmData
│   ├── Printing
│   ├── RDSTracing
│   ├── RepairAppx
│   ├── Task_Scheduler
│   ├── UEXCollect
│   ├── UXTrace
│   ├── WinRM
│   ├── WMI                      (also in WMI-Collect and WMI-Report)
│   └── WVD-Collect
├── DND    Windows setup
│   └── SetupReport
├── PRF    Performance
│   └── Perfomance_Counters
├── DiagManager                  Small undocumented app
├── MSDATA                       Empty placeholders
└── Windows_PODs.xlsx            The original project's list of tools
```

## What each tool is for

### ALL: general tools

| Tool | What it is for |
|---|---|
| [TSS](ALL/TSS) | Troubleshooting script toolset. Collects network traces, Procmon and Perfmon logs, ETL logs, process and memory dumps and more, with one command line. Version 2021.02.28.0 |
| [TSS with TTD](ALL/TSS/TTD) | A complete, older TSS package that also has the Time Travel Debugging recorder (also called TTT or iDNA). It records what a process does, so that you can replay it in a debugger |
| [psSDP](ALL/psSDP) | PowerShell version of the Support Diagnostic Package reports. Also included in TSS |
| [PartnerTTDRecorder](ALL/psSDP) | The Time Travel Debugging recorder alone, for x86 and x64. It is in the psSDP folder |
| [xray](ALL/xray) | Detects known issues and helps to resolve them. TSS runs it automatically |
| [Trace-process](ALL/Trace-process) | Collects time travel traces of one or more processes, and helps to find heap leaks and high memory use |
| [Norepad](ALL/Norepad) | Reader for huge text files, many gigabytes in size |
| [DNS_SUFFIX_RESET](ALL/DNS_SUFFIX_RESET) | Fixes the local DNS suffix list |
| [UCSlogTool](ALL/UCSlogTool) | Notes and a download link for the UCS Compatibility Log Collection Tool for Windows 10. The tool itself is not included |
| [KB4528577_REG](ALL/MISC/KB4528577_REG) | Registry files for the solution described in KB4528577 |
| [psScripts](ALL/psScripts) | `DecodeDiskEventID153.ps1` turns the binary data of Disk Event ID 153 into readable text |
| [MemoryDumpAnalysis](ALL/tools/MemoryDumpAnalysis) | Runs `!analyze` on every dump in a folder, and saves the loggers found in a dump to files |
| [Video](ALL/tools/Video) | TakeOne screen recorder and player |

### ADS: Active Directory, authentication and certificates

| Tool | What it is for |
|---|---|
| [ADS_DatabaseAnalyzer_public](ADS/ADS_DatabaseAnalyzer_public) | Shows the number and size of objects and attributes in an Active Directory database |
| [AD_ESR](ADS/AD_ESR) | Collects data about Enterprise State Roaming problems |
| [AD_GetRemoteToken](ADS/AD_GetRemoteToken) | Shows the security tokens of domain computers and users on a target machine, similar to `whoami` |
| [AD_NAT](ADS/AD_NAT) | White paper about domain controllers behind NAT |
| [AD_PERF](ADS/AD_PERF) | Collects performance data on a domain controller, for example for high CPU or memory use |
| [AD_Replfix](ADS/AD_Replfix) | Finds and corrects lingering objects between two domain controllers |
| [AD_Utils](ADS/AD_Utils) | Small Active Directory utilities, such as GUID, SID and Base64 conversion and long-term log keeping |
| [AD_usnmon](ADS/AD_usnmon) | Shows file and folder changes from the NTFS journal. Useful for DFSR problems |
| [AUTH](ADS/AUTH) | Collects authentication data: Kerberos, NTLM, smart card and credential provider traces |
| [IDNA_LSASS](ADS/IDNA_LSASS) | Records a time travel trace of `lsass.exe`. Needs the TTD recorder. The trace can contain credentials |
| [PKI_CA](ADS/PKI_CA) | Collects data from a Certification Authority server |
| [PKI_CEP_CES](ADS/PKI_CEP_CES) | Collects data from Certificate Enrollment Policy and Enrollment Web Service servers |
| [PKI_CertificateEnrollment_Client](ADS/PKI_CertificateEnrollment_Client) | Collects certificate enrollment data on a client |
| [PKI_Credential_Roaming](ADS/PKI_Credential_Roaming) | Collects and checks credential roaming data and settings |
| [PKI_CRUtil](ADS/PKI_CRUtil) | Extracts credential roaming data from an Active Directory user account |
| [PKI_EFS](ADS/PKI_EFS) | Collects data about Encrypting File System problems |
| [PKI_Scard](ADS/PKI_Scard) | Collects smart card data on a client |
| [PKI_Tools](ADS/PKI_Tools) | CAPI2 Log Explorer, LDIF Explorer, PKI AD Parser and Credential Roaming Utility |

### NET: networking

| Tool | What it is for |
|---|---|
| [CheckPCI](NET/CheckPCI) | Checks and repairs lost static IP addresses and missing network adapter drivers |
| [Containernet](NET/Containernet) | Collects container networking traces |
| [Firewall](NET/Firewall) | FWclean removes leftover firewall rules from the registry (KB 4073671). Versions for RS1 and RS5 |
| [FixIt](NET/FixIt) | Detects and repairs SMB binding problems on Windows 10 version 1709 |
| [HyperV](NET/HyperV) | Collects and validates the Hyper-V RSS and VMQ configuration |
| [MessageAnalyzer](NET/MessageAnalyzer) | Document with the known issues of Microsoft Message Analyzer 1.4 |
| [NetworkMonitor parsers](NET/NetworkMonitor_Parsers_Internal_03_04_2990) | Network Monitor 3.4, and newer parsers for it |
| [offline-SDPcheck](NET/offline-SDPcheck) | Analyzes SDP reports, for example to find missing updates |
| [psScripts](NET/psScripts) | Lists TCP connections with their processes, and shows the network connectivity status |
| [SDN](NET/SDN) | Notes about SDNNested, a project that deploys Microsoft SDN in a nested Azure VM |
| [TSS-olderBackup](NET/TSS-olderBackup) | `Portable_Diagnostic.exe`, an undocumented self-extracting package |
| [UCSlogTool](NET/UCSlogTool) | Same content as `ALL/UCSlogTool` |
| [VMLtrace](NET/VMLtrace) | `VmlTrace.exe` and `VmlTDump.exe`, for Hyper-V tracing |
| [winhttpDiag](NET/winhttpDiag) | Notes about WinHttpDiag, a tool for WinHTTP proxy problems. The tool itself is not included |

### SHA: storage, failover clusters and Hyper-V

| Tool | What it is for |
|---|---|
| [ChaseEvents](SHA/ChaseEvents) | Finds specific events in many event logs, and shows them side by side for each server |
| [ClusterHiveReaderFromClusterLog](SHA/ClusterHiveReaderFromClusterLog) | Extracts the cluster configuration from a `cluster.log` file |
| [GetLogs](SHA/GetLogs) | Collects data from the nodes of a Windows failover cluster |
| [Hyper-V_Tracing_Using_Channels](SHA/Hyper-V_Tracing_Using_Channels) | Traces Hyper-V with event channels, for long scenarios |
| [MergeEvents](SHA/MergeEvents) | Merges all event logs in a folder into one file |
| [ShaCollector](SHA/ShaCollector) | Collects traces, performance logs and support information for this area |
| [StorPortPacman](SHA/StorPortPacman) | Turns Storport traces into an easy-to-read format |
| [TraceLiveMigrationLargeBlackout](SHA/TraceLiveMigrationLargeBlackout) | Traces Hyper-V live migrations |
| [vm2dmp](SHA/vm2dmp) | Creates a memory dump from a Hyper-V virtual machine |

### UEX: Remote Desktop, printing, apps and management

| Tool | What it is for |
|---|---|
| [Desired_State_Configuration](UEX/Desired_State_Configuration) | Collects PowerShell DSC data |
| [EventLog](UEX/EventLog) | Collects data about problems with the Windows event log |
| [GetFarmData](UEX/GetFarmData) | Collects basic information about a Remote Desktop Services deployment |
| [Printing](UEX/Printing) | Collects dumps, events and traces for printing problems |
| [RDSTracing](UEX/RDSTracing) | Collects settings and traces from Remote Desktop clients and servers |
| [RepairAppx](UEX/RepairAppx) | Finds and fixes problems with modern (Microsoft Store) apps |
| [Task_Scheduler](UEX/Task_Scheduler) | Collects Task Scheduler data |
| [UEXCollect](UEX/UEXCollect) | Graphical tool that collects data while you reproduce a problem |
| [UXTrace](UEX/UXTrace) | Collects traces and logs for many Windows components with one command |
| [WinRM](UEX/WinRM) | Collects and checks data about WinRM and event log forwarding |
| [WMI](UEX/WMI) | Collects WMI data. The same tools are also in [WMI-Collect](UEX/WMI-Collect) and [WMI-Report](UEX/WMI-Report) |
| [WVD-Collect](UEX/WVD-Collect) | Collects data about Windows Virtual Desktop problems |

### Other folders

| Item | What it is for |
|---|---|
| [SetupReport](DND/SetupReport) | Collects data about Windows setup problems |
| [Perfomance_Counters](PRF/Perfomance_Counters) | Collects performance counter data |
| [DiagManager](DiagManager) | Small app without documentation |
| `DND/Package1`, `PRF/Package1`, `MSDATA` | Empty placeholders from the original project |
| [Windows_PODs.xlsx](Windows_PODs.xlsx) | The original project's list of tools and owners |

## Credits and license

The tools were created by their original authors, who are named in many of the scripts and readme files. This fork keeps them available for historical purposes.

The original project was published under the **[MIT License](LICENSE)**. Several tools, including TSS and psSDP, also have their own MIT License from **Microsoft Corporation**.

### What the MIT License allows

| Permission | What it means |
|---|---|
| ✅ **Commercial use** | You may use the tools for commercial purposes |
| ✅ **Modification** | You may change the tools |
| ✅ **Distribution** | You may share the tools, original or changed |
| ✅ **Private use** | You may use and change the tools privately |

These rights are granted free of charge, to any person who gets a copy. This is the text of the license:

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to **use, copy, modify, merge, publish, distribute, sublicense, and/or sell** copies of the Software [...]

**The condition:** keep the copyright notice and the license text in all copies.
**The limits:** the tools come without any warranty, and the authors are not liable for damages.

### Who granted the license

| Copyright holder | MIT License file |
|---|---|
| **Microsoft Corporation** | [TSS](ALL/TSS/license.txt), [psSDP](ALL/psSDP/license.txt), [Trace-process](ALL/Trace-process/license.txt), [SetupReport](DND/SetupReport/license.txt), [CheckPCI](NET/CheckPCI/License.txt), [FixIt](NET/FixIt/License.txt) |
| Milan Milosavljevic | [The original project](LICENSE), [UXTrace](UEX/UXTrace/LICENSE.txt) |
| Josef Holzer | [DNS_SUFFIX_RESET](ALL/DNS_SUFFIX_RESET/license.txt), [ClusterHiveReaderFromClusterLog](SHA/ClusterHiveReaderFromClusterLog/license.txt), [GetLogs](SHA/GetLogs/license.txt), [ShaCollector](SHA/ShaCollector/license.txt) |
| Walter Eder | [offline-SDPcheck](NET/offline-SDPcheck/license.txt) |

### Exceptions

- **Time Travel Debugging (TTD)** is not under the MIT License. It has its own Microsoft Software License Terms, which do not allow sharing or redistribution. You can find them in `x64/EULA.txt`, inside `ALL/TSS/TTD/tss_tools_ttt.zip`.
- Other programs that are included in the packages may also have their own terms, which still apply.

## DISCLAIMER:
THE SOFTWARE IN THIS REPOSITORY IS PROVIDED *AS IS*, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
