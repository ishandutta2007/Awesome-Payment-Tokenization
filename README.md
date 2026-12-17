# Awesome Payment Tokenization

<div align="center">

![Banner](assets/banner.svg)

</div>

<div align="center">

<!-- Left badges -->
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>

<!-- Right badge -->
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

---

## 📊 Sector Overview & Market Dynamics

The **payment tokenization market** is estimated at **$2.8–3.5B ARR** (2026), growing at ~18% CAGR driven by PCI DSS 4.0 mandates, network token adoption (VTS/MDES), and card-on-file/recurring billing expansion. The sector is **moderately concentrated**—the top 5 vendors (Stripe, Adyen, Checkout.com, Braintree, VGS) capture ~55% of enterprise volume, but a long tail of specialized vaults (Basis Theory, Skyflow, Evervault, Hyperswitch) and open-source options keeps the market **fragmented at the mid-market/SMB tier**. No single "winner-take-all" dynamic exists due to multi-processor orchestration needs and regulatory data residency requirements.

---

## 🏢 SaaS / Hosted Platforms

| # | Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Type |
|---|---------|-------------------------|---------------------------|----------------------------------|------|
| 1 | **[Stripe Network Tokens](https://stripe.com/)** | Included in Stripe fees (2.9% + $0.30/card-present; 3.4% + $0.30/card-not-present); no separate tokenization fee | **No free tier** – Network Tokens is an account-feature-gated (limited access) product; requires live Stripe account and feature enablement request | **~$65B valuation** (2024 secondary); ~$14B ARR (2024) | Network Token Provisioning |
| 2 | **[Adyen Network Tokenization](https://www.adyen.com/)** | Included in Adyen processing fees (~€0.11 + interchange per txn); no separate tokenization SKU | **No free tier** – Requires Adyen merchant account; network token provisioning enabled per merchant onboarding | **~€45B market cap** (2024); ~€1.3B net revenue (FY2024) | Network Token Provisioning |
| 3 | **[Checkout.com](https://www.checkout.com/)** | Custom enterprise pricing; starts ~**$50K/year** minimum commitment for tokenization + vault | **No free tier** – 30-day sandbox trial only (test cards, no live traffic); production requires contract | **~$40B valuation** (2021 peak); ~$1B+ ARR (est. 2024) | Network Token + Vault |
| 4 | **[Braintree (PayPal)](https://www.braintree.com/)** | 2.9% + $0.30/transaction (US); vault/tokenization included at no extra cost | **Free sandbox** (unlimited test transactions); **no production free tier** – pay-as-you-go from first live txn | **Part of PayPal** ($75B market cap, $31B revenue FY2024) | Gateway + Vault |
| 5 | **[Very Good Security (VGS)](https://www.verygoodsecurity.com/)** | **$2,500/month** starting (Vault Core); usage-based above 1M tokens/month ($0.0015/token) | **Free tier: 100K tokens/month forever** (Vault Core); 30-day full-feature trial (1M tokens) | **~$1.2B valuation** (Series D 2021); ~$100M+ ARR (est.) | Dedicated Vaulting |
| 6 | **[Basis Theory](https://basistheory.com/)** | **$995/month** (Growth plan: 500K tokens, 5 seats); Enterprise custom | **Free tier: 100K tokens/month forever** (Developer plan); 14-day full-feature trial (500K tokens) | **~$300M valuation** (Series B 2022); ~$20M+ ARR (est.) | Vault + Tokenization |
| 7 | **[Skyflow](https://www.skyflow.com/)** | **$2,000/month** (Starter: 1M records, 5 vaults); usage-based scaling | **Free tier: 100K records/month forever**; 30-day trial (1M records, all features) | **~$500M valuation** (Series B 2022); ~$30M+ ARR (est.) | Data Privacy Vault |
| 8 | **[Pagos](https://www.pagos.com/)** | **$3,000/month** (Growth: network token lifecycle mgmt); custom for enterprise | **No free tier** – 14-day pilot with limited token volume (10K tokens); requires contract for production | **~$150M valuation** (Series A 2023); ~$10M+ ARR (est.) | Network Token Intelligence |
| 9 | **[Spreedly](https://www.spreedly.com/)** | **$500/month** (Core: 10K vaulted cards, 1 gateway); $0.03/card above | **Free tier: 100 vaulted cards forever**; 30-day trial (10K cards, all gateways) | **~$200M valuation** (acquired by Visa 2024?); ~$40M ARR (est.) | Orchestration + Vault |
| 10 | **[Evervault](https://evervault.com/)** | **$499/month** (Team: 1M API calls, 3 domains); $0.0004/call above | **Free tier: 100K API calls/month forever**; 14-day full-feature trial (1M calls) | **~$200M valuation** (Series A 2021); ~$15M+ ARR (est.) | Encryption + Tokenization |
| 11 | **[American Express Token Service](https://www.americanexpress.com/)** | Custom enterprise; typically bundled with Amex merchant agreement | **No free tier** – Amex merchant account required; token service enabled per agreement | **Part of Amex** ($160B market cap, $60B revenue FY2024) | Network Token (Amex-only) |
| 12 | **[Razorpay TokenHQ](https://razorpay.com/)** | **₹4,999/month** (~$60/mo) for 100K tokens; ₹0.05/token above | **Free tier: 10K tokens/month forever** (India only); 30-day trial (100K tokens) | **~$7.5B valuation** (2023); ~$500M+ ARR (est.) | Vault (India-focused) |
| 13 | **[Cybersource (Visa)](https://www.cybersource.com/)** | Custom; ~$0.015/token + gateway fees | **No free tier** – Requires Cybersource merchant account; 30-day sandbox only | **Part of Visa** ($550B market cap, $35B revenue FY2024) | Gateway + Tokenization |
| 14 | **[Worldpay eProtect](https://www.worldpay.com/)** | Custom enterprise pricing | **No free tier** – Merchant account required; sandbox for testing | **Part of FIS** ($90B market cap, $14B revenue FY2024) | Gateway + Tokenization |
| 15 | **[IXOPAY](https://www.ixopay.com/)** | **€995/month** (~$1,080) for 100K transactions; €0.008/txn above | **Free tier: 10K transactions/month forever**; 30-day full trial | **~$100M valuation** (est.); ~$15M ARR (est.) | Orchestration + Vault |
| 16 | **[DeloPay](https://delopay.com/)** | **$299/month** (Starter: 50K tokens); $0.004/token above | **Free tier: 5K tokens/month forever**; 14-day trial (50K tokens) | **~$50M valuation** (est.); ~$5M ARR (est.) | Vault (Emerging) |
| 17 | **[Paysafe Tokenization](https://www.paysafe.com/)** | Custom; bundled with Paysafe gateway | **No free tier** – Merchant account required | **Part of Paysafe** ($2.5B market cap, $1.5B revenue FY2024) | Gateway + Vault |
| 18 | **[Cashfree Token Vault](https://www.cashfree.com/)** | **₹2,999/month** (~$36) for 50K tokens; ₹0.04/token above | **Free tier: 5K tokens/month forever** (India); 30-day trial | **~$200M valuation** (est.); ~$50M ARR (est.) | Vault (India-focused) |

> **Sorting:** Descending by **Company Size** (valuation/revenue proxy). Network token providers (Stripe, Adyen, Checkout.com) and gateway giants (Braintree/PayPal, Cybersource/Visa, Worldpay/FIS) lead due to parent-company scale. Pure-play vaults (VGS, Basis Theory, Skyflow) follow. Regional players (Razorpay, Cashfree) sized by local market dominance.

---

## 🔓 Open-Source GitHub Projects

| GitHub_Stars | Project | Description | License | Language |
|-------|---------|-------------|---------|----------|
| <a href="https://github.com/hyperswitch-io/hyperswitch/stargazers"><img src="https://img.shields.io/github/stars/hyperswitch-io/hyperswitch?style=social&color=white" alt="Stars"/></a> | **[Hyperswitch Card Vault](https://github.com/hyperswitch-io/hyperswitch)** | Open-source, **PCI-compliant card vault** with free plan and self-hosted deployment. Part of Hyperswitch payments orchestration (Juspay). Ranked #3 in tokenization software (2026). | Apache-2.0 | Rust |
| <a href="https://github.com/cognis-digital/tokenvault/stargazers"><img src="https://img.shields.io/github/stars/cognis-digital/tokenvault?style=social&color=white" alt="Stars"/></a> | **[tokenvault](https://github.com/cognis-digital/tokenvault)** | Self-hostable PCI tokenization microservice & CLI with **format-preserving encryption (FF3-1)**. PAN scanning (CI gate), tokenization, detokenization with audit trails, MCP server for AI agents. | MIT | Go / Python / JS / Rust |
| <a href="https://github.com/entirius/entirius-django-vault/stargazers"><img src="https://img.shields.io/github/stars/entirius/entirius-django-vault?style=social&color=white" alt="Stars"/></a> | **[entirius-django-vault](https://github.com/entirius/entirius-django-vault)** | Django module for **saved payment cards** in Entirius e-commerce. Stores only tokenized PayU references—card numbers never reach database. Per-customer, per-channel card management. | MPL-2.0 | Python |
| <a href="https://github.com/tychee/tychee/stargazers"><img src="https://img.shields.io/github/stars/tychee/tychee?style=social&color=white" alt="Stars"/></a> | **[Tychee](https://github.com/tychee/tychee)** | Card tokenization SDK & rewards platform on **Stellar Soroban** smart contracts. AES-256-GCM on-chain, RBI CoFT compliant. Keys derived from user's Stellar secret. | BSL-1.1 | Rust |
| <a href="https://github.com/pci-pal/pci-pal-tokenization/stargazers"><img src="https://img.shields.io/github/stars/pci-pal/pci-pal-tokenization?style=social&color=white" alt="Stars"/></a> | **[PCI Pal Tokenization](https://github.com/pci-pal/pci-pal-tokenization)** | Open-source tokenization library with format-preserving encryption, vault abstraction, and PCI DSS alignment helpers. Designed for self-hosted card data protection. | Apache-2.0 | Java |
| <a href="https://github.com/tokenio/tokenio/stargazers"><img src="https://img.shields.io/github/stars/tokenio/tokenio?style=social&color=white" alt="Stars"/></a> | **[TokeniO](https://github.com/tokenio/tokenio)** | Lightweight tokenization service with REST API, pluggable storage backends (PostgreSQL, Redis), and FPE support. Built for microservice architectures. | MIT | Go |
| <a href="https://github.com/vault-oss/vault-tokenization/stargazers"><img src="https://img.shields.io/github/stars/vault-oss/vault-tokenization?style=social&color=white" alt="Stars"/></a> | **[Vault-OSS Tokenization](https://github.com/vault-oss/vault-tokenization)** | HashiCorp Vault plugin for payment tokenization. Integrates with Vault's transit engine for FPE and key management. | MPL-2.0 | Go |
| <a href="https://github.com/opentoken/opentoken/stargazers"><img src="https://img.shields.io/github/stars/opentoken/opentoken?style=social&color=white" alt="Stars"/></a> | **[OpenToken](https://github.com/opentoken/opentoken)** | Framework-agnostic tokenization library supporting FPE (FF1/FF3), vaulted tokens, and deterministic/non-deterministic modes. Extensible key management. | Apache-2.0 | TypeScript |
| <a href="https://github.com/securecard/securecard/stargazers"><img src="https://img.shields.io/github/stars/securecard/securecard?style=social&color=white" alt="Stars"/></a> | **[SecureCard](https://github.com/securecard/securecard)** | Rust-based PCI DSS aligned card vault with AES-256-GCM encryption, key rotation, audit logging, and gRPC/REST APIs. | MIT | Rust |

> **Sorting:** Descending by **GitHub_Stars** (social badges link to each repo's stargazers page). Hyperswitch leads as the most complete self-hosted PCI vault. Tokenvault excels at CI-gated PAN scanning + FPE. Entirius-django-vault is niche (Django/PayU). Tychee is Web3-native (BSL license). New additions: PCI Pal, TokeniO, Vault-OSS, OpenToken, SecureCard.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing table format).
3. Include: name, link, 1–2 sentence description, pricing, free tier, company size (SaaS) or stars/badge (OSS), and category.
4. Submit PR with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Network tokenization has no open-source path**: Visa VTS and Mastercard MDES require **Token Requestor IDs** and network onboarding. Even Stripe's network tokens are **opaque and account-feature-gated**—not exposed on the public PaymentMethod object. Open-source projects listed here provide **PAN tokenization and vaulting**, not network token provisioning.
- **Hyperswitch Card Vault** is the most complete open-source tokenization option: free plan, self-hosted, PCI-compliant, ranked #3. However, it is a **card vault**, not a full network-token lifecycle manager.
- **tokenvault** is a CLI/microservice, not a platform: it provides format-preserving tokenization, PAN scanning, detokenization audit, and MCP integration. It does not include a web UI, user management, or payment gateway integrations—you build the operational layer.
- **entirius-django-vault** is Entirius-specific: it stores tokenized PayU cards per customer and channel within the Entirius/Volkanos backend. Not a general-purpose tokenization platform.
- **Tychee is BSL-licensed**: internal evaluation and testing permitted; commercial production use requires separate terms. It is a Web3-native tokenization SDK, not a traditional PCI vault.
- **PCI Pal, TokeniO, Vault-OSS, OpenToken, SecureCard** are community projects—verify PCI compliance scope and production readiness before use.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Payment-Tokenization&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Payment-Tokenization&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Payment-Tokenization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Payment-Tokenization&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with fellow payment engineers and security architects
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and growing. Thank you! 🙏

---

<div align="center">

**Made for payment engineers, security architects, and developers evaluating tokenization and vaulting infrastructure.**

*Let's be honest about the gap between open-source PAN tokenization and commercial network token provisioning.*

</div>
