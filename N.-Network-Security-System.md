### N.1 Early Epoch End

An early epoch stop occurs when a significant number of network participants fail to engage in the HBBFT Process, pushing the system toward its fault tolerance limit.

#### N.1.1 Node Communication and Smart Contracts

Nodes monitor each other communication and report disconnect/reconnect event of other nodes to a smart contract, which decides on the necessity of an early epoch termination. Observations are submitted only if there is a new communication failure or a recovery.

#### N.1.2 Smart Contract Decision-Making

The smart contract compiles individual connectivity reports from all nodes. It evaluates whether the count of stably connected nodes is sufficient to continue the epoch or if it's too risky, necessitating an early epoch switch.

#### N.1.3 Verifying Chain Data

To ensure that outdated information is not added to the blockchain, senders must include the block number and block hash in their reports to maintain accurate chain data. Additionally, the DMD ecosystem has a parameter called the ‘report disallow period’, which defines the time frame during which reports are not accepted. This period is measured in minutes following the start of a new epoch, during which reports will be declined. The length of this period can be voted on through the DAO, with a minimum duration of 3 minutes and a maximum of 30 minutes.

#### N.1.4 Faulty Nodes and Early Epoch Closure

Communication between nodes is monitored, and faulty nodes are flagged by other nodes. If a critical number of nodes (indicated by the table below) are deemed faulty, the epoch closes early. Hbbft Fault Tolerance (f) - the maximum number of faulty participants, for a specified network size (N), that the system can tolerate. May also be denoted as N > 3f.

Early Epoch End Trigger (t) sets a threshold number of faulty validators in the network, above which a decision on early end of the epoch will be made. A node is considered faulty, if 2/3 + 1 of the not flagged validators reported it as faulty.

Early Epoch End Trigger value is directly related to Hbbft Fault Tolerance value through an Early Stop Tolerance (S) parameter. DMD networks uses Early Stop Tolerance = 2, the resulting formula can be written as t = f - S

| Network Size | HBBFT Fault Tolerance | Early Epoch End Trigger |
| ------------ | --------------------- | ----------------------- |
| 1-3          | 0                     | 0                       |
| 4            | 1                     | 0                       |
| 7            | 2                     | 0                       |
| 10           | 3                     | 1                       |
| 13           | 4                     | 2                       |
| 16           | 5                     | 3                       |
| 19           | 6                     | 4                       |
| 22           | 7                     | 5                       |
| 25           | 8                     | 6                       |

#### N.1.5 Validator Set Upscaling

Upscaling occurs only when the validator set is below the optimal size of 25 validators. If the network detects a sufficient number of healthy, electable candidates, it will trigger an upscaling event. This involves shortening the current epoch's duration to initiate a new epoch with more validators. Consequently, the validators of the current epoch will receive reduced rewards proportional to the shortened timeframe. For example, if the epoch was initially set for 12 hours and is reduced to 6 hours, the rewards will be halved.

The upscaling only takes place when the active validator set is 16 or fewer.

The goal is to maintain a decentralized network, as a larger validator set provides more "spare" validators. In this context, "spare" refers to the fact that only 2/3 + 1 of the validators are required to produce a block, while the remaining validators act as additional security. The larger the validator set, the greater the number of spare validators, which enhances network resilience and security.

### N.2 Bonus Score System

#### N.2.1 Overview

The Bonus Score System is designed to incentivize validators to exhibit good behavior and penalize bad behavior within a blockchain network. Each validator has a bonus score that affects their likelihood of being selected for validation duties. The score ranges between a minimum score (MIN_SCORE) and a maximum score (MAX_SCORE), ensuring that no validator’s score falls below or exceeds these thresholds.
MIN_SCORE: 1
MAX_SCORE: 1000

The Bonus Score is multiplied by the staking amount to determine the likelihood of being selected as an active validator for the next epoch. This means that a validator with a Bonus Score of 1,000 has a likelihood of inclusion that is 1,000 times higher than that of a validator with a Bonus Score of 1.

#### N.2.2 Bonus Score Points
Validators start with a default score (at least MIN_SCORE) and their score is adjusted based on various factors described in the following sections.

##### N.2.2.1 Factors Increasing the Bonus Score

_1) Standby Bonus_

Description: Validators who were available and ready to participate but were not selected for the current validator set.

Impact: Their bonus score increases over time while they remain on standby, making them more likely to be selected in future rounds.

Contract Reference: `ScoringFactor.StandByBonus`

Mechanism: At epoch end, calculates the score increase based on the duration of availability since the last update.

