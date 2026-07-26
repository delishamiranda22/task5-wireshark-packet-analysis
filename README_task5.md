# Task 5 - Network Traffic Capture and Analysis Using Wireshark

## Objective
Capture live network packets on a Windows 11 PC using Wireshark, identify multiple protocols in the captured traffic, and analyze packet-level details — as part of the Elevate Labs Cyber Security Internship Program.

## Tools Used
- Wireshark v4.6.7 (free, open-source packet analyzer)
- Command Prompt (ping command to generate ICMP traffic)
- Browser (to generate HTTP/DNS/TLS traffic)
- NeverSSL (http://neverssl.com) — to generate unencrypted HTTP traffic

## System Information
- **OS:** Windows 11 Home Single Language
- **Interface:** Wi-Fi
- **Capture Date:** 26 July 2026

---

## Step 1: Started Capture on Wi-Fi Interface

Opened Wireshark, selected the **Wi-Fi** interface (the active interface with live traffic), and started capturing.

*(See screenshot: `step1_wireshark_interface.png`)*

---

## Step 2: Generated Network Traffic

While Wireshark was capturing, the following traffic was generated:

**ICMP traffic — via CMD ping:**
```
ping google.com
```
Result: 4 packets sent, 4 received, 0% packet loss. Response from 142.251.220.78 (Google), avg 16ms.

**HTTP traffic — visited:**
```
http://neverssl.com
```
NeverSSL is a site that intentionally never uses HTTPS/SSL, making HTTP packets fully visible and unencrypted in Wireshark.

**DNS/TLS/TCP traffic** was generated automatically by background browser activity and system processes.

*(See screenshots: `step2_ping_google.png`, `step2_neverssl_browser.png`)*

---

## Step 3: Stopped Capture

Stopped capture after approximately 2 minutes.
- **Total packets captured: 36,946**

*(See screenshot: `step3_capture_stopped.png`)*

---

## Step 4: Protocol Analysis

Applied display filters in Wireshark to isolate and analyze each protocol.

### Protocol 1: DNS (Domain Name System)
**Filter:** `dns`
**Packets displayed:** 446 (1.2% of total)

| Field | Detail |
|-------|--------|
| Protocol | DNS |
| Transport | UDP (port 53) |
| Function | Resolves domain names to IP addresses |
| Observed queries | onedriveclucprodbn20044.blob.core.windows.net, substrate.office.com, edge-consumer-static.azureedge.net, mobile.events.data.microsoft.com, v20.events.data.microsoft.com |
| Packet types | Standard query (request) and Standard query response |

**Key observation:** DNS traffic runs over UDP port 53. The PC was actively resolving Microsoft/Azure/Office 365 domains in the background — normal for a Windows machine.

*(See screenshot: `step4_filter_dns.png`)*

---

### Protocol 2: TCP (Transmission Control Protocol)
**Filter:** `tcp`

| Field | Detail |
|-------|--------|
| Protocol | TCP |
| Function | Reliable, connection-oriented data transfer |
| Observed ports | 443 (HTTPS), 19853, 25366 |
| Packet types | ACK, TCP Keep-Alive, TCP PDU reassembled, Dup ACK |
| Flags observed | ACK, SYN, FIN |

**Key observation:** TCP is the backbone of most internet traffic. The majority of packets were TCP ACKs on port 443 (encrypted web traffic), showing active connections to external servers.

*(See screenshot: `step4_filter_tcp.png`)*

---

### Protocol 3: ICMP (Internet Control Message Protocol)
**Filter:** `icmp`
**Packets displayed:** 8 (4 requests + 4 replies)

| Field | Detail |
|-------|--------|
| Protocol | ICMP |
| Function | Network diagnostics — ping/echo requests |
| Source | 192.168.0.102 (local PC) |
| Destination | 142.251.220.78 (google.com) |
| Packet types | Echo (ping) request and Echo (ping) reply |
| TTL | 118 |
| Packet size | 74 bytes each |

**Key observation:** Each ping generates one ICMP Echo Request and one ICMP Echo Reply. The TTL of 118 indicates the packet passed through approximately 10 routers (128 - 118 = 10 hops) to reach Google.

*(See screenshot: `step4_filter_icmp.png`)*

---

### Protocol 4: HTTP (Hypertext Transfer Protocol)
**Filter:** `http`

| Field | Detail |
|-------|--------|
| Protocol | HTTP/1.1 |
| Function | Unencrypted web traffic |
| Observed methods | GET, POST, HEAD, SUBSCRIBE |
| Response codes | 200 OK |
| Endpoints | /upnp/control/WANCommonIFC1, /filestreamingservice/files/, /gateicfgSCPD.xml |
| Packet types | Request and Response pairs |

**Key observation:** HTTP traffic is fully visible and unencrypted — this is why HTTPS is essential for sensitive data. The NeverSSL site generated plain HTTP traffic. UPnP (Universal Plug and Play) router control traffic was also visible over HTTP.

*(See screenshot: `step4_filter_http.png`)*

---

### Protocol 5: TLS (Transport Layer Security)
**Filter:** `tls`

| Field | Detail |
|-------|--------|
| Protocol | TLSv1.2 and TLSv1.3 |
| Function | Encrypted communication layer (HTTPS uses TLS) |
| Observed | Client Hello, Server Hello, Change Cipher Spec, Application Data |
| Destinations | 40.79.163.154, 150.171.28.11, 160.79.104.10 |
| SNI observed | mobile.events.data.microsoft.com |

**Key observation:** TLS handshake packets (Client Hello, Server Hello, Change Cipher Spec) are visible but the Application Data is encrypted and cannot be read by Wireshark — this confirms HTTPS/TLS is working correctly to protect data in transit.

*(See screenshot: `step4_filter_tls.png`)*

---

## Step 5: Exported Capture File

The full packet capture was exported as a `.pcap` file for documentation:
- **File:** `capture.pcap`
- **Location:** C:\Users\delis\OneDrive\Documents
- **Total packets:** 36,946

*(See screenshot: `step5_pcap_saved.png`)*

---

## Summary of Protocols Identified

| # | Protocol | Filter Used | Packets | Purpose | Encrypted |
|---|---------|-------------|---------|---------|-----------|
| 1 | DNS | `dns` | 446 | Domain name resolution | No (plain UDP) |
| 2 | TCP | `tcp` | Majority | Reliable data transport | Depends on payload |
| 3 | ICMP | `icmp` | 8 | Ping/network diagnostics | No |
| 4 | HTTP | `http` | Multiple | Unencrypted web traffic | No |
| 5 | TLS v1.2/1.3 | `tls` | Multiple | Encrypted web/app traffic | Yes |

Additional protocols observed in raw capture (not filtered): QUIC, SSDP, MDNS, IGMPv3

---

## Key Concepts Covered

- **Wireshark:** A free, open-source network protocol analyzer that captures and inspects packets in real time on a network interface
- **Packet:** The smallest unit of data transmitted over a network; contains a header (source/destination IP, protocol, port) and payload (actual data)
- **Display Filters:** Wireshark filters (e.g., `dns`, `tcp`, `icmp`) that show only packets matching a specific protocol or condition without removing other packets from the capture
- **TCP vs UDP:** TCP is connection-oriented and guarantees delivery (used for web, email); UDP is connectionless and faster but no delivery guarantee (used for DNS, streaming, gaming)
- **DNS query packet:** A UDP packet sent from the client to a DNS server (usually port 53) asking it to resolve a domain name (e.g., google.com) to an IP address (e.g., 142.251.220.78)
- **Can Wireshark decrypt TLS?** By default, no — TLS Application Data is encrypted end-to-end. Wireshark can only decrypt TLS if you provide the private key or session keys (possible in controlled lab environments)
- **Packet capture for troubleshooting:** Wireshark is used by network engineers to diagnose slow connections, identify malicious traffic, verify firewall rules, and debug application-level communication issues
