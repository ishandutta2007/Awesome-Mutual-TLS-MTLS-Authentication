# Awesome-Mutual-TLS-MTLS-Authentication

# Top Mutual TLS (mTLS) Authentication Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Client Certificate Lifecycle, Private PKI & Self-Hosted Certificate Authorities*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mutual TLS (mTLS) Authentication**. These tools establish bidirectional cryptographic trust—both client and server present certificates and verify each other's identity—replacing shared secrets and bearer tokens with short-lived, identity-bound credentials that cannot be replayed if intercepted.

**Examples** include Cloudflare Client Certificates, Smallstep, Venafi/CyberArk, Keyfactor, DigiCert, Sectigo, AWS Private CA, HashiCorp Vault PKI, Teleport, Okta, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence**, led by **Smallstep's `step` and `step-ca`**—an open-source online CA with OAuth/OIDC provisioners that makes obtaining personal mTLS certificates as easy as Let's Encrypt, with automatic renewal built in . **HashiCorp Vault's PKI secrets engine** generates X.509 certificates from a CA you control, with Vault Agent sidecars managing the full lifecycle and renewing before expiry . **Teleport** uses mTLS and certificate auth to eliminate VPNs and static credentials, multiplexing connections over a single port . The gap versus SaaS is **managed enterprise PKI governance**—Venafi/CyberArk and Keyfactor provide discovery, policy enforcement, and FIPS-hardened builds across multi-cloud Kubernetes environments .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Client Certificates](https://developers.cloudflare.com/ssl/client-certs/)**  
  **mTLS for any hostname**—validate client certificates against account-level CAs, then enforce with WAF custom rules or API Shield . **Cloudflare-managed CA** is the default; you can also generate your own private key and CSR . **Enforcement**: mTLS is verified in the Cloudflare WAF phase using `cf.tls_*` dynamic fields—create a WAF Custom Rule with action Block to reject requests without valid certificates . **Best for**: Cloudflare customers wanting mTLS at the edge without operating a CA.

