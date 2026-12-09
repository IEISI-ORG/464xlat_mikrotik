# 464XLAT Deployment in a Mid-size Operator (RIPE 87, Rome, Nov 2023)

Jordi Palet, The IPv6 Company. 14 slides, text only.

## Source

- PDF: https://ripe87.ripe.net/presentations/104-464XLAT-deployment-medium-size.pdf
- SHA-256 of the RIPE 87 PDF: `cd81c7432f7652121ed7ed0f7f72f71493299a546eae0c33ad92132dd433ec6a`, 481,074 bytes, checked 9 Dec 2026.

## Who the operator is

Unnamed. The deck shows it is in the APNIC region: its /32 is from APNIC, staff first trained at the APNIC meeting in New Caledonia, and it reaches outer islands over fibre or satellite. It runs both fixed and mobile networks.

## Slide notes

1. Title.
2. Fixed: 5,000 ADSL, 100 GPON, 150 business customers on PPPoE (Diameter for pre-paid, RADIUS for post-paid). No provisioning system (no TR-069 ACS), so every CPE is set up by hand.
3. Mobile: built for 70,000 subscribers, 40,000 contracts, about 25,000 concurrent; 80% Android, 20% iOS; 3G/4G/5G modems for broadband; VoLTE. No over-the-air update capability.
4. Starting point: CGN for subscribers; MPLS core with 6PE and OSPFv2/v3, already fit for IPv6; one dual-stack upstream; outer islands over L2TP and GRE.
5. Addressing: a /48 per customer, a /64 GUA per point-to-point link; multihomed government and data centre customers moved to APNIC IPv6 PI.
6. Training on site for all departments plus a "Why IPv6?" workshop for customers and executives. An equipment review found what needed firmware, what needed only enabling, what needed replacing, and some bugs.
7. Choice of mechanism: **the ADSL and GPON CPEs support dual stack but not 464XLAT**, so fixed stays dual stack until a provisioning system can update the CPEs to 464XLAT (RFC 6877). The mobile CGN devices already did NAT64, so mobile moves to 464XLAT easily.
8. to 9. Mobile setup: one APN for IPv4-only, IPv6-only and dual stack; phase by phone; check billing; PCRF enables IPv6 per roaming partner (RFC 7445); RFC 6459, RFC 7050, RFC 7278.
10. Open source IPAM; top 20 apps tracked through NetFlow/sFlow and DPI to size the NAT64; 6VPE; IPv6 PTRs and DNS64 in the existing BIND; NAT64 with the well-known prefix on the existing CGN boxes.
11. Security: don't filter ICMPv6, check PMTUD, IPv6 BGP filters, RPKI with AS0. No DNSSEC yet because the ccTLD wasn't ready.
12. Major issues: **CPE support is "the most difficult part"**, and the operator is looking to RFC 8585. Without provisioning, each CPE must be configured on site. Decision: install an ACS while replacing or updating CPEs. Some Androids need the user to choose the PDP type; Apple needs to be approached early.
13. Timing: training some years before, 2 weeks on site, 2 months remote, 6 months of the customer's own work. About the same time as a job for a 30-million-subscriber customer. Most of it is in RFC 8683.
14. Thanks.

## Why it matters for this repo

- The repo's case in miniature: a small fixed-line operator in the Asia-Pacific can run 464XLAT on mobile but is stuck on dual stack for broadband because its CPEs have no CLAT. That is the MikroTik hAP situation described in SUP-229689 and SUP-229785.
- It shows 464XLAT is not only for large carriers: 5,000 fixed and 25,000 concurrent mobile users.
- Its NAT64 ran on existing CGN boxes with the well-known prefix, so the PLAT side was easy; only the CE side blocked fixed-line 464XLAT.
- "About 25,000 concurrent" is close to the "over 25,000 users" in thread post 80, but post 80 says Europe and this operator is in the APNIC region. Treat any link as unconfirmed.
- Slide 13 says "30 million subscribers"; the 2021 deck says 25 million (`../2021-05-ripe-palet-464xlat-25m-subscribers/`). Probably the same customer counted at different dates, but the decks don't say.
