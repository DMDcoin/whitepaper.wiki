## **R.1 Overview**

The **DMD Naming System** brings decentralized identity and human-readable addressing to the **DMD Diamond blockchain**. It allows users to register **unique usernames as NFTs (ERC-721)** per wellet address, which can serve as aliases, chat handles, and DNS subdomains.

---

### **🔑 Key Features**

* **Usernames as NFTs:**  
   Each registered name is a non-fungible token (ERC-721 standard), ensuring uniqueness and verifiable on-chain ownership.

* **Single Active Name per Address:**  
   Users can own multiple addresses and each address can have several names. But only one name per address can be set as “active.” The active name is publicly associated with the address.

* **Activation Fee Model:**

  * First activation: **Free** (gas fees only)
  * 1st change: **0.3 DMD**
  * 2nd change: **0.6 DMD**
  * 3rd and all subsequent: **1 DMD**
  * Fees are **soft-burned** into a community-controlled Reinsert pot.

* **Renewal via Dead Man Switch:**  
   Names remain valid for 5 years from the last interaction by the owning address. To retain ownership, the address must initiate a simple “keep-alive” transaction before the 5-year period ends. If no action is taken within that time, the name becomes publicly claimable.

* **Search, Mint, and Trade:**

  * Built-in availability check and validation in the UI
  * Names are minted as NFTs using smart contracts
  * Tradeable through NFT marketplace or direct transfer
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

---

### **🔗 Integration with Diamond UI**

* All name management is performed via the **Diamond UI**, which integrates directly with the smart contracts.
* Users can register names, link them, attach them to DNS records, activate/deactivate, and manage their metadata—all in a Web3-native UX.

---

## **R.2 Use Cases**

### Use Case 1: Search for available Username

**Actors**  
- **User**: A person who owns an address and wants to register a username.  
- **DMD Naming System**: The blockchain-based system that checks username availability.

**Trigger**  
The user who owns an address wants to find out if a specific username is available for registration.

**Preconditions**  
- The user has access to the Diamond UI.  
- The user connected a wallet to the blockchain to verify name availability.

**Flow**  
1. The user enters a desired username in the search bar.  
2. The DMD Naming System checks if the username is already registered.  
3. If the username is available:  
   - The system displays a **“Available”** status.  
   - The system shows the creation fee and option to proceed.  
4. If the username is unavailable:  
   - The system displays a **“Taken”** status.  
   - The user can either:  
     - Choose another name.  
     - Wait for the current name to expire.

**Alternative Flow**  
- _None_

**Exception Flow**  
- **Blockchain Connection Issue**:  
  - If the system cannot fetch data from the blockchain, an error message is shown:  
    _“Unable to verify username availability. Please try again later.”_  
- **Invalid Username Format**:  
  - If the entered username violates length/character rules, an error message appears.

### Username Length and Format Requirements

**Length Requirements**  
- **Minimum Length**: 2 characters (prevents single-letter names, which can be too scarce and valuable)  
- **Maximum Length**: 63 characters (matches domain name standards and ensures practical usability)

**Format Requirements**  
1. **Allowed Characters**:  
   - Lowercase letters: `a-z`  
   - Numbers: `0-9`  
   - Hyphens `-` (not at the start or end)  
   - Periods `.` (for DNS compatibility)  

2. **Disallowed Characters**:  
   - Uppercase letters `A-Z`  
   - Special characters (`@`, `#`, `$`, `%`, `&`, `*`, etc.)  
   - Consecutive hyphens (`--`) or periods (`..`)

3. **Case Sensitivity**:  
   - Usernames are stored in lowercase only, so `Alice` and `alice` are considered the same.

**Format Validation Examples**  
✅ Valid Names:  
- `john`  
- `alice123`  
- `crypto-diamond`  
- `user.name`  

❌ Invalid Names:  
- `JohnDoe` (uppercase not allowed)  
- `-username` (cannot start with a hyphen)  
- `user--name` (double hyphen not allowed)  
- `user@name` (special character not allowed)

***

### Use Case 2: Create Username

**Actors**  
- **User**  
- **Smart Contract**

