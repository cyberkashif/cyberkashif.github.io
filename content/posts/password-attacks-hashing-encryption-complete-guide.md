+++ 
draft = false
date = 2026-07-22T11:04:10+05:30
title = "Understanding Password Attacks, Hashing, and Encryption: A Comprehensive Guide for Security Analysts - Part 6"
description = "Complete guide to password attacks, hashing algorithms, salting, pepper, and encryption for security analysts. Learn SOC detection and incident response workflows."
slug = "password-attacks-hashing-encryption-guide"
authors = ["Mohd Kashif"]
tags = ["PasswordAttacks", "Hashing", "Encryption", "45 Days of Cybersecurity"]
categories = ["cybersecurity- blue team"]
+++

# Understanding Password Attacks, Hashing, and Encryption: A Comprehensive Guide for Security Analysts

## Introduction

In today's cybersecurity landscape, understanding the various methods attackers use to compromise credentials is essential for any security professional. This guide covers password attack techniques, hashing mechanisms, encryption fundamentals, and how Security Operations Center (SOC) analysts can detect and respond to these threats.

---

## Key Security Concepts

Before diving into attack types, let's clarify two fundamental security mechanisms:

- **Rate Limiting** – Controls how many requests a system can handle per minute, preventing overwhelming the server with rapid login attempts.
- **Account Blocking** – Security measure that blocks IP addresses to prevent brute-force login attacks.

---

## Types of Password Attacks

### 1. Brute Force Attack

A brute force attack occurs when an attacker systematically tries every possible password combination until finding the correct one.

**Two Main Variants:**
- **Standard Brute Force** – Multiple password attempts against a single user account
- **Reverse Brute Force** – Using one weak password against many different user accounts

**How SOC Detects It:**
- Unusually high number of login attempts
- Attempts following common password patterns
- Failed login attempts across multiple systems

**Defense:**
- Account lockout policies
- Rate limiting
- CAPTCHA implementation

---

### 2. Dictionary Attack

Rather than trying every possible combination, dictionary attacks use precompiled wordlists of common passwords.

**Attack Characteristics:**
- Uses common password wordlists
- Moderate speed login attempts
- Attempts follow predictable patterns

**SOC Detection:**
- Multiple login attempts following common password patterns
- Login attempts across many different systems
- Attempts occur at moderate speed (not too fast, not too slow)

**Example Wordlist Entries:**
"password", "123456", "qwerty", "admin", "welcome"

text

---

### 3. Password Spraying

This attack uses one password across many user accounts, reducing the chance of triggering account lockouts.

**Attack Behavior:**
- One password attempted on many usernames
- Attempts spread across multiple accounts
- Attempts spaced over time to avoid detection

**Why It Works:**
- Many organizations have common passwords like "Winter2024!" or "Company@123"
- Account lockout policies only trigger after multiple failed attempts on a single account

**SOC Defense:**
- Monitor for single password attempts across multiple accounts
- Look for attempts spread over time
- No account lockout events triggered during the attack

**Example Scenario:**
Attempt 1: user1@company.com - Winter2024! (FAILED)
Attempt 2: user2@company.com - Winter2024! (FAILED)
Attempt 3: user3@company.com - Winter2024! (FAILED)

text

---

### 4. Hybrid Attack

Hybrid attacks combine dictionary words with common variations, making them more effective than simple dictionary attacks.

**Attack Behavior:**
- Starts with dictionary words
- Adds common variations (numbers, special characters)
- Often targeted at specific organizations

**Example Variations:**
- Company@123
- Company@1234
- Company@12345
- Company@123!

**SOC Detection:**
- Slight password variations observed
- Patterns reflecting company-specific terminology
- Targeted attempts against organization's naming conventions

---

### 5. Rainbow Table Attack

Rainbow table attacks use precomputed tables to reverse cryptographic hashes back into plaintext passwords.

**Understanding Rainbow Tables:**
Precomputed tables contain millions of hash-to-password mappings, allowing attackers to quickly look up the plaintext value of a stolen hash.

**SOC Perspective:**
SOC analysts may not directly detect this attack during its execution. However, Digital Forensics and Incident Response (DFIR) teams typically identify evidence of rainbow table attacks during post-breach investigations.

---

### 6. Credential Stuffing

Attackers use previously leaked username and password combinations from data breaches to attempt unauthorized access.

**Why It Works:**
Many users reuse passwords across multiple services.

**Attack Characteristics:**
- Uses credential databases from previous breaches
- Attempts login with known working credentials
- Often automated using tools like SentryMBA or OpenBullet

**SOC Detection:**
- Login attempts originating from multiple IP addresses
- Valid username with valid password combination (successful logins)
- Unusual geographic locations for legitimate users
- Impossible travel alerts (user logs in from two distant locations in short time)
- High login success rate following multiple failures

**Example:**
User "john.doe@company.com" used credentials leaked in the 2021 LinkedIn breach
Attempt to access company VPN
Login successful
Impossible travel alert: Login from USA and India within 15 minutes

text

---

### 7. MFA Fatigue Attack

