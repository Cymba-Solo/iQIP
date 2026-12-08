# iQIP · Interplanetary Quantum Identity Protocol

**A proposed network identity overlay for readable addresses, delegated namespaces, and authenticated endpoint mobility.**

![iQIP concept cover](iQIP-cover.webp)

## The idea

Network operators need to answer three different questions when a device moves between networks: **Who is this endpoint? Where can I reach it now? Who is authorized to make that binding?** iQIP proposes keeping those answers distinct. A stable, human-readable identity describes the endpoint's administrative scope. A separate locator describes its current network attachment. Signed registry evidence ties an identity to a public key and gives a verifier a basis for checking who authorized the binding.

The first deployment target is an opt-in overlay carried over existing IPv4 and IPv6 networks. A campus, industrial site, or multi-site lab can evaluate the concept within a controlled environment. The interplanetary framing extends the design question to longer delays and intermittent contacts, where even authentic state can become too old to trust.

## How the concept fits together

| Design element | Purpose |
| --- | --- |
| **Scoped, readable names** | Represent an administrative hierarchy that operators can inspect. A shorter display form can be used when peers share verified scope. |
| **Delegated namespaces** | Let regional or organizational authorities manage their own scope under explicit parent delegation. |
| **Identity and locator separation** | Keep the endpoint identity stable as its network attachment changes. A resolver returns a current locator with evidence of the binding and its freshness. |
| **Policy-aware forwarding** | Select an eligible path using reachability, measured network conditions and operator policy. The naming hierarchy supplies administrative context. |
| **Post-quantum evaluation** | Evaluate standardized signatures for registry evidence. Measure signing and verification cost, key and signature sizes, and rollover behavior. Physical quantum networking is a separate research direction. |

```mermaid
flowchart LR
    A["Endpoint with a stable identity"] --> B["Resolve identity"]
    B --> C{"Binding valid and fresh?"}
    D["Signed registry evidence"] --> C
    C -->|Yes| E["Forward to eligible locator"]
    C -->|No| F["Hold or reject under policy"]
```

### Example · A device moves between sites

An inspection device moves from a campus Wi-Fi network to a field gateway. Its administrative identity stays the same. The verifier checks evidence for the new locator before forwarding. If the latest trusted record expires while the sites are disconnected, the deployment's policy determines whether to hold or reject the request.

## Literature and standards

These references give readers starting points for comparing the proposal with established work.

| Reference | Relevance |
| --- | --- |
| [IETF RFC 9300 · Locator/ID Separation Protocol](https://www.rfc-editor.org/rfc/rfc9300.html) | An established comparison for separating endpoint identifiers from routing locators. |
| [W3C Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/) | A reference for issuer, holder and verifier roles and for representing verifiable claims. |
| [NIST FIPS 204 · Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final) | Specifies ML-DSA, a candidate for evaluating post-quantum registry signatures. |
| [IETF RFC 9171 · Bundle Protocol Version 7](https://www.rfc-editor.org/rfc/rfc9171.html) | A related transport model for delayed and disrupted connectivity, including explicit bundle lifetimes. |

## Media and project status

- [Watch or download **Decoding iQIP**](https://github.com/Cymba-Solo/iQIP/releases/download/media-v1/Decoding-iQIP.mp4)
- [Listen to or download **The Interplanetary Quantum Identity Protocol**](https://github.com/Cymba-Solo/iQIP/releases/download/media-v1/The-Interplanetary-Quantum-Identity-Protocol.m4a)
- [Browse the media release](https://github.com/Cymba-Solo/iQIP/releases/tag/media-v1)

This showcase presents an independent research concept by **J. C. Glover**. The first engineering milestone is a reproducible IPv4/IPv6 overlay pilot. Candidate tests include locator changes, expired or revoked bindings, recovery after a partition, and forwarding behavior under loss. The media and diagram describe the proposed design. Interoperability, production readiness, and performance remain to be verified.
