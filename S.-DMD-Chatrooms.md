This section outlines the proposed DMD Chatrooms feature: public on-chain discussions, posting permissions, moderation, and planned user flows.

> **Status: Planned roadmap feature — not yet implemented.** This section describes the proposed DMD Chatrooms functionality and its use cases. Phase 1 and Phase 2 are planned development stages, not currently available features. Open questions and example parameter values remain subject to implementation decisions.

**On this page**

- [Overview](#s1-overview)
  - [Purpose and Philosophy](#purpose-and-philosophy)
  - [Privacy & Censorship Resistance](#privacy--censorship-resistance)
  - [Phase 1: Core Use Cases](#phase-1-core-use-cases)
  - [Technical Rules and Spam Protection](#technical-rules-and-spam-protection)
  - [Technical Considerations](#technical-considerations)
  - [Phase 2: Expanded Features](#phase-2-expanded-features)
  - [UI/UX Design Insights](#uiux-design-insights)
  - [Cost and Incentive Design](#cost-and-incentive-design)
  - [Room Types & Rules (1st phase)](#room-types--rules-1st-phase)
  - [Front-End Behavior (Diamond UI)](#front-end-behavior-diamond-ui)
- [Use Cases](#s2-use-cases)
  - [Use Case 1: Create Proposal-Linked Chatroom](#use-case-1-create-proposal-linked-chatroom)
  - [Use Case 2: Post in Proposal-Linked Room](#use-case-2-post-in-proposal-linked-room)
  - [Use Case 3: Read Proposal Chatroom](#use-case-3-read-proposal-chatroom)
  - [Use Case 4: General Validator Chatroom Access](#use-case-4-general-validator-chatroom-access)
  - [Use Case 5: Create Validator Blog](#use-case-5-create-validator-blog)
  - [Use Case 6: Post in Validator Blog](#use-case-6-post-in-validator-blog)
  - [Use Case 7: Blacklisted Chat Rooms](#use-case-7-blacklisted-chat-rooms)
  - [Use Case 8: Hide Specific Messages from Display](#use-case-8-hide-specific-messages-from-display)
  - [(Phase 2) Use Case 9: Create Custom Chatroom](#phase-2-use-case-9-create-custom-chatroom)

## **S.1 Overview**

### **Purpose and Philosophy**

* **Goal**: To create an *on-chain communication tool* that **eliminates dependence on third-party services** for important discussions in a decentralized project, especially around **governance proposals**.

* **Design principle**: Communication should be **trustless and verifiable**, ensuring each message is tied to a blockchain address and its privileges (e.g., being a validator).

* **Not meant as a WhatsApp replacement**: Because each message costs a fee (paid in DMD), the system is intended for **serious, infrequent, and public communication**.

---

### **Privacy & Censorship Resistance**

* **Not a privacy tool**: All messages are **publicly visible**, even if only selected users are allowed to write. Restricted posting does not make a room or its messages private.

* **Censorship resistance** is a foundational value: Messages once written on-chain cannot be deleted, making it ideal for **permanent, immutable public records**.

---

### **Phase 1: Core Use Cases**

1. **Proposal-Linked Rooms**

   * Automatically created when a proposal is made.  
   * Everyone can read; only eligible validator pool owners can write.  
   * Rooms are **linked to the proposal** and navigable from the proposal's UI page.

2. **Validator-Only Chat**

   * A **general-purpose chat room** for validators to communicate outside of proposal contexts.  
   * Writing is restricted to eligible validator pool owners; read access is open to all.

3. **Validator Blog**

   * Each validator may have a **public message board**.  
   * Used for sharing updates, decisions, or statements.  
   * Writing is restricted to the eligible owner of the associated validator pool. Replies by other users remain an open question and are outside the confirmed Phase 1 scope.

---

### **Technical Rules and Spam Protection**

* **Access Control** Rules:

  * In Phase 1, posting is restricted to eligible validator pool owners. A validator blog permits posting only by the eligible owner of its associated pool. The signing address is the pool owner’s wallet address, not the validator node’s mining address.
  * The smart contract must check the sender’s eligibility and the room’s posting rules for every message transaction. Disabling a frontend control is an additional usability measure, not the enforcement mechanism.

  * **Minimum DMD balance** (e.g., 100 DMD, illustrative and not finalized) may be required to post in Phase 2 rooms that allow broader participation.  
  * Optional rules based on **account age** or **continuous DMD holding period** (open question).  
  * Consideration of **ERC20 token ownership** for access control (open question).  
  * **Social trust systems** (e.g., score) are considered for future phases.

* **Spam Defence via Frontend**:

  * Messages could be hidden **on the UI level** if the poster no longer meets posting criteria (e.g., moved DMD out) or violates the rules of the community.  
  * Content remains on-chain but might be invisible in frontend unless rules are met.

---

### **Technical Considerations**

* **Storage Optimization**:

  * Explore **compression methods** to reduce data load.  
  * Potential fee scaling based on message size to prevent spam and overuse (open question).

* **Frontend Moderation**:

  * Maintain a **blacklist file** (e.g., for inappropriate room names or legal reported inappropriate content containing rooms) for central UI instances (like Diamond UI).  
  * Self-hosted UIs can disable blacklists and view all content.

---

### **Phase 2: Expanded Features**

1. **User-Created Rooms**

   * DMD users who meet the room-creation requirements can create a room by **paying a creation fee** (e.g., 10 DMD, illustrative and not finalized).  
   * Fee helps **prevent spam** and is **soft-burned** into **Reinsert Pot**.

2. **Flexible Posting Rules**

   * Room creators define who can post (based on balance, token ownership, etc.).  
   * Posting rules can be **updated after creation**.

3. **Subscription Features (Future Consideration)**

   * Allow users to **subscribe to rooms or validators** to receive updates.  
   * Still focused on **announcement-style communication**, not continuous chat.

---

### **UI/UX Design Insights**

* **Navigation Integration**:

  * Proposal-linked rooms accessible via **proposal detail page**.  
  * Historic proposal pages should also provide access to old chats.  
  * Avoid complex new navigation structures; reuse existing UI elements.

* **Listing and Discoverability**:

  * Provide lists of validator blogs, proposal discussions, etc.  
  * Consider visibility tools like search, filters, or chat summaries in the future.

---

### **Cost and Incentive Design**

* Posting and room creation are **not free**:

  * Posting costs DMD (gas fees).  
  * Room creation might cost a **flat DMD fee**, deterring spam or trivial rooms.  
  * Aligns incentives with meaningful use of blockchain resources.

---

### **Room Types & Rules (1st phase)**

| Room Type | Writer Eligibility | Reader Eligibility | Creation Trigger |
| :---- | :---- | :---- | :---- |
| Proposal Room | Eligible validator pool owners | Public | Proposal creation |
| General Validator | Eligible validator pool owners | Public | At deployment |
| Validator Blog | Eligible owner of the associated validator pool | Public | On validator registration |

* Room identifiers and names are **immutable**. Phase 2 posting rules may be updated by the room creator where supported by the contract; these access-control settings are separate from the immutable room identity.  
* Messages are **permanent** (stored on-chain), cannot be edited or deleted.  
* Validator pool owners must meet eligibility **at the time of posting**, as checked by the smart contract. Eligibility must be applied consistently across Phase 1 room types; the term does not by itself mean membership in the current active validator set.

---

### **Front-End Behavior (Diamond UI)**

* Proposal page → Linked chat room (tab/button)  
* Validator page → Linked blog/chat  
* General validator chat → Validator list (separate tab)

---

## **S.2 Use Cases**

### **Use Case 1: Create Proposal-Linked Chatroom**

**Actors**

* Any DMD holder  
* Diamond UI frontend  
* Smart contract system

**Trigger**

* Any DMD holder submits a governance proposal.

**Preconditions**

* The proposer meets the DAO proposal-submission conditions, including the proposal phase and applicable fees, and has enough DMD for gas.

**Flow**

1. Any DMD holder submits a new proposal via Diamond UI.  
2. Smart contract automatically creates a chatroom linked to the proposal ID.  
3. Chatroom is initialized with rules: only eligible validator pool owners can post, everyone can read.  
4. Room ID is attached to the proposal object and indexed.  
5. Frontend displays a “Chat” tab in the proposal detail view.

**Alternative Flow**

\-

**Exception Flow**

* If the proposal fails to be created (e.g., out of gas, not enough DMD), the room is not initialized.

***

### **Use Case 2: Post in Proposal-Linked Room**

**Actors**

* Validator pool owner  
* Smart contract  
* Diamond UI frontend

**Trigger**

* The validator pool owner opens a proposal page and chooses to write a message.

**Preconditions**

* The connected wallet belongs to an eligible validator pool owner.  
* The room exists and its rules permit posting by that pool owner.

**Flow**

1. The validator pool owner opens the proposal room in the UI.  
2. The validator pool owner types and sends a message.  
3. Message is signed by wallet and pushed on-chain.  
4. The smart contract checks the sender’s eligibility and room rules, then stores the message and emits a *MessagePosted* event if authorized.  
5. Frontend refreshes message list.

**Alternative Flow**

* If the frontend identifies the pool owner as ineligible, it disables posting. The contract independently enforces eligibility even if the frontend state is outdated or the transaction is submitted directly.

**Exception Flow**

* If the sender is ineligible, room rules prohibit posting, or the transaction fails (e.g., insufficient gas), the message is not stored.

***

### **Use Case 3: Read Proposal Chatroom**

**Actors**

* Any user  
* Diamond UI frontend

**Trigger**

* User navigates to a proposal detail page.

**Preconditions**

* Proposal and its room exist.  
* Frontend is not blocking the room (e.g., not blacklisted).

**Flow**

1. User opens a proposal page.  
2. UI queries messages for the proposal room.  
3. Messages are rendered in the UI chronologically.  
4. Message author and address are displayed with each post.

**Alternative Flow**

\-

**Exception Flow**

\-

***

### **Use Case 4: General Validator Chatroom Access**

**Actors**

* Validator pool owner  
* Any reader  
* Smart contract  
* Diamond UI frontend

**Trigger**

* The validator pool owner visits the general validator chat page (created on deployment for validators' communication).

**Preconditions**

* The connected wallet belongs to an eligible validator pool owner.  
* The room was deployed with the correct rules for eligible validator pool owners.

**Flow**

1. The validator pool owner opens general chatroom.  
2. The validator pool owner types a message and submits it.  
3. Message is signed and broadcast on-chain.  
4. The contract checks the sender’s eligibility and room rules before storing the message. Once confirmed, the message is publicly readable, subject to frontend display filtering.

**Alternative Flow**

* If the pool owner no longer meets posting eligibility, the frontend disables posting and the contract rejects any message transaction from that sender.

**Exception Flow**

* Posting fails if the sender is ineligible, room rules prohibit posting, or the wallet cannot cover gas.

***

### **Use Case 5: Create Validator Blog**

**Actors**

* Validator pool owner  
* Smart contract  
* Diamond UI frontend

**Trigger**

* A validator pool is registered in the system for the first time.

**Preconditions**

* The validator pool has been successfully registered.  
* Blog creation is tied to the registered pool and its owner wallet address.

**Flow**

1. Upon registration, the system auto-generates a "blog" chatroom.  
2. Posting rights are assigned to the associated pool owner’s wallet, subject to posting eligibility.  
3. The validator pool owner sees the blog section on their page.  
4. Any user can view posts; only the eligible owner of the associated pool can write.

**Alternative Flow**

\-

**Exception Flow**

* The blog is not initialized if pool registration fails.

***

### **Use Case 6: Post in Validator Blog**

**Actors**

* Validator pool owner  
* Smart contract  
* Diamond UI frontend

**Trigger**

* The validator pool owner wants to share a message with followers.

**Preconditions**

* Blog room already exists.  
* The connected wallet is the owner of the pool associated with the blog and is eligible to post.

**Flow**

1. The validator pool owner opens their blog page.  
2. The validator pool owner writes and posts a message.  
3. The contract verifies that the sender owns the associated pool and meets posting eligibility, then stores the message on-chain.  
4. Public sees the message on the blog page.

**Alternative Flow**

* Replies by other users remain an open question and are outside the confirmed Phase 1 scope. Phase 1 blog posting is limited to the eligible owner of the associated pool.

**Exception Flow**

* Posting fails if the sender is not the associated pool owner, is ineligible, or lacks DMD for gas.

***

### **Use Case 7: Blacklisted Chat Rooms**

**Actors**

* Frontend (Diamond UI)  
* Server host (for hosted version)  
* End user (for local version)

**Trigger**

Certain chat rooms must be hidden from display within the Diamond UI interface, either due to legal obligations (server-hosted version) or personal/user filtering (locally run version).

**Preconditions**

* A configuration file named *hidden\_rooms.json* exists.  
* This file is either maintained by the server host or by the local user.  
* Diamond UI is configured to load and reference *hidden\_rooms.json* at startup and during runtime rendering.

**Flow (Server-Hosted Diamond UI)**

1. The server host maintains a *hidden\_rooms.json* file listing banned or hidden room IDs (e.g., by room name or room hash).  
2. During rendering, the UI excludes any room listed in *hidden\_rooms.json* from all views:  
   * Proposal-linked chat tabs  
   * Validator pages  
   * Chatroom lists or search results  
3. If a user tries to access a blacklisted room directly, the UI either blocks access or displays a limited message (“This room is hidden.”)  
4. Messages from those rooms are not rendered anywhere in the interface.  
5. Server maintainers may update the file in response to abuse reports, legal takedown requests, or policy violations.  
6. Users cannot override or bypass this behavior on the hosted UI.  

**Flow (Locally Run Diamond UI)**

1. A local user runs their own Diamond UI instance.  
2. The user may use the default *hidden\_rooms.json*, modify it, or delete it.  
3. At runtime, the UI applies the same filtering logic: rooms in the list are hidden from view.  
4. Messages from hidden rooms are not rendered.  
5. The user has the option to:  
   * Remove rooms from the list to re-enable them  
   * Clear the file entirely to show **all chatrooms**, bypassing any enforced filters.

**Alternative Flow**

* A local user may choose to **ignore** the *hidden\_rooms.json* file entirely to view all rooms and messages.  
* The **server-hosted Diamond UI** will **continue to enforce hidden room policies**, even if a user accesses hidden room links directly.

**Exception Flow**

* **Hosted UI:** If the room-filter configuration is missing, corrupted, or cannot be loaded, the frontend logs the error and does not render chatroom content until a valid configuration is available. Direct room links must follow the same rule. An explicitly configured empty list is valid and is not a loading failure.
* **Local UI:** The user may explicitly disable filtering. If filtering is enabled but its configuration cannot be loaded, the UI displays a warning and lets the local user choose whether to restore the configuration or continue without filtering.

***

### **Use Case 8: Hide Specific Messages from Display**

**Actors**

* Diamond UI frontend  
* Server host (for hosted version)  
* Local user (for self-hosted version)

**Trigger**

Certain messages need to be hidden from display in the Diamond UI interface, either for legal, moderation, or user preference reasons.

**Preconditions**

* A configuration file named *hidden\_messages.json* exists, maintained by the server host or by the local user.  
* Diamond UI is configured to load this file at startup and apply filtering rules during message rendering.  
* Each hidden message is identified by a unique identifier (e.g., *messageId, txHash, or roomId \+ timestamp \+ sender*).

**Flow (Server-Hosted Diamond UI)**

1. The server host maintains a *hidden\_messages.json* file containing a list of message IDs or hashes.  
2. When rendering a chatroom, the frontend checks each message against the hidden list.  
3. If a message matches a hidden entry:  
   * The message is not rendered in the chat feed.  
   * Optionally, a placeholder can be shown (e.g., “This message has been hidden.”).  
4. This behavior is enforced globally and cannot be overridden by public users.  
5. Moderators or legal teams update the list as necessary.

**Flow (Locally Run Diamond UI)**

1. The user runs their own Diamond UI instance.  
2. A local version of *hidden\_messages.json* is used.  
3. The user may:  
   * Manually add message IDs to the file to hide them.  
   * Remove entries to re-enable them.  
   * Delete or clear the file to view all messages.  
4. Hidden messages are filtered during runtime just as on the server version.

**Alternative Flow**

* Local users may bypass all message hiding by deleting or emptying *hidden\_messages.json.*  
* The server-hosted UI will continue to enforce hidden message logic consistently.

**Exception Flow**

* **Hosted UI:** If the message-filter configuration is missing, corrupted, or cannot be loaded, the frontend logs the error and does not render chat messages until a valid configuration is available. It must not fall back to an unfiltered feed. An explicitly configured empty list is valid.
* **Local UI:** The user may explicitly disable filtering. If filtering is enabled but its configuration cannot be loaded, the UI displays a warning and lets the local user choose whether to restore the configuration or continue without filtering.

***

### **(Phase 2\) Use Case 9: Create Custom Chatroom**

**Actors**

* Any DMD-holding user  
* Smart contract

**Trigger**

* User opens “Create Room” UI

**Preconditions**

* The wallet meets the configured room-creation conditions, if any. A minimum balance of 100 DMD is an illustrative proposal, not a finalized parameter.  
* Wallet signs and authorizes room creation.

**Flow**

1. User enters room name and rules (posting eligibility, reply on/off).  
2. Pays room creation fee.  
3. Smart contract deploys room and links it to creator.  
4. Room appears in user dashboard or “My Rooms.”

**Alternative Flow**

* Where the contract supports dynamic posting rules, the room creator may update them after creation. The room identifier and name remain unchanged.

**Exception Flow**

* Room creation fails if fee is not paid or name is invalid (e.g., blacklisted).