- **[DigiCert ONE Client Authentication Certificates](https://docs.digicert.com/)**  
  **mTLS for DigiCert ONE APIs**—required for Software Trust Manager signing operations, Device Trust Manager production issuance, and Content Trust Manager document signing . **Request flow**: generate CSR with OpenSSL, POST to `/account/api/v1/client-auth-certificate`, extract `x509_cert`, package as PKCS#12, test with `--cert` flag . **Best for**: organizations already on DigiCert ONE needing mTLS for high-security API operations.

- **[Sectigo Private CA](https://www.sectigo.com/)**  
  **Critical industry shift**: Sectigo is **deprecating the Client Authentication EKU from publicly trusted SSL/TLS certificates**—eIDAS QWAC certificates lose it April 7, 2025; default removal October 14, 2025; permanent removal February 10, 2027 . **No exceptions will be granted**. Sectigo recommends migrating mTLS use cases to **Private CA** solutions where you control issuance policies including Client Authentication EKU . **Best for**: organizations needing to migrate mTLS off publicly trusted certificates before the 2027 deadline.

- **[AWS Private CA](https://aws.amazon.com/privateca/)**  
  **Issue client certificates with TLS Client Authentication EKU** for CloudFront origin mTLS—use `EndEntityClientAuthCertificate` template, then import into ACM in `us-east-1` . **Critical limitation**: **ACM automatic renewal does not apply to imported certificates**—you are responsible for monitoring expiration and importing renewed certificates before expiry . **Certificate requirements**: PEM format, max chain depth 3, max chain size 64 KB, max private key size 5 KB, RSA 2048 or ECDSA P-256 . **Best for**: AWS-native teams needing private CA-issued client certificates for CloudFront origin mTLS.

- **[Venafi/CyberArk Certificate Manager](https://www.venafi.com/)**  
  **Enterprise machine identity management**—Venafi Trust Protection Platform 25.1 provides discovery, enrollment, provisioning, and lifecycle management for certificates and keys . **Certificate Manager for Kubernetes** (formerly Venafi TLS Protect) monitors cert-manager health, discovers SPIFFE/SVID/mTLS/TLS certificates including those not issued by cert-manager, and enforces standardized policies across multi-cloud clusters . **FIPS 140-2 compliant** signed and scanned builds available . **Best for**: enterprises needing discovery and governance of mTLS certificates across complex Kubernetes and multi-cloud estates.

- **[Keyfactor](https://www.keyfactor.com/)**  
  **Post-quantum mTLS interoperability**—EJBCA 9.3 with Bouncy Castle 1.80 and OpenSSL 3.5 supports **ML-DSA certificates for mTLS authentication** and **ML-KEM key exchange** . **Tested**: EJBCA-issued ML-DSA certs validated in OpenSSL; mTLS authenticated with PQC certificates between OpenSSL and Bouncy Castle . **Certificate Lifecycle Management**: PQC-enabled CSR generation, issuance, validation, CRL/OCSP revocation, CMP, and ACME . **Best for**: organizations planning crypto-agile migration to post-quantum mTLS.

- **[Okta mTLS Client Authentication](https://developer.okta.com/)**  
  **Self-service Early Access**—binds access tokens to the client TLS certificate via `self_signed_tls_client_auth` . **How it works**: present X.509 certificate during TLS handshake; Okta validates against registered JWKSet; issues token with `cnf.x5t#S256` claim containing certificate thumbprint . **Critical requirement**: resource server must compare thumbprint against token's `cnf.x5t#S256` and reject missing/mismatched certificates—**validating token signature alone is not sufficient** . **Limitations**: cannot use implicit or password grant types; DPoP cannot be enabled . **Best for**: Okta customers wanting certificate-bound access tokens to prevent token replay.

## Open-Source GitHub Projects

- **[Smallstep step-ca](https://github.com/smallstep/certificates)**  
  **Open-source online CA** designed to make internal mTLS as easy as Let's Encrypt . **OAuth/OIDC provisioners**: `step v0.9.0` adds OpenID Connect authentication—developers obtain **personal certificates via existing SSO providers** instead of SSH-and-curl workarounds . **Bootstrap helpers**: `ca.BootstrapClient`, `ca.BootstrapServer`, `ca.BootstrapListener` automatically configure mTLS with certificate rotation after 2/3 of lifetime . **Use case**: every entity in your infrastructure can obtain a valid certificate, enabling mutual authentication for every connection . **Best for**: teams wanting an open-source internal CA with SSO-integrated personal certificates and automatic renewal—no proprietary PKI required.

- **[HashiCorp Vault PKI Secrets Engine](https://github.com/hashicorp/vault)**  
  **Generate X.509 certificates from a CA you control**—Vault acts as root and intermediate CA, issuing certificates to services . **Vault Agent sidecar**: each service communicates with its own Vault Agent, which authenticates via AppRole, receives a token with capabilities to request/renew TLS certificates, writes secrets to files via templates, and signals services to reload on renewal . **Least privilege**: each service can request certificates only for its own common name—Vault prevents requests for names outside the role configuration . **Security model**: rogue service cannot impersonate another even with spoofed certificate; mTLS encrypts service data in transit . **Best for**: teams already on Vault wanting mTLS with automated certificate lifecycle and least-privilege issuance.

- **[Teleport](https://github.com/gravitational/teleport)**  
  **Secretless application access without VPNs**—multiplexes all connections to all apps and services on a **single public-facing port** using mTLS and certificate auth . **Zero trust**: access granted based on identity and authorization of the individual, with actions preserved via session recording . **Eliminates static credentials**: users and services authenticate through physical-world attributes—biometrics for humans, secure enclaves for machines . **Per-session MFA** for critical resources . **Best for**: teams wanting to replace VPNs with identity-based mTLS access and session-level audit trails.

- **[peerlink](https://pkg.go.dev/github.com/nfltr/link/peerlink)**  
  **Go library for mutual TLS with certificate-named peers**—example shows both ends presenting certificates of one CA, listener verifying dialer's certificate, and `link.CertAuth` naming the peer by its certificate CommonName (e.g., "client") . **TLS 1.3 minimum**; uses `tls.RequireAndVerifyClientCert` . **Best for**: Go developers wanting a lightweight mTLS peer authentication library with certificate-based identity naming.

- **[certs (Go package)](https://pkg.go.dev/)**  
  **Certificate generation and management helpers** for server transports—issues and rotates TLS material for listeners . **mTLS routines**: `MtlsC2ImplantGenerateECCCertificate`, `MtlsC2ServerGenerateECCCertificate`, `OperatorClientGenerateCertificate`, `OperatorClientGetCertificate` . **ACME integration**: `GetACMEManager` for automatic certificate issuance . **Best for**: Go developers wanting reusable certificate generation/rotation helpers for mTLS listeners and clients.

### Additional Strong Open-Source Options

- **cert-manager** — Kubernetes-native certificate management with automatic issuance and renewal from various CAs including Vault, ACME, and private CAs. **Best for**: Kubernetes teams wanting automated mTLS certificate lifecycle without manual CSR handling.
- **SPIFFE/SPIRE** — CNCF-graduated identity framework issuing SVIDs (SPIFFE Verifiable Identity Documents) for mTLS between workloads. **Best for**: platform teams wanting cryptographic workload identity across clusters and clouds.

**Frameworks for building custom systems**: For an **open-source internal CA with SSO-integrated personal certificates**, **Smallstep step-ca** provides OAuth/OIDC provisioners and bootstrap helpers with automatic rotation . For **Vault-native mTLS with sidecar-managed lifecycle**, **Vault PKI secrets engine** issues certificates with least-privilege naming and Vault Agent handles renewal . For **replacing VPNs with identity-based mTLS access**, **Teleport** multiplexes connections over one port with session recording . For **Go-native mTLS peer authentication**, **peerlink** provides certificate-named peers with TLS 1.3 . **No open-source project matches Venafi/CyberArk's enterprise discovery across multi-cloud Kubernetes** or **Keyfactor's post-quantum mTLS interoperability testing** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Publicly trusted certificates are losing Client Authentication EKU**: Sectigo is **deprecating the Client Authentication EKU from publicly trusted SSL/TLS certificates**—eIDAS QWAC certificates lose it April 7, 2025; default removal October 14, 2025; permanent removal February 10, 2027 . **No exceptions will be granted**. If you use publicly trusted certificates for mTLS, migrate to a **Private CA** before the deadline .
- **AWS Private CA client certificates require manual renewal**: ACM automatic renewal **does not apply** to imported certificates used for CloudFront origin mTLS—you must monitor expiration and import renewed certificates before expiry .
- **Okta mTLS requires resource-server thumbprint validation**: The token's `cnf.x5t#S256` claim contains the certificate thumbprint, but the **resource server must compare it** and reject missing/mismatched certificates. Validating the token's signature or active status alone is **not sufficient**—anyone who obtains the token can use it without the certificate .
- **Vault PKI least privilege is enforced by role configuration**: Each service can request certificates only for its own common name—Vault prevents requests for names outside the allowed names in the PKI secrets engine role configuration .
- **Smallstep's OAuth/OIDC provisioners solve the personal certificate problem**: The right way to connect to an mTLS service is with a personal certificate, but obtaining one was historically unreasonable for most developers. `step v0.9.0` makes it easy via existing SSO providers .

---

**Made for security engineers, platform teams, and architects evaluating mutual TLS authentication and certificate lifecycle infrastructure.**  
Let's make mTLS choices more open, lifecycle-aware, and honestly scoped.
