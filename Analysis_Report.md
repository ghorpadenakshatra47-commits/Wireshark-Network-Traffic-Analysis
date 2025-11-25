# Wireshark Traffic Analysis Report

## Title: Investigation of DNS Resolution Issues on Internal Network

## Date: November 25, 2025

## Analyst: [Your Name]

## Overview
This report details the findings from a Wireshark network traffic analysis conducted to investigate intermittent DNS resolution failures experienced by users on the internal network segment (VLAN 10, IP range 192.168.10.0/24). The analysis focused on identifying the root cause of these failures and any related network anomalies.

## Objectives
1.  Verify the occurrence of DNS resolution failures.
2.  Identify patterns or specific conditions under which failures occur.
3.  Determine the source of the DNS issues (client-side, server-side, or network path).
4.  Suggest potential remediation steps.

## Methodology
-   **Tool Used:** Wireshark v4.0.0
-   **Capture Point:** Port mirror on the core switch, capturing traffic from a sample client (192.168.10.15) and the internal DNS server (192.168.10.10).
-   **Duration:** 30 minutes during peak usage hours.
-   **Triggered Activity:** Client attempted to access various internal and external web resources during the capture period.
-   **Capture Filter:** `host 192.168.10.15 or host 192.168.10.10`
-   **Display Filters Used during Analysis:** `dns`, `dns.flags.response == 0`, `dns.flags.rcode != 0`

## Findings

### 1. Intermittent DNS Query Timeouts
-   **Observation:** Several DNS query packets from the client (192.168.10.15) did not receive a corresponding DNS response from the server (192.168.10.10) within a reasonable timeframe (typically 1-2 seconds).
-   **Evidence:** Filter `dns.flags.response == 0` showed packets with retransmissions from the client and eventual timeouts. (Screenshot: `http_traffic_analysis.png` - *representing DNS queries/responses in a sequence*)
-   **Impact:** Users experienced delays and "page not found" errors when browsing.

### 2. DNS Server Load
-   **Observation:** The DNS server (192.168.10.10) showed periods of high query volume, with some responses being delayed. This was observed by analyzing the time delta between DNS queries and their respective responses.
-   **Evidence:** I/O Graph for DNS traffic showed spikes coinciding with client timeouts. "Conversations" statistics revealed a high number of queries directed at the DNS server.

### 3. No Packet Loss Between Client and Server (Initial Analysis)
-   **Observation:** A direct analysis of TCP/IP conversations between the client and DNS server did not reveal significant packet loss on the network path itself. Retransmissions were primarily at the DNS application layer.

### 4. NXDOMAIN Responses for External Lookups (Secondary DNS)
-   **Observation:** When the primary DNS server was slow, some clients were observed querying a secondary DNS server (configured on client side, potentially external). These external DNS queries sometimes returned NXDOMAIN (Non-Existent Domain) for legitimate internal resources. This indicates a misconfiguration where internal resources were not resolvable by external DNS, leading to failed lookups when clients fall back.

## Conclusion
The intermittent DNS resolution failures appear to be primarily caused by an overloaded internal DNS server (192.168.10.10) leading to query timeouts. A secondary factor is client fallback to external DNS servers that cannot resolve internal corporate resources, resulting in "NXDOMAIN" errors for legitimate requests.

## Recommendations

1.  **Monitor DNS Server Performance:** Implement continuous monitoring for the internal DNS server (192.168.10.10) to track CPU, memory, and query processing times.
2.  **Optimize DNS Server Configuration:** Review and optimize the DNS server's caching, recursion settings, and forwarders. Consider increasing its resources if hardware is a bottleneck.
3.  **Implement Secondary Internal DNS Server:** Deploy a redundant internal DNS server for failover and load balancing to distribute query load and provide resilience.
4.  **Enforce Internal DNS Usage:** Configure DHCP to exclusively provide internal DNS server addresses to clients, preventing fallback to external DNS for internal resource lookups.
5.  **Review DNS Records:** Ensure all critical internal resources have correct and up-to-date DNS records on internal DNS servers.

## Appendix
-   Sample PCAP description: [./Sample_PCAP_Description.txt](./Sample_PCAP_Description.txt)
-   Screenshots:
    -   [Wireshark Main Window](./Screenshots/wireshark_main_window.png)
    -   [HTTP Traffic Analysis (representing DNS)](./Screenshots/http_traffic_analysis.png)
    -   [TCP Stream Follow](./Screenshots/tcp_stream_follow.png)
