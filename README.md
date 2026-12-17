# Awesome-Payment-Tokenization

# Top Payment Tokenization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Network Tokens, Vaulting-as-a-Service & Self-Hosted Tokenization Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Payment Tokenization**. These tools replace sensitive card numbers (PANs) with surrogate tokens so merchants, processors, and platforms can store, transmit, and reuse payment credentials without exposing raw card data—shrinking PCI scope and enabling card-on-file, recurring billing, and network token provisioning.

**Examples** include Stripe Network Tokens, Basis Theory, Very Good Security (VGS), Spreedly, Pagos, Adyen Network Tokenization, Checkout.com, Braintree, Evervault, Skyflow, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but fragmented open-source presence**. **Hyperswitch Card Vault** is the most complete self-hosted option surfaced—an open-source, PCI-compliant card vault with a free plan and self-hosted deployment . **tokenvault** provides a single-binary, format-preserving encryption CLI for CI-gated PAN scanning and detokenization with audit trails . **entirius-django-vault** is a Django module storing only tokenized PayU references per customer and channel . The gap versus SaaS is **network token provisioning**—Visa VTS and Mastercard MDES require Token Requestor IDs and network onboarding that no open-source project provides . Even Stripe's network tokens are opaque and account-feature-gated, not exposed on the public PaymentMethod object .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Network Tokens](https://stripe.com/)**  
  Network token provisioning through Stripe's platform. **Critical caveat**: Stripe Network Tokens is an **opaque, internal, account-feature-gated (limited-access) product**—even with a live `STRIPE_SECRET_KEY` and a tokenized PaymentMethod, the adapter cannot read the network token field it targets . Stripe auto-provisions network tokens, but the provisioning status and DPAN are not exposed on the public PaymentMethod object . **Best for**: Stripe merchants wanting network token benefits without direct VTS/MDES onboarding; verify feature access with Stripe before assuming availability.

