# CIA Triad & Security Fundamentals — Notes

## What is the CIA Triad?

The CIA Triad is the foundational model for information security. Every security decision, policy, and tool is designed to protect one or more of these three principles:

```
        +------------------+
        | CONFIDENTIALITY  |
        +------------------+
               /    \
              /      \
+-------------+      +-------------+
| INTEGRITY   |------| AVAILABILITY|
+-------------+      +-------------+
```

---

## 1. Confidentiality

**Definition:** Ensuring that information is only accessible to those who are authorized to see it.

**Goal:** Prevent unauthorized disclosure of data.

### Key Concepts
- **Authentication** — Verifying who a user is (e.g. passwords, MFA)
- **Authorization** — Controlling what a user can access
- **Encryption** — Scrambling data so only authorized parties can read it
- **Access Control Lists (ACLs)** — Rules that define who can access what

### Real-World Example
A hospital stores patient records. Only doctors and nurses assigned to a patient should be able to view their medical history. Encrypting the database and requiring login credentials protects **confidentiality**.

### Common Threats to Confidentiality
| Threat | Description |
|--------|-------------|
| Phishing | Tricking users into giving up credentials |
| Eavesdropping | Intercepting unencrypted network traffic |
| Insider Threat | Authorized users misusing their access |
| Data Breach | Unauthorized access to a database |

---

## 2. Integrity

**Definition:** Ensuring that information is accurate, complete, and has not been tampered with.

**Goal:** Prevent unauthorized modification of data.

### Key Concepts
- **Hashing** — Generating a unique fingerprint of a file (e.g. MD5, SHA-256). If the file changes, the hash changes.
- **Digital Signatures** — Verifying that a message came from who it claims to be from
- **Version Control** — Tracking changes to files over time (e.g. Git)
- **Checksums** — A value used to verify data has not been corrupted

### Real-World Example
A software company releases a new application. They publish the SHA-256 hash of the installer on their website. Users can verify the downloaded file matches the hash — if it doesn't, the file may have been tampered with.

### Common Threats to Integrity
| Threat | Description |
|--------|-------------|
| Man-in-the-Middle (MitM) | Attacker intercepts and modifies data in transit |
| Malware | Software that corrupts or alters files |
| SQL Injection | Attacker manipulates a database by injecting malicious queries |
| Insider Tampering | Authorized user modifies records maliciously |

---

## 3. Availability

**Definition:** Ensuring that systems and data are accessible to authorized users when needed.

**Goal:** Prevent disruption of service.

### Key Concepts
- **Redundancy** — Having backup systems in case the primary fails
- **Failover** — Automatic switching to a backup system
- **Backups** — Regular copies of data stored separately
- **Uptime / SLA** — Service Level Agreements defining minimum availability (e.g. 99.9%)

### Real-World Example
An online banking website must be available 24/7. If an attacker floods the server with traffic (a DDoS attack), customers cannot access their accounts — this is an attack on **availability**.

### Common Threats to Availability
| Threat | Description |
|--------|-------------|
| DDoS Attack | Overwhelming a server with traffic to take it offline |
| Ransomware | Encrypting files and demanding payment to restore access |
| Hardware Failure | Physical disk or server failure causing downtime |
| Natural Disasters | Floods, fires, or power outages affecting data centers |

---

## Applying the CIA Triad — Scenario Analysis

### Scenario 1: A company's employee database is leaked online
- **Confidentiality** ❌ — Unauthorized parties now have access to private data
- **Integrity** ✅ — Data was not modified, just exposed
- **Availability** ✅ — The database is still accessible internally

### Scenario 2: A ransomware attack encrypts all company files
- **Confidentiality** ✅ — Data is encrypted, unauthorized parties can't read it
- **Integrity** ❌ — Files have been altered/encrypted without authorization
- **Availability** ❌ — Users can no longer access their files

### Scenario 3: An attacker intercepts and changes a wire transfer amount
- **Confidentiality** ❌ — Attacker intercepted private communication
- **Integrity** ❌ — The data was modified in transit
- **Availability** ✅ — The system itself remained online

---

## Key Takeaway

No single principle is more important than the others — a strong security posture requires balancing all three. Security professionals must evaluate every risk in terms of how it impacts **Confidentiality**, **Integrity**, and **Availability**.
