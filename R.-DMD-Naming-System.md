This section describes the DMD Naming System, including name ownership, registration, fees, renewal, moderation, and the planned DNS and email integration. Practical instructions are available in [Manage DMD Names](https://github.com/DMDcoin/whitepaper/wiki/U.-Diamond-UI-User-Guide-and-Wallet-Compatibility#u7-manage-dmd-names).

**On this page**

- [Overview](#r1-overview)
- [Ownership and Active Names](#r2-ownership-and-active-names)
- [Registration and Name Format](#r3-registration-and-name-format)
- [Fees and Governance](#r4-fees-and-governance)
  - [Minting Fee](#r41-minting-fee)
  - [Activation Fee](#r42-activation-fee)
  - [Transfer Fee and Application Compatibility](#r43-transfer-fee-and-application-compatibility)
- [Validity and Renewal](#r5-validity-and-renewal)
- [Moderation and Display Filtering](#r6-moderation-and-display-filtering)
  - [Reports and Hosted UI Filtering](#r61-reports-and-hosted-ui-filtering)
  - [DAO-Governed Blacklisting](#r62-dao-governed-blacklisting)
- [DNS and Email Integration](#r7-dns-and-email-integration)
  - [Website Targets and Email Forwarding](#r71-website-targets-and-email-forwarding)
  - [On-Chain Configuration and Synchronization](#r72-on-chain-configuration-and-synchronization)
  - [Ownership Changes and Moderation](#r73-ownership-changes-and-moderation)

## R.1 Overview

The DMD Naming System provides human-readable names for addresses and identities within the DMD Diamond ecosystem. A registered name, such as `alice.dmd`, is represented by an ERC-721 NFT, with ownership and history recorded on-chain.

Names serve as wallet aliases and identifiers in supported ecosystem applications, including Diamond UI and chat services. DNS integration extends their use to websites and email services, as described below.

Diamond UI provides name search, registration, activation, renewal, ownership transfers, and history. For step-by-step instructions, see [Manage DMD Names](https://github.com/DMDcoin/whitepaper/wiki/U.-Diamond-UI-User-Guide-and-Wallet-Compatibility#u7-manage-dmd-names).

## R.2 Ownership and Active Names

An address can own multiple name NFTs, but only one name can be active for that address at a time. The active name is the public name associated with the address in supported views. Ownership and active-name selection are separate: owning several names does not make all of them active. When an address already has an active name, registering another name leaves the new name inactive until the owner activates it. The existing active name remains unchanged.

Names can be transferred to another address subject to the mandatory transfer fee. On-chain records provide verifiable information about the creator, creation time, ownership transfers, active-name changes, and related transactions.

DMD also supports recognition of names registered natively on Ethereum through its naming integration. This does not imply reciprocal recognition of DMD names by Ethereum applications, which requires integration on their side.

## R.3 Registration and Name Format

Registration checks name availability and format before minting the name NFT. The following rules apply to the name itself, excluding the displayed `.dmd` suffix.

| Rule | Requirement |
|---|---|
| Length | 2–63 characters |
| Characters | Lowercase letters `a–z`, digits `0–9`, and hyphens `-` |
| Hyphens | Cannot appear at the beginning or end, or consecutively |
| Excluded characters | Spaces, underscores, periods, and other special symbols |
| Case | Names are case-insensitive and stored in lowercase; uppercase characters are not part of the stored name format |

## R.4 Fees and Governance

Name operations require network gas fees. Minting, changing the active name, and transferring ownership also follow the fee rules below. The current minting fee is a governance parameter; its initial default is not a statement of the current fee.

### R.4.1 Minting Fee

The initial minting fee was **5 DMD**. The economic target is approximately **USD 10** per registration, with adjustments made through DAO governance rather than an automatic fixed-dollar conversion.

The permitted minting-fee values, in DMD, are:

`0.078125, 0.15625, 0.3125, 0.625, 1.25, 2.5, 5, 10, 20, 40`

Community members can propose an adjustment when the DMD-denominated fee diverges from the target. Minting fees are transferred to the Reinsert Pot. See [DAO Governance](https://github.com/DMDcoin/whitepaper/wiki/G.-DAO-Governance) for parameter-change proposals and voting rules.

### R.4.2 Activation Fee

The activation fee depends on how many times an address has changed its active name and is calculated as a percentage of the minting fee.

| Activation event | Fee, excluding gas |
|---|---|
| First activation | Free |
| First change | 10% of the minting fee |
| Second change | 20% of the minting fee |
| Third and subsequent changes | 30% of the minting fee |

Activation fees are transferred to the Reinsert Pot.

### R.4.3 Transfer Fee and Application Compatibility

Every successful name transfer requires a fee of **10% of the minting fee**, in addition to gas. This requirement is enforced by the NFT smart contract, regardless of the interface used.

Diamond UI automatically includes the required transfer fee. A standard NFT transfer through a wallet or marketplace that does not implement this fee mechanism fails at the contract level. Third-party applications can support transfers or trading only by integrating the required transfer-fee logic; ERC-721 support alone is insufficient.

## R.5 Validity and Renewal

Names have a **10-year validity window** under the naming system's inactivity mechanism (Dead Man Switch). The owner can send a keep-alive transaction at any time to restart that window from the time of confirmation.

If the validity window elapses without the required activity, the name expires and becomes publicly claimable. Diamond UI displays expiration information and provides reminders during the final year. Owners can use **Renew** to submit the keep-alive transaction; see [Renew a Name](https://github.com/DMDcoin/whitepaper/wiki/U.-Diamond-UI-User-Guide-and-Wallet-Compatibility#u75-renew-a-name).

## R.6 Moderation and Display Filtering

A name can reach the hosted Diamond UI’s blocklist through a report to the moderation team or a DAO vote. In either case, the hosted UI deactivates the name if it is active and displays the wallet address in its place. While the name is on the blocklist, its owner cannot activate it through the hosted UI. The owner retains the name NFT, and the name and its history remain on the blockchain.

### R.6.1 Reports and Hosted UI Filtering

Select **Report Username** in Diamond UI to send an email to the community moderator for review by the moderation team. If the team upholds the report, it adds the name to the hosted UI’s blocklist. Filing the report alone leaves the name’s status unchanged.

Locally hosted UI installations can manage their own display-filtering preferences.

### R.6.2 DAO-Governed Blacklisting

A community member can submit a **Usernames Moderation** proposal to block a name. The community votes under the applicable DAO rules. Once an approved proposal is executed, the name is added to the same hosted UI blocklist. A rejected proposal leaves the name’s status unchanged.

See [Voting Weight and Approval Thresholds](https://github.com/DMDcoin/whitepaper/wiki/G.-DAO-Governance#g3-voting-weight-and-approval-thresholds) for the applicable voting thresholds and [DAO Proposal and Voting Guide](https://github.com/DMDcoin/whitepaper/wiki/Q.-DAO-Proposal-and-Voting-Guide) for submission, voting, finalization, and execution.

## R.7 DNS and Email Integration

**Status: DNS integration is in the final stages of implementation.** This section describes the agreed functionality; availability in Diamond UI depends on its release.

### R.7.1 Website Targets and Email Forwarding

DNS integration connects a registered name such as `alice.dmd` with the conventional internet subdomain `alice.dmd.domains`.

| Setting | Purpose |
|---|---|
| A record | Points the subdomain to an IPv4 address |
| CNAME record | Makes the subdomain an alias of another domain or hostname |
| Email forwarding | Forwards messages sent to an alias such as `alice@dmd.domains` to the owner's chosen email address |

Only one website target, A or CNAME, can be active at a time. Email forwarding is a separate setting and does not provide mailbox storage. A CNAME is a DNS alias rather than a web redirect; website hosting and HTTPS configuration remain the responsibility of the owner or hosting provider.

Basic DNS configuration and email forwarding are provided as free ecosystem services, while changes recorded on-chain require gas. Optional website hosting, dedicated mailboxes, and other paid services are handled separately by external providers.

### R.7.2 On-Chain Configuration and Synchronization

Owners manage their settings through Diamond UI. Creating, updating, or removing a configuration submits a transaction to the naming contract, which stores the authoritative settings on the DMD blockchain.

A synchronization service reads those settings and updates the external DNS provider. Diamond UI does not directly modify the provider's records or expose its API credentials. The service is supported by the non-profit DMD Diamond Association, with DNS infrastructure operated by an external provider.

A synchronization interval of approximately 15 minutes has been proposed. This is not a guaranteed propagation time: synchronization and DNS caching can delay when changes become visible.

### R.7.3 Ownership Changes and Moderation

When a name changes ownership, its existing website and email forwarding settings are automatically cleared on-chain. The synchronization service removes the corresponding provider configuration, subject to synchronization delays and DNS caching. The new owner can configure fresh settings.

Names on the server-side hidden or blocked list are not published to DNS. If a previously published name is subsequently blocked, its existing DNS records are removed through synchronization. See [Moderation and Display Filtering](#r6-moderation-and-display-filtering) for the two ways a name can reach the blocklist.
