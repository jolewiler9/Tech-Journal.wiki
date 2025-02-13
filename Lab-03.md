# Lab 03 – Hold the Door: Sliver is Coming!

**Course:** FORSEC-440 – Threat Simulation and Hunting (SP25)  
**Instructor:** Ali Hadi  
**Tools Used:** Sliver C2, SysInternals, Process Hacker, Sysmon  

## Overview
In this lab, we explored how to configure a Command and Control (C2) framework using Sliver. The primary objective was to understand the tactics, techniques, and procedures (TTPs) employed by adversaries in red teaming and breach attack simulations. This lab covered implant creation, process injection, and evasion techniques.

## Objectives
By completing this lab, I was able to:
- Deploy and operate a Sliver C2 framework.
- Create and use implants (beacons and sessions).
- Perform process injection and PPID spoofing.
- Monitor and analyze logs with Sysmon.
- Conduct network investigations using Zeek logs.

## Lab Tasks

### Task 1 – Working with Sliver
- Installed Sliver C2 on Kali Linux.
- Configured and started the Sliver server.
- Set up multiplayer mode for multiple operator access.

**Deliverable 1.1:** Identified the protocol and port number the server was running on.
![1 1](https://github.com/user-attachments/assets/faf41d7c-6917-479b-8b5a-2118c34276eb)

### Task 2 – Creating and Using Implants
- Generated session and beacon implants with different callback mechanisms.
- Hosted the implants on a simple Python HTTP server for easy distribution.
- Deployed the implants to test victim machines.

**Deliverable 2.1:** Provided a screenshot of the successfully created session and beacon profiles.
  ![2 1](https://github.com/user-attachments/assets/8a666146-a28e-47cf-9099-0e9fef92a5f3)

**Deliverable 2.2:** Verified the implant files using Linux's `file` command.
![2 2](https://github.com/user-attachments/assets/2d096600-af22-4d1f-a4d1-a8bfe5ed8bfe)

### Task 3 – Interacting with Sessions
- Activated an mtls listener.
- Deployed implants to establish a session.
- Executed system commands on the victim machine to confirm control.

**Deliverable 3.1:** Provided proof of successful session connection using commands like `whoami`, `ls`, or `ifconfig`.
![3 1](https://github.com/user-attachments/assets/b6820fec-ff05-4eaa-b2f3-282ea4926429)

### Task 4 – PPID Spoofing
- Used `ps` to identify `explorer.exe` and spoofed its process ID.
- Verified PPID spoofing through Process Explorer and Sysmon.
- Repeated the process for `notepad.exe`, making `svchost.exe` its parent.

**Deliverable 4.1:** Screenshot showing `mspaint.exe` running under `explorer.exe`.
![4 1](https://github.com/user-attachments/assets/b8cb81f1-854e-4aac-ae3e-305e01514964)

**Deliverable 4.2:** Proof that `notepad.exe` was successfully spoofed to run under `svchost.exe`.
![4 2](https://github.com/user-attachments/assets/9e2d30f8-40f2-4d9b-b336-cd46358be88c)

### Task 5 – Enabling Command Line Auditing
- Enabled process command-line logging via AuditPol and registry edits.
- Used Sysmon to detect anomalous command executions.

**Deliverable 5.1:** Proof that command-line arguments were logged in Event ID 4688.
![5 1](https://github.com/user-attachments/assets/600f5fba-9cc1-4522-8cb0-f1754d372432)

**Deliverable 5.2:** Excluded `procexp64.exe` from Sysmon logs and verified the exclusion.
![5 2](https://github.com/user-attachments/assets/fa3d3c32-f273-4493-a1d0-40c9cd6c630b)

### Task 6 – Process Injection
- Uploaded a beacon implant and renamed it to `OneDrive.exe`.
- Migrated execution to another process using Sliver's `migrate` command.
- Executed the beacon from `svchost.exe`.

**Deliverable 6.1:** Proof of successful process migration.
![6 1](https://github.com/user-attachments/assets/26d52545-6381-4a27-8871-8fac4269f8d4)

**Deliverable 6.2:** Verification that `OneDrive.exe` executed from `svchost.exe`.
![6 2](https://github.com/user-attachments/assets/8beb511a-999e-477d-b7ed-bdf3abf5288d)

**Deliverable 6.3:** Analysis of attempting to migrate into a `svchost.exe` process in session -1.
![6 3](https://github.com/user-attachments/assets/4025ba89-6a74-4624-ba05-d5993802e84b)

### Task 7 – Lessons Learned
This lab provided hands-on experience with C2 frameworks and adversarial tactics. The key takeaways include:
- The importance of understanding C2 frameworks for both offensive and defensive security.
- How process injection and PPID spoofing can be used for stealthy persistence.
- The effectiveness of Sysmon and Zeek in detecting abnormal behaviors.