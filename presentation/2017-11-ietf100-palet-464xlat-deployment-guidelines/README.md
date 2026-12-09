# 464XLAT Deployment Guidelines in Operator Networks (IETF 100, Singapore, Nov 2017)

Jordi Palet, The IPv6 Company. 10 slides, v6ops working group, presenting draft-palet-v6ops-464xlat-deployment-00.

## Source

- PDF: https://datatracker.ietf.org/meeting/100/materials/slides-100-v6ops-sessa-464xlat-deployment-guidelines-in-operator-networks-00
- Draft: https://datatracker.ietf.org/doc/draft-palet-v6ops-464xlat-deployment/ (rev 00 only). The datatracker records draft-ietf-v6ops-nat64-deployment as replacing it, and that became RFC 8683 (Informational, Nov 2019): https://www.rfc-editor.org/rfc/rfc8683.html
- SHA-256 of the datatracker PDF: `79aa86a6039740a713fe797b23edd406681a03f9369f07175c485c386fa677d4`, 111,867 bytes, checked 9 Dec 2026.

## Slide notes

1. Title.
2. History. Came from an IETF discussion about running only NAT64 on the IETF meeting network. DNS64 breaks DNSSEC; 464XLAT can run without DNS64, NAT64 alone can't.
3. Deployment in 2017. Deployed only in cellular networks, where it had more users than all other transition protocols together. Some early non-cellular deployments.
4. Multiservice network (diagram). One PLAT (DNS64/NAT64) serving cellular, residential and corporate networks, each with CLATs.
5. Goal 1. RFC 6877 is Informational; a BCP would give 464XLAT a more formal status and put guidance from at least 10 documents in one place.
6. Goal 2. Counter the view that 464XLAT is only for cellular. Present it as "IPv4 as a service": used while customers need it, nothing extra in the operator network, nothing to remove later.
7. DNSSEC workarounds: a DNS64-aware validator, a stub validator, a CLAT with a DNS proxy and validator, client ACLs, mapping out IPv4 addresses.
8. 464XLAT without DNS64 works only if clients have dual-stack access; it doesn't work for IPv6-only clients.
9. Other sections: DNS64 reverse mapping; a dedicated /64 for the CLAT's stateless NAT46.
10. Next steps: asks whether v6ops will adopt it.

## Why it matters for this repo

- Slide 6's "IPv4 as a service" framing and the multiservice diagram on slide 4 match the repo's case for a CLAT on fixed-line CPE, not just on handsets.
- The DNSSEC points on slides 2 and 7 back the repo's note that DNS64 is optional and that DNSSEC validation must happen upstream of it (`docs/requirements.md`, RFC 6147 s5.5).
- Slide 9's dedicated /64 for the CLAT is the same point as RFC 6877 s6.3, which the requirements table follows.
