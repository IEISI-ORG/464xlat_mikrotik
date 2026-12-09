# Presentations

Conference talks on live IPv6-only networks and IPv4 as a service (464XLAT, NAT64, MAP-T), kept for reference. Each talk has its own folder with a README: the link to the published deck, its SHA-256, slide notes, later updates and how the talk bears on this repo.

The decks are other people's material, so the repo keeps only these summaries. Follow each link for the original.

Folders are named `YYYY-MM-venue-speaker-topic`. The table runs oldest first.

| Folder | Talk | Mechanism | Operator or subject |
|--------|------|-----------|---------------------|
| [2015-05-lacnic23-palet-464xlat](2015-05-lacnic23-palet-464xlat/README.md) | Jordi Palet, LACNIC 23, Lima (Spanish; original URL not found, later version [here](https://www.lacnic.net/innovaportal/file/2638/1/464xlat_v4.pdf)) | 464XLAT | Introduction for Latin American operators |
| [2017-11-ietf100-palet-464xlat-deployment-guidelines](2017-11-ietf100-palet-464xlat-deployment-guidelines/README.md) | Jordi Palet, IETF 100 v6ops, Singapore ([PDF](https://datatracker.ietf.org/meeting/100/materials/slides-100-v6ops-sessa-464xlat-deployment-guidelines-in-operator-networks-00)) | 464XLAT | Draft that led to RFC 8683 |
| [2020-02-apricot2020-palet-rfc8683](2020-02-apricot2020-palet-rfc8683/README.md) | Jordi Palet, APRICOT 2020 / APNIC 49, Melbourne ([PDF](https://2020.apricot.net/assets/files/APAE432/464XLAT:NAT64-deployment-guidelines-in-operator-and-enterprise-networks.pdf)) | 464XLAT, NAT64 | RFC 8683 scenarios |
| [2021-05-ripe-palet-464xlat-25m-subscribers](2021-05-ripe-palet-464xlat-25m-subscribers/README.md) | Jordi Palet, RIPE NCC Open House ([PDF](https://www.ripe.net/media/documents/Jordi_Palet_-_464XLAT-for-millions-v3.pdf)) | 464XLAT | Unnamed operator, 25 million subscribers |
| [2021-05-ripe-sky-italia-map-t](2021-05-ripe-sky-italia-map-t/README.md) | Richard Patterson, RIPE NCC Open House ([PDF](https://www.ripe.net/media/documents/Richard_Patterson_-_Sky_Italia_and_MAP-T_-_RIPE_Open_House_2021.pdf)) | MAP-T | Sky Italia, AS210278 |
| [2023-11-ripe87-palet-464xlat-mid-size-operator](2023-11-ripe87-palet-464xlat-mid-size-operator/README.md) | Jordi Palet, RIPE 87, Rome ([PDF](https://ripe87.ripe.net/presentations/104-464XLAT-deployment-medium-size.pdf)) | 464XLAT | Unnamed APNIC-region operator, fixed and mobile |
| [2024-11-ietf121-palet-464xlat-nat64-dns64-to-std](2024-11-ietf121-palet-464xlat-nat64-dns64-to-std/README.md) | Jordi Palet, IETF 121 v6ops, Dublin ([PDF](https://datatracker.ietf.org/meeting/121/materials/slides-121-v6ops-464xlat-to-std-00)) | 464XLAT, NAT64, DNS64 | Moving the RFCs to Internet Standard |
| [2026-07-ietf126-palet-464xlat-map-t-optimization](2026-07-ietf126-palet-464xlat-map-t-optimization/README.md) | Jordi Palet and Alejandro D'Egidio, IETF 126 v6ops, Vienna ([PDF](https://datatracker.ietf.org/meeting/126/materials/slides-126-v6ops-jordi-palet-464xlatmap-t-optimization-00)) | 464XLAT, MAP-T | Keeping IPv4-only device traffic to CDNs on IPv6 |

## Notes across the set

- Six of the eight decks are by Jordi Palet, lead author of RFC 8585 and RFC 8683, who replied to Terry's APNIC Talk post on 7 Dec 2026.
- Two decks come from operators that are named (Sky Italia) or partly identified (the APNIC-region operator in the RIPE 87 deck). In both, third-party or legacy CPE without a CLAT or MAP-T CE is the main blocker.
- Each README gives the SHA-256 of the published PDF, checked 9 Dec 2026. No published copy of the LACNIC 23 version was found; the table links the later LACNIC 24 version.
