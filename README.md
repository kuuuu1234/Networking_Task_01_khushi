Networking Task 01: Understanding Your Network Environment
Date: June 7,2026
Intern: Khushi Gaikwad

---

📌 Task Objectives

•⁠  ⁠Understand the basic components of a network and identify local configuration
•⁠  ⁠Define core networking terminology and components
•⁠  ⁠Map the device connection architecture visually
•⁠  ⁠Execute basic network diagnostic commands and analyze connectivity outputs
•⁠  ⁠Create an organized documentation folder and deploy it to GitHub

---

🛠️ Tools and Commands Used

•⁠  ⁠"ifconfig" – Network interface configuration tool
•⁠  ⁠"ping" – ICMP network connectivity tester
•⁠  ⁠"traceroute" – Packet route path diagnostic utility
•⁠  ⁠"Canva" / "Draw.io" – Network diagram architecture designer

---

 Part A: Network Setup & Configuration

The network configuration details extracted from my local system are as follows:

Property| Configuration Value
Hostname (Device Name)| MacBook Pro
IPv4 Address| 192.168.1.11
MAC Address| 00:1A:2B:3C:4D:5E
Default Gateway| 192.168.1.1
DNS Server| 8.8.8.8

---

 Part B: Basic Networking Concepts

•⁠  ⁠IP Address: A unique numerical label assigned to each device in a network for identification and communication.
•⁠  ⁠MAC Address: A permanent hardware address assigned to a network interface card (NIC).
•⁠  ⁠Default Gateway: A router that connects a local network to external networks (Internet).
•⁠  ⁠DNS (Domain Name System): Translates domain names (e.g., google.com) into IP addresses.
•⁠  ⁠Private IP: Used within a local network; not accessible from the internet.
•⁠  ⁠Public IP: Assigned by ISP; globally unique and accessible on the internet.

---

 Part C: Basic Network Diagram

   [ Local Device: MacBook Pro ] (IP: 192.168.1.11)
                 │
                 ▼  (Wi-Fi Connection)
   [ Default Gateway Router ] (IP: 192.168.1.1)
                 │
                 ▼  (ISP WAN Gateway)
              [ INTERNET ]

---

 Part D: Network Connectivity Test

 1. Ping Test ("ping google.com")

•⁠  ⁠Packets Sent: 18
•⁠  ⁠Packets Received: 18
•⁠  ⁠Packet Loss: 0%

---

 2. Traceroute Test ("traceroute google.com")

•⁠  ⁠Maximum Hops Allowed: 64
•⁠  ⁠Destination IP: 172.217.24.174
•⁠  ⁠Total Hops Observed: 7

---

📝 Questions & Answers

1. Was the ping successful?

 Yes, the ping was successful with 0% packet loss, which indicates stable network connectivity.

---

2. How many hops were shown?

 A total of 7 hops were observed, meaning the data passed through 7 routing points before reaching the destination.

---

3. What is the purpose of traceroute?

 Traceroute helps track the path that data packets take from the source device to the destination, showing each intermediate router along the way.

---
