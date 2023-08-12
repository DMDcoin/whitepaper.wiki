# Network Participants 


**Coin Holders & Wallets** 

Any coin holder on the DMD network can stake their tokens on validators to earn Epoch rewards and to vote when governance decisions become available in versions DMDv4.1 and onward. The staking will be available from a web-based dApp accessible for anyone with a wallet that supports a custom Ethereum style network and WalletConnect, such as Minerva, Metamask, or MyEtherWallet 12. Anyone with DMDv3 must upgrade to a new wallet and claim DMDv4 as described in the Migration from DMDv3 to DMDv4 section, and then they can easily participate in the securing and governance of the network.




**Validators**


DMD Diamond v4 utilizes validators for the transactions, as per the HBBFT protocol. Each elected (active) validator receives an equal share of Epoch rewards for cooperative contributing to block creation and validating the transactions and compute smart contract executions on the DMD blockchain in a defined timeframe (one Epoch), each active validator shares the rewards among themselves and their delegates. The validation process has been described in detail in the Secure Consensus section.

Block rewards for active validators and delegates on them are split proportionally according to the number of coins staked for that validator. However, the minimum to the validator will be 30% of the block reward. If the validator’s share of the staked coins is less than 30%, the validator gets 30% and the rest 70% is distributed among the coin holders proportionally according to their stakes.
Validator candidates require:

● Full node installation of the DMDv4 chain on a Linux server with the DMD version of Open Ethereum which include the DMDv4 extensions including HBBFT/POSDAO and the proper configuration

● Internet with Static IP address and a reliable 24/7 uptime.

● Minimum collateral of 10,000 DMD (from validator candidate owner), maximum 50,000 DMD can be staked on one validator candidate (combined from the owner and others who stake on top of his node).

● Link to address of the node that delivers the work.

● The validator candidate registration and collateral locking through the POSDAO dApp.

Note that the node address is not the same as the address where the coins are coming from. Validator candidates re-stake the coins they earn as rewards. Validator candidates and dPOS stakers on top of them can adjust (deposit or withdraw) staked coins anytime (inside the allowed range) and the change (transaction of coins) happens at the next Epoch (12 hours).

POSDAO whitepaper refers to validators and all dPOS staker on top of him as a mining pool. DMD Diamond prefers the terminology validator candidate because no mining is conducted in the DMD network and the word mining is misleading.

