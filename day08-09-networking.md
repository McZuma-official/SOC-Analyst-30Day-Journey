# Days 08–09: Windows Event Viewer & SOC Event IDs

## Overview
- **Tool:** Windows Event Viewer (`eventvwr.msc`) — logs OS, security, and application activity on a Windows machine.
- **Where logs live:** `.evtx` files saved in `C:\Windows\System32\winevt\Logs\`.
- **Layout:**
  - **Left:** Navigation tree (**Windows Logs** like `Security` and `System`, plus **Applications and Services Logs** like `PowerShell` and `Sysmon`).
  - **Middle:** Event list on top (Level, Date/Time, Source, Event ID) and event details + raw XML view at the bottom.
  - **Right:** Actions menu — mainly use **Filter Current Log...** to cut out noise and isolate specific Event IDs.

---

## Key Event IDs to Watch

### Authentication (Who logged in?)
- **`4624` (Security):** Successful logon. Always check the **Logon Type**:
  - `2` = Interactive (local keyboard login)
  - `3` = Network (SMB / shared folder access)
  - `5` = Service (background service starting up)
  - `10` = RemoteInteractive (RDP)
- **`4625` (Security):** Failed logon. A bunch of these in a short time = brute-force or password spray attempt.
- **`4672` (Security):** Admin / special privileges assigned to a new logon.

### Execution (What ran?)
- **`4688` (Security):** New process created. Check **New Process Name** and **Creator Process Name** (parent process) for weird chains (e.g., `WINWORD.EXE` launching `cmd.exe` or `powershell.exe`).
- **`4104` (PowerShell Operational):** PowerShell script block logging — captures the actual script code that ran in memory.

### Persistence (How do they stay?)
- **`4720` (Security):** New local user account created (watch for rogue backdoor accounts).
- **`4732` (Security):** User added to a local security group (especially the `Administrators` group).
- **`7045` (System):** New Windows service installed (malware often uses services to survive reboots).

### Defense Evasion (Covering tracks)
- **`1102` (Security):** Security audit log was cleared. Big red flag.
- **`104` (System):** System or Application log was cleared.

---

## Patterns to Look For (Correlations)
- **Brute force:** Multiple `4625` (failed) events from one IP $\rightarrow$ followed by `4624` (success) + `4672` (admin rights).
- **Phishing payload:** `4688` showing Word/Excel spawning PowerShell $\rightarrow$ followed by `4104` showing an encoded script.
- **Backdoor + cleanup:** `4720` (new user) + `4732` (added to Admins) $\rightarrow$ followed by `1102` (Security log wiped).

---

## PowerShell Quick Queries
Run PowerShell as Administrator to pull logs faster than clicking through the GUI:

```powershell
# Last 10 Security events
Get-WinEvent -LogName Security -MaxEvents 10

# Failed logons (4625)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} -MaxEvents 20

# New processes created (4688)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} -MaxEvents 20