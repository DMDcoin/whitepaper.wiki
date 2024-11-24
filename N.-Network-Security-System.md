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


