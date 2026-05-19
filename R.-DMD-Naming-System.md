## **R.1 Overview**

The DMD Naming System introduces decentralized identity and human-readable addressing to the DMD Diamond blockchain.

It allows users to register unique usernames as NFTs (ERC-721) linked to wallet addresses. These names can function as:

- wallet aliases
- chat handles
- DNS-compatible identifiers
- identity anchors across DMD ecosystem tools

Each name is fully owned on-chain, transferable, and verifiable.

---

## **R.2 Key Features**

### Usernames as NFTs

Each registered name is minted as an ERC-721 NFT, ensuring:

- uniqueness
- transferable ownership
- verifiable on-chain history

### Single Active Name per Address

Users can own multiple addresses, and each address can have several names. But only one name per address can be set as “active.”

The active name is publicly associated with the address.

### Fee Model

Registering a username requires the following fees in addition to network gas fees:

| Fee Type | Purpose |
|---|---|
| Minting Fee | Payment required to create the username NFT |
| Activation Fee | Paid when switching the active username |
| Transfer Fee | Paid when the NFT is transferred to another wallet |

#### Minting Fee

The Minting Fee represents the economic cost of creating a username NFT.

Initial default value:

```text
5 DMD
```

The system aims to maintain a ~$10 equivalent price for registering a name.

Because the token price fluctuates, the minting fee is governed through DAO ecosystem parameters.

DAO governance can modify the fee using the following steps:

```text
0.078125 0.15625 0.3125 0.625 1.25 2.5 5 10 20 40
```

If the price deviates significantly from the target, the community may submit a proposal to adjust the parameter.

All minting fees are transferred to the Reinsert Pot.

#### Activation Fee

Activation fees are calculated as a percentage of the Minting Fee.

| Activation Event | Fee |
|---|---|
| First activation | Free (gas only) |
| 1st change | 10% of minting fee |
| 2nd change | 20% of minting fee |
| 3rd & later | 30% of minting fee |

All activation fees are transferred to the Reinsert Pot.

#### Transfer Fee

The Transfer Fee is enforced directly at the NFT smart contract level and is required for every successful username transfer.

The Diamond UI is aware of this logic and automatically includes the required Transfer Fee when performing transfers.

Third-party applications, wallets, or NFT marketplaces can also support transfers if they implement the required fee logic correctly.

If a transfer attempt is made through a tool that does not support the required Transfer Fee mechanism, the transaction will fail at the smart contract level.

The Transfer Fee is calculated as a percentage of the Minting Fee.

| Action | Fee |
|---|---|
| Transfer via Diamond UI | 10% of Minting Fee |

### Renewal via Dead Man Switch

Names remain valid for 10 years from the last interaction by the owning address.

To retain ownership, the address must send a keep-alive transaction.

If no interaction occurs during the 10-year window:

- the name expires
- the name becomes publicly claimable

The Diamond UI will provide reminders during the final year.

A DMD name owner can trigger the keep-alive transaction anytime he wants so that the 10-years counter starts from that point once again.

### Search, Mint and Trade

The system includes:

- built-in username availability search
- format validation
- on-chain minting via smart contracts

### Fully Transparent History

The system records:

- creator address
- creation timestamp
- transaction reference
- ownership transfers
- activation/deactivation history

All history is verifiable on-chain.

### DNS Integration (Phase 2)

#### Subdomain Linking

Each username can be linked to a DNS subdomain:

```text
username.dmd.domains
```

#### Managed by a Non-Profit

The `.dmd.domains` DNS zone is operated by a non-profit DMD Association supporting the DMD ecosystem.

The DNS infrastructure:

- monitors on-chain records
- synchronizes DNS configuration automatically

#### Free DNS Records

Basic DNS records supported:

| Record | Purpose |
|---|---|
| A Record | Point to a server IP |
| MX Record | Email routing |

#### Optional Paid Add-Ons

Optional services may be offered by third-party providers:

- web hosting
- email inbox storage
- additional storage services

### Moderation and UI Filtering

#### DAO-Governed Blacklisting

Community members can submit proposals to blacklist inappropriate names.

If approved:

- the name is added to a not-creatable blacklist
- server-hosted UI hides the name

#### UI Filtering

Server-hosted Diamond UI uses:

```text
hidden_names.json
```

Hidden names:

- are not displayed
- the wallet address is shown instead

Local UI installations allow users to manage their own filtering preferences.

### Technical Constraints

#### Username Length

| Rule | Value |
|---|---|
| Minimum length | 2 characters |
| Maximum length | 63 characters |

#### Allowed Characters

Only characters allowed in domain names are permitted:

```text
a-z
0-9
hyphen (-)
```

Hyphen rules:

- cannot start the name
- cannot end the name
- cannot appear consecutively

#### Disallowed Characters

Not allowed:

- uppercase letters
- special symbols
- spaces
- underscores
- periods (`.`)

#### Case Sensitivity

Names are case insensitive.

All names are stored in lowercase.

### Integration with Diamond UI

All name management occurs through Diamond UI, which connects directly to the blockchain.

Users can:

- search names
- register names
- activate/deactivate names
- renew ownership
- view history
- transfer names