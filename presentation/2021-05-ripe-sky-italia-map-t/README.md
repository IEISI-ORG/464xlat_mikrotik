# Sky Italia: IPv6-only with MAP-T (RIPE NCC Open House, May 2021)

Richard Patterson, Sky Italia (AS210278). 19 slides.

## Source

- PDF: https://www.ripe.net/media/documents/Richard_Patterson_-_Sky_Italia_and_MAP-T_-_RIPE_Open_House_2021.pdf
- Talk recording (RIPE NCC Open House on IPv6-only networks, MAP-T talk from 00:37 to 1:09): https://www.ripe.net/participate/meetings/open-house/ripe-ncc-open-house-ipv6-only-networks
- Found through post 95 in forum thread 263487 (juanfrancisco2023, 8 Dec 2026): https://forum.mikrotik.com/t/feature-request-464xlat/263487/95
- SHA-256 of the RIPE PDF: `00c369ca3f5249dd8224afc4417b38c5271f9ea9767ecd7166b565227bc2683a`, 2,200,299 bytes, checked 9 Dec 2026.

## Slide notes

1. Title. Sky Italia, AS210278.
2. Why MAP-T. IPv4 as a service over an IPv6-only access layer; IPv4 sharing or 1:1; less overhead than encapsulation; layer 4 header visible for hashing; no DNS synthesis (no DNS64); stateless. Against: no vendor had a large reference customer, CPE support was lacking, and IP pool management gets harder.
3. Border Relay vendors. Cisco ASR9K, A10 Thunder, Nokia vSR/ESA and Huawei CX600-X8. Huawei was chosen as the BNG, and the MAP BR came with it for the cost of a licence.
4. Topology (diagram). MAP CE on GPON, EVPN E-LAN metro, BNG and MAP BR on one box, IPv4/MPLS core with 6PE. NAPT44 then NAT46 on the CE, NAT64 at the BR. Native IPv6 end to end.
5. IPv4 allocations. Greenfield network: a new LIR /22 plus a /13 bought on the open market. Dual stack at launch to lower risk, using IPv4 borrowed from Sky UK, so the /13 stayed clean for MAP domains.
6. IPv4 plan for 101.56.0.0/13 (diagram). One /15 at 16:1 sharing (about 2.1M subscribers), one /15 at 1:1 (130K), the rest reserved or for infrastructure and CDN.
7. IPv6 allocations. An LIR gets up to a /29 without question, enough for about 500K subscribers at /48 per subscriber (RIPE-690). More needs justification, and IPv6 transition constraints don't count as one. Sky nearly fell back to /56.
8. IPv6 plan for 2a0e:400::/25 (diagram). /48 per subscriber, about 8M in total.
9. Pool management. With MAP, IPv4 use is tied to DHCPv6 pools: a delegated prefix plus the Basic Mapping Rule gives an IPv4 address and port set. Over-provisioning DHCPv6 now wastes IPv4.
10. Sharing. About 95% of subscribers on 16:1 and about 5% on an "opt-out" 1:1 profile, for port forwarding, DMZ, GRE and ESP. Opt-out triggers are detected through WebPA, including UPnP port-mapping requests.
11. Regulation. Stateless means no per-flow logging. AGCOM caps IPv4 sharing at 16:1 for fixed and 32:1 for mobile. RADIUS accounting is enriched with MAP rules; RFC 8658 support was still to come.
12. CPE (Sky Hub 4, RDK-B on Broadcom). The trials used CERNET's ivi, which broke port forwarding and non-port protocols. Sky moved to Andrew Yourtchenko's nat46 kernel module (https://github.com/ayourtch/nat46), the one OpenWrt uses.
13. Port-restricted SNAT in Netfilter. Broadcom patched connlimit for destination-aware port reuse. The regulator's 16:1 cap gives (65536-1024)/16 = 4,032 ports per subscriber.
14. MTU. Translation adds 20 bytes, encapsulation 40 or more, plus 8 for the IPv6 Fragment Header, which is used to carry IPv4 DF=0 even when the packet isn't fragmented.
15. IPv6 first. Recursive DNS, voice and CPE management (WebPA, NTP, firmware) run over IPv6-only. Plume pods use GRE over IPv6 with ULA endpoints.
16. CDN and analytics. EDNS Client Subnet is all IPv6 because the CPE proxies DNS over IPv6. IPv4 and IPv6 topologies can differ.
17. Dual stack. Time lost on dual-stack bugs, such as a wholesale provider's DHCPv4 bug (Cisco CSCvt83520). Customers with third-party CPE that lacks MAP-T are the hard cases; 0.085% were on IPv4-only third-party CPE.
18. Status in May 2021. Staff trial with more than 500 subscribers. A DHCPv6 S46 PortParams bug affected OpenWrt but not Sky Hubs. Rollout targeted for July 2021, with MAP-T on by default for new subscribers by August.
19. APNIC Labs chart for AS210278, about 90% IPv6-capable from mid-2020 to April 2021. The slide title says "AS201278", a typo: RIPEstat gives AS201278 to Radio Televizija Vojvodine, and the chart itself is labelled AS210278.

## What happened next

- **24 Nov 2021, IETF v6ops** (Richard Patterson): "MAP-T is now default-on for all new customers of Sky Italia, and we've migrated about 95% of existing ones." The rest had third-party CPEs, and "their only real other option is OpenWRT currently". Italy's "Modem Libero" rule stops operators locking customers to their CPE. https://mailarchive.ietf.org/arch/msg/v6ops/Nne4IMOPOTQ_3Wsn6TySoa9aE40/
- **ITNOG 8, deck dated May 2024** (Simone Carturan, Sky Italia): "Sky WiFi & MAP-T". Says all subscribers are IPv6-only. /48 per subscriber, MAP rules in DHCPv6 option 95 (RFC 7598), 1:16 sharing. APNIC figures in the deck: AS210278 89.24% IPv6-capable, 978,451 estimated users. Traffic was still 65% IPv4, 35% IPv6. https://www.itnog.it/itnog8/files/6-Sky%20Wifi%20%26%20MAP-T%20-%20ITNOG.pdf
- **APNIC Labs, checked 9 Dec 2026**: AS210278 IPv6-capable 90.80%, 91.38% and 89.68% on 5, 6 and 7 Dec 2026. https://stats.labs.apnic.net/ipv6/AS210278

## Why it matters for this repo

- It is a large, live IPv6-only access network with about 90% IPv6-capable users for over five years. That supports the repo's position that dual stack is a waypoint and 90%+ IPv6 is reachable now.
- It is MAP-T, not 464XLAT. MAP-T needs no DNS64 and no stateful PLAT, but it needs MAP rules in DHCPv6 and a CE that does MAP-T. Don't cite it as a 464XLAT deployment.
- Its blocker was the same one this repo describes: third-party CPE. In 2021 the only alternative to the operator's own CPE was OpenWrt. RouterOS has no MAP-T either (no MAP-T line in any RouterOS v7 changelog up to 7.26rc1, per `docs/requirements.md`). RFC 8585 (Informational) lists MAP-T among the five mechanisms that an IPv6 Transition CE Router intended for the retail market must support.
- Post 95 gives no context. Post 80 promised "a successful case study from Europe, where 464XLAT has been deployed for over 25,000 users". Sky Italia is MAP-T, not 464XLAT, and far larger than 25,000 users, so it is probably not that case. Two other decks in this store fit the number better: `../2021-05-ripe-palet-464xlat-25m-subscribers/` (25.000.000 in Spanish notation) and `../2023-11-ripe87-palet-464xlat-mid-size-operator/` (about 25,000 concurrent mobile users, APNIC region). None is confirmed.
