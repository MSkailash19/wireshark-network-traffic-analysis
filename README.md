# wireshark-network-traffic-analysis
Practical network traffic analysis and DNS protocol inspection using Wireshark 

## DNS Analysis - Experimental Results

### Environment
- Operating System: Kali Linux
- Network Interface: wlan0
- Analysis Tool: Wireshark
- DNS Query Tool: nslookup

### Display Filter
`dns.flags.response == 1`

### Observations

1. Successfully captured DNS queries and responses.
2. Identified a DNS response with two A records.
3. Observed the following IPv4 addresses:
   - 172.66.147.243
   - 104.20.23.154
4. Identified an AAAA response containing an IPv6 address.
5. Observed a successful DNS response with no error.

### Key Learning Outcomes

- Understood DNS query and response communication.
- Learned the difference between A and AAAA records.
- Inspected DNS answer resource records.
- Understood how DNS provides IPv4 and IPv6 addresses.
## Evidence

### DNS Response Analysis

![Wireshark DNS Response](dns-response.png.jpeg)



---

# Experiment 02: TCP, UDP and TLS Traffic Analysis

## 1. Objective

To understand the differences between TCP and UDP communication and observe how HTTPS traffic uses TCP and TLS by analysing real network packets using Wireshark.

## 2. Tools and Environment

- Operating System: Kali Linux
- Network Interface: wlan
- Packet Analysis Tool: Wireshark
- DNS Testing Tool: nslookup
- HTTP Testing Tool: curl

## 3. Commands Used

### Generate DNS Traffic

```bash
nslookup example.com
```

### Generate HTTPS Traffic

```bash
curl --http1.1 -I https://example.com
```

## 4. Wireshark Display Filters

### UDP Traffic

```text
udp
```

### TCP Traffic

```text
tcp
```

### TCP Connection Initiation

```text
tcp.flags.syn == 1
```

### Isolate a TCP Conversation

```text
tcp.stream eq 0
```

## 5. Practical Observations

### A. UDP Analysis

- Captured UDP network packets.
- Observed DNS queries and responses.
- Identified DNS communication using destination port 53.
- Also observed NTP packets in the capture.

### B. TCP Three-Way Handshake

Identified the following TCP packets:

1. SYN - Client initiates a connection.
2. SYN-ACK - Server acknowledges and responds.
3. ACK - Client acknowledges the server.

This confirmed the TCP connection establishment sequence.

### C. TLS Handshake Analysis

After the TCP handshake, observed:

- TLS Client Hello.
- TLS Server Hello.
- Change Cipher Spec.
- TCP acknowledgement packets.
- TLS Application Data.

The Client Hello contained SNI indicating:

```text
example.com
```

### D. TLS Application Data Inspection

Observed the following details in Wireshark:

- TLS Version: TLS 1.2
- Version value: 0x0303
- Content Type: Application Data (23)
- Observed record length: 3856 bytes

The application data was protected by TLS encryption.

## 6. Key Learnings

- Understood the difference between connection-oriented TCP and connectionless UDP.
- Observed the TCP three-way handshake.
- Learned how TCP acknowledgements work.
- Understood the purpose of TLS in securing communication.
- Identified SNI in a TLS Client Hello.
- Observed TLS Application Data in encrypted HTTPS communication.

## 7. Conclusion

This experiment provided practical experience in analysing TCP and UDP traffic and understanding how TLS protects application communication over a TCP connection.


---

## Experiment 02 - Practical Evidence

### 1. TCP Three-Way Handshake
![TCP Handshake](tcp-handshake.jpeg)

### 2. TLS Application Data Inspection
![TLS Application Data](tlc-application-data.jpeg)

### 3. UDP Traffic Analysis
![UDP Traffic](udp-%20data.jpeg)

