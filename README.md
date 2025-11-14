# Task1-PortScan
🛡️ Cyber Security Internship – Task 1
Local Network Port Scanning Using Nmap
📌 Objective

The goal of this task is to perform a port scan on your local network using Nmap, identify active devices, list open ports, and analyze potential security risks.

🛠️ Tools Used

Nmap (Network Mapper) – Free and open-source

Command Prompt / Terminal

Wireshark (optional for packet capture)

📶 Step-by-Step Process
1️⃣ Installed Nmap

Downloaded and installed Nmap from the official website:
https://nmap.org/download.html

2️⃣ Found My Local IP Range

Used the following command to identify the local network range:

Windows:

ipconfig


Example IP range used:

192.168.1.0/24

3️⃣ Performed a TCP SYN Scan

Ran the following command to discover devices and identify open ports:

nmap -sS 192.168.1.0/24


This scan shows:

Active hosts

Open TCP ports

Running services

4️⃣ Saved Scan Results
nmap -sS 192.168.1.0/24 > nmap_scan_results.txt


The file nmap_scan_results.txt is included in this repository.

5️⃣ Analyzed Open Ports

Reviewed open ports and common services, such as:

Port	Service	Description
80	HTTP	Web server
443	HTTPS	Secure web server
22	SSH	Secure remote login
21	FTP	File transfer protocol
3389	RDP	Remote Desktop
🚨 Security Risks Identified
Open Port	Risk
21 (FTP)	Unencrypted & vulnerable to sniffing
22 (SSH)	Brute-force attack target
80 (HTTP)	Susceptible to exploits if outdated
3389 (RDP)	High-risk for remote attacks
🛡️ Recommendations

Disable unnecessary ports in router/firewall

Use SSH keys instead of passwords

Avoid running FTP, Telnet, or unencrypted services

Keep all devices updated

Use strong password policies

📁 Files Included in This Repository
Task1-PortScan/
│── README.md
│── nmap_scan_results.txt
│── open_ports_report.md
└── screenshots/
    ├── nmap_scan.png

📄 Summary

This task demonstrates:

Basic network reconnaissance

Identifying exposed services

Understanding network security risks

Using Nmap for ethical security analysis
