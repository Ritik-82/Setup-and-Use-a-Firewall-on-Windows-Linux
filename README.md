# 🧱 Task 4 — Configure and Test Basic Firewall Rules

**Internship:** Cybersecurity Fundamentals  
**Author:** Ritik Roushan  
**Date:** October 2025  

---

## 🧭 Description
This task involves configuring and testing basic firewall rules to control network traffic. You will block insecure ports (like Telnet 23), allow secure ones (like SSH 22), verify rule effectiveness using tools such as Nmap or Telnet, and understand how firewalls filter inbound and outbound connections to enhance network security.

---

## 🎯 Objective
To learn how to create, test, and manage firewall rules that allow or restrict traffic based on defined security policies, improving understanding of network protection mechanisms.

---

## 🧰 Tools Used
- **Windows Defender Firewall** *(for Windows systems)*    
- **Command Prompt / PowerShell / Terminal**  
- **Nmap / Telnet   
- **Wireshark** *(optional for packet verification)*  

---

## ⚙️ Steps Performed

1. **Open Firewall Configuration Tool**  
   - Windows: `wf.msc` or through *Control Panel → Firewall → Advanced Settings*  
     

2. **List Current Firewall Rules**  
   ```bash
   # Windows
   netsh advfirewall firewall show rule name=all

