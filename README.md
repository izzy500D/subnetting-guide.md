# subnetting-guide.md

IPv4 & IPv6 Subnetting & Address Planning Guide

A practical reference guide covering IPv4 CIDR subnetting, host range calculations, and IPv6 address compression & prefix allocation.

1. Quick IPv4 CIDR Reference Table


CIDR	Subnet Mask	Block Size (Last Active Octet)	Total IPs	Usable Hosts
/24
	255.255.255.0	1 (in 4th octet)	256	254
/25
	255.255.255.128	128	128	126
/26
	255.255.255.192	64	64	62
/27
	255.255.255.224	32	32	30
/28
	255.255.255.240	16	16	14
/29
	255.255.255.248	8	8	6
/30
	255.255.255.252	4	4	2 (Point-to-Point)


2. Worked IPv4 Troubleshooting Example

Scenario: Host A (192.168.1.10/25) cannot ping Host B (192.168.1.130/25) on the same switch without a router. Why?
1. Identify the Subnet Mask: /25 = 255.255.255.128 (Block size = 256 - 128 = 128).
2. Calculate Subnets:
	• Subnet 1: 192.168.1.0 – 192.168.1.127 (Usable: .1 to .126)
	• Subnet 2: 192.168.1.128 – 192.168.1.255 (Usable: .129 to .254)
3. Root Cause: Host A and Host B belong to different network addresses (192.168.1.0 vs. 192.168.1.128). Host A treats Host B as a remote network and forwards traffic to its Default Gateway rather than resolving via local Layer 2 ARP.
4. Resolution: Configure a Layer 3 router/default gateway to route between both subnets, or align both hosts into the same subnet if they belong on the same broadcast domain.

3. IPv6 Address Compression & Subnetting Rules


Zero Compression Rules

1. Omit leading zeros in each 16-bit hextet (0db8 -> db8, 0000 -> 0).
2. Double colon (::) replaces one contiguous block of all-zero hextets (can only be used once per address to avoid ambiguity).
Example:
• Full Address: 2001:0db8:0000:0000:0000:ff00:0042:8329
• Compressed: 2001:db8::ff00:42:8329

Standard IPv6 Subnet Allocation (/48 to /64)

• Global Routing Prefix: First 48 bits (/48) assigned to an organization.
• Subnet ID: Next 16 bits (bits 49–64), giving 65,536 standard /64 subnets (2^16).
• Interface ID: Last 64 bits (/64), standard size for all LAN segments.