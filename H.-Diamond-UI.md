Diamond UI is the DMD ecosystem's interface for staking, validator pool management, network information, DAO governance, and human-readable names. It connects users to the network's contracts and public records through a web application.

**On this page**

- [Overview and Access](#h1-overview-and-access)
- [Staking and Pool Management](#h2-staking-and-pool-management)
- [Network and Participant Information](#h3-network-and-participant-information)
- [Governance and Naming](#h4-governance-and-naming)
- [Wallet Connections and User Resources](#h5-wallet-connections-and-user-resources)

<a id="diamond-ui"></a>
<a id="h1-general-information"></a>
<a id="h11-system-overview"></a>
<a id="h21-accessing-the-staking-platform"></a>

## H.1 Overview and Access

The [Diamond UI Mainnet](https://ui.bit.diamonds/) provides access to the live DMD network. A separate [Diamond UI Testnet](https://testnet-ui.bit.diamonds/) supports testing. Public information can be viewed without connecting a wallet; transactions require a connected account and wallet confirmation.

The application can also be run locally and configured to use an available DMD RPC endpoint, including a user's own node. This provides an alternative to the hosted interface. Contract interactions still require network access and an operational endpoint; services such as hosted statistics may have separate availability requirements.

<a id="h12-user-access-levels"></a>
<a id="h2-getting-started"></a>
<a id="h23-create-a-pool"></a>
<a id="h24-remove-a-pool"></a>
<a id="h26-delegate-coins"></a>
<a id="h27-unstake-coins"></a>
<a id="h28-auto-restake"></a>

## H.2 Staking and Pool Management

Diamond UI supports the main staking workflows for coin holders and validator pool owners:

| Participant | Available functions |
| --- | --- |
| **Coin holders and delegators** | Review pools, delegate DMD, add to existing delegations, track stake and rewards, and withdraw available stake or request withdrawal of locked stake. |
| **Validator pool owners** | Register and manage a pool, manage owner stake, review delegates and pool information, configure a node operator reward share, and remove a pool when the contract conditions permit. |

Transaction availability depends on the account's role, pool status, stake balances, and contract rules. An immediate withdrawal and an ordered withdrawal are distinct operations: stake that remains locked requires a withdrawal request and a later claim when eligible.

Allocated staking rewards are added to staked balances. Rewards depend on pool participation and eligibility, rather than on delegation alone. The UI displays staking information; the network's contracts determine selection, reward allocation, and withdrawal conditions.

Pool roles, staking limits, and operator arrangements are described in [Network Participants](https://github.com/DMDcoin/whitepaper/wiki/D.-Network-Features-and-Participation#d6-network-participants). Reward funding is described in [Coin Economy](https://github.com/DMDcoin/whitepaper/wiki/F.-Coin-Economy).

<a id="h22-homepage"></a>
<a id="h25-validator-candidate-list"></a>
<a id="h29-validator-candidate-detailed-page"></a>

## H.3 Network and Participant Information

The interface provides network and epoch statistics, a validator directory, and participant profiles. Pool information includes stake, delegation, Bonus Score, governance voting weight, and connectivity information where available. Profiles and histories help users review participation over time.

| Validator status | Meaning |
| --- | --- |
| **Active** | The validator belongs to the current active set. Reward eligibility also depends on the applicable participation and availability conditions. |
| **Standby** | The validator is not currently active but is eligible for selection. |
| **Invalid** | The pool does not meet the required conditions, for example because the validator is unavailable or owner stake is below the required minimum. |

Active and Standby pools form the Eligible Candidates group. Selection combines stake, Bonus Score, and randomness; a status or stake balance alone does not guarantee selection or rewards. Detailed status and availability rules are described in [Validators](https://github.com/DMDcoin/whitepaper/wiki/D.-Network-Features-and-Participation#d62-validators).

## H.4 Governance and Naming

The DAO module provides access to proposals, voting, results, and proposal history. Eligible pool owners vote through their governance accounts, while delegators participate indirectly through their choice of pool. The interface also exposes finalization and execution actions when permitted by the proposal's state. The governing rules are described in [DAO Governance](https://github.com/DMDcoin/whitepaper/wiki/G.-DAO-Governance).

The DMD Naming System associates human-readable names with addresses in supported interface views. Its registration, ownership, activation, and moderation rules are described in [DMD Naming System](https://github.com/DMDcoin/whitepaper/wiki/R.-DMD-Naming-System). For step-by-step instructions, see [Manage DMD Names](https://github.com/DMDcoin/whitepaper/wiki/U.-Diamond-UI-User-Guide-and-Wallet-Compatibility#u7-manage-dmd-names).

<a id="h3-dmd-key-management-tools-compatibility-with-diamond-ui"></a>

## H.5 Wallet Connections and User Resources

Users connect through supported wallet integrations, including browser wallets and WalletConnect-compatible applications. Compatibility depends on the wallet, connection method, device, and operation being performed. WalletConnect is a connection method rather than a separate wallet.

The [Diamond UI User Guide and Wallet Compatibility](https://github.com/DMDcoin/whitepaper/wiki/U.-Diamond-UI-User-Guide-and-Wallet-Compatibility) contains practical staking and pool-management instructions, recorded wallet test results, and known issues. It distinguishes successful operations from partial compatibility and community reports. The [DAO Proposal and Voting Guide](https://github.com/DMDcoin/whitepaper/wiki/Q.-DAO-Proposal-and-Voting-Guide) covers proposal submission and voting.