This psychological attack overwhelms users with MFA notifications until they approve one out of frustration.

**Attack Pattern:**
- Attacker repeatedly attempts login
- MFA prompts sent to user's device
- User receives multiple notifications
- User approves one prompt to stop notifications
- Attacker gains access

**SOC Detection:**
- Multiple MFA requests for same user
- MFA prompts followed by successful login
- Very common in Azure Active Directory environments
- Abnormal MFA prompt patterns

---

## Common Attack Targets

Attackers commonly target these services and ports:

| Service | Port | Description |
|---------|------|-------------|
| RDP | 3389 | Remote Desktop Protocol |
| SSH | 22 | Secure Shell |
| VPN | Varies | Virtual Private Network portals |
| Web Applications | 443/80 | Web login pages |
| Databases | Varies | Database login panels |
| Routers | Varies | Network device login panels |

---

## Attack Chain Example

Here's how a typical credential-based attack unfolds:
Phishing Email Sent to Employee

Employee Credentials Stolen

Attacker Attempts VPN Access

Attacker Performs Password Spray

MFA Blocks Access (Fail)

Attacker Finds Weak Service Account

Internal Access Gained

Lateral Movement Begins

text

---

## SOC L1 Investigation Workflow

When a security alert for "Multiple Failed Login Attempts" is triggered, analysts should follow this workflow:

**Immediate Checks:**

1. **Source IP Analysis**
   - Investigate the IP address origin
   - Check IP reputation databases
   - Identify if IP belongs to known threat actors

2. **Geolocation Verification**
   - Compare location with legitimate user locations
   - Check for impossible travel scenarios
   - Identify if location is high-risk (e.g., known threat regions)

3. **Username Investigation**
   - Identify which usernames are targeted
   - Check if usernames follow corporate naming conventions
   - Determine if targets are high-value users

4. **Login Success/Failure Pattern**
   - Count failed attempts
   - Identify any successful logins after failures
   - Review timestamp patterns

5. **Frequency Analysis**
   - Determine attempt speed (burst vs. spread out)
   - Identify if attempts are triggering lockout policies
   - Compare to baseline behavior

6. **Account Lockout Check**
   - Verify if accounts have been locked out
   - Identify pattern of lockouts
   - Check if lockouts are intentional (attacker) or accidental

7. **Post-Failure Activity**
   - Monitor for successful logins after failure patterns
   - Check if MFA was triggered
   - Investigate what happens after success

---

## Critical Logs for Investigation

### Windows Event Logs

| Event ID | Description |
|----------|-------------|
| 4625 | Failed Login Attempt |
| 4624 | Successful Login |
| 4776 | NTLM Authentication |
| 4740 | Account Lockout |

### Linux Logs
/var/log/auth.log → SSH login attempts and authentication events
/var/log/secure → Authentication logs (RHEL/CentOS)
/var/log/syslog → System-wide authentication events

text

### Firewall Logs

- Repeated connection attempts to sensitive ports
- Blocked connection spikes
- Unusual outbound connection patterns
- Traffic to suspicious IP addresses

---

## Understanding Hashing

Hashing is a one-way mathematical transformation that converts data of any size into a fixed-length string. It preserves data integrity.

**Basic Process:**
password → Hash Function (bcrypt) → Hash Password (fixed length)

text

**Key Properties:**

| Property | Description |
|----------|-------------|
| One-Way | Cannot be easily reversed to original data |
| Deterministic | Same input always produces same output |
| Fixed Length | Output length is always the same regardless of input size |
| Avalanche Effect | Small input change → Completely different output |

**Common Hashing Algorithms:**

| Algorithm | Status | Use Case |
|-----------|--------|----------|
| MD5 | Insecure | Legacy systems, checksums |
| SHA1 | Insecure | Legacy systems, git commits |
| SHA256 | Secure | General purpose, certificates |
| SHA512 | Secure | General purpose, military grade |
| bcrypt | Very Strong | Password storage |
| Argon2 | Very Strong | Modern standard, password storage |

---

## Salting: The Essential Defense

Hashing alone is insufficient because identical passwords produce identical hashes, making them vulnerable to rainbow table attacks.

**The Problem Without Salting:**
user1: password123 → 5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8
user2: password123 → 5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8 (SAME HASH!)

text

**How Salting Works:**
A salt is a random string added to the password before hashing.
password → password + salt → Hash Function → Salted Hash

Example:
password123 + 3x424k2 → Hash Function → 7f83b1657ff1fc53b92dc18148a1d65d

text

**With Salting:**
user1: password123 + abc123 → hash1
user2: password123 + xyz789 → hash2 (different hash!)

text

**How Salt Storage Works:**
1. Database stores: `username`, `salt`, `hash`
2. When user logs in:
   - System retrieves stored salt
   - Appends salt to entered password
   - Hashes the combination
   - Compares with stored hash
   - If match = login successful

**Important SOC Questions During Database Breaches:**
- Was hashing used?
- Was salting implemented?
- Which hashing algorithm was used?
- Was bcrypt/Argon2 used, or MD5/SHA1?

