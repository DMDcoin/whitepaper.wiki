## Solving the Lost Coins Problem (Previously Treasure Digging)

All coins are created at the genesis block and put in different pools for distribution over time through the blockchain rules of DMD. DMDv4 has four pots:

● Claiming pot: The Claiming pot starts as the total amount of coins that should be held by coin holders and are already allocated to the coin holders in DMDv3. At the initiation of the chain, coins are sent directly to their owners as soon as they run the claiming dApp tool to prove ownership of the old DMDv3 address and link it to their new DMDv4 address. The remaining claiming pot is a 1-to-1 representation of all coins that are waiting to be claimed by the DMDv3 coin holders.

● Delta pot: The delta is the coins that would have been generated between the current issuance at DMDv3 snapshot and the maximum total coins of 4.38 million DMD. These are the reserve coins that are released over time in DMDv4 as part of Epoch rewards.

● Reinsert pot: The Reinsert pot is funded with half of the coins that are abandoned by being staked on an inactive validator node. Coins are recovered to the reinsert pot under two circumstances: when people do not claim their DMDv4 coins and when validators are inactive for 10 years. Validator nodes are closed if they are not active for 10 years, so if someone stakes their coins on a validator node that has not been active for 9 years, their stake will be reclaimed 1 year later — but it should be obvious that someone should not stake coins on an inactive validator.

● Governance pot: The Governance pot will be managed by a DAO. The pool is funded by half of the lost coins that are not placed in the reinsert pot, and the coin holders can create and vote on proposals for distribution of the coins. Voting on the use of the Governance pot is weighted according to people’s coin holdings so that the network will vote in the best interest of maintaining the value of the coins.

The block rewards that are allocated from the Delta and Reinsert pools are related to the amount of funds in those pools. As the size of the pool reduces, the amount of DMD per transaction will also reduce. Depending on the value of the coins at the time, this may or may not represent a real change in the reward value for the validators.


**Coins are recovered according to the following schedule:**

● If a DMDv3 holder does not claim their coins within 3 months of the DMDv4 mainnet release, 25% of the coins are recovered and split between the Reinsert and DAO pools. As of the publication of this White Paper, DMDv3 holders can claim their coins, so in fact, they have 6 months from the date of release of the White Paper to claim DMDv4.

● If the DMDv3 holder does not claim their coins within 6 months of the release of DMDv4, another 25% of the coins are recovered.

● If the DMDv3 holder does not claim their coins in 5 years, all coins are recovered and they lose their rights to claim DMDv4. This could happen intentionally if they decide to stay with DMDv3 or if they are simply inactive.

● If a validator candidate is inactive for 10 years, the staked tokens for the validator nodes are recovered into the pools. Also, any delegated staked tokens for that inactive validator are returned to the pool. 

These mechanisms are sustainable over the long term to remove the problem of missing coins, and also to continuously fund the DAO and the Reinsert pool.


## Use of Funds

During the coin rollout, 10% of coins are used to fund the development. In addition, the DAO is funded by 50% of the unclaimed coins in the transition from v3 to v4. The DAO funds will be used to promote the DMD project, as voted on by the community members. Funds can be used for chain upgrade developments, marketing, or any other activity that the coin holders choose to fund based on proposals to the Governance DAO.