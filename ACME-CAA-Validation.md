# Overview

These diagrams describe the proposed CAA validation architecture for ACME.

Phase 1 provides CAA checking without requiring DNSSEC. Phase 2 adds DNSSEC enforcement through the same DNS interface. The shared CAA policy engine remains independent of the selected DNS library.

Deployment restrictions, dependency delivery and supported configurations require qualification.

Security-sensitive: issuance authorization, DNS response processing and DNSSEC trust handling require focused security and standards review.

# Issuance Workflow

```text
ACME client submits finalize request with CSR
                    |
                    v
       Validate CSR against order identifiers
                    |
          +---------+---------+
          |                   |
        Invalid             Valid
          |                   |
          v                   v
    Reject request       CAA enabled?
                              |
                    +---------+---------+
                    |                   |
                   Yes                  No
                    |                   |
                    v                   |
       Extract DNS names and            |
       retain wildcard status           |
                    |                   |
                    v                   |
       Obtain trusted ACME account      |
       and validation-method context    |
                    |                   |
                    v                   |
       Discover and evaluate CAA        |
       for every certificate DNS name   |
                    |                   |
                    v                   |
       Every name allowed and           |
       decision still unexpired?        |
                    |                   |
          +---------+---------+         |
          |                   |         |
          No                 Yes        |
          |                   |         |
          v                   +----+----+
    Mark order invalid             |
    Return CAA/DNS error           v
    Do not invoke issuer     Invoke configured issuer
                                   |
                                   v
                         CA authorization, profile
                         and request checks
                                   |
                                   v
                         Sign if checks succeed
                                   |
                                   v
                         ACME stores certificate ID
                         and marks order valid
```
The diagram shows the successful issuer path. Issuer failures follow normal ACME error handling. Deployment controls must preserve the checked names and CAA decision freshness through actual signing.

# Deployment Topology

ACME performs CAA checking after CSR/order consistency checks and before submitting enrollment to the CA.

For covered certificates, CA authorization and profile controls must prevent enrollment routes that bypass ACME's checks, preserve the checked certificate names and wildcard status, and ensure signing occurs within the accepted CAA decision lifetime.

```text
Protected ACME / Validation Tier
Outside the signing network

ACME Client
    |
    | HTTPS: finalize request with CSR
    v
ACME Server
    |
    +--> CSR and order consistency checks
    |
    +--> CAA policy engine
    |        |
    |        v
    |    Selected DNS adapter -> DNS infrastructure
    |
    | Submit only after successful, unexpired CAA authorization
    |
    | Restricted mTLS enrollment
    v
================ CA Firewall ================
    |
    v
CA Server
    |
    +--> Caller authorization
    +--> Permitted profile and request checks
    |
    v
Signing operation / HSM
```

mTLS authenticates the enrollment caller. CA authorization and profile restrictions establish which issuance operations that identity may perform; mTLS alone does not prove that CAA checking occurred.

This topology keeps CAA-related DNS processing in the ACME validation tier. Domain-control validation remains a separate ACME operation.

# DNS Plugin Architecture

Both DNS adapters are optional and omitted from default builds. The CAA core remains included, with checking disabled by default.

At startup, ACME reads its configuration and loads one selected provider when CAA is enabled. The provider creates a DNS client implementing the common interface. A missing or unusable provider must prevent issuance rather than silently disable checking.

```text
ACME startup
    |
    +--> Read caa.conf
             |
             +--> CAA disabled
             |      |
             |      +--> Do not load a DNS provider
             |
             +--> CAA enabled
                      |
                      v
             CAADNSClientProvider
             Selected by dns.class
                      |
                      | open(configuration)
                      v
                 CAADNSClient
                      ^
                      | resolveCaa(candidate, budget)
                      |
               Shared CAA engine
                      |
                      v
               Issuance decision


Provider implementations:
  dnsjava adapter
  libunbound adapter

ACME shutdown -> close the selected DNS client
```

The shared CAA engine depends on the common DNS interface rather than dnsjava or libunbound types.

The DNS adapter follows aliases, checks response relevance and returns DNS records, negative-answer information and validation evidence. Parent discovery and CAA authorization remain in the shared engine.

The engine evaluates issuer identifiers, wildcard rules, critical properties and applicable RFC 8657 account/method restrictions. It continues parent discovery only after a lookup establishes CAA absence.

The configured provider class fixes DNSSEC behavior. There is no separate configurable validation mode and no automatic fallback between providers.

# DNSSEC Alternatives

Two adapters provide three DNSSEC validation choices:

| Choice | Validation location | Trust-anchor ownership |
| :-- | :-- | :-- |
| dnsjava with delegation | Separate enforcing resolver process | Resolver operator |
| dnsjava internal validator | ACME JVM | External owner maintains a static anchor file |
| libunbound | ACME process through JNI | External owner maintains a static anchor file |

Delegation remains the preferred direction, subject to supported dnsjava delivery and agreement on resolver ownership. The local alternatives avoid requiring a separate validating resolver daemon.

## 1. dnsjava with a delegated validating resolver