**Trigger**  
The user who owns an address wants to register a new unique name.

**Precondition**  
- The name must be available and meet the length/format requirements.  
- The user must have at least **1 DMD** in their wallet for the address.

**Flow**  
1. The user inputs the desired username and initiates the registration process.  
2. The smart contract checks if the name is available and meets formatting rules.  
3. If valid, the user confirms the transaction and pays the **1 DMD** creation fee.  
4. The smart contract **soft-burns** the fee into the **Reinsert pot**.  
5. The smart contract mints the name as an **ERC-721 NFT** and assigns it to the user's address.  
6. If this is the address's **first username**, it is automatically set as their **active name**.

**Alternative Flow**  
- If the address already owns other usernames, the newly minted name is **not auto-activated** and can be activated later manually.

**Exception Flow**  
- If the name is already taken, the registration is rejected.  
- If the user lacks sufficient DMD balance, the transaction fails.

***

### Use Case 3: Link (Activate) Username

**Actors**  
- **User**  
- **Smart Contract**

**Trigger**  
The user who owns the address wants to set a specific username as their active name.

**Precondition**  
- The user must own the selected name associated with the address.

**Flow**  
1. The user selects a name from their owned usernames and initiates activation.  
2. The smart contract checks that the address is the owner and calculates the applicable activation fee.  
3. The user confirms the transaction and pays the fee (if required).  
4. The smart contract updates the active name in the system to be linked to the address as active.

**Alternative Flow**  
- If it’s the address’s **first activation**, no fee is required (only gas costs apply).

**Exception Flow**  
- If the address does **not own** the selected name, the request is denied.  
- If the user **lacks the required DMD** for the activation fee, the transaction fails.

**Activation Fee Structure**

| **Activation Event**     | **Fee (DMD)**     | **Reasoning**                                         |
|--------------------------|------------------|--------------------------------------------------------|
| First Activation         | Free (Gas Only)  | Allows users to set an initial name without extra cost. |
| 1st Change               | 0.3 DMD          | Introduces a minimal fee to prevent unnecessary changes. |
| 2nd Change               | 0.6 DMD          | Increases cost to discourage frequent switching.        |
| 3rd & Subsequent Changes | 1.0 DMD          | Sets a fixed cost to maintain long-term stability.      |

**Soft Burn Mechanism:**  
All activation fees are **soft-burned** into the **Reinsert Pot**, that may be redistributed through DAO initiatives in future.

***

### Use Case 4: Renew Username

**Actors**  
- **User**  
- **Smart Contract**  
- **Diamond UI**

**Trigger**  
The user who owns the address wants to keep their username active by resetting the dead man switch timer.

**Precondition**  
- The username is still within the active **5-year period** since the last interaction.  
- The dead man switch has **not yet expired**.

**Flow**  
1. The **Diamond UI** automatically detects when a name enters its **final year** of the 5-year activity window.  
2. The user receives a **reminder notification** to maintain ownership for the address.  
3. The user clicks **"Renew"** in the UI, triggering an on-chain interaction.  
4. The smart contract **resets the dead man switch counter**, granting a fresh 5-year window for the address.  
5. The username remains active and fully owned by the address, **preventing expiration** or public reclaim.

**Alternative Flow**  
- If the user **ignores reminders**, the countdown continues, and the name will expire if no renewal occurs.

**Exception Flow**  
- If the 5-year period has passed without interaction, the **dead man switch expires** and the name becomes **claimable by anyone**.  
- The user who owns the address must **re-register** the name through the normal creation process if it's still available.  
- If the **renewal transaction fails** (e.g., due to insufficient gas), the counter is not reset and the user is prompted to try again.

***
### Use Case 5: See Username History

**Actors**  
- **User**  
- **Smart Contract**

**Trigger**  
A user wants to view the ownership history of a specific username.

**Precondition**  
- The name exists on the blockchain.

**Flow**  
1. The user searches for the name in the system.  
2. UI reads historical records, including:
   - The wallet address that **created** the name.  
   - The **timestamp** and **block number** of creation.  
   - Historical **ownership transfers** and **linking events**, showing when the name was linked to specific wallets.
