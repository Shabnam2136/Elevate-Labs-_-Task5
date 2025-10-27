# Elevate-Labs-_-Task5
Network traffic capture and protocol analysis using Wireshark. The .pcapng file contains live network data including DNS, TCP, UDP, TLS, HTTP, HTTP/2, HTTP/3 (QUIC), ARP, and WebSocket traffic. Packets were analyzed to observe communication flow, protocol behavior, and encrypted sessions.

# Network Packet Capture and Protocol Analysis

This repository contains the network capture file **Task5_LiveNetworkCapturing.pcapng**. The capture was analyzed to identify network protocols and study packet behavior.

## Packet Analysis Summary

- **ARP** traffic was observed, responsible for resolving local IP to MAC addresses.
- **DNS** packets were used for domain name resolution over the network.
- **TCP** traffic indicated connection-based communication with retransmissions where required.
- **UDP** packets were present, commonly used alongside DNS and streaming protocols.
- **TLS/HTTPS** encryption was observed, protecting data in transit.
- **HTTP/2** and **HTTP/3 (QUIC)** protocols were seen, showing optimized web communication.
- **WebSocket** packets appeared, suggesting interactive web application activity.
- **IPv4 and IPv6** traffic coexisted in the capture.
- **mDNS** was seen for service discovery on local network.
- **ICMPv6** packets indicated IPv6 device communication testing.
- **JSON data** appeared inside some application payloads.
- **Malformed frames (_ws.malformed)** were detected, likely due to packet loss or capture timing.

