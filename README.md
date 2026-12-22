<p align="center">
  <img src="assets/banner.svg" alt="Awesome Machine Identity & Service Access Banner" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome-Machine-Identity-Service-Access

## 🌐 Top Machine Identity & Service Access Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Workload Identity (SPIFFE/SPIRE), Zero-Trust Infrastructure Access, Dynamic Secrets, OIDC Federation & Non-Human Identity (NHI) Governance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Machine Identity & Service Access**. These systems authenticate, authorize, and audit non-human identities—including microservices, Kubernetes pods, CI/CD runners, AI agents, service principals, and virtual machines—replacing static API keys and long-lived credentials with short-lived cryptographic X.509/JWT SVIDs, OIDC workload identity federation, dynamic database credentials, and zero-trust mTLS tunnels.



**Examples** include Databricks Service Principals, Okta, Microsoft Entra ID (Workload ID), CyberArk, Teleport, StrongDM, HashiCorp Vault, Akeyless, BeyondTrust, and Saviynt (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for cryptographic workload attestation (SPIFFE & SPIRE), zero-trust infrastructure access planes (Teleport Community Edition, OpenZiti, Pomerium, Warpgate, Boundary), self-hosted secrets and dynamic credential engines (OpenBao, Infisical, Vault), and automated PKI certificate lifecycle managers (cert-manager, Step-CA) — ideal for platform security engineers, DevSecOps teams, and zero-trust architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

- [🤝 How to Contribute](#-how-to-contribute)

- [⭐ Star History](#-star-history)

- [💖 Support](#-support)

- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Machine Identity Management market is estimated at **$2.64B–$4.70B in 2026** (growing at ~11%–15.8% CAGR), propelled by zero-trust adoption, ephemeral cloud workloads, and the surge of non-human and AI agent identities. The sector is **moderately fragmented**—spanning cloud hyperscalers and specialized pure-play vendors—while undergoing active consolidation as major cybersecurity platforms acquire niche secrets, PKI, and PAM providers.



## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Microsoft Entra ID (Workload ID & Managed Identities)](https://microsoft.com)** | Cloud identity platform eliminating hardcoded secrets via Azure Managed Identities, service principals, and OIDC federated credentials for GitHub Actions and Kubernetes. | $3/workload identity/mo (Workload ID Premium) | Free forever (included with Azure/Power Platform): create/manage workload identities, Managed Identities, OIDC federation, 7-day sign-in log retention | $331.84B annual revenue (FY26) |
| **[Databricks Service Principals (Unity Catalog)](https://databricks.com)** | Non-human machine identities governed via OAuth M2M tokens and Unity Catalog RBAC for automated CI/CD jobs, pipelines, and API access across workspaces. | ~$0.07–$0.22+/DBU (consumption-based DBU pricing + cloud infra) | Free forever (Free Edition: 1 2X-Small SQL warehouse, 5 concurrent job tasks, serverless notebooks only, daily/monthly fair-use quotas); 28-day business trial ($400 credits) | $236B valuation ($8B+ revenue run-rate) |
| **[CyberArk (Conjur Cloud & Secrets Manager)](https://cyberark.com)** | Enterprise Privileged Access Management (PAM) and machine identity security platform governing secrets, certificates, and dynamic credentials across DevOps pipelines. | ~$16,000–$20,000+/yr (quote-based, licensed per workload identity package) | No self-service SaaS trial (sales-led PoC only); Conjur OSS is free forever (self-hosted, no enterprise SaaS tooling/support) | ~$25B valuation (acquired by Palo Alto Networks; ~$1.36B revenue) |
| **[HashiCorp Vault (HCP Vault Dedicated)](https://hashicorp.com)** | Managed secrets management and encryption engine providing dynamic short-lived database/cloud credentials, PKI certificates, and workload identity brokering. | Dev tier ~$0.62/cluster/hr (~$45/mo); Production Essentials ~$1.58/cluster/hr + ~$73/client/mo | No permanent free SaaS tier; $500 trial credit for new HCP accounts (Dev cluster capped at 25 clients, no SLA) | $6.4B valuation (acquired by IBM; ~$583M–$650M pre-acquisition revenue) |
| **[Saviynt](https://saviynt.com)** | Converged Identity Governance and Administration (IGA) platform providing discovery, lifecycle management, and least-privilege controls for non-human identities. | ~$15–$25/user/identity/mo (~$50–$333/user/yr, quote-based) | No public self-serve free trial; sales-led PoC evaluation only | ~$3B valuation (Series B led by KKR) |
| **[Okta (Workload Identity & Machine-to-Machine)](https://okta.com)** | Enterprise identity cloud offering OAuth 2.0 client credentials, API Access Management, and machine-to-machine authentication policies. | Workforce Identity starts at $6/user/mo ($1,500/yr min); Auth0 CIAM starts at ~$150/mo | 30-day free trial (Workforce Identity); Integrator Free Plan capped at 100 auths/min | $2.9B annual revenue (FY26) |
| **[BeyondTrust](https://beyondtrust.com)** | Enterprise Privileged Access Management and endpoint privilege security suite automating credential rotation and service account governance. | Password Safe ~$800–$1,200/account/yr; Endpoint Privilege Manager ~$40–$75/endpoint/yr (SMB avg ~$18,000/yr) | 14–30 day sales-provisioned free trial / PoC (capped active sessions, jump clients, and managed assets) | ~$300M–$350M+ annual revenue (PE-backed by Clearlake Capital) |
| **[Teleport Enterprise](https://goteleport.com)** | Identity-native infrastructure access plane unifying SSH, Kubernetes, databases, internal web apps, and Machine ID cryptographic certificates without static keys. | Quote-based by Monthly Active Users (MAUs) & Protected Resources (TPRs); enterprise contracts typically several thousand $/yr | 14–30 day cloud free trial; Community Edition is free forever (self-hosted, lacks Enterprise SSO/FedRAMP/SLAs) | $1.1B valuation (Series C) |
| **[StrongDM](https://strongdm.com)** | Zero-trust Privileged Access Management proxy granting humans and service accounts auditable, just-in-time access to databases, servers, and clusters. | Starts at ~$50/user/mo (10–20 user minimums; mid-market contracts ~$25,000+/yr) | 14-day free trial / PoC (sales-coordinated) | ~$270M valuation (Series C; acquired by Delinea; ~$16M–$38M est. revenue) |
| **[Akeyless](https://akeyless.io)** | SaaS-based Unified Secrets Management and Zero-Trust Machine Identity platform powered by Distributed Fragments Cryptography (DFC) and universal OIDC federation. | Starts at $0 (Free tier); Paid/Enterprise is custom usage-based (per client, connector, cert, and txn) | Free forever: 5 clients, 500 static secrets, 5 dynamic secrets, 5 rotated secrets, 1 connector, 1,000 daily KMS txns, 5 certs, 3-day audit logs | ~$220M–$275M+ valuation (~$16M–$18M est. revenue) |



## 🛠️ Open-Source GitHub Projects



- **[Istio (`istio/istio`)](https://github.com/istio/istio)** [![GitHub stars](https://img.shields.io/github/stars/istio/istio?style=social&color=white)](https://github.com/istio/istio/stargazers)  

  CNCF graduated service mesh providing SPIFFE-compliant cryptographic workload identities, automatic mTLS, and fine-grained service-to-service authorization policies.



- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  

  CNCF open-source Identity and Access Management server supporting OAuth 2.0 Client Credentials, Signed JWT service accounts, token exchange, and dynamic client registration.



- **[Vault (`hashicorp/vault`)](https://github.com/hashicorp/vault)** [![GitHub stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  

  Foundational BSL-licensed secrets and identity broker automating dynamic credential leases across PostgreSQL, MySQL, AWS, GCP, Azure, and Kubernetes.



- **[Infisical (`Infisical/infisical`)](https://github.com/Infisical/infisical)** [![GitHub stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  

  Open-source secrets management, internal PKI, and machine identity platform supporting Universal Auth, Kubernetes/AWS/OIDC native auth, and dynamic database leases.



- **[Authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![GitHub stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  

  Self-hosted open-source Identity Provider supporting OAuth2/OIDC machine service accounts, proxy outpost auth, and LDAP.



- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  

  Open-source zero-trust infrastructure access plane featuring Teleport Machine ID (`tbot`) to issue short-lived SSH and X.509 certificates to CI/CD runners and microservices.



- **[Ory Hydra (`ory/hydra`)](https://github.com/ory/hydra)** [![GitHub stars](https://img.shields.io/github/stars/ory/hydra?style=social&color=white)](https://github.com/ory/hydra/stargazers)  

  Cloud-native open-source OAuth 2.0 and OpenID Connect server engineered for high-throughput machine-to-machine client credentials and mTLS-bound access tokens.



- **[cert-manager (`cert-manager/cert-manager`)](https://github.com/cert-manager/cert-manager)** [![GitHub stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers)  

  CNCF graduated Kubernetes controller automating the issuance, rotation, and renewal of X.509 machine certificates from Let's Encrypt, Vault/OpenBao, Venafi, and private CAs.



- **[Linkerd (`linkerd/linkerd2`)](https://github.com/linkerd/linkerd2)** [![GitHub stars](https://img.shields.io/github/stars/linkerd/linkerd2?style=social&color=white)](https://github.com/linkerd/linkerd2/stargazers)  

  CNCF graduated ultralight service mesh providing zero-config automatic mTLS and cryptographic workload identity for Kubernetes pods.



- **[Dex (`dexidp/dex`)](https://github.com/dexidp/dex)** [![GitHub stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers)  

  CNCF sandbox federated OpenID Connect (OIDC) provider bridging upstream identity providers with Kubernetes clusters and machine service accounts.



- **[OpenBao (`openbao/openbao`)](https://github.com/openbao/openbao)** [![GitHub stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  

  Linux Foundation MPL-2.0 open-source fork of HashiCorp Vault providing dynamic secrets generation, AppRole/Kubernetes/JWT machine auth, PKI, and transit encryption.



- **[Smallstep Step-CA (`smallstep/certificates`)](https://github.com/smallstep/certificates)** [![GitHub stars](https://img.shields.io/github/stars/smallstep/certificates?style=social&color=white)](https://github.com/smallstep/certificates/stargazers)  

  Apache-2.0 private Certificate Authority and ACME/OIDC server automating short-lived X.509 TLS and SSH certificates for containers, VMs, and microservices.



- **[Warpgate (`warp-tech/warpgate`)](https://github.com/warp-tech/warpgate)** [![GitHub stars](https://img.shields.io/github/stars/warp-tech/warpgate?style=social&color=white)](https://github.com/warp-tech/warpgate/stargazers)  

  Smart, lightweight Rust bastion host and protocol-aware proxy (SSH, HTTPS, MySQL, PostgreSQL) requiring zero client software and recording full audit sessions.



- **[External Secrets Operator (`external-secrets/external-secrets`)](https://github.com/external-secrets/external-secrets)** [![GitHub stars](https://img.shields.io/github/stars/external-secrets/external-secrets?style=social&color=white)](https://github.com/external-secrets/external-secrets/stargazers)  

  CNCF sandbox Kubernetes operator securely synchronizing machine credentials and rotated secrets from OpenBao, Vault, AWS Secrets Manager, and Infisical into K8s Secrets.



- **[Sigstore Cosign (`sigstore/cosign`)](https://github.com/sigstore/cosign)** [![GitHub stars](https://img.shields.io/github/stars/sigstore/cosign?style=social&color=white)](https://github.com/sigstore/cosign/stargazers)  

  Keyless OIDC-backed cryptographic signing and verification of machine artifacts, containers, and CI/CD builds.



- **[Pomerium (`pomerium/pomerium`)](https://github.com/pomerium/pomerium)** [![GitHub stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  

  Open-source identity-aware access proxy enforcing continuous OIDC/JWT policy verification and mTLS device/service authentication for internal services and APIs.



- **[OpenZiti (`openziti/ziti`)](https://github.com/openziti/ziti)** [![GitHub stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  

  Apache-2.0 programmable zero-trust overlay network and SDK embedding mutual TLS (mTLS) cryptographic machine identity directly into applications with zero open inbound ports.



- **[HashiCorp Boundary (`hashicorp/boundary`)](https://github.com/hashicorp/boundary)** [![GitHub stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  

  Open-source identity-based access management controller providing dynamic session brokering to private hosts and services without exposing network credentials.



- **[SPIFFE & SPIRE (`spiffe/spire`)](https://github.com/spiffe/spire)** [![GitHub stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  

  CNCF graduated open-source workload identity control plane issuing short-lived, cryptographically verifiable X.509 and JWT SVIDs to services via hardware/platform attestation.



- **[Conjur Open Source (`cyberark/conjur`)](https://github.com/cyberark/conjur)** [![GitHub stars](https://img.shields.io/github/stars/cyberark/conjur?style=social&color=white)](https://github.com/cyberark/conjur/stargazers)  

  Apache-2.0 secrets management and machine identity authorization engine providing declarative RBAC policies for containers, CI/CD pipelines, and cloud workloads.



- **[Tornjak (`spiffe/tornjak`)](https://github.com/spiffe/tornjak)** [![GitHub stars](https://img.shields.io/github/stars/spiffe/tornjak?style=social&color=white)](https://github.com/spiffe/tornjak/stargazers)  

  Open-source management plane and web UI providing centralized visibility, registration entry management, and federation controls across SPIRE server deployments.



**Frameworks for building custom systems**: Combine **SPIFFE & SPIRE** (for cryptographic workload attestation) with **OpenBao / Infisical** (for dynamic short-lived database & cloud secrets), **cert-manager / Step-CA** (for automated X.509 mTLS rotation), and **Teleport Community Edition / Pomerium** for a complete, zero-secret machine identity and service access plane.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.


## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Machine-Identity-Service-Access&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Machine-Identity-Service-Access&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Machine-Identity-Service-Access**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new tools or updates
- 📢 **Share** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
