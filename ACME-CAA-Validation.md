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
                    ACME startup
                         |
                         | Read caa.conf
                         | dns.class + dns.settings.*
                         v
              +=======================+
              | CAADNSClientLoader    |
              +=======================+
                         |
                         | Load configured implementation
                         v
              +=======================+
              | CAADNSClientProvider  |  Provider SPI
              | open(config)          |
              +=======================+
                         |
                         | Creates
                         v
              +=======================+
              | CAADNSClient          |  Common DNS interface
              +=======================+
                         ^
                         | Uses
              +=======================+
              | DefaultCAAValidator   |
              | Discovery and policy  |
              +=======================+
                         ^
                         |
              +=======================+
              | CAAIssuanceGate       |
              +=======================+
                         ^
                         |
              ACME finalization flow


Optional implementations of the provider and client:

+===========================+   +===========================+
| dnsjava adapter           |   | libunbound adapter        |
|                           |   |                           |
| Java DNS message handling |   | Java adapter + JNI bridge |
|                           |   |            |              |
|                           |   |            v              |
|                           |   | Native libunbound         |
+===========================+   +===========================+
              |                              |
              v                              v
+===========================+   +===========================+
| Configured DNS resolver   |   | Upstream DNS              |
| Separate process/service  |   | infrastructure            |
+===========================+   +===========================+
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