**Risk Example:**
Weak Hashing → Database Breach → Hashes Cracked in Minutes → Users Reuse Passwords → Credential Stuffing Attacks → Account Takeovers

text

**SOC Detection After Weak Hashing:**
- Login attempts from multiple IPs
- Account takeover incidents
- Impossible travel alerts
- High success rates from unusual locations

**Root Cause:** Poor hashing and salting practices.

---

## Pepper: Advanced Protection

Pepper is a secret value stored outside the database (e.g., server configuration, environment variables).

**Hash Creation Process:**
Original: password + salt
With Pepper: password + salt + pepper → Hash

text

**Advantage:**
If database is breached, attackers don't have the pepper value, adding an extra layer of protection.

**Comparison:**

| Method | Where Stored | Protection Level |
|--------|--------------|------------------|
| Hashing Only | In database | Weak |
| Salting | In database (per user) | Good |
| Pepper | Outside database (server config) | Excellent |

**Security Flow:**
Salting → Hashing → Pepper → Secure Storage

text

---

## Encryption Explained

Encryption converts readable data into unreadable data using cryptographic keys, ensuring confidentiality.

**Basic Encryption Flow:**
Plaintext → Encryption Algorithm + Key → Ciphertext
Ciphertext → Decryption Algorithm + Key → Plaintext

text

**Common Use Cases:**
- HTTPS website traffic
- VPN communication
- Disk encryption
- Secure messaging
- File encryption
- Database encryption
- Email encryption

---

## Symmetric Encryption

Uses a single key for both encryption and decryption.

**Process:**
Plaintext + Secret Key → Ciphertext
Ciphertext + Secret Key → Plaintext

text

**Common Uses:**
- Disk encryption
- VPN tunneling
- File encryption
- Database encryption

**Popular Algorithms:**

| Algorithm | Status | Use Case |
|-----------|--------|----------|
| AES | Modern Standard | General encryption |
| 3DES | Legacy | Legacy systems |
| DES | Insecure | Historical use |
| ChaCha20 | Modern Secure | Mobile, web applications |

**Key Challenge:** Secure key sharing between parties.

---

## Asymmetric Encryption

Also known as public-key cryptography, uses two keys:

- **Public Key** – Shared with everyone
- **Private Key** – Kept secret by the owner

**Process:**
Plaintext + Public Key → Ciphertext
Ciphertext + Private Key → Plaintext

text

**Common Uses:**
- HTTPS/SSL/TLS
- Email encryption (PGP)
- Digital signatures
- Secure key exchange

**Popular Algorithms:**

| Algorithm | Status | Use Case |
|-----------|--------|----------|
| RSA | Standard | SSL/TLS, digital signatures |
| ECC | Modern Standard | Mobile devices, IoT |
| Diffie-Hellman | Standard | Key exchange protocols |

---

## How HTTPS Works

When you visit a website, this process occurs:

**Step-by-Step:**
1. **Browser → Server:** Requests secure connection
2. **Server:** Sends public key and certificate to browser
3. **Browser:** Verifies certificate validity
4. **Browser:** Generates session key
5. **Browser:** Encrypts session key with server's public key
6. **Browser → Server:** Sends encrypted session key
7. **Server:** Decrypts session key using private key
8. **Secure Communication:** All traffic encrypted with session key

**Summary:** This is how HTTPS establishes secure communication without exposing sensitive data.

---

## Why These Concepts Matter for SOC Analysts

Understanding cryptography and attack techniques enables SOC analysts to:

**Investigate Data Breaches More Effectively:**
- Determine if credentials are stored securely
- Understand impact of breaches
- Identify root causes

**Analyze Password Dumps:**
- Recognize hashed vs. encrypted passwords
- Identify weak hashing practices
- Assess breach severity

**Understand Credential Theft:**
- Recognize attack patterns
- Identify how credentials were compromised
- Understand attacker behavior

**Investigate Encrypted Traffic:**
- Differentiate legitimate from malicious encryption
- Understand TLS/SSL handshake patterns
- Identify traffic anomalies

**Perform Malware Analysis:**
- Understand encryption used in malware
- Identify cryptographic techniques in malicious code
- Determine communication patterns

---

## Best Practices Summary

### For Password Security:
- Always use strong hashing algorithms (bcrypt, Argon2)
- Implement salting (unique per user)
- Consider pepper for additional security
- Enforce strong password policies
- Implement MFA

### For SOC Monitoring:
- Monitor multiple failed login attempts
- Track impossible travel alerts
- Watch for credential stuffing patterns
- Monitor MFA fatigue attempts
- Review account lockout patterns

### For Incident Response:
- Always ask about hashing and salting during investigations
- Assess whether credentials could be cracked
- Identify patterns in login attempts
- Understand the attack chain
- Implement logging best practices

---

## Conclusion

Understanding password attacks, hashing, salting, and encryption is fundamental for modern cybersecurity professionals. SOC analysts equipped with this knowledge can better detect attacks, investigate breaches, and protect organizational assets.

**Remember:** Security is not just about having the right tools—it's about understanding how attacks work, how defenses operate, and how to piece together evidence during investigations.