# Deploying 464XLAT in 12 Steps for 25.000.000 Subscribers (RIPE NCC Open House: IPv6-Only Networks, May 2021)

Jordi Palet, The IPv6 Company. 22 slides. Same Open House session as Richard Patterson's Sky Italia MAP-T talk (`../2021-05-ripe-sky-italia-map-t/`).

## Source

- PDF: https://www.ripe.net/media/documents/Jordi_Palet_-_464XLAT-for-millions-v3.pdf
- Session page with recording: https://www.ripe.net/participate/meetings/open-house/ripe-ncc-open-house-ipv6-only-networks
- SHA-256 of the RIPE PDF: `551d4f354140c09d100ad0a266d864b72e4abcbcc711b90ce888e51e66c87a1a`, 1,001,170 bytes, checked 9 Dec 2026.

## Slide notes

1. Title. "25.000.000" uses the Spanish thousands separator: 25 million.
2. "Dual-Stack is NOT the Future". IPv6-only with IPv4 as a service; remove IPv4 from access and core, keep dual stack only on client VLANs (private IPv4 behind NAT plus IPv6 GUA). SIIT-DC (RFC 7755) for data centres.
3. "NAT64 is NOT a Valid Solution" (diagram). IPv4-only devices and apps, IPv4 literals, socket APIs and peer-to-peer with IPv4 referrals fail.
4. "464XLAT is the Solution" (diagram). The only valid option for cellular; the best for wired and wireless broadband, with a CLAT on the CPE.
5. Traffic flows. Typically more than 85% IPv6, 14% through NAT64, 1% through CLAT + NAT64.
6. RFC 8585 tells CE providers what you need; RFC 8683 covers the network. The talk is the 12 steps of a real deployment for an operator with 25 million subscribers across cellular, DSL and GPON, still in progress. The operator isn't named.
7. Step 1, training and network review. Staff need the same knowledge as the consultant; assign prefixes (/48), not addresses.
8. Step 2, addressing and routing. /48 per broadband subscriber (about 50,000 per /32), /64 per cellular subscriber.
9. Step 3, broadband access. BRAS/BNG, OLT, RADIUS, provisioning, billing and monitoring must all handle IPv6-only.
10. Step 4, CEs. Full RFC 8585 or 464XLAT only? NAT64 prefix discovery by RFC 7050, RFC 7225 (PCP), RFC 8781 (RA) or the well-known prefix 64:ff9b::/96. Existing CEs: reflash, replace, or sell an upgrade.
11. Step 5, packet core. HLR/HSS, one APN for IPv6, IPv4v6 and IPv4 PDP contexts.
12. Step 6, handsets. Android has IPv6-only and CLAT on by default; iOS needs the operator's Apple liaison; Windows 10 has CLAT.
13. Step 7, preview the impact with DPI: apps, traffic per app, CDN share, DNSSEC use.
14. Step 8, a testbed close to production.
15. Step 9, test the top 20 or so apps in every scenario.
16. Test matrix, 18 apps on open source and Cisco ASA NAT64. Every 464XLAT row (DSL, GPON, Android) passes. NAT64 + DNS64 without a CLAT fails VPN, RDP and PlayStation (IPv4-only).
17. Step 10, choose the NAT64. Typically only 20% of traffic passes through it, and falling. HA, ALGs, logging for law enforcement.
18. Step 11, NAT64 placement: central or distributed, balancing, well-known or network-specific prefix.
19. Step 12, rollout. Beta groups, then by region or BRAS; business customers may stay dual stack or use EAM.
20. Savings. No IPv4 to buy; new CEs reduce NAT64 load and can be sold on better Wi-Fi, IPTV, GPON and VoIP.
21. Multiservice network diagram (as at IETF 100).
22. Thanks.

## Why it matters for this repo

- Slide 16 is direct evidence for the repo's main point: on DSL and GPON, NAT64 + DNS64 alone broke VPN, RDP and PlayStation, and adding a CLAT on the CE fixed all of them.
- Slide 10 lists the same CE questions the requirements table asks (RFC 8585 support; prefix discovery by RFC 7050 or RFC 8781).
- Slide 2 matches the repo's position that dual stack is a waypoint.
- The operator is unnamed, so cite the deck for the method and the test matrix, not for a named deployment.
- Post 80 in thread 263487 (juanfrancisco2023, 7 Dec 2026) mentions "a successful case study from Europe, where 464XLAT has been deployed for over 25,000 users". This deck's "25.000.000" may be that case, misread or mistranslated. The deck doesn't say the operator is in Europe, so this is unconfirmed.
