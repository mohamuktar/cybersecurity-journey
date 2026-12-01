# LAB 10: Use Wireshark to Inspect TCP Streams

**Objective:** Examine a TCP conversation and use Wireshark to analyze the data being transmitted between two hosts.

### What I Did
- Opened the provided packet capture (PCAP) file in Wireshark.
- Examined the TCP conversation and identified the 113 packets exchanged between the two hosts.
- Used the Conversations window to identify the client, server, packet count, and conversation duration.
- Inspected the TCP handshake and identified the SYN and ACK flags.
- Identified Telnet traffic using port 23 and examined the source and destination IP addresses.
- Inspected TCP payload data and converted bytes into binary to identify the ASCII encoding.
- Examined the username and password transmitted through the unencrypted Telnet session.
- Used **Follow TCP Stream** to reassemble and view the complete conversation.

### What I Learned
I learned how Wireshark can be used to inspect TCP connections, analyze packet headers, and view the actual data being transmitted. I also learned why unencrypted protocols like Telnet are insecure and how SSH protects communication by encrypting transmitted data.