# 464XLAT/NAT64 Deployment Guidelines in Operator and Enterprise Networks, RFC 8683 (APRICOT 2020 / APNIC 49, Melbourne, Feb 2020)

Jordi Palet, The IPv6 Company. 19 slides.

## Source

- PDF: https://2020.apricot.net/assets/files/APAE432/464XLAT:NAT64-deployment-guidelines-in-operator-and-enterprise-networks.pdf
- RFC 8683 (Informational, Nov 2019): https://www.rfc-editor.org/rfc/rfc8683.html. The 2017 draft it grew from is in `../2017-11-ietf100-palet-464xlat-deployment-guidelines/`.
- SHA-256 of the APRICOT PDF: `60e67465f4973cd55a9fe03f990daaa10eaaab59b04219b332d617e79ca1c281`, 1,638,550 bytes, checked 9 Dec 2026.

## Slide notes

1. Title.
2. Questions RFC 8683 answers: how an ISP (broadband or cellular) or enterprise should deploy 464XLAT/NAT64, and whether NAT64 with DNS64 alone is valid.
3. Datatracker screenshot of RFC 8683 (was draft-ietf-v6ops-nat64-deployment).
4. What decides the scenario: DNSSEC-validating hosts, IPv4 literals or non-IPv6 APIs, IPv4-only hosts or apps.
5. to 7. Diagrams: NAT64 + DNS64; 464XLAT with DNS64; 464XLAT without DNS64.
8. Six comparison criteria: DNSSEC, literals/APIs, IPv4-only, foreign DNS, DNS load, connection delay.
9. Comparison table of the 12 scenarios in RFC 8683.
10. Summary. If the network must carry IPv4 literals, non-IPv6 APIs or IPv4-only hosts, only scenarios with a CLAT (or built-in address synthesis) work, and they keep working when the user changes DNS. 464XLAT without DNS64 relies on Happy Eyeballs v2 (RFC 8305).
11. to 15. Issues: DNSSEC approaches (as at IETF 100, plus "not using DNS64"); reverse DNS "just works"; foreign DNS, DNS over TLS/HTTPS/QUIC and split DNS break DNS64; well-known versus network-specific prefix; EAM; incoming connections.
13. Traffic split: with DNS64, about 1% of traffic is double-translated through the CLAT (literals and non-compliant APIs) and about 24% is single-translated by NAT64. Without DNS64, about 25% is double-translated. No source or operator is given for these figures.
16. Enterprise diagrams (RFC 8683 figures 14 to 16): IPv6-only enterprise with NAT64 + DNS64; dual-stack enterprise with CLAT and dual-stack Internet; dual-stack enterprise with CLAT over IPv6-only access.
17. RFC 8585 as the RFI/RFP text for CE routers: "Tell your CE providers that you need 464XLAT, or you will find an alternative one!"
18. Summary. "NAT64 (with DNS64) is not a solution"; 464XLAT works in all cases, because the CLAT covers missing or broken DNS64.

## Why it matters for this repo

- Slides 10 and 18 are the RFC 8683 case for a CLAT on the CE, and slide 17 is the RFC 8585 procurement message the repo's ticket template uses.
- Slide 14 (DNS64 breaks with DNS over TLS, HTTPS or QUIC and with manual DNS) supports keeping DNS64 optional and putting the CLAT on the router.
- The 1% / 24% / 25% split on slide 13 has no source in the deck, and RFC 8683's text has no such figures (searched 9 Dec 2026). Don't quote it as an RFC figure. The 2021 RIPE Open House deck gives a similar split (`../2021-05-ripe-palet-464xlat-25m-subscribers/`), also without a named operator.
- Given in Melbourne at APNIC 49, the region of Terry's APNIC Talk post.