- **[Basis Theory](https://basistheory.com/)**  
  Payment tokenization and vaulting platform starting at **$995/month** . Offers a vault for storing and tokenizing sensitive data, with an **open-source KMS SDK** for encryption posture customization . Positioned for companies wanting a dedicated tokenization layer separate from their payment processor.

- **[Very Good Security (VGS)](https://www.verygoodsecurity.com/)**  
  Payment tokenization and data security platform. Competitors in the tokenization software category include Cashfree Token Vault, Worldpay eProtect, Cybersource, Hyperswitch Card Vault, IXOPAY, DeloPay, Paysafe, American Express Token Service, and Razorpay TokenHQ . **Best for**: organizations wanting a dedicated vaulting layer that keeps raw card data out of their systems.

- **[Spreedly](https://www.spreedly.com/)**  
  Payment orchestration platform with tokenization capabilities; lets merchants vault cards once and use them across multiple gateways.

- **[Pagos](https://www.pagos.com/)**  
  Payment intelligence and tokenization platform focused on network token lifecycle management and payment optimization.

- **[Adyen Network Tokenization](https://www.adyen.com/)**  
  Network token provisioning integrated into Adyen's unified payments platform; handles VTS/MDES onboarding and token lifecycle on behalf of merchants.

- **[Checkout.com](https://www.checkout.com/)**  
  Payment platform with tokenization and network token support; positioned for enterprise merchants wanting unified token management across channels.

- **[Braintree (PayPal)](https://www.braintree.com/)**  
  Payment gateway with tokenization and vaulting; supports card-on-file and recurring billing with stored payment methods.

- **[Evervault](https://evervault.com/)**  
  Encryption and tokenization platform focused on developer experience; lets teams encrypt and tokenize sensitive data at the edge before it reaches their servers.

- **[Skyflow](https://www.skyflow.com/)**  
  Data privacy vault for PII and payment data; tokenizes and encrypts records so applications can operate on protected data without seeing plaintext.

## Open-Source GitHub Projects

- **[Hyperswitch Card Vault](https://github.com/)**  
  Open-source, **PCI-compliant card vault** with a **free plan** and **self-hosted deployment** . Ranked **#3 in payment tokenization software** in a 2026 comparison . Part of the Hyperswitch ecosystem (Juspay), which provides payments orchestration alongside the vault. **Best for**: teams wanting a self-hosted card vault with PCI compliance and no per-transaction tokenization fees.

- **[tokenvault (Cognis Digital)](https://github.com/cognis-digital/tokenvault)**  
  Self-hostable **PCI tokenization microservice and CLI** that swaps PANs for **format-preserving tokens** (FF3-1) and **proves no raw card data persists** . **Key capabilities**: `scan` detects PANs and exits `2` on a hit (CI gate); `tokenize` replaces PANs with format-preserving tokens keeping the leading BIN (default 6); `detokenize` reverses a token and **audits the access**; `audit` exports the trail as JSON for SIEM . **Single-purpose, scriptable, self-hostable**; runs on Linux/macOS/Windows, Docker, devcontainer; Python/JavaScript/Go/Rust ports available . **MCP server** for AI agent integration . **Best for**: teams wanting a lightweight, CI-gateable tokenization CLI with detokenization audit trails.

- **[entirius-django-vault](https://github.com/entirius/entirius-django-vault)**  
  Django module for **saved payment cards** in the Entirius e-commerce platform (MPL-2.0) . **Stores only the link between a customer and the payment provider's vault**—cards stay tokenized at PayU; **card numbers never reach the database** . Lists, adds, and deletes saved cards per customer and sales channel; guarded by customer authentication and `X-API-KEY` header . **Best for**: Django/Entirius e-commerce deployments wanting tokenized card-on-file without storing PANs.

### Additional Strong Open-Source Options

- **Tychee** — Card tokenization SDK and rewards platform on Stellar's Soroban smart contracts (BSL 1.1). AES-256-GCM encryption stored on-chain; RBI-compliant CoFT guidelines followed; no raw card data stored; keys derived from user's Stellar secret key (SHA-256) . **Caveat**: BSL 1.1 license—internal evaluation and testing permitted, commercial production use requires separate terms . **Best for**: Web3-native card tokenization experiments; not a traditional PCI vault.

**Frameworks for building custom systems**: For a **self-hosted PCI-compliant card vault**, **Hyperswitch Card Vault** is the most complete open-source option—free plan, self-hosted deployment, #3 ranked in tokenization software . For **CI-gated PAN scanning and format-preserving tokenization with audit trails**, **tokenvault** provides a single-binary CLI with MCP integration . For **Django e-commerce tokenized card-on-file**, **entirius-django-vault** stores only PayU vault references . **No open-source project provides network token provisioning (Visa VTS/MDES)**—that requires Token Requestor IDs and network onboarding. **No open-source project matches Basis Theory's $995/month managed vault or VGS's dedicated tokenization layer** out of the box.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Network tokenization has no open-source path**: Visa VTS and Mastercard MDES require **Token Requestor IDs** and network onboarding . Even Stripe's network tokens are **opaque and account-feature-gated**—not exposed on the public PaymentMethod object . Open-source projects listed here provide **PAN tokenization and vaulting**, not network token provisioning.
- **Hyperswitch Card Vault is the most complete open-source tokenization option**: Free plan, self-hosted deployment, PCI-compliant, ranked #3 in tokenization software . However, it is a **card vault**, not a full network-token lifecycle manager.
- **tokenvault is a CLI/microservice, not a platform**: It provides format-preserving tokenization, PAN scanning, detokenization audit, and MCP integration . It does not include a web UI, user management, or payment gateway integrations—you build the operational layer.
- **entirius-django-vault is Entirius-specific**: It stores tokenized PayU cards per customer and channel within the Entirius/Volkanos backend . It is not a general-purpose tokenization platform.
- **Tychee is BSL-licensed**: Internal evaluation and testing are permitted; commercial production use requires separate terms . It is a Web3-native tokenization SDK, not a traditional PCI vault.

---

**Made for payment engineers, security architects, and developers evaluating tokenization and vaulting infrastructure.**  
Let's be honest about the gap between open-source PAN tokenization and commercial network token provisioning.
