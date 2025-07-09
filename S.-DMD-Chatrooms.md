## **S.1 Overview**
### **Purpose and Philosophy**

* **Goal**: To create an *on-chain communication tool* that **eliminates dependence on third-party services** for important discussions in a decentralized project, especially around **governance proposals**.

* **Design principle**: Communication should be **trustless and verifiable**, ensuring each message is tied to a blockchain address and its privileges (e.g., being a validator).

* **Not meant as a WhatsApp replacement**: Because each message costs a fee (paid in DMD), the system is intended for **serious, infrequent, and public communication**.

---

### **Privacy & Censorship Resistance**

* **Not a privacy tool**: All messages are **publicly visible**, even if only selected users are allowed to write. This design avoids potential misuse (e.g., by terrorists) and promotes transparency.

* **Censorship resistance** is a foundational value: Messages once written on-chain cannot be deleted, making it ideal for **permanent, immutable public records**.

---

### **Phase 1: Core Use Cases**

1. **Proposal-Linked Rooms**

   * Automatically created when a proposal is made.  
   * Everyone can read, only validators can write.  
   * Rooms are **linked to the proposal** and navigable from the proposal's UI page.

2. **Validator-Only Chat**

   * A **general-purpose chat room** for validators to communicate outside of proposal contexts.  
   * Writing restricted to validator pool owners; read access is open to all.

3. **Validator Blog**

   * Each validator may have a **public message board**.  
   * Used for sharing updates, decisions, or statements.  
   * Writing restricted to the validator; could allow or disable replies.

---

### **Technical Rules and Spam Protection**

* **Access Control** Rules:

  * **Minimum DMD balance** (e.g., 100 DMD) required to post (for phase 2, when everyone can write).  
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

   * Any DMD user can create a room by **paying a creation fee** (e.g., 10 DMD).  
   * Fee helps **prevent spam** and is **soft-burned** into **Reinsert pot**.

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
| Proposal Room | Validator owners | Public | Proposal creation |
| General Validator | Validator owners | Public | At deployment |
| Validator Blog | Validator owner | Public | On validator registration |

* Rooms are **immutable**: names and metadata cannot be changed.  
* Messages are **permanent** (stored on-chain), cannot be edited or deleted.  
* Validators must meet eligibility **at the time of posting**.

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

* Any DMD holder has enough DMD to pay the proposal creation fee.

**Flow**

1. Any DMD holder submits a new proposal via Diamond UI.  
2. Smart contract automatically creates a chatroom linked to the proposal ID.  
3. Chatroom is initialized with rules: only validators can post, everyone can read.  
4. Room ID is attached to the proposal object and indexed.  
5. Frontend displays a “Chat” tab in the proposal detail view.

**Alternative Flow**

\-

**Exception Flow**

* If the proposal fails to be created (e.g., out of gas, not enough DMD), the room is not initialized.

***

### **Use Case 2: Post in Proposal-Linked Room**

**Actors**

* Validator  
* Smart contract  
* Diamond UI frontend

**Trigger**

* Validator opens a proposal page and chooses to write a message.

**Preconditions**

* Validator address is active and recognized.  
* Room exists and rules permit validator posting.

**Flow**

1. Validator opens the proposal room in the UI.  
2. Validator types and sends a message.  
3. Message is signed by wallet and pushed on-chain.  
4. Smart contract stores message and emits *MessagePosted* event.  
5. Frontend refreshes message list.

**Alternative Flow**

* If frontend shows validator is ineligible (e.g., lost validator status), posting is disabled at UI level.

**Exception Flow**

* Transaction fails (e.g., gas error) → Message not posted.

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

* Validator  
* Any reader  
* Smart contract  
* Diamond UI frontend

**Trigger**

* Validator visits the general validator chat page (created on deployment for validators' communication).

**Preconditions**

* Validator is still in the validator registry.  
* Room was deployed with correct validator-only rules.

**Flow**

1. Validator opens general chatroom.  
2. Validator types a message and submits it.  
3. Message is signed and broadcast on-chain.  
4. Message becomes visible to all users.

**Alternative Flow**

* If validator is removed or unbonded, frontend disables their posting UI.

**Exception Flow**

* Posting fails due to low balance or expired validator status.

***

### **Use Case 5: Create Validator Blog**

**Actors**

* Validator  
* Smart contract  
* Diamond UI frontend

**Trigger**

* Validator is registered in the system for the first time.

**Preconditions**

* Validator is onboarded.  
* Blog creation is tied to validator address.

**Flow**

1. Upon registration, the system auto-generates a "blog" chatroom.  
2. Posting rights are assigned to the validator wallet.  
3. Validator sees the blog section on their page.  
4. Any user can view posts; only validator can write.

**Alternative Flow**

\-

**Exception Flow**

* Blog room creation fails if validator is not properly onboarded or misconfigured.

***

### **Use Case 6: Post in Validator Blog**

**Actors**

* Validator  
* Diamond UI frontend

**Trigger**

* Validator wants to share a message with followers.

**Preconditions**

* Blog room already exists.  
* Validator is eligible to post.

**Flow**

1. Validator opens their blog page.  
2. Validator writes and posts a message.  
3. Message is posted to chain.  
4. Public sees the message on the blog page.

**Alternative Flow**

* Room could be configured to disallow replies or discussion (open question if we need replies at validator blog).

**Exception Flow**

* Posting fails if validator lacks DMD balance.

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
4. Messages from hidden rooms are suppressed, and only wallet addresses are shown where applicable.  
5. The user has the option to:  
   * Remove rooms from the list to re-enable them  
   * Clear the file entirely to show **all chatrooms**, bypassing any enforced filters.

**Alternative Flow**

* A local user may choose to **ignore** the *hidden\_rooms.json* file entirely to view all rooms and messages.  
* The **server-hosted Diamond UI** will **continue to enforce hidden room policies**, even if a user accesses hidden room links directly.

**Exception Flow**

* If *hidden\_rooms.json* is missing or corrupted, the frontend logs a warning at startup: ‘Warning: Hidden room configuration not found. All rooms will be shown.’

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

* If hidden\_messages.json is missing or corrupted, the frontend logs a warning: ‘Warning: Hidden message configuration not found. All messages will be shown.’

***

### **(Phase 2\) Use Case 9: Create Custom Chatroom**

**Actors**

* Any DMD-holding user  
* Smart contract

**Trigger**

* User opens “Create Room” UI

**Preconditions**

* User wallet holds minimum DMD (e.g., 100 DMD).  
* Wallet signs and authorizes room creation.

**Flow**

1. User enters room name and rules (posting eligibility, reply on/off).  
2. Pays room creation fee.  
3. Smart contract deploys room and links it to creator.  
4. Room appears in user dashboard or “My Rooms.”

**Alternative Flow**

* If rules are dynamic, the user may later update who can post.

**Exception Flow**

* Room creation fails if fee is not paid or name is invalid (e.g., blacklisted).

