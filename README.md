<p align="center"><img src=".github/assets/qq-icon.png" alt="Qtonic Quantum Corp" width="120"></p>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC--BY--4.0-blue.svg)](LICENSE) [Link-check runs](https://github.com/qtonicquantum/awesome-pqc/actions/workflows/lint.yml)

# Post-Quantum Cryptography Resources

[Qtonic Quantum Corp](https://qtonicquantum.com) and contributors curate this guide to **post-quantum cryptography (PQC) migration** for security teams, architects and technology buyers. Updated December 29, 2026.

[PQC](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography) uses algorithms designed to withstand attacks from both classical and quantum computers. For migration, separate two jobs. **Key establishment** lets two peers agree on a secret for encrypting a session. **Digital signatures** let verifiers check the origin and integrity of software, certificates and messages. One can change while the other stays classical.

**Where should we start?** Pick a data flow that must stay confidential for years or a device that must verify updates for its entire service life. Identify every system that makes a cryptographic decision along that path.

| Decision | Start here | Evidence to collect |
| --- | --- | --- |
| Which systems should migrate first? | [Inventory](#cbom--cryptographic-inventory) and [priorities](#quantum-threat-timeline) | Data lifetime, upgrade time, owner and unobserved dependencies |
| Does a service use hybrid TLS? | [Worked example](#check-one-tls-connection) | Negotiated group and authentication on each hop |
| Can we change the signing algorithm? | [Signature standards](#algorithm-standards) and [test vectors](#test-vectors--kats) | Acceptance and rejection results for each verifier |
| Should we accept a supplier's PQC claim? | [Supplier checklist](#how-do-i-evaluate-a-pqc-supplier) | A test your team can repeat on the release you will use |
| What changed after the upgrade? | [Reassessment](#how-do-i-retest-after-an-upgrade) | A comparison against the same baseline and a recovery record |

See [how QScout engineers work with customers](#how-do-qscout-findings-turn-into-results), inspect the [synthetic report examples](https://qtonicquantum.com/qscout/report-examples) or review [QShield connection protection](#what-does-qshield-protect).

## Contents

- [How do I evaluate a PQC supplier?](#how-do-i-evaluate-a-pqc-supplier)
- [What changed in 2026](#what-changed-in-2026)
- [Check one TLS connection](#check-one-tls-connection)
- [Standards & Specifications](#standards--specifications)
- [Government & Policy](#government--policy)
- [Libraries & Implementations](#libraries--implementations)
- [Tools & Scanners](#tools--scanners)
- [CBOM & Cryptographic Inventory](#cbom--cryptographic-inventory)
- [Research & Papers](#research--papers)
- [Test Vectors & KATs](#test-vectors--kats)
- [Migration Guides & Playbooks](#migration-guides--playbooks)
- [Quantum Threat Timeline](#quantum-threat-timeline)
- [Conferences & Communities](#conferences--communities)
- [Educational](#educational)
- [Vendor & Industry](#vendor--industry)
- [Qtonic Quantum Corp resources](#qtonic-quantum-corp-resources)
  - [How do QScout findings turn into results?](#how-do-qscout-findings-turn-into-results)
  - [QScout, QScout Pulse, QStrike and QSolve](#when-should-i-use-qscout-qscout-pulse-qstrike-or-qsolve)
  - [What does QShield protect?](#what-does-qshield-protect)
  - [What does Time to Swap™ measure?](#what-does-time-to-swap-measure)
- [Contributing](#contributing)
- [License](#license)

Links marked † need a manual check because automated access was restricted.

## How do I evaluate a PQC supplier?

Ask the supplier to show **one transaction on the release you intend to buy**. Have the team responsible for that service repeat the check. Use the same test at renewal.

| Claim | Ask for | Defer acceptance if |
| --- | --- | --- |
| “Our TLS 1.3 service negotiates hybrid ML-KEM.” | Product version, configuration, peer versions and a handshake showing the negotiated group. | The evidence shows only a library feature or an offered group. |
| “We inventoried your cryptography.” | Count of systems in scope, observed systems, exclusions and a finding linked to its source. | A missing asset counts as a clean result. |
| “We support post-quantum signing.” | A signed artifact and results on your oldest supported verifier for both valid and altered copies. | Only the signer was tested. |
| “We can replace an algorithm quickly.” | A dated drill with before-and-after inventory, elapsed time and an independent check for remaining uses. | The only evidence is an estimate. |

**Accept the claim for the tested scope** when your result matches the agreed criteria and the exceptions are documented. Otherwise, name an owner and set a retest date. For a broader procurement review, use the [ASD, CISA and NSA supplier questionnaire (joint PDF)](https://media.defense.gov/2026/Nov/04/2004022835/-1/-1/0/POST_QUANTUM_QUESTIONS_TO_ASK_YOUR_VENDORS.PDF).

**Example decision.** Your team reproduces the supplier's hybrid TLS result at the public gateway. Accept it for that hop. Keep the proxy-to-origin connection marked **unverified** until your team checks its handshake.

### How do I retest after an upgrade?

1. Repeat the baseline test with the upgraded component. Keep the path, other peer versions and policy fixed where possible. Record the new build and any other changes.
2. Compare negotiated groups, certificate signatures and verification results. Count newly discovered, retired and unobserved assets separately.
3. Exercise the documented recovery procedure in staging. Verify service health and the required cryptographic policy after recovery.
4. Close the change when the scoped checks pass. Keep exceptions visible with an owner, impact and next review date.

## What changed in 2026

| Date and source | Status | Why it matters |
| --- | --- | --- |
| Dec 28 · [DNSSEC transition plan, revision 01](https://datatracker.ietf.org/doc/draft-jabley-dnsop-pq-dnssec-transition/01/) | Individual Internet-Draft | The author proposes a staged transition without choosing an algorithm. Check resolver support and response sizes before planning a signing change. |
| Dec 18 · [ANSSI advisory, in French](https://cyber.gouv.fr/actualites/courbes-elliptiques-et-transition-post-quantique/) | National guidance | ANSSI recommends accelerating hybrid key exchange. It describes larger conventional key sizes as an interim measure where that change can happen sooner. |
| Dec 16 · [UK NCSC update](https://www.ncsc.gov.uk/blogs/supporting-the-uk-through-the-migration-to-post-quantum-cryptography) | Guidance and planned work | NCSC reaffirmed its January 1, 2031 target for high-priority migration and outlined upcoming supplier guidance. Record which suppliers control your upgrades now. |
| Dec 11 · [Cloudflare certificate update](https://blog.cloudflare.com/pq-your-domain) | Provider plan | Cloudflare described different actions for managed and customer-uploaded certificates. Check who controls the certificate on each side of your proxy. |
| Dec 3 · [NIST statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) | Agency assessment | NIST reaffirmed confidence in its PQC standards and urged faster migration for critical and high-risk systems. |
| Dec 2 · [NSA advisory for national security systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) | U.S. national security guidance | Identify firmware verifiers and hardware roots of trust before buying devices that may be difficult to update. |
| Nov 4 · [Joint vendor guidance](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4641375/nsa-joins-asds-acsc-and-cisa-to-provide-practical-questions-to-evaluate-third-p/) | Procurement guidance | Ask for dependencies, release-specific support and test evidence at renewal using the [supplier questionnaire (joint PDF)](https://media.defense.gov/2026/Nov/04/2004022835/-1/-1/0/POST_QUANTUM_QUESTIONS_TO_ASK_YOUR_VENDORS.PDF). |
| Oct 27 · [NIST release notice](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547) | Final transition report | Use [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) to map existing key-establishment and signature standards to their replacements. |
| Aug · [RFC 10024](https://datatracker.ietf.org/doc/rfc10024/) | Published IETF Proposed Standard | The RFC defines three groups combining elliptic-curve Diffie–Hellman with ML-KEM. Check the selected group separately from certificate authentication. |

## Check one TLS connection

A reverse proxy terminates Transport Layer Security (TLS) and opens a second connection to the application. The first handshake tells you how the client reached the proxy. Check the second hop separately.

| Illustrative observation | Supported conclusion | Still open |
| --- | --- | --- |
| The client offers `X25519MLKEM768` in `ClientHello`. | The client proposed a hybrid group. | Which group did the server choose? |
| The server selects `X25519MLKEM768` in `ServerHello` and the full TLS 1.3 handshake succeeds. | This connection used X25519 with ML-KEM-768 for key establishment. | How did the server authenticate? |
| The endpoint log shows ECDSA in the server's `CertificateVerify`. | The handshake used classical server authentication. | Which algorithms signed the certificates in the chain? |
| Only the client-to-proxy session was recorded. | The second hop remains unverified. | Who can capture the origin-side negotiation? |

> **Example finding**
>
> The client-to-proxy connection used hybrid key establishment and ECDSA authentication. The proxy-to-origin connection remains unverified.

Record the time, endpoints, software versions and evidence source with that finding.

Use the [IANA registry](https://www.iana.org/assignments/tls-parameters) to distinguish group `4588` (`X25519MLKEM768`) from obsolete group `25497` (`X25519Kyber768Draft00`). Keep them separate in dashboards. The [TLS 1.3 cipher suite](https://datatracker.ietf.org/doc/rfc9846/) alone, such as `TLS_AES_128_GCM_SHA256`, identifies neither the key exchange nor the signature.

For a local capability check with [OpenSSL 3.5](https://docs.openssl.org/3.5/man1/openssl-list/), run these commands in the environment used by your application.

```sh
openssl list -providers
openssl list -tls-groups -tls1_3
openssl list -tls-signature-algorithms
```

A listed group shows local capability. Confirm which library and policy the application loads. If policy requires hybrid key establishment, verify that a compatible peer connects with the required group and that a classical-only peer cannot negotiate a weaker connection in staging. Save both outcomes.

## Standards & Specifications

### Algorithm standards

A key-encapsulation mechanism (KEM) establishes a shared secret. A digital signature lets a verifier authenticate signed data. Track these functions separately in an inventory.

- [NIST FIPS 203 — ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) — The final standard (August 13, 2024) defines ML-KEM-512, ML-KEM-768 and ML-KEM-1024 for key establishment.
- [NIST FIPS 204 — ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) — The final standard (August 13, 2024) defines a module-lattice digital signature algorithm.
- [NIST FIPS 205 — SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final) — The final standard (August 13, 2024) defines a stateless hash-based digital signature algorithm.
- [NIST SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final) — Final recommendation for stateful LMS and XMSS profiles. NIST requires key and signature generation in hardware cryptographic modules that do not export secret keying material; state must prevent one-time key reuse.
- [NIST SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final) — Final guidance from September 2025 on using KEMs in cryptographic applications.

Before writing tests, review the errata on the FIPS 203 and 204 publication pages and record the version you used.

### Protocols and formats

- [ETSI TS 103 744](https://www.etsi.org/deliver/etsi_ts/103700_103799/103744/) — The [February 2026 edition (V1.2.2)](https://www.etsi.org/deliver/etsi_ts/103700_103799/103744/01.02.02_60/ts_103744v010202p.pdf) specifies techniques for hybrid key establishment.
- [RFC 9180 — HPKE](https://www.rfc-editor.org/rfc/rfc9180) — In this Informational RFC, “hybrid” refers to public-key and symmetric encryption, so check the chosen KEM for PQC support.
- [RFC 9794 — Hybrid terminology](https://datatracker.ietf.org/doc/rfc9794/) — Informational vocabulary for combinations of post-quantum and traditional algorithms.
- [RFC 9846 — TLS 1.3](https://datatracker.ietf.org/doc/rfc9846/) — The July 2026 Proposed Standard supersedes [RFC 8446](https://datatracker.ietf.org/doc/rfc8446/) and specifies the handshake fields used in the example above.
- [RFC 9881 — ML-DSA in X.509](https://datatracker.ietf.org/doc/rfc9881/) — October 2025 Proposed Standard for encoding ML-DSA keys and signatures in certificates and revocation lists. Review [verified erratum 8699](https://errata.rfc-editor.org/eid8699), which corrects the ML-DSA-87 public-key size in Appendix A's ASN.1 module, and [erratum 8700](https://errata.rfc-editor.org/eid8700), which corrects a NIST identifier label.
- [RFC 9964 — ML-DSA in JOSE and COSE](https://datatracker.ietf.org/doc/rfc9964/) — May 2026 Proposed Standard for JSON and CBOR signatures, published from [draft-ietf-cose-dilithium](https://datatracker.ietf.org/doc/draft-ietf-cose-dilithium/).
- [RFC 10024 — Hybrid TLS 1.3](https://datatracker.ietf.org/doc/rfc10024/) — August 2026 Proposed Standard defining `X25519MLKEM768`, `SecP256r1MLKEM768` and `SecP384r1MLKEM1024`.

### Drafts and ongoing work

An IETF RFC at **Proposed Standard** is a published standards-track specification. An **Internet-Draft** can still change, so record its revision when testing interoperability.

- [IETF Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) — [Revision 09](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/09/) of this working-group draft (December 2, 2026) proposes integrating certificate logging to reduce logging overhead from short-lived certificates and large post-quantum signatures.
- [IETF ML-KEM for TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/) — [Revision 11](https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/11/) of this standalone ML-KEM draft (September 2026) was in the RFC Editor queue with intended Informational status at review time.

### Selection history and research programs

- [IETF PQUIP](https://datatracker.ietf.org/wg/pquip/about/) — The concluded working group's archive provides background on using PQC in Internet protocols.
- [NIST additional digital signatures](https://csrc.nist.gov/news/2026/nist-advances-9-candidates-to-the-3rd-round-of-pqc) — Nine candidates advanced to round three on May 14, 2026 for further evaluation.
- [NIST IR 8413 Update 1](https://csrc.nist.gov/pubs/ir/8413/upd1/final) — The 2022 third-round report records the original selections and their rationale.
- [NIST IR 8545](https://csrc.nist.gov/pubs/ir/8545/final) — The March 2025 fourth-round report explains the selection of HQC as an additional KEM.
- [NIST PQC project](https://csrc.nist.gov/projects/post-quantum-cryptography) — NIST lists Falcon signatures and HQC key encapsulation as selected for standardization, with work ongoing.

## Government & Policy

Match the policy to the system and jurisdiction. Check U.S. National Security Systems (NSS) separately from civilian federal systems. Dates below apply to the scope named by each source.

### United States

- [CISA quantum resources †](https://www.cisa.gov/topics/risk-management/quantum) — Agency landing page for quantum readiness, with a [joint vendor questionnaire (PDF)](https://media.defense.gov/2026/Nov/04/2004022835/-1/-1/0/POST_QUANTUM_QUESTIONS_TO_ASK_YOUR_VENDORS.PDF) authored by Australia's Cyber Security Centre in partnership with CISA and NSA.
- [Executive Order 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) — Section 4 of the June 22, 2026 order sets separate targets for covered federal high-value assets and high-impact systems, with key establishment by December 31, 2030 and signatures by December 31, 2031.
- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) — The final October 2026 report identifies affected standards and sets out NIST's transition approach.
- [NIST PQC project](https://csrc.nist.gov/projects/post-quantum-cryptography) — Track published standards, ongoing work and changes to the transition timeline here.
- [NSA CNSA 2.0 announcement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3148990/) — The September 2022 announcement explains the scope of the Commercial National Security Algorithm Suite for NSS.
- [NSA CNSA 2.0 advisory](https://media.defense.gov/2025/May/30/2003728741/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS.PDF) — The September 2022 v1.0 advisory notifies NSS owners, operators and vendors of future quantum-resistant algorithm requirements.
- [NSA CNSA 2.0 FAQ](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF) — Version 2.2 (October 2026) lists the algorithms and parameter sets for NSS.
- [OMB M-23-02](https://www.whitehouse.gov/wp-content/uploads/2022/11/M-23-02-M-Memo-on-Migrating-to-Post-Quantum-Cryptography.pdf) — The November 18, 2022 memorandum documents the earlier federal inventory and reporting instructions.
- [OMB M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf) — The June 24, 2026 memorandum directs agencies to prioritize critical IT and submit migration plans, and explicitly excludes NSS.
- [White House NSM-10](https://bidenwhitehouse.archives.gov/briefing-room/statements-releases/2022/05/04/national-security-memorandum-on-promoting-united-states-leadership-in-quantum-computing-while-mitigating-risks-to-vulnerable-cryptographic-systems/) — This archived May 4, 2022 memorandum records the original U.S. policy direction on cryptographic risk.

### Europe and the United Kingdom

- [ANSSI position paper](https://messervices.cyber.gouv.fr/guides/en-follow-position-paper-post-quantum-cryptography) — ANSSI's 2023 follow-up paper explains hybrid migration choices and provides context for the [December 2026 advisory](https://cyber.gouv.fr/actualites/courbes-elliptiques-et-transition-post-quantique/).
- [BSI migration guidance](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Quantentechnologien-und-Post-Quanten-Kryptografie/quantentechnologien-und-post-quanten-kryptografie_node.html) — Germany's federal cybersecurity agency collects guidance on quantum technologies and the transition to quantum-safe cryptography.
- [BSI TR-02102](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr02102/tr02102_node.html) — Start with TR-02102-1 for mechanisms and key lengths, then consult the part for the protocol you operate.
- [Dutch PQC Migration Handbook](https://ir.cwi.nl/pub/34604/34604D.pdf) — AIVD, CWI and TNO's December 2024 handbook guides teams through inventory, risk assessment and migration planning.
- [EU coordinated roadmap](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography) — The European Commission's June 23, 2025 summary of the roadmap calls for Member States to start by the end of 2026 and for protection of critical infrastructure to transition by the end of 2030.
- [EU NIS2 Directive †](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) — Article 21(2)(h) addresses cryptography and encryption policies, while the PQC milestones above come from the separate roadmap.
- [UK NCSC migration timelines](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) — Use the 2028, 2031 and 2035 milestones to plan discovery, priority migrations and completion.
- [UK NCSC preparation paper](https://www.ncsc.gov.uk/paper/preparing-for-quantum-safe-cryptography) — This background paper explains how quantum computing affects public-key cryptography and how to prepare for a transition.

## Libraries & Implementations

Check the exact version, provider and protocol integration in your build. A library can implement ML-KEM while an application using it still negotiates only classical groups.

### Libraries and providers

- [AWS s2n-tls](https://github.com/aws/s2n-tls) — A C TLS implementation. Its [PQ support guide](https://aws.github.io/s2n-tls/usage-guide/ch16-post-quantum.html) describes hybrid and pure ML-KEM key exchange and ML-DSA authentication for TLS 1.3. PQ algorithms require an AWS-LC build and a supporting security policy; ML-DSA also requires a configured certificate. Check the exact release and configuration.
- [BoringSSL](https://boringssl.googlesource.com/boringssl/) — Google's TLS implementation is useful for studying deployments, though the project offers no stable API or ABI for external users.
- [Bouncy Castle](https://www.bouncycastle.org/) — Java and C# libraries with separate release lines and documentation for post-quantum algorithms.
- [CIRCL](https://github.com/cloudflare/circl) — Cloudflare's Go library provides cryptographic primitives for comparing implementations and testing integrations.
- [libcrux](https://github.com/celabshq/libcrux) — The Rust project includes `libcrux-ml-kem` and describes its crates as pre-release.
- [OpenSSL 3.5](https://openssl-library.org/post/2025-04-08-openssl-35-final-release/) — The April 8, 2025 release added native support for ML-KEM, ML-DSA and SLH-DSA.

### Prototypes, teaching and reference code

- [dilithium-py](https://github.com/GiacomoPope/dilithium-py) — Educational Python code for ML-DSA and Dilithium whose author explicitly warns against security-sensitive use.
- [liboqs](https://github.com/open-quantum-safe/liboqs) — Open Quantum Safe's C library supports prototyping and comparing post-quantum algorithms.
- [ml-kem](https://github.com/itzmeanjan/ml-kem) — A header-only C++20 implementation of ML-KEM with compile-time evaluation support.
- [oqs-provider](https://github.com/open-quantum-safe/oqs-provider) — An OpenSSL 3 provider for experimenting with liboqs algorithms alongside the capabilities of a specific OpenSSL build.
- [PQClean](https://github.com/PQClean/PQClean) — Portable C implementations preserved for reference after the project was archived on August 4, 2026. Its retirement notice points to [PQ Code Package](https://github.com/pq-code-package) for maintained standardized implementations; assess each project and release independently.
- [SPHINCS+ reference code](https://github.com/sphincs/sphincsplus) — Code accompanying the original submission, useful for studying its design alongside FIPS 205.

## Tools & Scanners

Choose the tool by the evidence you need. A certificate identifies a public key and issuer signature. Check handshake evidence to learn what two peers negotiated.

- [cbom-cyclonedx-examples](https://github.com/qtonicquantum/cbom-cyclonedx-examples) — The nginx example from Qtonic Quantum Corp separates the current configuration from a planned migration target in CycloneDX 1.7.
- [CycloneDX CLI](https://github.com/CycloneDX/cyclonedx-cli) — Compare inventories, merge documents and convert between supported formats after checking the tool's schema support.
- [Nmap](https://nmap.org/) — Use service discovery on systems you administer to identify endpoints for a TLS assessment.
- [pqc-readiness-cli](https://github.com/qtonicquantum/pqc-readiness-cli) — Qtonic Quantum Corp's local CLI reads PEM or DER certificates and emits a CycloneDX 1.7 cryptography bill of materials.
- [Sandwich](https://github.com/sandbox-quantum/sandwich) — SandboxAQ's multi-library API is an architectural reference, archived on October 7, 2026.
- [ssllabs-scan](https://github.com/ssllabs/ssllabs-scan) — The SSL Labs API client submits assessments to an external service, so confirm permission to share endpoint information first.
- [testssl.sh](https://testssl.sh/) — This command-line tool checks TLS protocols, cipher suites and key exchange, including STARTTLS services.

## CBOM & Cryptographic Inventory

A **cryptography bill of materials (CBOM)** connects cryptographic assets to the software, services and hardware that use them. Start with one critical service and follow every dependency to its owner.

| Record | Include |
| --- | --- |
| Scope | Service, environment, endpoint or artifact, owner and collection date |
| Function | Key establishment, endpoint authentication, certificate issuance, code signing or data protection |
| Dependency | Algorithm, parameter set, library or provider version, key identifier and trust anchor |
| Evidence | Configuration, negotiated value or verification result, with a timestamp and source |
| Decision | Confidentiality lifetime or verifier lifetime, upgrade dependency, exception owner and retest date |

Keep operational details in a linked register when the CBOM schema lacks a suitable field. Mark unobserved paths as **unknown**. Store identifiers and references instead of secret key material.

- [CISA SBOM resources †](https://www.cisa.gov/sbom) — Background on software component inventories that can be linked to cryptographic assets.
- [CycloneDX CBOM guide (PDF, second edition)](https://cyclonedx.org/guides/OWASP_CycloneDX-Authoritative-Guide-to-CBOM-en.pdf) — Explains how to represent algorithms, certificates, cryptographic material and protocols.
- [CycloneDX JSON reference, version 1.7](https://cyclonedx.org/docs/1.7/json/) — Use the `cryptographic-asset` component type and its properties to inspect an example document.
- [CycloneDX specification](https://cyclonedx.org/specification/overview/) — The overview links the object model, supported formats and versioned documentation.
- [NTIA minimum elements](https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom) — The 2021 software bill of materials (SBOM) baseline provides useful component and supplier context for an inventory.
- [OWASP CycloneDX](https://owasp.org/projects/cyclonedx) — The project page links the standard to its maintainers and wider tooling ecosystem.

## Research & Papers

Use submission names to find design papers and standardized names to specify implementations. Check the algorithm version and encoding before comparing test results.

- [CRYSTALS-Dilithium](https://pq-crystals.org/dilithium/) — Original signature project and design documents behind ML-DSA.
- [CRYSTALS-Kyber](https://pq-crystals.org/kyber/) — Original KEM project and specifications behind ML-KEM.
- [Falcon](https://falcon-sign.info/) — Submission materials for the signature scheme selected for ongoing NIST standardization.
- [FrodoKEM](https://frodokem.org/) — The project describes its inclusion in [ISO/IEC 18033-2 Amendment 2](https://www.iso.org/standard/86890.html), published in June 2026.
- [IACR Cryptology ePrint Archive †](https://eprint.iacr.org/) — Search for preprints and check the revision and publication history before relying on a result.
- [Mosca's migration argument †](https://eprint.iacr.org/2015/1075) — The 2015 paper frames urgency in terms of information lifetime and the time required to migrate.
- [NIST IR 8413 Update 1](https://csrc.nist.gov/pubs/ir/8413/upd1/final) — Read the third-round evaluation to understand the selection criteria and tradeoffs among submissions.
- [SPHINCS+](https://sphincs.org/) — The stateless hash-based signature submission that led to SLH-DSA.

## Test Vectors & KATs

A **known-answer test (KAT)** compares a result against an expected value for fixed inputs. [NIST's archive](https://csrc.nist.gov/Projects/post-quantum-cryptography/pqc-archive) identifies older ML-KEM and ML-DSA intermediate values as draft material and points to the final vectors.

| Operation | NIST vector directory | Check |
| --- | --- | --- |
| ML-KEM | [Encapsulation and decapsulation](https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files/ML-KEM-encapDecap-FIPS203) | Match the parameter set and operation before comparing outputs. |
| ML-DSA | [Signature verification](https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files/ML-DSA-sigVer-FIPS204) | Confirm the expected verdict for valid and invalid cases. |
| SLH-DSA | [Signature verification](https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files/SLH-DSA-sigVer-FIPS205) | Match the hash family and parameter set to the verifier. |

Pair `prompt.json` with `expectedResults.json` from the same directory and commit. Record the test group and case IDs with the implementation version. Follow up with an interoperability test against a second implementation. Passing vectors alone establishes neither algorithm nor module validation.

- [liboqs tests](https://github.com/open-quantum-safe/liboqs/tree/main/tests) — The source tree includes KEM and signature KAT programs and a test harness.
- [NIST ACVP Server](https://github.com/usnistgov/ACVP-Server) — The validation server repository includes [JSON test files](https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files) organized by algorithm, operation and revision.
- [NIST Cryptographic Algorithm Validation Program](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program) — Check the validation record for the algorithm implementation and operating environment.
- [NIST module search](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search) — Check module certificates and their status separately from local vector results.
- [NIST PQC standardization archive](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization) — Use the historical submission rounds to identify the provenance of older test material.
- [Project Wycheproof](https://github.com/C2SP/wycheproof) — Community-maintained vectors supplement conformance checks with edge cases and expected rejection behavior.

## Migration Guides & Playbooks

**For a firmware signing change, start with the oldest device that must accept an update.** Identify its trust anchor, supported signature formats, storage limits and recovery path. Test a valid update, a tampered update and recovery on representative hardware before changing the production signer.

**For a service migration, select one route and one rollback owner.** Agree on acceptable handshake failure rates and latency before the trial. Repeat the [post-upgrade checks](#how-do-i-retest-after-an-upgrade) after every change to the endpoint, proxy or cryptographic provider.

- [AWS post-quantum cryptography](https://aws.amazon.com/security/post-quantum-cryptography/) — Match the service and client library in your inventory to the provider's published migration guidance.
- [Cloudflare post-quantum articles](https://blog.cloudflare.com/tag/post-quantum/) — Deployment reports cover client compatibility, certificate changes and origin connections.
- [Google on Android PQC](https://blog.google/security/security-for-the-quantum-era-implementing-post-quantum-cryptography-in-android/) — Google's March 2026 article describes planned Android 17 PQC changes to verified boot and remote attestation.
- [IBM Quantum Safe](https://www.ibm.com/quantum/quantum-safe) — A vendor perspective on discovery, migration planning and modernization.
- [NIST crypto agility guidance](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) — CSWP 39, updated June 29, 2026, covers how to plan for changes to algorithms and their implementations.
- [NIST NCCoE migration project](https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc) — Ongoing work covers discovery, prioritization, interoperability and benchmarking, with draft publications labeled by stage.
- [NSA CNSA 2.0 timeline](https://www.nsa.gov/Resources/CNSA-Suite/) — This planning schedule applies to the Commercial Solutions for Classified program and is subject to change.
- [UK NCSC TLS guidance](https://www.ncsc.gov.uk/blogs/post-quantum-updates-to-our-tls-guidance) — The October 15, 2026 update recommends hybrid and pure post-quantum cipher choices for TLS 1.3 and ties migration to high-priority activities by 2031.

## Quantum Threat Timeline

**How long must today's data stay confidential, and how long will it take to replace its protection?** Suppose you issue records throughout a four-year migration and each record must stay confidential for ten years from its creation. A record intercepted just before migration finishes could still be sensitive nearly fourteen years from today. This is the risk of **harvest now, decrypt later (HNDL)**. The [Dutch migration handbook](https://ir.cwi.nl/pub/34604/34604D.pdf) explains this planning model on page 45 of the PDF.

For signatures, ask how long deployed verifiers must accept updates and whether their trust anchors can change. If a device cannot change its verifier, the next purchase may lock in a signature algorithm for the life of the fleet.

- [GRI Quantum Threat Timeline Report 2023](https://globalriskinstitute.org/publication/2023-quantum-threat-timeline-report/) — An earlier survey of expert estimates for historical comparison.
- [GRI Quantum Threat Timeline Report 2025](https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/) — Published March 9, 2026, this edition reports the views of 26 experts.
- [Mosca's framework †](https://eprint.iacr.org/2015/1075) — Vary the confidentiality period and migration duration to see which systems deserve priority across multiple scenarios.
- [NIST PQC FAQ](https://csrc.nist.gov/projects/post-quantum-cryptography/faqs) — Check implementation clarifications, including key formats, before estimating the work required for a change.
- [Y2Q](https://www.y2q.org/) — Cybersecurity Ventures offers a commentary on quantum timelines for readers comparing public forecasts with expert surveys.

## Conferences & Communities

- [Crypto Forum Research Group](https://datatracker.ietf.org/rg/cfrg/about/) — The IRTF group discusses cryptographic research relevant to Internet protocols.
- [IACR Cryptology ePrint Archive †](https://eprint.iacr.org/) — Follow new manuscripts and revisions between conference proceedings.
- [IETF PLANTS](https://datatracker.ietf.org/wg/plants/about/) — Follow the working group's certificate and transparency work for systems facing larger signatures.
- [IETF PQUIP](https://datatracker.ietf.org/wg/pquip/about/) — Browse the concluded group's charter and protocol migration work.
- [NIST events](https://csrc.nist.gov/Events) — Search the events calendar and past programs for PQC workshops and presentations.
- [PQCrypto](https://pqcrypto.org/) — A starting point for the post-quantum cryptography conference series and research community.
- [Real World Crypto †](https://rwc.iacr.org/) — IACR symposium on applying cryptography in deployed systems.

## Educational

- [Boneh and Shoup, A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) — Free textbook for the foundations of encryption, signatures and protocols.
- [Cloudflare's 2022 deployment account](https://blog.cloudflare.com/post-quantum-for-all/) — A historical account of early hybrid key exchange that predates the final ML-KEM standard.
- [IBM Quantum Learning](https://quantum.cloud.ibm.com/learning/en) — IBM's course catalog succeeds the former Qiskit learning site.
- [Microsoft Research](https://www.microsoft.com/en-us/research/project/post-quantum-cryptography/) — Background and research projects on post-quantum cryptography.
- [Stanford CS355](https://crypto.stanford.edu/cs355/) — Graduate cryptography course materials, with topics that vary by offering.

## Vendor & Industry

Compare each announcement with the release notes and defaults for the version you run. For example, [Cloudflare's December 3, 2026 roadmap](https://blog.cloudflare.com/project-quantum-leap/) set a 2027 goal, while [Mozilla's update that day](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) distinguished private certificate deployments from public Web PKI.

- [AWS](https://aws.amazon.com/security/post-quantum-cryptography/) — Ask which service endpoints and client versions negotiate hybrid key exchange by default.
- [Cloudflare](https://blog.cloudflare.com/tag/post-quantum/) — Ask which party manages certificates and key exchange on each side of the proxy.
- [Google Tink](https://developers.google.com/tink) — Use the current language documentation because the [original shared repository](https://github.com/tink-crypto/tink) was archived on April 17, 2024.
- [IBM Quantum Safe](https://www.ibm.com/quantum/quantum-safe) — Ask how discoveries are tied to applications, owners and a remediation sequence.
- [Let's Encrypt](https://letsencrypt.org/2026/12/03/crypto-algorithms) — Its December 3, 2026 plans describe work on ML-DSA and Merkle Tree Certificates.
- [Microsoft Research](https://www.microsoft.com/en-us/research/project/post-quantum-cryptography/) — Use the project links to compare research prototypes with the versions supported by your software supplier.
- [Qtonic Quantum Corp](https://qtonicquantum.com) — The maintainer's [resources](#qtonic-quantum-corp-resources) cover assessment, migration, connection protection and evaluation.
- [SandboxAQ Sandwich](https://github.com/sandbox-quantum/sandwich) — If a service depends on this archived project, identify its maintainer and replacement path.

<a name="what-qtonic-quantum-does"></a>

## Qtonic Quantum Corp resources

### How do QScout findings turn into results?

**QScout finds cryptographic exposure within approved scope and helps prioritize migration work.** When you review a priority finding with an engineer, ask three questions. Which system is affected? Who owns the change? What test will show that it worked?

Consider the [TLS example](#check-one-tls-connection). In that illustration, the gateway uses hybrid key establishment. The open question belongs to the team operating the origin connection. That team can capture the missing handshake, change the configuration if needed and repeat the test before closing the finding.

**Qtonic Quantum Corp is [never a paid reseller](https://qtonicquantum.com/film).** [Partners can introduce or co-deliver engagements](https://qtonicquantum.com/partners). [We accept no vendor payments for product promotion](https://qtonicquantum.com/services). Apply the [same supplier checklist](#how-do-i-evaluate-a-pqc-supplier) to the services below.

### When should I use QScout, QScout Pulse, QStrike or QSolve?

| Your decision | Resource | Evidence to review |
| --- | --- | --- |
| Where do we have cryptographic exposure? | [QScout](https://qtonicquantum.com/qscout) inventories the agreed scope and prioritizes migration work. | Inspect the [synthetic report examples](https://qtonicquantum.com/qscout/report-examples) and ask which assets, owners and gaps a scoped report will cover. Request CycloneDX CBOM output where approved. |
| What changed since our baseline? | [QScout Pulse](https://qtonicquantum.com/qscout/pulse) is a separately scoped reassessment against a QScout baseline. | Compare the same assets over time and separate configuration changes from changes in coverage. |
| Which finding warrants further action? | [QStrike](https://qtonicquantum.com/qstrike) demonstrates the implications of selected findings within agreed limits. | Review the [synthetic engagement report](https://qtonicquantum.com/sample-report) for sample findings and remediation. Ask what would confirm or rule out each finding in your environment. |
| Who owns the migration? | [QSolve](https://qtonicquantum.com/qsolve) provides human-led advice on sequencing remediation. | Ask for the owner, dependency, completion criteria and evidence for each change. |

### What does QShield protect?

[QShield](https://qtonicquantum.com/qshield) is designed to protect traffic routed between enrolled Linux hosts. The published design uses ML-KEM-1024 for key establishment and ML-DSA-87 for endpoint authentication. The design calls for traffic to stop if security conditions fail, with no fallback to classical key establishment.

**Evaluate one confidential transfer.** Identify where protection begins and ends, agree on key custody and test what happens when the protected path is unavailable. Ask for logs and a check your team can repeat. Any traffic outside that path needs its own assessment.

The [QShield evidence page](https://qtonicquantum.com/proof-center/qshield-endurance) separates a September 13–16, 2026 endurance test from September 26–28 network observations. Both are historical records. Establish current performance on your own route.

### What does Time to Swap measure?

**Time to Swap™** measures crypto agility under Qtonic Quantum Corp's [published specification](https://qtonicquantum.com/learn/time-to-swap). It counts elapsed days from declaring an algorithm retired to verifying from outside the changed systems that it is absent across the stated production scope.

**Time to Swap™ has launched, is an active part of QScout Pulse and is ready to deploy.**

Specification 1.0 divides the elapsed time into four stages.

1. **Locate** every use in scope and sign the inventory.
2. **Decide** who owns the replacement and approve the change.
3. **Change** the affected systems through the last production deployment.
4. **Verify** from outside those systems that the retired algorithm is gone.

A **prediction** uses inventory and change history. A **demonstrated result** comes from a live drill. Record the old and new algorithms, the systems and count in scope, and the date.

<a name="why-qtonic-quantum"></a>

### How to read the published evidence

The [assessment methodology](https://qtonicquantum.com/methodology) separates observed facts, inferences and recommended actions. Use the [QScout evidence fields](https://qtonicquantum.com/qscout/methodology) to trace a finding from the affected asset to the proposed next step.

The [Time to Swap™ announcement](https://qtonicquantum.com/press/time-to-swap-launch) describes the company's metric. [NIST CSWP 39 Update 1](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) provides general guidance on crypto agility. Compare drills only if their scope and verification rules match.

[Qtonic Quantum Lab](https://qtonicquantum.com/lab) publishes a registry of vendor evidence. The October 5, 2026 snapshot withholds rankings. Check the [methodology and conflict disclosure](https://qtonicquantum.com/lab/methodology) before using a registry entry in a purchasing decision.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md), the [editorial criteria](docs/CRITERIA.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Add entries alphabetically with a canonical HTTPS link and one factual sentence ending in a period. Include the publication date and status for standards, drafts and announcements.

Run `npx awesome-lint` as described in the contribution guide. The [link-check workflow](https://github.com/qtonicquantum/awesome-pqc/actions/workflows/lint.yml) accepts some access restrictions, including HTTP 403 and 429. Check the page title, destination and relevant section before calling a link verified.

Report confirmed failures through the broken-link issue template. Include the failing URL, date and observed response.

## License

[Post-Quantum Cryptography Resources](https://github.com/qtonicquantum/awesome-pqc) is curated by [Qtonic Quantum Corp](https://qtonicquantum.com) and contributors and licensed under [CC BY 4.0](LICENSE). When adapting this list, credit the contributors, link to the [license](https://creativecommons.org/licenses/by/4.0/) and indicate your changes. Linked projects retain their own licenses.
