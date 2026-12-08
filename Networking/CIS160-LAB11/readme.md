# LAB 11: Skills Assessment - Troubleshooting & Routing

## Overview
This lab involved exploring a multi-router topology (R1, R2, R3) and troubleshooting connectivity issues between IPv4/IPv6 clients (PC1, PC2) and remote servers (Intranet, Extranet). The exercise focused on identifying Layer 3 misconfigurations and verifying end-to-end connectivity.

## Addressing Summary
Key subnets identified during the lab:
*   **PC1 LAN:** `10.10.1.96/27` (Gateway: `10.10.1.97`)
*   **PC2 LAN:** `10.10.1.128/27` (Gateway: `10.10.1.129`)
*   **Intranet LAN (S3):** `10.10.1.16/28` (Gateway: `10.10.1.17`)
*   **R1-R2 Serial Link:** `10.10.1.4/30`
*   **R2-R3 Serial Link:** `10.10.1.8/30`

## Troubleshooting Findings

### 1. Default Gateway MAC Address
The MAC address of PC1's default gateway (R1) was identified as:
`0009.7cda.a741`

### 2. R2 Interface Addressing
R2 was verified to have both IPv4 and IPv6 addressing correctly configured on its interfaces to route traffic between R1 and R3.

### 3. Connectivity Failure Diagnosis
Initial pings from PC1 to the Intranet failed with a "Destination host unreachable" error. After verifying PC1 and R2, the issue was isolated to **R3**.
*   **The Problem:** R3's GigabitEthernet0/1 interface (facing the Intranet switch S3) was misconfigured with the IP address `10.10.1.71`.
*   **The Reason:** The Intranet network is `10.10.1.16/28`. The valid host range is `10.10.1.17` to `10.10.1.30`. The address `10.10.1.71` belongs to a different subnet, meaning R3 could not route packets to the server.

### 4. Resolution
The issue was fixed by correcting the IP address on R3's LAN interface and ensuring proper routing.

**Commands applied on R3:**
```text
R3> enable
R3# configure terminal
R3(config)# interface GigabitEthernet0/1
R3(config-if)# ip address 10.10.1.17 255.255.255.240
R3(config-if)# no shutdown


Once the interface IP was corrected and the routing tables updated, the ping from PC1 to the Intranet was successful.

### 5. Secret Message
Upon successful connection to the Intranet web server (`http://10.10.1.30`), the following secret message was retrieved:
**`92184746`**