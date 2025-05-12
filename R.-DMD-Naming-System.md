The **DMD Naming System** brings decentralized identity and human-readable addressing to the **DMD Diamond blockchain**. It allows users to register **unique usernames as NFTs (ERC-721)**, which can serve as wallet aliases, chat handles, and DNS subdomains.

---

### **🔑 Key Features**

* **Usernames as NFTs:**  
   Each registered name is a non-fungible token (ERC-721 standard), ensuring uniqueness and verifiable on-chain ownership.

* **Single Active Name per Wallet:**  
   Users can own multiple names but only one can be set as “active.” The active name is publicly associated with the user’s address across apps like DMD Chat or DNS.

* **Activation Fee Model:**

  * First activation: **Free** (gas fees only)
  * 1st change: **0.3 DMD**
  * 2nd change: **0.6 DMD**
  * 3rd and all subsequent: **1 DMD**
  * Fees are **soft-burned** into a community-controlled Reinsert pot.

* **Renewal via Dead Man Switch:**  
   Names are valid for **5 years** from last wallet interaction. A simple “keep-alive” transaction resets the timer. If expired, the name becomes publicly claimable.

* **Search, Mint, and Trade:**

  * Built-in availability check and validation in the UI
  * Names are minted as NFTs using smart contracts
  * Tradeable through NFT marketplaces or direct transfers
  * No need to unlink before trading

* **Fully Transparent History:**  
   The system records:

  * Creator wallet address
  * Creation block and timestamp
  * Ownership transfers
  * Activation/deactivation history

---

### **🌐 DNS Integration**

* **Subdomain Linking:**  
   Every name can be linked to a subdomain (e.g., `username.dmd.domains`), making the system DNS-compatible.

* **Managed by a Non-Profit:**  
   The `.dmd.domains` zone is maintained by a non-profit association that supports the DMD ecosystem.

* **Free DNS Records Supported:**

  * **A Record:** Point to an IP address for hosting content
  * **MX Record:** Forward email to a designated mail server
  * Changes are triggered via on-chain data, synced by the DNS server.

* **Paid Add-ons (via third parties):**  
   Optional services like web hosting, inboxes, and storage will be handled by separate for-profit providers.

---

### **🔒 Moderation and UI Filtering**

* **DAO-Governed Blacklisting:**  
   Users can submit proposals to blacklist names via a community vote.

* **Server-Based UI Filtering:**  
   Server-hosted versions of the Diamond UI use a centralized config file (`hidden_names.json`) to hide names that are legally restricted.  
   Locally run UI instances allow the user to manage their own hidden name preferences.

---

### **🧱 Smart Contract Stack**

* **ERC-721 Compliant NFT Contract:**

  * Minting, burning, ownership transfers
  * Metadata (name string, timestamps, creator)

* **Name Activation Logic:**  
   Tracks active name per address and handles fee escalation

* **Dead Man Switch:**  
   Tracks last activity timestamp and enforces expiration windows

* **DNS Link Contract:**  
   Stores DNS data (e.g., A/MX record hashes) to be polled by the DNS server

* **Moderation Contract:**  
   Maintains a registry of blacklisted names (for UI to consume)

---

### **📦 Technical Constraints & Rules**

* **Username Format:**

  * Length: 2 to 63 characters
  * Allowed: `a-z`, `0-9`, hyphens (`-`, not at start/end), periods (`.`)
  * Disallowed: uppercase letters, special characters, consecutive symbols
  * Case-insensitive (stored as lowercase)

* **Name Lifecycle:**

  * Created via smart contract
  * Linked and activated
  * Renewed periodically to remain valid
  * Automatically reclaims if wallet inactive for 5 years

---

### **🔗 Integration with Diamond UI**

* All name management is performed via the **Diamond UI**, which integrates directly with the smart contracts.
* Users can register names, link them, attach them to DNS records, activate/deactivate, and manage their metadata—all in a Web3-native UX.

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