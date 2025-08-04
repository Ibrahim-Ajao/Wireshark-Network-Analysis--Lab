#  Wireshark Network Packet Analysis Lab

This project demonstrates how to capture and analyze network traffic using Wireshark. It simulates both normal and suspicious network activities between virtual machines and identifies patterns that may indicate reconnaissance, credential leaks, or data exfiltration.

---

##  Objective

- To Understand TCP/IP packet structure
- Capture live network traffic using Wireshark
- Simulate attack behaviors (e.g. port scans, password sniffing)
- Apply filters and analyze malicious activity
- Document and report findings

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Wireshark | Packet capture and analysis |
| VirtualBox | Virtual environment for traffic simulation |
| Kali Linux | Simulate attacker behavior |
| Windows 10 | Simulate victim environment |

---

##  Activities Simulated

| Activity | Goal |
|----------|------|
| HTTP login to test site | Capture plaintext credentials |
| Nmap SYN scan | Detect port scan via TCP flags |
| DNS exfiltration | Observe long and odd DNS queries |

## Pictures

![](./2.jpg)
![](./6.jpg)
## wireshark on Kali linux

![](./3.jpg)
![](./7.jpg)
## wireshark on windows 10
