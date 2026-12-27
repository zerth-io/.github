<!-- markdownlint-disable MD033 MD041 -->
<div align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="https://raw.githubusercontent.com/zerth-io/.github/main/assets/zerth-white.svg" />
    <source
      media="(prefers-color-scheme: light)"
      srcset="https://raw.githubusercontent.com/zerth-io/.github/main/assets/zerth-dark.svg" />
    <img
      alt="Zerth — The Open Source Zero Trust Gateway"
      width="362"
      src="https://raw.githubusercontent.com/zerth-io/.github/main/assets/zerth-dark.svg" />
  </picture>

  <h3>The Open Source Zero Trust Gateway</h3>
  <p><em>Never trust. Always verify.</em></p>

  <p>
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
    <a href="#project-status"><img src="https://img.shields.io/badge/Status-Early%20Development-orange.svg" alt="Status: Early Development" /></a>
    <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Built%20with-Rust-informational.svg" alt="Built with Rust" /></a>
  </p>
</div>
<!-- markdownlint-enable MD033 MD041 -->

---

## About Zerth

**[Zerth](https://zerth.io)** is a standalone, open-source **Zero Trust Gateway** built in **Rust**, designed to secure both **L4** and **L7** traffic.

Modern applications communicate across distributed environments, microservices, and cloud infrastructure. Our mission is to make Zero Trust security accessible, transparent, and practical — securing every request whether it originates outside the network (North–South) or from another internal service (East–West).

## Our Philosophy

Traditional security models rely on network boundaries ("castle-and-moat"). Once a single service or credential inside the network is compromised, attackers can move laterally across internal services.

Trust should never be implicit. Zerth removes implicit network trust by treating every request as untrusted until its cryptographic identity, message integrity, and authorization policy have been verified — whether traffic comes from the public internet or an internal microservice.

## Architecture & Planned Capabilities

```mermaid
flowchart LR
    C["Client / Workload Pod"] -->|"Ingress TLS + SNI"| Q["Zerth Gateway (RFC 9421 PoP + x-authz + Rate Limits)"]
    Q <-->|"Egress mTLS"| B["Internal Backend Services"]
```

- **Transport Security (L4 TLS + SNI & Egress mTLS):** Dynamic SNI certificate selection on ingress and mandatory Mutual TLS (`mTLS`) on egress so backends reject traffic that bypasses Zerth.
- **Proof-of-Possession Authentication ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421) & [RFC 9530](https://www.rfc-editor.org/rfc/rfc9530)):** Asymmetric HTTP Message Signatures (`Ed25519`, `ECDSA P-256`, `RSA`) bound to per-request nonces, freshness windows, and constant-time `Content-Digest` body verification before forwarding bytes upstream.
- **Stateless Workload Identity:** Kubernetes projected ServiceAccount token exchange into key-bound Session JWTs verified locally against cached JWKS — zero per-request identity-provider calls on the hot path.
- **Declarative OpenAPI Authorization (`x-authz`):** Layered Scopes, RBAC, ABAC (path/query/claim checks), rate limits, and optional fail-closed external authorizers.
- **High-Performance Rust Runtime:** Lock-free hot reloads, single-flight caching, sandboxed Lua extensions, and OpenTelemetry tracing/metrics.

## Design Principles

- 🔐 **Zero Trust by design** — Verify every request regardless of its network origin.
- 🪪 **Identity-first security** — Make access decisions based on cryptographically verified identities.
- 🌐 **Unified traffic protection** — Secure both North–South and East–West communication.
- ⚡ **Performance** — Built in Rust for low-latency, memory-safe traffic processing.
- 🧩 **Standalone architecture** — Minimize external runtime dependencies on the request hot path.
- 🌍 **Open source** — Build transparent, auditable, community-driven security infrastructure.

## Project Status

> [!NOTE]
> **🚧 Early Development:** Zerth's architecture and MVP scope are actively being refined. Zerth is not yet production-ready.

## Contact

- 🌐 **Website:** [zerth.io](https://zerth.io)
- 💬 **Questions and feedback:** [hello@zerth.io](mailto:hello@zerth.io)
- 🛡️ **Security:** Please report vulnerabilities privately to [security@zerth.io](mailto:security@zerth.io), never in a public GitHub issue.
- 🤝 **Conduct:** [conduct@zerth.io](mailto:conduct@zerth.io)

---

<!-- markdownlint-disable MD033 -->
<div align="center">

**Zerth — Never trust. Always verify.**

</div>
<!-- markdownlint-enable MD033 -->
