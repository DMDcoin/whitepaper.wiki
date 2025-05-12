The DMD Naming System introduces human-readable, blockchain-secured usernames as NFTs (ERC-721 tokens) on the DMD Diamond ecosystem. These names function as on-chain identities for users, allowing them to claim, manage, and link names across apps, DNS subdomains, and community features—all with full ownership transparency.

## 🔑 Key Features
* **Unique Names as NFTs:** Each username is minted as a non-fungible token and tied to a user’s wallet.

* **Flexible Activation System:** Users may own multiple names, but only one active name at a time. The first activation is free; subsequent changes incur small DMD fees.

* **Dead Man Switch Expiry:** Names must be renewed at least once every 5 years via a simple transaction, or they become claimable by others.

* **DNS Integration:** Usernames can be linked to DNS subdomains (e.g. yourname.dmd.domains). DNS operations are managed by a non-profit association, with optional 3rd-party add-ons (e.g., web/email hosting).

* **Username History:** Transparent on-chain logs show name creation, ownership, and linking history.

* **Trading Enabled:** Names can be traded via NFT marketplaces or directly transferred between wallets.

* **Moderation & UI Control:** The system supports DAO-based moderation for blacklisting names and UI-level filtering via configuration files.

* **Smart Contracts:** Govern the creation, activation, expiration, and trading logic while ensuring full decentralization and auditability.

## 🛠 Use Cases Include:
1. 🔍 Search & Validate Name Availability

1. 🆕 Register & Mint Username NFTs

1. 🔄 Switch or Activate a Username

1. ♻️ Renew Name Ownership (Dead Man Switch)

1. 📜 View Historical Name Ownership

1. 💱 Trade or Transfer Name NFTs

1. 🌐 Link Names to DNS Subdomains

1. 🧾 DAO-Moderated Blacklisting

1. 👁️ UI-Level Name Hiding (Legal or Local Preference)

See the development documentation [DMD naming system - Use Cases.docx](https://github.com/user-attachments/files/20160811/DMD.naming.system.-.Use.Cases.docx)

## ⚙️ Technical Details
**1. Name Requirements:**

* 2–63 characters
* Lowercase a-z, 0-9, hyphens (-) and periods (.)
* No uppercase, special symbols, or repeated punctuation

**2. Fee System:**

* 1 DMD creation fee (soft-burned)
* Activation fees: Free → 0.3 → 0.6 → 1 DMD

**3. DNS Management:**

* Operated by a non-profit DMD association
* Supports free records like A and MX
* Add-on services (webspace, email) offered via for-profit partners

## 🔗 Integration with Diamond UI
The system is accessible via the Diamond UI, with user-friendly forms for name registration, renewal, linking, and history lookup. Moderation and DNS config tools are also included.