3. The information is **fetched from the blockchain** by scanning name (token) transfer events.  
4. Once available, this history is **displayed to the user** in the Diamond UI.
5. (Future enhancement: A backend **database** can be used to speed up and simplify this process.)

**Alternative Flow**  
- _None_

**Exception Flow**  
- If the name does **not exist**, the system shows an error message:  
  _"Username not found on the blockchain."_

***
### Use Case 6: Trade Username

**Actors**  
- **User (Seller)**  
- **User (Buyer)**  
- **NFT Marketplace**  
- **Smart Contract**

**Trigger**  
A user who owns the address wants to sell their username to another user.

**Precondition**  
- The username must be **owned by the seller address**.

**Flow**  
1. The seller lists the username NFT on a supported **NFT marketplace**.  
2. A buyer purchases the username, triggering the **smart contract** to transfer ownership.  
3. The buyer receives the NFT and may choose to **activate the username** through the DMD Naming System UI and link it as active for the address.

**Alternative Flow**  
- Instead of using a marketplace, the seller may **directly transfer** the username NFT to the buyer via a standard wallet transaction.  
- The buyer address then owns the name and can activate it when desired.

**Exception Flow**  
- If the **buyer lacks sufficient funds**, the marketplace transaction fails.  
- If a **smart contract or wallet error** occurs during the transfer, the transaction is reverted and the NFT remains with the seller.

***
### Use Case 7: Link Username to Subdomain

TO BE ADDED

***
### Use Case 8: Moderate Usernames Through DAO Voting

**Actors**  
- **DAO Members**  
- **Smart Contract**  
- **Diamond UI**

**Trigger**  
A username is reported for violating community guidelines.

**Precondition**  
- A **voting proposal** is created and governance rules are followed.

**Flow**  
1. A user submits a moderation request by creating a **DAO proposal** to review the reported username.  
2. **DAO members vote** on whether the username violates community rules.  
3. If the vote **passes**, the name is added to the **not-creatable blacklist** via smart contract update.  
4. The **server-hosted Diamond UI** automatically hides blacklisted names from public display.

**Alternative Flow**  
- The community may **appeal** a blacklisted name by creating a follow-up DAO vote to review or remove the blacklist entry.

**Exception Flow**  
- If the **voting process does not meet quorum** or fails to reach consensus, the username remains unchanged and publicly visible.

***
### Use Case 9: Hide Names on the UI

**Actors**  
- **User**  
- **Diamond UI (Server Host or Local Instance Operator)**

**Trigger**  
Certain usernames must be hidden from display within the Diamond UI interface, either due to **legal enforcement** (server version) or **user preference** (local version).

**Precondition**  
- A list of names to hide exists in a **configuration file** (`hidden_names.json`) managed by the server host or local user.  
- Diamond UI is configured to **load and reference** this file at startup and during runtime rendering.

**Flow (Server-Hosted Diamond UI)**
1. The **server host** maintains a special `hidden_names.json` file.  
2. Names in the list are **excluded from all UI views**, including dashboard, search, and history.  
3. The UI displays only the **wallet address** instead of the username.  
4. **Users cannot override** this behavior.  
5. Server maintainers update the file to comply with **legal or regulatory requirements**.

**Flow (Locally Run Diamond UI)**
1. The user runs the Diamond UI **locally** and has full control over configuration.  
2. A local version of `hidden_names.json` is used or created.  
3. The user may **manually edit** the file to hide or unhide names.  
4. Diamond UI reads the file at runtime and applies the same hiding behavior (shows wallet address only).  
5. The user may **opt to show all names**, bypassing any hiding.

**Alternative Flow**  
- A local user may choose to **ignore the hidden names list** and display all usernames.  
- The server-hosted UI continues to **enforce hidden name policies**, even when accessed via deep links or direct interaction.

**Exception Flow**  
- If the `hidden_names.json` file is **missing or corrupted**, a warning is shown in logs:  
  _“Warning: Hidden name configuration not found. All names will be shown.”_