Factor: 20 points / epoch ([DAO votable parameter](https://github.com/DMDcoin/whitepaper/wiki/G.-Decentralized-Autonomous-Organization#g231-proposal-types))

##### N.2.2.2 Factors Decreasing the Bonus Score

_1) No Standby Penalty_

Description: Validators who are marked as unavailable when they should be on standby.

Impact: Their bonus score decreases, reducing their chances of being selected.

Contract Reference: `ScoringFactor.NoStandByPenalty`

Mechanism: At epoch end, decreases the score based on the duration of unavailability since the last update.

Factor: -15 points / epoch

_2) No Key Write Penalty_

Description: Validators who fail to write necessary keys or participate in key generation processes (e.g., missing Part/ACK messages).

Impact: Immediate and significant reduction in their bonus score.

Mechanism: Applies a fixed score deduction regardless of time.

Contract Reference: `ScoringFactor.NoKeyWritePenalty`

Factor: -100 points

_3.a) Temporary Disconnection Penalty_

Description: Validators losing network connectivity.

Impact: Their bonus score decreases proportionally to the duration of disconnection.

Mechanism: On re-connection, calculates the score reduction based on the time interval of disconnection.

Contract Reference: `ScoringFactor.BadPerformancePenalty`

Factor: maximum -100 points / epoch (depends on the disconnection duration)

_3.b) Epoch End Unavailability Penalty_

Description: Validators still disconnected at the end of an epoch.

Impact: Immediate and significant reduction in their bonus score.

Mechanism: Applies a fixed score deduction regardless of time.

Contract Reference: `ScoringFactor.BadPerformancePenalty`

Factor: -100 points

#### N.2.3 Examples
We assume a default epoch length of 12 hours.

For a validator starting with 1(MIN_SCORE) bonus score, being available uninterrupted for 33 days will earn 66 * 15 = 990 bonus points for a total score of 991. 

If the validator is unavailable for 6 hours, then reconnects he will lose 100 * 0.5 = 50 points. If the validator missed an epoch end during that time another 100 points are deducted for a total of 150 points.

### N.3 Key Generation Process for DMD Validators

The DMD network follows a structured process to elect and prepare new validator sets for each epoch. This process is crucial for ensuring the security and functionality of the blockchain.

#### N.3.1 Election of Pending Validators

Approximately 5 minutes before the start of a new epoch, the network begins electing a new validator set. These validators enter a "pending" state and must complete specific tasks to transition to the "active" state. One critical task is generating a threshold encryption key that the active validator set will use to collectively create blocks.

#### N.3.2 Threshold Key Generation 

To generate the threshold encryption key, each pending validator must send keygen **PARTs** and **ACKs** transactions. These transactions are essential for the collaborative creation of the encryption key. The process proceeds as follows:

1. **Submission of Keygen PARTs:** Each pending validator submits their keygen PARTs transaction within a specified timeframe.  
2. **Handling Missing Transactions:** If any pending validators fail to submit their keygen PARTs within the timeframe, they lose score and are removed from the pending set. Replacement validators are then elected to take their place and must begin the key generation process anew.  
3. **Acknowledgment with Keygen ACKs:** Once all keygen PARTs are submitted, each validator must also submit **keygen ACKs** to confirm their participation. If all ACKs are submitted within the designated timeframe, the threshold encryption key is successfully generated, and the pending set becomes the new active validator set.  
4. **Consequences of Failure on ACKs Submission Phase:** If a validator fails to submit keygen ACKs on time, they are removed from the pending set, lose score, and are replaced by newly elected validators. The current contract implementation treats both missed **keygen PARTs** and missed **keygen ACKs** in the same manner. Any missing transactions (PARTs or ACKs) lead to the removal of previous submissions, and the round counter is incremented. Validators who successfully submit their PARTs and ACKs will remain in the pending set.  
   **Corner Case**: If all pending validators fail to submit their transactions and no replacements are available, the pending set will remain unchanged.

#### N.3.3 Optimization and Efficiency

The design of the key generation process discourages multiple rounds of key generation:

* **Score Penalty:** Validators who fail to complete their responsibilities during key generation rounds lose score and also marked as unavailable, incentivizing them to perform their duties efficiently.  
* **Database Impact:** Keygen transactions are large and consume significant space in the blockchain database. Since these transactions are only relevant for 12 hours, minimizing keygen rounds helps maintain the database's long-term efficiency and reduces unnecessary data accumulation.

This system ensures that the validator set is reliable, well-prepared, and operates with minimal disruption to the network.
