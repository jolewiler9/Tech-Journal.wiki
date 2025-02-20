# Lab 04 - Art of The Dragon

## Overview  
In this lab, we investigated different **code injection techniques** used by threat actors to evade detection and maintain persistence on a compromised system. The lab focused on **DLL Injection, Process Injection, and Remote PE Injection**, techniques commonly employed by adversaries to execute malicious code within legitimate processes.  

Through **Sysmon, SysInternals, Process Hacker, and Velociraptor**, we explored how these attacks work, how they can be identified, and how they can be remediated.  

## Objectives  
By completing this lab, we gained hands-on experience in:  

- Understanding **code injection techniques** (DLL Injection, Process Injection, and Remote PE Injection).  
- Analyzing **Windows Event Logs** and **Sysmon data** to detect attacks.  
- Utilizing **SysInternals tools** for process analysis and injected code detection.  
- Investigating **memory forensics** to identify malicious code execution in real time.  
- Performing **advanced threat hunting with Velociraptor**.  

## Lab Environment  
- **GOAD Windows VMs**  
- **Kali Linux** (192.168.56.50)  
- **Velociraptor Server** on Ubuntu (192.168.56.201)  
- **Tools:**  
  - Sliver C2  
  - Sysmon  
  - Process Hacker  
  - SysInternals Suite  

---

## Task 1 - Lab Setup  

To begin, we prepared our environment by extracting the provided files, setting up a local HTTP server, and modifying the Windows host file.  

### Steps:  
1. **Extract Lab Files**  
   - Extract `injection-tools.7z` to a working directory on Windows.  
   - This created three folders:  
     - `DLL_Injection`  
     - `Process_Injection`  
     - `Remote_PE_Injection`  

2. **Set Up HTTP Server on Kali**  
   - Move the files to `/home/vagrant/Public`.  
   - Start a Python HTTP server:  
     ```bash
     cd /home/vagrant/Public
     python3 -m http.server 80
     ```

3. **Modify Windows Host File**  
   - Edit `C:\Windows\System32\drivers\etc\hosts` and add:  
     ```
     192.168.56.50   simlab.local
     ```
   - Save the file.

4. **Confirm Connectivity**  
   - Ping `simlab.local` to ensure it resolves correctly.  

📌 **Deliverable 1.1:** Submit a screenshot of the ping output.

---

## Task 2 - DLL Injection Investigation  

A **malicious script** downloads a **DLL** and injects it into a running process. We had to determine:  
- Where the DLL was stored.  
- Which process it was injected into.  
- Any suspicious strings inside the DLL.  
- How to remove the DLL.  

### Steps:  
1. **Run the Attack Simulation**  
   - Execute `RemoteDLL.exe` on the victim machine.  

2. **Find the Downloaded DLL**  
   - Check **Sysmon Event ID 11 (FileCreate)** in Event Viewer for the DLL location.  
   - Look for **Event ID 8 (CreateRemoteThread)** to identify the injected process.  

📌 **Deliverable 2.1:** Submit proof of identifying the downloaded DLL.

3. **Identify the Injected Process**  
   - Run **ListDLLs** from SysInternals:  
     ```bash
     listdlls64.exe > dlls.txt
     type dlls.txt | findstr /i "malicious.dll"
     ```
   - Note the associated process.  

📌 **Deliverable 2.2:** Submit proof of detecting the injected DLL with ListDLLs.

4. **Verify with Process Explorer**  
   - Open **Process Explorer (procexp.exe)**.  
   - Locate the infected process and list loaded DLLs.  

📌 **Deliverable 2.3:** Submit proof from Process Explorer.

5. **Unload the Injected DLL**  
   - Open **Process Hacker** → Locate the process → Right-click **Modules** → Unload malicious DLL.  

📌 **Deliverable 2.4:** Submit proof of removing the injected DLL.

---

## Task 3 - Process Injection (Sliver C2)  

A **downloader** executes a **Sliver C2 client** (`runme.exe`). We had to determine:  
- How `runme.exe` was downloaded and executed.  
- If persistence mechanisms were used.  

### Steps:  
1. **Run the Attack Simulation**  
   - Execute `SliverC2Downloader.exe` as Administrator.  

2. **Find the Process in Sysmon**  
   - Look for **Event ID 3 (NetworkConnect)** to `simlab.local`.  
   - Look for **Event ID 1 (ProcessCreate)** confirming execution.  

📌 **Deliverable 3.1:** Submit proof of detecting Sliver C2 execution in Sysmon.

3. **Check Running Processes**  
   ```powershell
   Get-Process | Where-Object { $_.Path -like "*runme.exe*" }