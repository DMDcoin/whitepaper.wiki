
# Diamond UI

### H.1 GENERAL INFORMATION

#### H.1.1 System Overview

Diamond UI serves as a platform for the DMD community's operations. It offers access to the validators list, epoch and network statistics, DMD news and partners, Decentralized Autonomous Organization (DAO) decisions, and personal profiles for every network participant. Users can lock coins in staking mode, receive rewards, unstake coins, and perform various other operations.

This dapp is designed to provide a clear and transparent way to manage your DMD coins, significantly upgrading the ‘old’ Staking UI with enhanced features and an updated design.

While the DAO is integrated into the new Diamond UI, it functions as a separate module from a user flow perspective. You can find the User Guide for its functionality [here](https://github.com/DMDcoin/whitepaper/wiki/G.-Decentralized-Autonomous-Organization).

#### H.1.2 User Access Levels

_**Validator Candidate with a connected wallet**_: This user meets the requirements to become a validator candidate within the DMD ecosystem. They have access to their profile, where they can manage their stake, view their score, voting power, delegates, and the validators they've staked on. Additionally, they can set up a node operator share.

_**DMD coin holder with a connected wallet:**_ This user, who prefers not to run their own validator candidate node or doesn't own the minimum required DMD amount (10,000), can stake on validator candidates and receive rewards. They have a personalized profile to view their stakes on other candidates and see detailed information.

### H.2 GETTING STARTED

The DMD network allows any full node with 10,000 DMD to become a validator candidate, and any coin holder with at least 100 DMD can stake their coins on these validator candidate nodes. This mechanism lets coin holders signal which nodes they trust the most for reliability and stability, thereby increasing those nodes' chances of being selected for the active validator set. The maximum amount of DMD per node is capped at 50,000 DMD, either held by the node itself or staked by coin holders. Based on the DMD in circulation, up to 438 nodes can participate.

Validation duties rotate among the candidate nodes, with 25 nodes selected randomly every 12 hours, known as the Epoch. During each Epoch, these validator nodes use the Honey Badger Byzantine Fault Tolerance consensus protocol to validate transactions, and rewards for the Epoch are distributed equally among the nodes. The distribution algorithm ensures that every node has a chance to be included in the Validator Set in proportion to the amount of staking on the node.

Besides earning rewards as a validator candidate or a delegated staker, there's the configurable node operator share, another method to earn a fair share of DMD Diamond’s epoch reward. This mechanism allows a node owner to delegate a portion of their rewards to a different node operator address. It's tailored for DMD Diamond coin holders who want to earn rewards through node ownership but lack the technical expertise to operate it. For instance, if you have the minimum 10,000 DMD Diamond coins required to be a validator candidate but lack the skills to manage a blockchain node on a Linux server, you can delegate node operation to someone with the necessary skills, thus sharing the node owner rewards with them.

#### H.2.1 Accessing the Staking Platform

_Option 1_

1. Visit the official website of the DMD blockchain staking platform. Testnet URL: https://testnet-ui.bit.diamonds/ Mainnet URL: https://ui.bit.diamonds/
2. Click ‘Connect’ to connect your wallet.

> Diamond UI supports Metamask native wallet, Walletconnect, Brave, Coinbase wallets and others. The full list of the wallets tested together with the Diamond UI is presented at the bottom of the page. To view your balance in DMD instead of USD in Metamask, navigate to Settings -> General and enable the 'Show native token as main balance' checkbox.

_Option 2_

The Diamond application, designed as a DApp, can be downloaded from GitHub and launched locally in your browser.

This setup allows you to bypass our UI page and interact directly with the blockchain. You can also replace the API server with your own node or any DMD node that provides API access.

While some centralized data like Grafana statistics might be unavailable if centralized servers are offline, you can still perform basic interactions with the DMD network for staking purposes even if all our websites are offline.

#### H.2.2 Homepage

Users with connected wallets have access to Personal Profile:

* Username: Can be changed through the DMD renaming system (future planned upgrade).
* Stake: Total stake of the network participant and his pool (if it was created).
* Create a pool option: For validator candidates if the amount of DMD exceeds 10000.
* Voting Power: Calculated as the percentage of coins staked by the validator candidate relative to the total coins in staking mode.
* Stake on Other Candidates: List of addresses where the user has staked DMD on one or several validators.
* Score: Combined score value based on key generation results, validator connection stability, and misbehavior reports.
* Delegates List: Accounts that have staked on the validator candidate.
* Node Operator Share: [Node operator share](https://github.com/DMDcoin/whitepaper/wiki/D.-The-DMD-Diamond-Blockchain's-Solutions#d63-node-operator-share) value, if applicable.
* DAO Phase: Current DAO period, either Proposal or Voting phase.
* DMD News: Latest news within the DMD ecosystem (future planned upgrade).
* Network and Epoch Statistics: Indexes related to the network and epoch state.
* Top 5 Validator Candidates: List of the top 5 validators with the highest total stake.

#### H.2.3 Create a pool

To become a validator candidate, follow these steps:

1. Connect your wallet.
2. Go to your personal profile.
3. Click the ‘Create a pool’ button.

Next, a pop-up will appear, allowing you to:

1. Select the number of coins you want to lock (minimum 10,000 DMD).
2. Provide the public key of the node.

If you wish to share the node owner reward with the node operator, check the box and enter the node operator address along with the reward percentage (0.001% to 20%).

You can set up the node operator address anytime after pool creation through your personal profile. Note that it can be edited once per epoch, and only one target address can be active at a time. Setting a new address will disable the old one.

Finally, click the ‘Create’ button. A wallet pop-up will prompt you for transaction approval. Click ‘Approve’ to finalize the pool creation. Once the transaction is complete, the staked amount and node information will be updated, and your voting power will be calculated.

#### H.2.4 Remove a pool

To remove a pool, the validator candidate must not be part of the active set. Once removed, the same address cannot be used for a new pool. To remove a pool, click the ‘Remove pool’ button in your personal profile.

It's important to note that you cannot remove or unstake a portion of the pool if it falls below the minimum requirement of 10,000 DMD. The entire amount must be removed at once.

#### H.2.5 Validator candidate list

To see all available validators, click the Validators tab or the ‘See full list’ button below the Top 5 validator candidates on the Homepage. This will display a list of all validators.

Each validator candidate in the list includes:

* Wallet or Username information
* Status
* Total stake
* Voting power
* Score
* Connectivity report (CR): Value, based on how many other active validators did report bad connectivity towards that node
* Miner address
* Public key

If you have connected your wallet and have at least 100 DMD (minimum required for staking), a ‘Stake’ button will appear next to the validator candidate. You can stake on top of valid or active candidates with less than 50,000 DMD. Note that while you can stake on active candidates, your coins will only become active in the next Epoch. If you have already staked on a validator candidate, your stake will be visible next to the candidate in the list, and you will have options to delegate more or unstake your coins.

Filters for the page include:

* All: Display all candidates.
* Active candidates: Candidates who are part of the active validators set.
* Valid candidates: Candidates eligible for election in the next epoch.
* Invalid candidates: Candidates flagged as unavailable on the blockchain or lacking sufficient stake.
* Candidates I've staked on: Candidates you have staked on.

#### H.2.6 Delegate coins

To delegate tokens to your chosen validator, follow these steps:

1. Click the ‘Stake’ button near the desired validator on the Validator list page or from the Validator detailed page.
2. A form will appear, displaying the validator and a field to enter the amount of tokens to lock in staking mode. Enter the amount (minimum 100 DMD) and click ‘Stake’.
3. A wallet popup will appear for transaction approval. Click ‘Approve’.

Your tokens are now delegated to the selected validator, and you can see the delegated amount next to the validator in the list. If you stake on an active validator, your coins will become active and earn rewards starting from the next Epoch. This information will be indicated in the staking pop-up.

Upcoming Feature: Redelegation In future releases, you will be able to ‘Redelegate’ tokens from one validator candidate to another. To redelegate, click the ‘Stake’ button, and a popup will show information about your current stakes and allow you to select the amount you wish to redelegate to a new validator. 

#### H.2.7 Unstake coins

To remove your coins from a validator, follow these steps:

1. Click the ‘Unstake’ button on the Validator list or detailed page.
2. A pop-up will appear, asking for the amount you wish to unstake. Note that the minimum required stake amount (10,000 DMD) cannot be partially unstaked; the full amount must be removed by removing the node.
3. The ‘Unstake’ button will calculate the DMD you can currently unstake and the amount that can be ordered. Unstake available coins first to proceed with the order flow, then approve the transaction in your wallet.

You can also unstake from an active validator, provided the minimum stake amount remains in staking mode. This minimum can be further unstaked once the validator candidate is no longer part of the active set.

If some coins cannot be unstaked immediately because they are part of an active or pending validator's stake, you will need to follow the order flow:

1. Unstake all available coins first, as indicated by Diamond UI.
2. Create a separate unstake request for the remaining amount by clicking ‘Unstake’ again. The amount to be ordered will be shown on the UI, and these coins will be kept until you claim them after the Epoch ends.

To claim your coins, click the ‘Claim’ button next to your stake amount in the validator candidates list. This button appears at the end of the Epoch, indicating your ordered coins are ready to be unstaked.

#### H.2.8 Auto-restake

At the end of each Epoch, all claimable rewards are credited directly to the staked balance of the validator and their delegates. This means there is no separate entity for reward storage; instead, your rewards are added to your stake and can be unstaked if needed.

Example:

If you have staked 500 DMD on a validator and receive an epoch reward of 100 DMD (assuming your reward is 10%), your stake will increase to 510 DMD at the next Epoch.

#### H.2.9 Validator candidate detailed page

* Username: If available (planned for future releases).
* Wallet Address
* Status:
  + Active: Part of the active set.
  + Valid: Not part of the active set, but eligible for election and has announced availability.
  + Invalid: Flagged as unavailable on the blockchain or does not have enough stake.
* Total Candidate's Stake 
* Node Stake + history
* Stake on Other Candidates + History
* Score + History
* Voting Power
* List of Delegates: Includes username/address and the delegated stake.
* Validator Candidate's Participation during the DAO Phase: Note that historic proposals are not presented on this page, but you can navigate to the DAO historic proposals' storage to find previous voting results.

If you have already staked on a candidate, you can lock more coins in staking mode or unstake your coins directly from this page.

### H.3 DMD Key Management Tools Compatibility with Diamond UI
> Community members experience

| Participant | Wallet / Key Management Tool | Access Method | OS / Device | Experience Summary | Issues / Limitations | Notes / Takeaways |
| --- | --- | --- | --- | --- | --- | --- |
| helmut_bit.diamonds | Brave Wallet | Brave browser | Windows 11 | Works well for DMD Diamond | No direct issue reported with Brave Wallet on this setup | Uses this as main desktop setup |
| helmut_bit.diamonds | MetaMask app | Mobile app | Android | Works for smaller-value address | Prefers not to keep access to large addresses on mobile; UI works better on bigger screens |  |
| helmut_bit.diamonds | MetaMask | Apple devices | Apple devices | Different behavior observed compared to other platforms | No specific technical issue detailed, but consistency differs | Indicates platform-specific differences |
| helmut_bit.diamonds | MetaMask | Edge browser | Windows | Previously problematic | At one MetaMask update, sending was blocked due to a cross-chain support check, even for DMD-to-DMD transactions; GitHub issue was opened | This issue pushed user to switch to Brave |
| Saint Danbo | MetaMask | Firefox extension | Various OS | Partially works | UI sometimes requires account switching in MetaMask to refresh properly; MetaMask becomes unresponsive in less than a day, suspected memory leaks; requires Firefox restart | Uses separate browser profile for security/isolation; only runs MetaMask when necessary |
| Pokeytex | MetaMask | Chrome extension | Not specified | Positive experience | No issues reported so far | Has not tested sending coins to an exchange |
| Amin | MetaMask | Built-in browser inside MetaMask | iPhone, latest iOS | Everything works as expected | No issues reported | Strong positive mobile experience in this setup |
| Amin | MetaMask | Chrome browser connected to MetaMask | iPhone | Mostly works | Small visual bugs | Functional, but not as smooth visually |
| Trimegistus | MetaMask | Brave and Edge browsers | Windows 11; sometimes Windows 10 and Linux | Mostly good experience | One or two failed deposit/withdraw attempts, possibly caused by the external platform rather than MetaMask/DMD | Cross-platform usage appears stable overall |
| shveicar | MetaMask plugin | Supremium portable browser | Windows 7 | No recent problems noticed | No issues reported with this setup | Uses older OS by choice; notes newer browsers like Firefox/Brave are not compatible with Windows 7 now |
| KrisDMD | WalletConnect + SafePal wallet | Chrome browser | macOS | Good experience | No issues with validator experience |  |
| KrisDMD | Rabby Wallet | Chrome extension | Windows 11 laptop | Custom network was added without issues; staking and unstaking are working | No issues reported | Positive test result; Rabby appears compatible for core staking flows; very user-friendly and comfortable to use |
| KrisDMD | Coinbase Wallet | Chrome extension | Windows 11 laptop | Custom network was added without issues; staking and unstaking are working | No issues | Nothing special, it is just working |
| KrisDMD | OKX Wallet | Chrome extension | Windows 11 laptop | Custom network was added without issues | At the staking stage, the transaction could not be confirmed because the confirmation button was grayed out and not clickable | Looks like a MetaMask clone, but staking could not be completed |
| KrisDMD | Enkrypt Wallet | Chrome extension | Windows 11 laptop | Custom network was added without issues; wallet felt intuitive and comfortable; staking and unstaking are working | No issues | Comfortable and user-friendly wallet that worked without issues |
| KrisDMD | TokenPocket | Chrome extension | Windows 11 laptop | Custom network was added without issues; wallet was moderately intuitive, but staking could not be completed | Diamond UI returned a transaction receipt error with invalid params / expected 0x-prefixed hex string | Usable wallet overall, but staking failed due to a transaction-related error |
| KrisDMD | Zerion | Chrome extension | Windows 11 laptop | Custom network was added without issues after enabling Testnet Mode; staking and unstaking worked, but sending tDMD back to MetaMask failed | Sending tDMD back to MetaMask failed due to invalid params / unknown `chainId` field | Comfortable and user-friendly overall, but not recommended for the DMD ecosystem at the moment |
| KrisDMD | OneKey | Chrome extension | Windows 11 laptop | Custom network was added without issues and tDMD was received successfully, but staking could not be completed | Staking failed with JSON RPC execution exception | Wallet felt intuitive and generally easy to use, but staking was not successful |
| KrisDMD | Trust Wallet | Chrome extension | Windows 11 laptop | Custom network was added without issues; receiving, staking, unstaking, and sending tDMD worked successfully | No issues reported | Intuitive wallet with all required functionality working correctly |