# Networking Basics — TCP/IP, DNS, HTTP Notes

---

## 1. The TCP/IP Model

TCP/IP is the foundational communication framework of the internet. It breaks network communication into **4 layers**, each with a specific role.

```
+---------------------------+
|  4. Application Layer     |  HTTP, DNS, FTP, SMTP
+---------------------------+
|  3. Transport Layer       |  TCP, UDP
+---------------------------+
|  2. Internet Layer        |  IP, ICMP
+---------------------------+
|  1. Network Access Layer  |  Ethernet, Wi-Fi
+---------------------------+
```

### Layer Breakdown

| Layer | Role | Example Protocols |
|-------|------|-------------------|
| Application | User-facing services and apps | HTTP, HTTPS, DNS, FTP |
| Transport | Breaks data into segments, ensures delivery | TCP, UDP |
| Internet | Handles addressing and routing between networks | IP, ICMP |
| Network Access | Physical transmission of data | Ethernet, Wi-Fi |

---

## 2. TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Guaranteed delivery | No guarantee |
| Speed | Slower (overhead) | Faster |
| Use Cases | Web browsing, email, file transfer | Video streaming, DNS, gaming |
| Error Checking | Yes | Minimal |

### The TCP 3-Way Handshake
Before data is sent over TCP, a connection is established:

```
Client                        Server
  |                              |
  |------- SYN ----------------> |   "I want to connect"
  |                              |
  |<------ SYN-ACK ------------- |   "OK, I acknowledge"
  |                              |
  |------- ACK ----------------> |   "Great, let's go"
  |                              |
  |====== Data Transfer ======== |
```

### Security Implication
A **SYN Flood Attack** abuses the handshake by sending thousands of SYN packets without completing the connection, exhausting server resources (an attack on **Availability**).

---

## 3. IP Addressing

### IPv4
- 32-bit address written as 4 octets: `192.168.1.1`
- ~4.3 billion unique addresses
- Running out — being replaced by IPv6

### IPv6
- 128-bit address: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
- Virtually unlimited addresses

### Private vs Public IP Ranges
| Range | Type |
|-------|------|
| 192.168.0.0 – 192.168.255.255 | Private (home/office networks) |
| 10.0.0.0 – 10.255.255.255 | Private |
| 172.16.0.0 – 172.31.255.255 | Private |
| Everything else | Public (internet-facing) |

---

## 4. DNS — Domain Name System

**What it does:** Translates human-readable domain names into IP addresses.

```
User types: www.google.com
     |
     v
DNS Resolver checks cache
     |
     v
Queries Root DNS Server → .com TLD Server → Google's DNS Server
     |
     v
Returns: 142.250.80.46
     |
     v
Browser connects to 142.250.80.46
```

### DNS Record Types
| Record | Purpose | Example |
|--------|---------|---------|
| A | Maps domain to IPv4 address | google.com → 142.250.80.46 |
| AAAA | Maps domain to IPv6 address | google.com → 2607:f8b0::... |
| MX | Mail server for the domain | gmail.com → mail server |
| CNAME | Alias for another domain | www → example.com |
| TXT | Text records (used for verification) | SPF, DKIM records |

### Security Implications
| Attack | Description |
|--------|-------------|
| DNS Spoofing / Cache Poisoning | Injecting false DNS records to redirect users to malicious sites |
| DNS Hijacking | Attacker changes DNS settings to control where traffic goes |
| DNS Amplification (DDoS) | Using DNS servers to amplify attack traffic against a target |

---

## 5. HTTP vs HTTPS

### HTTP (HyperText Transfer Protocol)
- Used to transfer web pages between client and server
- **Port 80**
- Data sent in **plaintext** — anyone intercepting traffic can read it

### HTTPS (HTTP Secure)
- HTTP + **TLS/SSL encryption**
- **Port 443**
- Data is encrypted in transit — protects against eavesdropping

### HTTP Request/Response Cycle
```
Client (Browser)                    Server
       |                               |
       |--- GET /index.html HTTP/1.1 ->|   Request
       |                               |
       |<-- HTTP/1.1 200 OK -----------|   Response
       |<-- (HTML content) ------------|
```

### Common HTTP Status Codes
| Code | Meaning |
|------|---------|
| 200 | OK — request succeeded |
| 301 | Moved Permanently — redirect |
| 403 | Forbidden — no permission |
| 404 | Not Found |
| 500 | Internal Server Error |

### Security Implications
| Attack | Description |
|--------|-------------|
| Man-in-the-Middle (MitM) | Intercepting HTTP traffic on unsecured networks |
| SSL Stripping | Downgrading HTTPS to HTTP to intercept traffic |
| HTTP Header Injection | Injecting malicious headers into HTTP requests |

---

## Key Takeaways

- TCP/IP is the backbone of all internet communication — understanding it is essential for any cybersecurity role
- DNS is a critical service and a frequent attack target — always validate DNS configurations
- **Always use HTTPS** — HTTP sends data in plaintext and is vulnerable to interception
- Every protocol has security implications; a network security professional must know how each can be exploited and defended
