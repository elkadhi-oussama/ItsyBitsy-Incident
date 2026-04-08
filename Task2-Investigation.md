# Task 2 - Investigation

## Scenario

An IDS alert detected a potential C2 communication from a user in the HR department.

---

## Investigation Steps

### Step 1 - Analyze Logs

Filtered logs for March 2022.

* Total Events: 1482

---

### Step 2 - Identify Suspicious IP

* IP Address: 192.166.65.54

---

### Step 3 - Detect Suspicious Activity

The system used a legitimate Windows binary:

* Tool: bitsadmin

This indicates a Living-off-the-Land technique.

---

### Step 4 - Identify C2 Server

* Domain: pastebin.com
* URL: pastebin.com/yTg0Ah6a

---

### Step 5 - Analyze Accessed File

* File: secret.txt
* Code Found: THM{SECRET__CODE}

---

## Key Point

Attackers used a trusted tool to communicate with a remote C2 server.
