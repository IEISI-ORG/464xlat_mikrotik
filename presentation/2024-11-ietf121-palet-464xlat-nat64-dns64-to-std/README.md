# 464XLAT, NAT64 & DNS64 to STD (IETF 121, Dublin, Nov 2024)

Jordi Palet, The IPv6 Company. 7 slides, v6ops working group.

## Source

- PDF: https://datatracker.ietf.org/meeting/121/materials/slides-121-v6ops-464xlat-to-std-00
- SHA-256 of the datatracker PDF: `1c522cc339cdc427f0e9817d1d328d321628c38e3832e83fd908830334219d40`, 68,933 bytes, checked 9 Dec 2026.

## Slide notes

1. Title.
2. Goal. 464XLAT, NAT64 and DNS64 are the most successful transition mechanisms by number of users, yet 464XLAT isn't a standards-track document while the other IPv6-only mechanisms are. Time to move them to Internet Standard (STD).
3. to 4. RFC 6410's criteria for Internet Standard: two independent interoperating implementations with wide deployment, no interop-breaking errata, no unused features that add complexity, and a licensing test if patents apply.
5. Candidates: RFC 6146 (NAT64) and RFC 6147 (DNS64), both Proposed Standard; RFC 6877 (464XLAT), Informational.
6. Also: RFC 6052 (IPv4-embedded IPv6 addressing) and RFC 7915 (SIIT).
7. Plan: a -00 of each document by Dec 2024 or Jan 2025.

## What happened next (datatracker, checked 9 Dec 2026)

- NAT64: draft-palet-v6ops-rfc6146-bis was adopted as draft-ietf-v6ops-rfc6146-bis, rev 16 (14 Oct 2026), intended status Internet Standard. https://datatracker.ietf.org/doc/draft-ietf-v6ops-rfc6146-bis/
- SIIT: draft-palet-v6ops-rfc7915-bis rev 01 (Feb 2026) and draft-palet-v6ops-siit-std rev 00 (Jan 2026), both individual drafts.
- RFC 6052: draft-palet-v6ops-translators-addressing-std rev 01 (Apr 2026), individual.
- EAM (RFC 7757): draft-palet-v6ops-eam-std rev 01 (Apr 2026), individual.
- 464XLAT (RFC 6877) and DNS64 (RFC 6147): no reclassification or bis draft found by name ("6877", "464xlat", "dns64").
- The CLAT requirements for CE routers moved forward separately in draft-ietf-v6ops-claton, which this repo already cites (approved by the IESG, in the RFC Editor queue as Proposed Standard).

## Why it matters for this repo

- Slide 2 supports the repo's point that 464XLAT is the most deployed IPv4-as-a-service mechanism.
- It also explains a weak spot sceptics may raise: RFC 6877 itself is Informational. The answer is that NAT64 (RFC 6146) is Proposed Standard and heading to Internet Standard, SIIT (RFC 7915) is standards track, and the CE router CLAT requirements are in draft-ietf-v6ops-claton.
