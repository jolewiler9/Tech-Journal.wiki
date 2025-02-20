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
![4-1 1](https://github.com/user-attachments/assets/87288d42-2856-48ec-a6a6-9a04ece5e773)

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
![4-2 1](https://github.com/user-attachments/assets/cdb0f513-af48-4453-9484-840022a9098d)
![4-2 1 2](https://github.com/user-attachments/assets/99bee8de-6759-415e-9b2d-4807aff46e90)

3. **Identify the Injected Process**  
   - Run **ListDLLs** from SysInternals:  
     ```bash
     listdlls64.exe > dlls.txt
     type dlls.txt | findstr /i "malicious.dll"
     ```
   - Note the associated process.  

📌 **Deliverable 2.2:** Submit proof of detecting the injected DLL with ListDLLs.
![4-2 2](https://github.com/user-attachments/assets/ca01605c-0f4c-43e2-92f8-c60afc7c2df2)

4. **Verify with Process Explorer**  
   - Open **Process Explorer (procexp.exe)**.  
   - Locate the infected process and list loaded DLLs.  

📌 **Deliverable 2.3:** Submit proof from Process Explorer.
![4-2 3](https://github.com/user-attachments/assets/056f2023-05f4-41e1-8952-987d81842334)

5. **Unload the Injected DLL**  
   - Open **Process Hacker** → Locate the process → Right-click **Modules** → Unload malicious DLL.  

📌 **Deliverable 2.4:** Submit proof of removing the injected DLL.
![4-2 4](https://github.com/user-attachments/assets/5b231a1c-10a6-4d2d-8d9e-7ff4a309a773)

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
![4-3 1](https://github.com/user-attachments/assets/739d0d06-fd5b-484d-b182-aaf98e42ee0e)

4. **Find Network Connections**  
   - Open **TCPView** to check Sliver C2’s network activity.  

📌 **Deliverable 3.3:** Submit proof from TCPView.  
![4-3 3](https://github.com/user-attachments/assets/fd45f414-961d-413f-a478-2b508d484dcf)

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
![4-4 1](https://github.com/user-attachments/assets/7bac7dc9-f8d1-4442-b7d0-c8755611be33)

3. **Analyze Memory Space**  
   - Open **Process Explorer** → View **Strings** tab for injected data.  

📌 **Deliverable 4.2:** Submit proof of findings.  
![4-4 2](https://github.com/user-attachments/assets/50e3066d-771c-4a2c-9e67-41266c1132ae)

4. **Dump Process Memory**  
   - Identify the memory allocation with **Process Hacker**.  
   - Dump the memory and search for strings.  

📌 **Deliverable 4.3 & 4.4:** Submit findings from memory analysis.  
![4-4 3](https://github.com/user-attachments/assets/6c600360-6f26-4c5a-9ca2-81dd2d9d947f)
![4-4 4](https://github.com/user-attachments/assets/3196d7b2-417c-41ae-b8cd-61800d0e3236)
![4-4 4 2](https://github.com/user-attachments/assets/e7b72db8-e1c5-4c36-b8ab-038a646d0d7c)

---

## Task 5 - Lessons Learned  

Reflecting on this lab, we analyzed how **code injection techniques** operate and how to **detect them** using forensic tools like **Sysmon, Process Explorer, and Velociraptor**. Key takeaways include:  
- Code injection is difficult to detect without **proper logging and monitoring**.  
- **Sysmon Event IDs** are valuable for tracking suspicious behavior.  
- Process analysis tools like **Process Explorer** and **Process Hacker** are essential for investigating in-memory attacks.  
- **Threat actors use multiple injection methods** to evade detection and persist within systems. 