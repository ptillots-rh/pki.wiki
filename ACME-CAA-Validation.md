# Deployment Topology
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

# Component Boundaries
```text
pki-acme: included in default builds
+====================================================+
| ACMEOrderServlet.finalizeOrder()                    |
|     |                                              |
|     +--> Validate CSR                              |
|     +--> CAAIssuanceGate                            |
|     |        |                                     |
|     |        v                                     |
|     |    DefaultCAAValidator                       |
|     |        |                                     |
|     |        v                                     |
|     |    CAADNSClient interface                     |
|     |                                              |
|     +--> Invoke configured issuer, if permitted     |
+====================================================+
               |
               | Provider selected through caa.conf
               v
Optional adapters: either, both, or neither installed
+=======================+  +=========================+
| dnsjava adapter       |  | libunbound adapter       |
| Java JAR              |  | Java JAR + JNI bridge   |
+=======================+  +=========================+
```

# DNSSEC Alternatives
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