```text
ACME JVM                         Separate resolver process
+------------------------+       +-------------------------+
| CAA policy engine      |       | Trusted local Unbound   |
|          |             |       |                         |
| CAADNSClient interface |       | DNSSEC validation       |
|          |             |       | Trust-anchor management |
| dnsjava adapter        |------>| Cache                   |----> DNS
+------------------------+ TCP   +-------------------------+
                           loopback
```

Provider:

```text
org.dogtagpki.acme.caa.dnsjava.DNSJavaCAAProvider$LocalValidatingResolver
```

ACME relies on the trusted resolver to validate DNSSEC and withhold bogus answers. An AD-clear response does not independently establish that a domain is unsigned.

The resolver's operational owner manages its configuration, trust anchors, updates, monitoring and recovery. Loopback TCP does not cryptographically authenticate the resolver; host and resolver configuration form part of the trust boundary.

Unbound is the initial resolver target. Each additional supported resolver requires interoperability qualification.

## 2. dnsjava internal validating resolver

```text
Externally maintained static DS/DNSKEY file
                  |
                  | Load at initialization
                  v
ACME JVM
+--------------------------------------+
| Loaded trust anchors                 |
|          |                           |
|          v                           |
| dnsjava ValidatingResolver            |
|   Signature and chain validation     |
|          ^                           |
|          |                           |
| dnsjava adapter                      |
|          ^                           |
|          |                           |
| CAADNSClient interface               |
|          ^                           |
|          |                           |
| CAA policy engine                    |
+-------------------|------------------+
                    |
                    | DNS queries over TCP
                    v
             Configured DNS resolver ----> DNS
```

Provider:

```text
org.dogtagpki.acme.caa.dnsjava.DNSJavaCAAProvider$Validating
```

dnsjava performs signature and chain validation inside ACME. The upstream resolver supplies DNS answers and supporting proofs; its AD flag is not trusted as evidence of local validation.

This path requires no JNI or separate validating daemon. It adds DNSSEC cryptographic work inside the ACME JVM.

The configured static DS/DNSKEY anchor file is loaded at initialization. Its operational owner must provide authenticated bootstrap, updates, monitoring and recovery. Anchor changes require an ACME instance restart. Automatic reload and RFC 5011 rollover are outside the initial design.

## 3. libunbound local validation

```text
Externally maintained static DS/DNSKEY file
                  |
                  | Load at initialization
                  v
ACME process
+--------------------------------------+
| Java                                 |
|   CAA policy engine                  |
|          |                           |
|   CAADNSClient interface             |
|          |                           |
|   libunbound adapter                 |
|          | JNI                       |
| Native   v                           |
|   libunbound                         |
|     Signature and chain validation   |
|          ^                           |
|     Loaded trust anchors             |
+-------------------|------------------+
                    |
                    | DNS queries
                    v
             Configured DNS forwarder ----> DNS
```

Provider:

```text
org.dogtagpki.acme.caa.libunbound.LibUnboundCAAProvider$Validating
```

libunbound performs DNSSEC validation inside the ACME process through an RHCS-maintained JNI bridge. It does not rely on the forwarder's AD flag and does not require a separate validating resolver daemon.

The Java adapter, JNI bridge and response mapping require maintenance and review. Native resource ownership, cancellation and architecture-specific packaging require qualification.

The configured static DS/DNSKEY anchor file is loaded at initialization. Its operational owner must provide authenticated bootstrap, updates, monitoring and recovery. Anchor changes require an ACME instance restart. Automatic reload and RFC 5011 rollover are outside the initial design.

## Shared behavior and responsibilities

```text
Acceptable secure or legitimately insecure result
    |
    v
Evaluate CAA policy
    |
    +--> Authorized and unexpired -> permit issuer submission
    |
    +--> Denied or expired ------> block issuer submission


Bogus data, lookup failure or unusable required assurance
    |
    v
Block issuer submission
```

Delegated acceptance of AD-clear results depends on the trusted enforcing-resolver contract. Local validation must establish the required trust coverage. Root anchors allow validation of secure data and legitimate insecurity; zone-only anchors require secure results.

All paths require bounded deadlines and resource use, relevant and complete DNS results, decision freshness and operational ownership. Local validation still requires DNS connectivity.

Selecting a library or separating processes does not establish FIPS compliance. The cryptographic implementation, operating mode and supported platform require qualification.

# Configuration Reference

Instance configuration:

```text
/etc/pki/<acme-instance>/acme/caa.conf
```

Select one provider through `dns.class`. Local validation additionally requires `dns.settings.trustAnchors`, pointing to an explicit static DS/DNSKEY file. These anchors are DNSSEC records, not X.509 certificates.

Restart the ACME instance after changing configuration or local trust anchors.

See the [configuration template](https://github.com/ptillots-rh/pki/blob/caa-prototyping/base/acme/conf/caa.conf), [dnsjava adapter guide](https://github.com/ptillots-rh/pki/tree/caa-prototyping/base/acme/caa-plugins/dnsjava) and [libunbound adapter guide](https://github.com/ptillots-rh/pki/tree/caa-prototyping/base/acme/caa-plugins/libunbound).