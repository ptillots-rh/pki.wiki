# Overview
These diagrams describe the proposed CAA validation architecture for ACME. Phase 1 provides CAA checking without requiring DNSSEC. Phase 2 adds DNSSEC enforcement through the same DNS interface. Deployment restrictions and supported configurations remain subject to qualification.

# Deployment Topology
ACME performs CAA before submitting enrollment. For covered certificates, CA authorization and profile controls must prevent routes that bypass these checks, preserve the checked names, and ensure signing occurs within the accepted CAA decision lifetime.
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

# DNS Plugin Architecture
Both DNS adapters are optional and omitted from default builds. CAA is disabled by default. When explicitly enabled, a missing or unusable provider must prevent issuance rather than silently disable checking.
```text
1. dnsjava + delegated validating resolver
   --------------------------------------

   ACME JVM                         Separate resolver process
   +------------------------+       +-------------------------+
   | CAA policy engine      |       | Trusted local Unbound   |
   |          |             |       |                         |
   | CAADNSClient interface |       | DNSSEC validation       |
   |          |             |       | Trust-anchor management |
   | dnsjava adapter        |------>| Cache                   |----> DNS
   +------------------------+ TCP   +-------------------------+
                              loopback

   Provider: DNSJavaCAAProvider$LocalValidatingResolver

   Trust: ACME relies on the configured resolver to withhold bogus answers.
   Anchors: managed by the resolver and its operational owner.


2. dnsjava internal validating resolver
   -----------------------------------

   ACME JVM
   +--------------------------------------+
   | CAA policy engine                    |
   |          |                           |
   | CAADNSClient interface               |
   |          |                           |
   | dnsjava adapter                      |
   |          |                           |
   | dnsjava ValidatingResolver           |
   |   Signature and chain validation     |
   |          ^                           |
   |   Static DS/DNSKEY trust-anchor file  |
   +-------------------|------------------+
                       |
                       | TCP
                       v
                Configured DNS resolver ----> DNS

   Provider: DNSJavaCAAProvider$Validating

   Trust: ACME validates locally; upstream AD is not trusted.
   Anchors: maintained externally and loaded at initialization.
            Updates require an ACME instance restart.
            No automatic RFC 5011 rollover.


3. libunbound local validation
   --------------------------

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
   |   Static DS/DNSKEY trust-anchor file  |
   +-------------------|------------------+
                       |
                       v
                Configured DNS forwarder ----> DNS

   Provider: LibUnboundCAAProvider$Validating

   Trust: ACME validates locally; upstream AD is not trusted.
   Anchors: maintained externally and loaded at initialization.
            Updates require an ACME instance restart.
            No automatic RFC 5011 rollover.
```
At startup, ACME loads one configured provider, which creates a DNS client. The shared CAA engine uses that client through the common interface without depending on dnsjava or libunbound types. The provider class determines its fixed DNSSEC behavior. ACME owns the client lifecycle and closes it during shutdown. Disabled CAA does not load a provider.

# DNSSEC Alternatives
Delegated validation places DNSSEC and trust-anchor maintenance in the resolver process. Local validation uses an externally maintained static trust-anchor file loaded by libunbound. Both paths must block bogus data and unusable required assurance without an unchecked fallback.
```text
Delegated DNSSEC

ACME process                         Separate resolver process
+=======================+            +=======================+
| CAA policy engine     |            | Local Unbound         |
|          |            | DNS over   |                       |
| dnsjava adapter       |===========>| DNSSEC validation     |
+=======================+ loopback   | Managed trust anchors |
                                     +=======================+
                                                |
                                                v
                                         DNS infrastructure


Local DNSSEC

ACME process
+====================================================+
| CAA policy engine                                  |
|          |                                         |
| libunbound Java adapter                            |
|          | JNI                                     |
| libunbound: DNS resolution and DNSSEC validation    |
|          ^                                         |
| Configured static DS/DNSKEY trust-anchor file       |
+====================================================+
                       |
                       v
                DNS infrastructure
```
Shared behavior
---------------

Secure data or established legitimate insecurity -> evaluate CAA policy
Bogus data, lookup failure or unusable assurance   -> block issuer submission

Delegated AD-clear acceptance depends on the trusted enforcing-resolver
contract; AD clear alone does not prove legitimate insecurity.

All paths require bounded resources, freshness checks and operational
ownership. Local validation still requires DNS connectivity.
