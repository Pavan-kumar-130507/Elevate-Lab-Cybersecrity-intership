Cyber Security Internship – Task 1

Scan Your Local Network for Open Ports

1. Objectiv
To discover devices and identify open ports on an authorized local network using Nmap.

2. Tools Used
- Nmap
-Windows Command Prompt
- Wireshark (Optional)

3. Concepts Learned
- IP Address
- Local Network
- Port Scanning
- TCP SYN Scan
- Open and Closed Ports
- Network Security
- Firewall

4. Procedure:
1. Installed Nmap on Windows.
2. Checked the local IP address using "ipconfig".
3. Identified the authorized local network range.
4. Discovered active devices using Nmap.
5. Scanned authorized devices for open ports.
6. Studied the services associated with discovered ports.
7. Identified possible security risks.
8. Saved scan results.

5. ----Commands Used----

Check Nmap:
"nmap --version"

Find IP address:
"ipconfig"

Discover devices:
"nmap -sn  192.168.xx.x"

Scan authorized devices:
"nmap -sS "

Save results:
"nmap -sS -oN scan-results.txt 192.168.x.x/24 "

6. Security Analysis
Open ports may expose network services. Unnecessary services should be disabled, and necessary services should be protected using firewalls and authentication.

7. Conclusion
Successfully learned the basics of network discovery and port scanning using Nmap. Understood how to identify open ports and improve network security.

8. Authorization
All scanning was performed only on devices and networks for which permission was available.
