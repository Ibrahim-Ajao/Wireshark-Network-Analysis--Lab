# 📡 Wireshark Network Packet Analysis Lab

This project demonstrates how to capture and analyze network traffic using Wireshark. It simulates both normal and suspicious network activities between virtual machines and identifies patterns that may indicate reconnaissance, credential leaks, or data exfiltration.

---

## 🎯 Objective

- Understand TCP/IP packet structure
- Capture live network traffic using Wireshark
- Simulate attack behaviors (e.g. port scans, password sniffing)
- Apply filters and analyze malicious activity
- Document and report findings

---

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| Wireshark | Packet capture and analysis |
| VirtualBox | Virtual environment for traffic simulation |
| Kali Linux | Simulate attacker behavior |
| Windows 10 | Simulate victim environment |

---

## 🛠️ Activities Simulated

| Activity | Goal |
|----------|------|
| HTTP login to test site | Capture plaintext credentials |
| Nmap SYN scan | Detect port scan via TCP flags |
| DNS exfiltration | Observe long and odd DNS queries |

---

## 📂 File Descriptions

| File/Folder | Description |
|-------------|-------------|
| `lab_capture.pcap` | Wireshark packet capture |
| `reports/` | Written report of findings |
| `filters/` | SPL-style Wireshark filters |
| `screenshots/` | Visual examples of suspicious activity |

---

## 📎 Sample Filters

- `http.request.method == "POST"`
- `tcp.flags.syn == 1 && tcp.flags.ack == 0`
- `dns.qry.name contains ".attacker.com"`

See `filters/useful_filters.md` for more.

---

## 📈 Learning Outcomes

✅ Identified packet metadata and payload  
✅ Detected port scanning using TCP flags  
✅ Captured credentials in unencrypted HTTP  
✅ Simulated real attacker behavior in a lab  
✅ Wrote an incident-style report from traffic evidence

---

## 👤 Author

**Ajao Ibrahim Adewale**  
SOC Analyst Trainee  
Google Cybersecurity Certificate Graduate  
📧 your.email@example.com  
🔗 [GitHub Portfolio](https://github.com/yourusername)

---
