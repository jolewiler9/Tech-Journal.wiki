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

   📌 **Deliverable 3.2:** Submit proof of detecting `runme.exe`.  

4. **Find Network Connections**  
   - Open **TCPView** to check Sliver C2’s network activity.  

   📌 **Deliverable 3.3:** Submit proof from TCPView.  

5. **Check Registry Persistence**  
   - Open **Regedit** and navigate to:  

     ```
     HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
     ```

   - Look for `runme.exe`.  

   📌 **Deliverable 3.4:** Submit findings from registry analysis.  

---

## Task 4 - Remote PE Injection  

A **malicious executable** injects a payload directly into memory. We had to:  
- Identify the memory injection.  
- Locate the allocated memory space.  

### Steps:  

1. **Run the Attack Simulation**  
   - Execute `RemoteMsgBox32.exe` and observe the spawned message box.  

2. **Detect Injection with Sysmon**  
   - Look for **Event ID 8 (CreateRemoteThread)** to track the injected process.  

   📌 **Deliverable 4.1:** Submit proof of detecting process injection in Sysmon.  

3. **Analyze Memory Space**  
   - Open **Process Explorer** → View **Strings** tab for injected data.  

   📌 **Deliverable 4.2:** Submit proof of findings.  

4. **Dump Process Memory**  
   - Identify the memory allocation with **Process Hacker**.  
   - Dump the memory and search for strings.  

   📌 **Deliverable 4.3 & 4.4:** Submit findings from memory analysis.  

---

## Task 5 - Lessons Learned  

Reflecting on this lab, we analyzed how **code injection techniques** operate and how to **detect them** using forensic tools like **Sysmon, Process Explorer, and Velociraptor**. Key takeaways include:  
- Code injection is difficult to detect without **proper logging and monitoring**.  
- **Sysmon Event IDs** are valuable for tracking suspicious behavior.  
- Process analysis tools like **Process Explorer** and **Process Hacker** are essential for investigating in-memory attacks.  
- **Threat actors use multiple injection methods** to evade detection and persist within systems. 