
# Diamond UI

### H.1 GENERAL INFORMATION

#### H.1.1 System Overview

**Diamond UI** is a unified platform for the DMD community’s operations. It gives access to the validators list, epoch and network statistics, DMD news and partners, Decentralized Autonomous Organization decisions, and a personal profile for every network participant. The user has the ability to lock coins in staking mode, receive rewards, unstake the coins and many other operations.

The dapp is created with the purpose of providing an understandable and transparent way to operate your DMD coins. It is a huge upgrade to the ‘old’ Staking UI with updated features and design.

The DAO is part of the new Diamond UI, but it is a separate module from the userflow point of view, so you can see the User Guide for the functionality [here](https://github.com/DMDcoin/whitepaper/wiki/G.-Decentralized-Autonomous-Organization).

#### H.1.2 User Access Levels

**User, who doesn’t connect a wallet:** the user who has access to the Staking UI Homepage, which contains network/epoch statistics, the validators list with the detailed page, FAQ.

**Validator Candidate, who connects a wallet:** the user who meets the conditions required to become a validator candidate inside the DMD ecosystem. The user has access to his profile, where he can manage his stake, and see the score, the voting power, his delegates and validators he staked on top. Moreover, he can set up a node operator share.

**Any DMD token holder, who connects a wallet:** the user who prefers not to run his own validator candidate node or doesn't own enough minimum required DMD amount(10000). The user has the ability to stake on validator candidates and receive rewards. He has his own version of the profile to see the stake on other candidates and the details.

### H.2 GETTING STARTED

The DMD network allows any full node with 10,000 DMD to become a validator candidate, and any coin holder with at least 100 DMD can stake their coins on validator candidate nodes. In this way, coin holders can signal the nodes they trust most to be reliable or stable, increasing their chance of being selected to be part of the active validator set more often. The maximum DMD per node is 50,000 DMD, either held by the node or staked by DMD coin holders. Up to 438 nodes are possible, based on the amount of DMD in circulation.

Validation rotates among the validation candidates, with 25 being picked randomly every 12 hours, called the Epoch. During the Epoch, the validator nodes use the Honey Badger Byzantine Fault Tolerance consensus protocol to validate transactions, and Epoch rewards are distributed equally among nodes. The distribution algorithm is weighted such that every node will get chosen to be in the Validator Set in proportion to the amount of staking on the node.

In addition to earning rewards by being a validator candidate or a delegated staker on top of a validator, the configurable node operator share is another way to have a fair share of DMD Diamond’s epoch reward. It is a reward mechanism where a node owner delegates a share of their node owner rewards to a different node operator address. It’s designed for DMD Diamond coin holders who want to earn rewards by owning a node but don’t have the technical skills to operate it. For example, you might have the minimum 10,000 DMD Diamond coins required to be a validator candidate but lack the technical know-how to operate a blockchain node on a Linux server. A way to maintain node ownership (rather than opting to be a delegated staker on another validator candidate) and still earn node owner rewards (at the end of the epoch) is to delegate node operation to another candidate with the necessary skills, ultimately sharing the node owner rewards with them.

#### H.2.1 Accessing the Staking Platform

_Option 1_

1. Visit the official website of the DMD blockchain staking platform. Link: To be added by dev team once open beta is launched
2. Click ‘Connect’ to connect your wallet.
> [!IMPORTANT]  
> Diamond UI supports Metamask native wallet, Walletconnect, Brave and Coinbase wallets

_Option 2_

The Diamond application is designed as a DApp so you can just download it from a GitHub page and launch it locally from your device inside your browser.

In this case, you don’t need to interact with our UI page, but you can directly interact with the blockchain and even replace the API server to your own node or any DMD node that provide API access for interacting with the blockchain.

Some centralized stored data like Grafana statistics could be empty if the centralized servers are offline, but basic interaction with the DMD network for staking purposes will be possible even if all our websites are offline.

#### H.2.2 Homepage

Users who haven’t connected wallets have access to the main page of the Staking UI with

1. Network and Epoch statistics (the indexes related to the network and epoch state)
2. DMD news (the section related to the latest news inside the DMD ecosystem) - future planned upgrade
3. Top 5 validator candidates list (top 5 with the highest total stake)
4. DMD Ecosystem participants (the partner’s list)
5. FAQ.

Moreover, they can go to the full validator candidate list with the total stake, voting power, and score visible. The validator candidate detailed page is available as well.
Once a wallet is connected, the users see their personal profile, where all the important information about their coins is stored with:

1. Username (can be changed through DMD renaming system) - future planned upgrade
2. Stake (if enough they can create a pool as a validator candidate)
3. Voting power (for validator candidates; it is calculated as %: amount of coins staked by the validator candidate to the whole amount of coins in staking mode)
4. Stake on other candidate and the list of the adderesses (in case if the user staked DMD on one or several validators)
5. Score (for validator candidates; combined score value, based on the results of generating the shared key, the stability of the validator connection and misbehavior reports from other validators)
6. Delegates list (for validator candidates; the list of accounts, who staked on the validator candidate)
7. [Node operator share](https://github.com/DMDcoin/whitepaper/wiki/D.-The-DMD-Diamond-Blockchain's-Solutions#d63-node-operator-share) value (if exists)
8. DAO phase (the DAO period: either Proposal phase or Voting phase)
9. DMD News (the section related to the latest news inside the DMD ecosystem) - future planned upgrade
10. Network and Epoch statistics (the indexes related to the network and epoch state)
11. Top 5 validator candidates (top 5 with the highest total stake)

#### H.2.3 Create a pool

Any user who wants to be a validator candidate needs to create a pool and stake his coins. To do it, you need to connect your wallet, go to your personal profile and click the ‘Create a pool’ button. 

After that, a pop-up appears where you can choose the number of coins you want to lock (minimum 10000 DMD), moreover, you need to provide a public key of the node. 

If you want to share the the node owner reward with the node operator, activate the checkbox. Once it is activated, you need to provide the node operator address and reward % you want to pass to the node operator, allowing a portion of you share as a validator (20%) to be forwarded (0.001% - 20% (20% means 100% of the node owner reward)). A node operator address can be set up anytime after the pool creation in the personal profile. It is editable once per epoch. One target address can be active at a time; setting a new one disables the old one.

After that click the ‘Create’ button. A wallet pop-up will appear, asking for approval for the transaction. Click ‘Approve’ to finalize the pool creation. After the transaction is completed, the amount appears in the my stake and node stake information, and the voting power is calculated for your stake.

#### H.2.4 Remove a pool

It is possible to remove a pool, but the validator candidate must not be a part of active set. A new pool can never be setup with the same address that was used in a previous pool (by removing empty pools we can exclude them for all data collections and history). To perform the pool removal, click on the ‘Remove pool’ button in the personal profile.

You can’t remove or unstake the part of the pool (less than 10000 DMD minimum required), the full amount of coins must be removed at once.

#### H.2.5 Validator candidate list

To see all the available validators, click the Validators tab or the ‘See full list’ button below the Top 5 validator candidates on the Homepage. A list of all validators will be shown.

Every validator candidate has Wallet or Username information, status, total stake, voting power, and score mentioned in the list. If you have connected your wallet with at least the minimum amount of coins to be available for staking (100 DMD), ‘Stake’ button appears near the validator candidate, and you can stake on top (the mandatory condition is that the validator candidate must be valid or active, and have less than 50000 DMD). You can stake on active candidates, but your coins will become active in the next Epoch. If you have already staked on the validator candidate, you will see your stake near the validator candidate in the list. In this case, you can either delegate more or unstake your coins.

Filters for the page include

- All
- Active candidates (the candidates who are part of active validators set)
- Valid candidates (the candidates who can be elected to be active in the next epoch)
- Invalid candidates (the candidates who is flagged unavailable on the blockchain or has not enough stake)
- Candidates I've staked on

#### H.2.6 Delegate coins

To delegate tokens to your desired validator, click the ‘Stake’ button near the validator you wish to delegate on the Validator list page. You can also delegate from the Validator detailed page.

A form will appear, showing the validator and a field to enter the amount to lock in staking mode. Enter the amount of tokens you wish to lock and click ‘Stake’. Please note, that the minimum required amount for delegation is 100 DMD. A wallet popup will appear, asking for approval for the transaction. Click ‘Approve’ to finalize the lock in staking mode. After the transaction is completed, a popup will indicate that the tokens were successfully locked.

Your tokens are now delegated to the selected validator. You can now see the delegated amount next to the validator in the validator list. If you choose the active validator to stake on top, the coins locked will become active and earn rewards for you in the next Epoch only. The staking pop-up will notify about it.

In the next releases, there will be the ability to ‘Redelegate’ the coins from one validator candidate to another. In this case, if you want to move your tokens to a different validator, you can use the ‘Stake’ button. Once you click it, a popup will show up with information about the validators you have already staked coins on and the proposal that you choose the amount you would like to redelegate to the new validator. 

#### H.2.7 Unstake coins

If you want to remove your coins from a validator, you can use the ‘Unstake’ button on the Validator list or detailed page. Once you click on it, a pop-up will show up asking you which amount you would like to unstake. The flow is applicable to the validator candidate stake as well, when you want to withdraw rewards, the only limitation is that the minimum required stake amount (10000 DMD) is not available to be touched, you can return coins back only be removing the node. 
‘Unstake’ button triggers the calculation of DMD you are able to unstake at the moment and the amount, which can be ordered. You need to unstake available coins first to proceed with the order flow. Click on the ‘Unstake’ button and approve the transaction in your wallet. 
Moreover, you can unstake your coins from active validator in such a way, that the delegator minimum stake must be left in staking mode. It can be further unstaked, once the validator candidate is moved from the active set. 

Order flow takes place if some of the coins are not available to be unstaked at the moment, as they are part of the stake of the active validator or pending validator, who is preparing to become active in the next epoch (usually the status lasts for 5 minutes maximum). So firstly you need to unstake all available coins, Diamond UI tells you the amount. To order DMD you need to create a separate unstake request by clicking on ‘Unstake’ once again. In this case, as well, the amount to be ordered will be shown on the UI. Your ordered coins will be kept till you claim them as soon as the Epoch ends.

To claim coins, please, click ‘Claim’ button near your stake amount in the validator candidates list. The button appears near your staked coins on the Epoch end and it means, that your ordered coins are ready to be unstaked.

#### H.2.8 Auto-restake

Every Epoch end all claimable rewards are accredited to the staked balance of the validator and his delegates. It means that there is no additional entity for reward storage, but your rewards are added to the stake and can be further unstaked if needed.

Example:

You have staked 500 DMD on the validator, common reward received is 100 DMD (let’s assume that your reward is 10%). It means that at the next Epoch your stake becomes 510 DMD.

#### H.2.9 Validator candidate detailed page

You can inspect the main information about every validator on the validator detailed page. Here there are

- Username (if exists) - planned in future releases
- Wallet
- Status (Active candidate is part of the active set; Valid - is not part of the active set, but can be elected and announced availability; Invalid - a candidate who is flagged unavailable on the blockchain or has not enough stake)
- Total candidate’s stake
- Node stake
- Stake on other candidates
- Score
- Voting power
- List of delegates with username/address and delegated stake
- Validator candidate’s participation during the DAO phase. Please note, that historic proposals are not presented on the page, but you can navigate to the DAO historic proposals' storage to find the voting results of the previous voting phases

If you have already staked on the candidate, it is possible to lock more coins in staking mode on the page or unstake your coins.
