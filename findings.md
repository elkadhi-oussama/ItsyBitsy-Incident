# Findings - Incident Report

## Incident Summary

A potential C2 communication was detected by IDS.

The investigation confirmed malicious activity from an infected host.

---

## Key Findings

* Infected Host IP: 192.166.65.54
* User Department: HR
* Suspicious Tool: bitsadmin
* C2 Server: pastebin.com
* Malicious URL: pastebin.com/yTg0Ah6a
* File Accessed: secret.txt
* Secret Code: THM{SECRET__CODE}

---

## Attack Technique

The attacker used a legitimate Windows tool (bitsadmin) to download data.

This is known as Living-off-the-Land (LOLbins).

---

## Impact

* Possible data exfiltration
* Unauthorized remote communication
* System compromise

---

## Recommendation

* Isolate the infected host
* Block the malicious domain
* Investigate user activity
* Improve detection rules

---

## Final Verdict

🚨 True Positive - Confirmed Security Incident
