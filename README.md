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
