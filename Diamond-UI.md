
# Diamond UI

### 1.0 GENERAL INFORMATION

#### 1.1 System Overview

Diamond UI is a unified platform for the DMD community’s operations. It gives access to the validator candidates list, Epoch and Network statistics, DMD news and partners, Decentralized Autonomous Organization decisions, and a personal profile for every network participant. The user has the ability to lock coins in staking mode, receive rewards, unstake the coins and many other operations.

The web application is created with the purpose of providing an understandable and transparent way to operate your DMD coins. It is a huge upgrade to the ‘old’ Staking UI with updated features and design.

The DAO is part of the new Diamond UI, but it is a separate module from the user flow point of view, so you can see the User Guide for the functionality [here](https://github.com/DMDcoin/whitepaper/wiki/7.-Decentralized-Autonomous-Organization).

#### 1.2 User Access Levels

User, who doesn’t connect a wallet: the user who has access to the Staking UI Homepage, which contains network/epoch statistics, the validator candidates list with the detailed page, and the DAO proposal list with voting details.

Validator Candidate, who connects a wallet: the user who meets the conditions required to become a validator candidate inside the DMD ecosystem. The user has access to his profile, where he can manage his stake, and see the score and the history of his funds' movement. Moreover, the validator candidate's detailed page shows the delegators who staked on top of him.

Any DMD token holder, who connects a wallet: the user who prefers not to run his own validator candidate node or doesn't own enough minimum DMD (10000). The user has the ability to stake on validator candidates and receive rewards.

### 2.0 GETTING STARTED

The DMD network allows any full node with 10,000 DMD to become a validator candidate, and any coin holder with at least 100 DMD can stake their coins on validator candidate nodes. In this way, coin holders can signal the nodes they trust most to be reliable or stable, increasing their chance of being selected to be part of the active validator set more often. The maximum DMD per node is 50,000 DMD, either held by the node or staked by DMD coin holders. Up to 438 nodes are possible, based on the amount of DMD in circulation.

Validation rotates among the validation candidates, with 25 being picked randomly every 12 hours, called the Epoch. During the Epoch, the validator nodes use the Honey Badger Byzantine Fault Tolerance consensus protocol to validate transactions, and Epoch rewards are distributed equally among nodes. The distribution algorithm is weighted such that every node will get chosen to be in the Validator Set in proportion to the amount of staking on the node.

Epoch rewards get split equally at the end of the Epoch between all active validators. Each validator then split his share proportionally between the coin owners who staked upon this validator. Misbehaving validators get no rewards at all; their coins get locked, and they cannot become a part of the active set during a few Epochs.

The minimum for the validator will be 30% of the block reward. If the validator’s share of the staked coins is less than 30%, the validator gets 30%, and the rest 70% is distributed among the coin holders proportionally according to their stakes.

Validator candidates re-stake the coins they earn as rewards. Validator candidates and dPOS stakers on top of them can adjust (stake more or unstake) their coins anytime (inside the allowed range) and the change (transaction of coins) happens at the next Epoch (12 hours).

#### 2.1 Accessing the Staking Platform

_Option 1_

1. Visit the official website of the DMD blockchain staking platform
2. Click ‘Sign in’ to connect your wallet. Click ‘Connect Wallet’ to continue. A pop-up window will appear requesting that you connect Staking UI to your DMD wallet. Click ‘Approve’ to continue.

_Option 2_

The Diamond application is designed as a DApp so you can just download it from a GitHub page and launch it locally from your device inside your browser.

In this case, you don’t need to interact with our UI page, but you can directly interact with the blockchain and even replace the API server to your own node or any DMD node that provide API access for interacting with the blockchain.

Some centralized stored data like Grafana statistics could be empty if the centralized servers are offline, but basic interaction with the DMD network for staking purposes will be possible even if all our websites are offline.

#### 2.2 Homepage

Users who haven’t connected wallets have access to the main page of the Staking UI with

1. Network and Epoch statistics (the indexes related to the network and epoch state)
2. DMD news (the section related to the latest news inside the DMD ecosystem)
3. Top 5 validator candidates list (top 5 with the highest total stake)
4. DMD Ecosystem participants (the partner’s list)
5. FAQ.

Moreover, they can go to the full validator candidate list with the total stake, voting power, and score visible. The validator candidate detailed page is available as well. As well as the DAO functionality.

Once a wallet is connected, the users see their personal profile, where all the important information about their coins is stored with

1. Username (can be changed through DMD renaming system)
2. Stake (they can create a pool as a validator candidate)
3. Voting power (is calculated as %: amount of coins staked by the validator candidate to the whole amount of coins in staking mode)
4. Stake on other candidate (in case if the user staked DMD on one or several validators)
5. Score (combined score value, based on the results of generating the shared key, the stability of the validator connection and misbehavior reports from other validators)
6. Delegators list (the list of accounts, who staked on the validator candidate)
7. DAO proposal phase (the DAO period: either Proposal phase or Voting phase)
8. DMD News (the section related to the latest news inside the DMD ecosystem)
9. Network and Epoch statistics (the indexes related to the network and epoch state)
10. Top 5 validator candidates (top 5 with the highest total stake)

#### 2.3 Create a pool

Any user who meets the conditions to be a validator candidate needs to create a pool and stake his coins. To do it, you need to connect your wallet, go to your personal profile and click the ‘Create a pool’ button. After that, a pop-up appears where you can choose the number of coins you want to add and click the ‘Create’ button. A wallet popup will appear, asking for approval for the transaction. Click ‘Approve’ to finalize the pool creation. After the transaction is completed, a popup will indicate that the tokens were successfully locked. Click ‘Done’ to continue. After that, the amount appears in the stake information, and the voting power is calculated for your stake.

If the DMD needs to be unstaked, please click the ‘Unstake’ button near the stake information.

#### 2.4 Validator candidate list

To see all the available validators, click the Validators candidates tab or the ‘See full list’ button below the Top 5 validator candidates on the Homepage. A list of all validators will be shown. To see more validators, you can click the pagination arrows at the bottom of the page.

Every validator candidate has Wallet or Username information, status, total stake, voting power, and score mentioned in the list. If you have connected your wallet with at least the minimum amount of coins to be available for staking (100 DMD), ‘Stake’ button appears near the validator candidate, and you can stake on top (the mandatory condition is that the validator candidate must be valid = be in greed status, and have less than 50000 DMD). If you have already staked on the validator candidate, you will see your stake near the validator candidate in the list. In this case, you can either delegate more or unstake your coins.

Filters for the page include

- All
- Valid candidates (green status)
- Invalid candidates (red status)
- Candidates I've staked on (for delegators only)

#### 2.5 Delegate your coins

To delegate tokens to your desired validator, click the ‘Stake’ button near the validator you wish to delegate on the Validator candidates list page. You can also delegate from the Validator candidate detailed page.

A form will appear, showing the validator and a field to enter the amount to lock in staking mode. Enter the amount of tokens you wish to lock and click ‘Lock coins’. A wallet popup will appear, asking for approval for the transaction. Click ‘Approve’ to finalize the lock in staking mode. After the transaction is completed, a popup will indicate that the tokens were successfully locked. Click ‘Done’ to continue.

Your tokens are now delegated to the selected validator. You can now see the delegated amount next to the validator in the validator list. You will also be given the additional option to ‘Unstake’ from this validator.

In the next releases, there will be the ability to ‘Redelegate’ the coins from one validator candidate to another. In this case, if you want to move your tokens to a different validator, you can use the ‘Stake’ button. Once you click it, a popup will show up with information about the validators you have already staked coins on and the proposal that you choose the amount you would like to redelegate to the new validator. Click on the ‘Lock coins’ button and approve the transaction in your wallet as you did before. At this point, a popup will appear indicating that the redelegation succeeded.

#### 2.6 Unstake coins

If you want to remove your tokens from a validator, you can use the ‘Unstake’ button on the Validator candidates list or detailed page. Once you click on it, a popup will show up asking you which amount you would like to unstake.

Click on the ‘Unstake’ button and approve the transaction in your wallet, as you did before. At this point, a popup will appear indicating that the unstake succeeded.

#### 2.6 Auto-restake

Every Epoch end all claimable rewards are accredited to the staked balance of the validator and his delegators. It means that there is no additional entity for reward storage, but your rewards are added to the stake and can be further unstaked if needed.

Example:

You have staked 500 DMD on the validator, common reward received is 100 DMD (let’s assume that your reward is 10%). It means that at the next Epoch your stake becomes 510 DMD.

#### 2.8 Validator candidate detailed page

You can inspect the main information about every validator on the validator candidate detailed page. Here there are

- Username (if exists)
- Wallet
- Total candidate’s stake
- Personal stake without delegator’s stake
- Score
- Voting power
- List of delegators with username/address and delegated stake
- Validator candidate’s answers to the active proposals during the voting phase. Please note, that historic proposals are not presented on the page, but you can navigate to the DAO historic proposals' storage to find the voting results of the previous voting phases

If you have already staked on the candidate, it is possible to lock more coins in staking mode on the page, redelegate to another candidate or unstake your coins.
