# 464XLAT/MAP-T Optimization (IETF 126, Vienna, Jul 2026)

Jordi Palet (The IPv6 Company) and Alejandro D'Egidio (Telecentro, Argentina). 12 slides, v6ops working group, presenting draft-ietf-v6ops-464xlat-optimization-06.

## Source

- PDF: https://datatracker.ietf.org/meeting/126/materials/slides-126-v6ops-jordi-palet-464xlatmap-t-optimization-00
- Draft: https://datatracker.ietf.org/doc/draft-ietf-v6ops-464xlat-optimization/ (rev 06, 6 Jul 2026; datatracker title "464XLAT/MAT-T Optimization", a typo for MAP-T)
- SHA-256 of the datatracker PDF: `b60e06a3da027c70d056f152d02d428fd97a32509973d47567c517a1633a3af5`, 992,718 bytes, checked 9 Dec 2026.

## Draft status (datatracker, checked 9 Dec 2026)

- WG Last Call in Jul 2020; returned to WG Document in Jan 2021.
- Set to "Dead WG Document" by v6ops chair Nick Buraglio on 21 Oct 2025.
- The authors kept revising it after that (rev 05, 28 May 2026; rev 06, 6 Jul 2026) and presented it at IETF 126. It is still shown as a dead WG document. Don't cite it as live v6ops work without checking again.
- It leans on draft-ietf-v6ops-nat64-wkp-1918, which is in IESG Evaluation (rev 12, 7 Dec 2026): https://datatracker.ietf.org/doc/draft-ietf-v6ops-nat64-wkp-1918/

## Slide notes

1. Title.
2. Problem. In IPv6-only networks using NAT46 (464XLAT or MAP-T), traffic from IPv4-only devices to dual-stack CDNs, caches and services leaves as IPv4, so it is translated twice and loads the NAT64 for no reason. "In many cases this may become a show-stopper." With IPv4 CGN, CDNs avoid the same problem by accepting 100.64.0.0/10.
3. to 6. Diagrams: a typical 464XLAT deployment; an IPv6-capable device reaching the CDN over IPv6; an IPv4-only device (smart TV, set-top box, VoIP) going CLAT, NAT64, then IPv4 to a dual-stack CDN; the optimised path that stays IPv6.
7. Approach 1, DNS and routing. The CLAT synthesises AAAA from A (64:ff9b::192.0.2.1). The CDN puts that address on an interface and the operator routes a more specific prefix to it. draft-ietf-v6ops-nat64-wkp-1918 lets CDNs do this the way they handle CGN today.
8. Diagram of the optimised IPv4-only flow.
9. Approach 2, the CLAT as DNS proxy builds EAM entries (RFC 7757) by itself: it spots IPv4-only devices (MAC with only an IPv4 address), spots IPv6-enabled services, and maps them.
10. Approach 3, the operator pushes the EAM table or the CE pulls it. Works even when users change DNS on set-top boxes and TVs, but adds complexity and needs a CDN API or the operator's own caches.
11. Conclusion. Approach 1 wasn't recommended before, but if draft-ietf-v6ops-nat64-wkp-1918 is accepted, it becomes the simplest and matches what CDNs do for CGN.
12. Next steps. Asks CDN operators to confirm; proposes splitting into an Informational document with all three approaches and a short BCP for approach 1.

## Why it matters for this repo

- It is the one deck in this store that covers 464XLAT and MAP-T together. The optimisation sits on the CE (CLAT or MAP-T CE), so a RouterOS CLAT would be where an operator turns it on.
- The co-author is from Telecentro, an Argentine operator, which gives a second Latin American operator voice next to the two ticket filers in thread 263487.
- It answers a likely objection ("double translation to CDNs costs too much") with a design that keeps IPv4-only device traffic on IPv6 to the CDN.
- Its WG status is "dead", so cite the problem statement and slide 2, not the draft, as an IETF direction.
