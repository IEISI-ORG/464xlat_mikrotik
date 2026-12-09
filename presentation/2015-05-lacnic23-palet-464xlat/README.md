# 464XLAT (LACNIC 23, Lima, May 2015)

Jordi Palet Martínez, Consulintel. 13 slides, in Spanish. The PDF metadata title is "464XLAT_v3.pptx", created 20 May 2015.

## Source

- Original URL: not found. A search of lacnic.net on 9 Dec 2026 didn't find the LACNIC 23 copy. A later version of the same deck, given at LACNIC 24 in Bogotá, is at https://www.lacnic.net/innovaportal/file/2638/1/464xlat_v4.pdf (not compared).

## Slide notes (translated)

1. Title. LACNIC 23, Lima, Peru.
2. Why 464XLAT. IPv4 exhaustion stops operators giving IPv4 to end users, so some will want IPv6-only networks, for operating cost, fewer IPv4 resources and performance.
3. IPv6-only example: Facebook's data centres. IPv6 was 90% of internal traffic at the end of 2014, with 100% planned for June 2015.
4. Performance. Facebook's public data (17 Mar 2015) on US dual-stack mobile: IPv6 was 30% to 40% faster than IPv4 to finish a newsfeed request on iOS and Android.
5. NAT64/DNS64 recap. Fine when the client needs no IPv4, but IPv4 literals, IPv4 socket APIs and peer-to-peer apps with IPv4 referrals (Skype) break.
6. What 464XLAT is. RFC 6877, combining RFC 6145 (stateless) and RFC 6146 (stateful). N x 64,000 flows per IPv4 address; network growth no longer depends on IPv4; works with literals and socket APIs; commercial and open source implementations.
7. How it works (diagram). Private IPv4 on the LAN, CLAT translates statelessly 4 to 6, IPv6-only ISP, PLAT translates statefully 6 to 4 to public IPv4.
8. Uses (diagram). IPv6-only clients need only the PLAT (DNS64/NAT64); IPv4-only clients behind a CLAT reach IPv4 through the PLAT.
9. Simplicity (diagram by Dan Drown). An app without DNS64 on a handset, clat daemon NAT 4 to 6, IPv6-only cell network, plat server NAT 6 to 4, IPv4 service.
10. Availability. Products from A10, Cisco, F5, Juniper and NEC, plus Linux and OpenBSD; CLAT on Android, Nokia and Windows Phone. Deployments: T-Mobile US (over 57 million users), Orange, Telstra, SK Telecom.
11. Cost. No CapEx, no CGN, no IPv4 to buy. PCRF logic can turn IPv6 on per roaming partner; no billing impact if IPv6 addresses are truncated in CDRs.
12. Addressing example. 192.168.2.3 on the LAN becomes 2001:db8:abcd::192.168.2.3 at the CLAT, the destination 200.3.14.147 becomes 2001:db8:1234::200.3.14.147 (a /96 NAT64 prefix), and the PLAT sends it from its IPv4 pool.
13. Thanks.

## Why it matters for this repo

- It shows the 464XLAT pitch to Latin American operators in 2015, the same region as the two ISPs that filed SUP-229689 and SUP-229785 in Dec 2026.
- The 2015 claims (T-Mobile US over 57 million users, vendor list) are from 2015. Use them only as history, not as current figures.
- Slide 5 is the reason a CLAT is needed on the router at all: NAT64/DNS64 alone leaves IPv4 literals and IPv4-only apps broken.
