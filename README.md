# Awesome-Machine-Identity-Service-Access

# Top Machine Identity & Service Access Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Workload Identity (SPIFFE/SPIRE), Zero-Trust Infrastructure Access, Dynamic Secrets, OIDC Federation & Non-Human Identity (NHI) Governance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Machine Identity & Service Access**. These systems authenticate, authorize, and audit non-human identities—including microservices, Kubernetes pods, CI/CD runners, AI agents, service principals, and virtual machines—replacing static API keys and long-lived credentials with short-lived cryptographic X.509/JWT SVIDs, OIDC workload identity federation, dynamic database credentials, and zero-trust mTLS tunnels.

**Examples** include Databricks Service Principals, Okta, Microsoft Entra ID (Workload ID), CyberArk, Teleport, StrongDM, HashiCorp Vault, Akeyless, BeyondTrust, and Saviynt (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for cryptographic workload attestation (SPIFFE & SPIRE), zero-trust infrastructure access planes (Teleport Community Edition, OpenZiti, Pomerium, Warpgate, Boundary), self-hosted secrets and dynamic credential engines (OpenBao, Infisical, Vault), and automated PKI certificate lifecycle managers (cert-manager, Step-CA) — ideal for platform security engineers, DevSecOps teams, and zero-trust architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Service Principals (Unity Catalog)](https://databricks.com)**  
  Non-human machine identities governed via OAuth M2M tokens and Unity Catalog RBAC for automated CI/CD jobs, pipelines, and API access across workspaces.

- **[Okta (Workload Identity & Machine-to-Machine)](https://okta.com)**  
  Enterprise identity cloud offering OAuth 2.0 client credentials, API Access Management, and machine-to-machine authentication policies.

- **[Microsoft Entra ID (Workload ID & Managed Identities)](https://microsoft.com)**  
  Cloud identity platform eliminating hardcoded secrets via Azure Managed Identities, service principals, and OIDC federated credentials for GitHub Actions and Kubernetes.

- **[CyberArk (Conjur Cloud & Secrets Manager)](https://cyberark.com)**  
  Enterprise Privileged Access Management (PAM) and machine identity security platform governing secrets, certificates, and dynamic credentials across DevOps pipelines.

- **[Teleport Enterprise](https://goteleport.com)**  
  Identity-native infrastructure access plane unifying SSH, Kubernetes, databases, internal web apps, and Machine ID cryptographic certificates without static keys.

- **[StrongDM](https://strongdm.com)**  
  Zero-trust Privileged Access Management proxy granting humans and service accounts auditable, just-in-time access to databases, servers, and clusters.

- **[HashiCorp Vault (HCP Vault Dedicated)](https://hashicorp.com)**  
  Managed secrets management and encryption engine providing dynamic short-lived database/cloud credentials, PKI certificates, and workload identity brokering.

- **[Akeyless](https://akeyless.io)**  
  SaaS-based Unified Secrets Management and Zero-Trust Machine Identity platform powered by Distributed Fragments Cryptography (DFC) and universal OIDC federation.

- **[BeyondTrust](https://beyondtrust.com)**  
  Enterprise Privileged Access Management and endpoint privilege security suite automating credential rotation and service account governance.

- **[Saviynt](https://saviynt.com)**  
  Converged Identity Governance and Administration (IGA) platform providing discovery, lifecycle management, and least-privilege controls for non-human identities.

## Open-Source GitHub Projects

- **[SPIFFE & SPIRE (`spiffe/spire`)](https://github.com)**  
  CNCF graduated open-source workload identity control plane issuing short-lived, cryptographically verifiable X.509 and JWT SVIDs to services via hardware/platform attestation.

- **[OpenBao (`openbao/openbao`)](https://github.com)**  
  Linux Foundation MPL-2.0 open-source fork of HashiCorp Vault providing dynamic secrets generation, AppRole/Kubernetes/JWT machine auth, PKI, and transit encryption.

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com)**  
  Open-source zero-trust infrastructure access plane featuring Teleport Machine ID (`tbot`) to issue short-lived SSH and X.509 certificates to CI/CD runners and microservices.

- **[Infisical (`Infisical/infisical`)](https://github.com)**  
  Open-source secrets management, internal PKI, and machine identity platform supporting Universal Auth, Kubernetes/AWS/OIDC native auth, and dynamic database leases.

- **[cert-manager (`cert-manager/cert-manager`)](https://github.com)**  
  CNCF graduated Kubernetes controller automating the issuance, rotation, and renewal of X.509 machine certificates from Let's Encrypt, Vault/OpenBao, Venafi, and private CAs.

- **[Smallstep Step-CA (`smallstep/certificates`)](https://github.com)**  
  Apache-2.0 private Certificate Authority and ACME/OIDC server automating short-lived X.509 TLS and SSH certificates for containers, VMs, and microservices.

- **[OpenZiti (`openziti/ziti`)](https://github.com)**  
  Apache-2.0 programmable zero-trust overlay network and SDK embedding mutual TLS (mTLS) cryptographic machine identity directly into applications with zero open inbound ports.

- **[Pomerium (`pomerium/pomerium`)](https://github.com)**  
  Open-source identity-aware access proxy enforcing continuous OIDC/JWT policy verification and mTLS device/service authentication for internal services and APIs.

- **[HashiCorp Boundary (`hashicorp/boundary`)](https://github.com)**  
  Open-source identity-based access management controller providing dynamic session brokering to private hosts and services without exposing network credentials.

- **[Warpgate (`warp-tech/warpgate`)](https://github.com)**  
  Smart, lightweight Rust bastion host and protocol-aware proxy (SSH, HTTPS, MySQL, PostgreSQL) requiring zero client software and recording full audit sessions.

- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  
  CNCF open-source Identity and Access Management server supporting OAuth 2.0 Client Credentials, Signed JWT service accounts, token exchange, and dynamic client registration.

- **[Ory Hydra (`ory/hydra`)](https://github.com)**  
  Cloud-native open-source OAuth 2.0 and OpenID Connect server engineered for high-throughput machine-to-machine client credentials and mTLS-bound access tokens.

- **[Vault (`hashicorp/vault`)](https://github.com)**  
  Foundational BSL-licensed secrets and identity broker automating dynamic credential leases across PostgreSQL, MySQL, AWS, GCP, Azure, and Kubernetes.

- **[Conjur Open Source (`cyberark/conjur`)](https://github.com)**  
  Apache-2.0 secrets management and machine identity authorization engine providing declarative RBAC policies for containers, CI/CD pipelines, and cloud workloads.

- **[Tornjak (`spiffe/tornjak`)](https://github.com)**  
  Open-source management plane and web UI providing centralized visibility, registration entry management, and federation controls across SPIRE server deployments.

- **[External Secrets Operator (`external-secrets/external-secrets`)](https://github.com)**  
  CNCF sandbox Kubernetes operator securely synchronizing machine credentials and rotated secrets from OpenBao, Vault, AWS Secrets Manager, and Infisical into K8s Secrets.

- **[Dex (`dexidp/dex`)](https://github.com)**  
  CNCF sandbox federated OpenID Connect (OIDC) provider bridging upstream identity providers with Kubernetes clusters and machine service accounts.

### Additional Strong Open-Source Options

- **[Kube-OIDC-Proxy (`jetstack/kube-oidc-proxy`)](https://github.com)** for authenticating machine and user requests to Kubernetes API servers via OIDC tokens.
- **[Authentik (`goauthentik/authentik`)](https://github.com)** for a self-hosted open-source Identity Provider supporting OAuth2/OIDC machine service accounts, proxy outpost auth, and LDAP.
- **[Cilium Tetragon & Envoy SPIFFE](https://github.com)** for eBPF kernel-level workload identity enforcement and transparent mTLS service mesh authentication.
- **[Sigstore (`sigstore/fulcio` & `sigstore/cosign`)](https://github.com)** for keyless OIDC-backed cryptographic signing and verification of machine artifacts, containers, and CI/CD builds.
- **[1Password / Bitwarden Secrets Manager SDKs (`bitwarden/sdk-sm`)](https://github.com)** for open-source CLI and language SDKs injecting machine secrets into CI/CD and runtime environments.

**Frameworks for building custom systems**: Combine **SPIFFE & SPIRE** (for cryptographic workload attestation) with **OpenBao / Infisical** (for dynamic short-lived database & cloud secrets), **cert-manager / Step-CA** (for automated X.509 mTLS rotation), and **Teleport Community Edition / Pomerium** for a complete, zero-secret machine identity and service access plane.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
