# MITRE-ATT-CK-Mapping---SSH-Brute-Force
SSH brute-force investigation on Ubuntu with authentication log analysis and MITRE ATT&CK T1110 mapping.
# SSH Brute Force Investigation & MITRE ATT&CK Mapping

## Project Overview

This project demonstrates how to investigate repeated failed SSH login attempts on Ubuntu Linux and map the activity to the MITRE ATT&CK framework.

The objective was to simulate a brute-force attack, analyse authentication logs, identify indicators of malicious activity, and document appropriate detection and mitigation strategies.

---

## Skills Demonstrated

- Linux administration
- Authentication log analysis
- SSH investigation
- Incident analysis
- MITRE ATT&CK mapping
- Security documentation

---

## Lab Environment

- Ubuntu 24.04 LTS (WSL)
- OpenSSH Server
- Terminal
- MITRE ATT&CK Framework

---

# Step 1 – Create Project Directory

A dedicated project directory was created.

<img width="1920" height="1080" alt="New Folder (1)" src="https://github.com/user-attachments/assets/a40d658c-5aaa-4fb3-9ab5-bac547872e8c" />

# Step 2 – Simulate Failed SSH Logins

Multiple failed SSH authentication attempts were generated using an invalid username.

<img width="1920" height="1080" alt="Failed Login (2)" src="https://github.com/user-attachments/assets/27261a92-85b8-4fa7-8994-5ef2cabe7cb7" />

# Step 3 – Investigate Authentication Logs

Authentication logs were reviewed to identify the failed login attempts.

<img width="1920" height="1080" alt="Failed Log Ins (3)" src="https://github.com/user-attachments/assets/7c0f406d-99eb-4bff-9b98-efff5e8a5e0c" />

# Step 4 – Check I.P Address of Attacker

IP Address of Attacker Machine was checked.

<img width="1920" height="1080" alt="IP Address (4)" src="https://github.com/user-attachments/assets/f4fed693-e5ce-43d7-91eb-d168f02b0204" />


# Step 5 – MITRE ATT&CK Mapping

The observed behaviour was mapped to:

**Technique:** T1110 – Brute Force

Reason:

Repeated failed SSH authentication attempts indicate a brute-force attack against a user account.

<img width="1920" height="1080" alt="MITRE (5)" src="https://github.com/user-attachments/assets/420f1f1e-e289-4739-b20f-ef20feaf14c4" />

# Detection Opportunities

SOC analysts could detect this activity by monitoring for:

- Multiple failed SSH logins
- High volumes of authentication failures
- Repeated attempts against the same account
- Numerous login attempts from a single source IP

---

# Mitigation Recommendations

Recommended security controls include:

- Multi-Factor Authentication (MFA)
- Strong password policies
- Account lockout policies
- Restrict SSH access where possible
- Disable password authentication in favour of SSH keys

---

# Lessons Learned

This project demonstrated how authentication logs can be used to identify brute-force attacks and how security events can be classified using the MITRE ATT&CK framework. It also reinforced the importance of documenting investigations and recommending practical defensive controls.
