DMD Diamond combines connectivity monitoring, validator scoring, and threshold key generation to support network operation across epochs. Connectivity reports help determine when an epoch should end early, Bonus Score influences validator selection, and key generation prepares the next validator set for consensus.

**On this page**

- [Connectivity Monitoring and Epoch Transitions](#n1-connectivity-monitoring-and-epoch-transitions)
  - [Connectivity Reports](#n11-connectivity-reports)
  - [Early Epoch Termination](#n12-early-epoch-termination)
  - [Validator Set Upscaling](#n13-validator-set-upscaling)
- [Bonus Score System](#n2-bonus-score-system)
  - [Score Adjustments](#n21-score-adjustments)
  - [Calculation Examples](#n22-calculation-examples)
- [Validator Key Generation](#n3-validator-key-generation)
  - [Pending Validator Selection](#n31-pending-validator-selection)
  - [Key Generation Rounds](#n32-key-generation-rounds)
  - [Failures and Retries](#n33-failures-and-retries)

## N.1 Connectivity Monitoring and Epoch Transitions

The network monitors validator connectivity to identify conditions that could bring HBBFT consensus close to its fault-tolerance limit. An epoch may end early in response to connectivity failures or to expand a reduced validator set when sufficient eligible candidates are available.

### N.1.1 Connectivity Reports

Validators monitor communication with one another and submit reports when a new disconnection or recovery occurs. A smart contract aggregates these observations and evaluates whether enough validators remain reliably connected to continue the epoch.

Reports include a block number and block hash to identify the chain state to which they refer and help reject outdated information. Reports are also rejected during the **report disallow period** following the start of an epoch. This period is configurable through governance within a range of **3–30 minutes**. See [Governance Parameters](https://github.com/DMDcoin/whitepaper/wiki/G.-DAO-Governance#g4-governance-parameters).

### N.1.2 Early Epoch Termination

A validator is considered faulty when it has been reported as faulty by **2/3 + 1 of the validators not already flagged**. The **Early Epoch End Trigger (t)** is the threshold number of faulty validators used to evaluate early epoch termination when a connectivity report is processed.

**HBBFT fault tolerance (f)** is the maximum number of faulty participants tolerated for a validator set of size **N**, subject to **N > 3f**. The **Early Epoch End Trigger (t)** provides a margin below that limit using **Early Stop Tolerance (S) = 2**. The relationship is **t = max(0, f − S)**: if **f − S ≤ 0**, the threshold is **t = 0**. For the validator sets with fewer than 10 validators listed below, **t = 0**. In this case, early epoch termination is triggered when at least one validator submits a connectivity report about another validator and the report is processed, even if no validator has yet been classified as faulty.

| Validator Set Size (N) | HBBFT Fault Tolerance (f) | Early Epoch End Trigger (t) |
| --- | --- | --- |
| 1–3 | 0 | 0 |
| 4 | 1 | 0 |
| 7 | 2 | 0 |
| 10 | 3 | 1 |
| 13 | 4 | 2 |
| 16 | 5 | 3 |
| 19 | 6 | 4 |
| 22 | 7 | 5 |
| 25 | 8 | 6 |

### N.1.3 Validator Set Upscaling

Upscaling applies when the active validator set contains **16 or fewer validators** and sufficient healthy, eligible candidates are available to increase it toward the target size of **25 validators**. The current epoch is shortened so that a new epoch can begin with a larger validator set.

The duration-based reward allocation is reduced proportionally to the shortened epoch. For example, shortening a planned 12-hour epoch to 6 hours halves this allocation, with other reward conditions unchanged. See [Epoch Rewards and Governance Funding](https://github.com/DMDcoin/whitepaper/wiki/F.-Coin-Economy#f4-epoch-rewards-and-governance-funding).

A larger validator set increases the number of failures that can be tolerated under the HBBFT rules. Validators beyond the required consensus threshold provide additional fault tolerance; they are still members of the active set rather than a separate reserve group.

## N.2 Bonus Score System

Bonus Score reflects validator availability and participation in protocol duties. Each validator starts with a default score of at least **MIN_SCORE = 1**, and subsequent adjustments remain bounded by **MIN_SCORE = 1** and **MAX_SCORE = 1,000**.

The selection weight combines the staking amount and Bonus Score:

**Selection weight = staking amount × Bonus Score**

For equal staking amounts, a score of 1,000 gives 1,000 times the selection weight of a score of 1. Selection also involves randomness; this weight comparison does not guarantee inclusion in the next active set. See [Validator Eligibility and Selection](https://github.com/DMDcoin/whitepaper/wiki/D.-Network-Features-and-Participation#d623-validator-eligibility-and-selection).

### N.2.1 Score Adjustments

The Standby Bonus of **20 points per epoch** below is the initial value documented in [Governance Parameters](https://github.com/DMDcoin/whitepaper/wiki/G.-DAO-Governance#g4-governance-parameters). It is a historical reference value; the current on-chain setting may differ following governance changes.

| Adjustment | Condition and Timing | Score Change | Contract Reference |
| --- | --- | --- | --- |
| **Standby Bonus** | Available validators that are ready to participate but not selected for the current active set. Calculated at epoch end from the duration of availability since the last update. | **+20 points per epoch**, adjusted for the eligible duration; configurable through governance; see [Governance Parameters](https://github.com/DMDcoin/whitepaper/wiki/G.-DAO-Governance#g4-governance-parameters). | `ScoringFactor.StandByBonus` |
| **No Standby Penalty** | Validators marked unavailable when they should be on standby. Calculated at epoch end from the duration of unavailability since the last update. | **−15 points per epoch**, adjusted for the unavailable duration. | `ScoringFactor.NoStandByPenalty` |
| **No Key Write Penalty** | Failure to submit the required key generation PARTs or ACKs. A fixed deduction applies independently of the elapsed time. | **−100 points**. | `ScoringFactor.NoKeyWritePenalty` |
| **Temporary Disconnection Penalty** | Loss of connectivity. Calculated on reconnection from the duration of the disconnection. | Up to **−100 points per epoch**, proportional to the disconnected duration. | `ScoringFactor.BadPerformancePenalty` |
| **Epoch End Unavailability Penalty** | A validator remains disconnected at epoch end. A fixed deduction applies independently of the disconnected duration. | **−100 points**. | `ScoringFactor.BadPerformancePenalty` |

### N.2.2 Calculation Examples

The following examples assume **12-hour epochs**, a **20-point Standby Bonus** as documented for the DAO launch, and the penalty values listed above. All resulting scores remain subject to the minimum and maximum bounds.

- **Continuous standby availability:** A validator starting at a score of 1 and remaining eligible for the Standby Bonus throughout 33 days accumulates 66 epochs of eligible time. The uncapped calculation is **1 + (66 × 20) = 1,321**; the resulting score is capped at **1,000**. This example assumes the validator remains on standby and incurs no penalties.
- **Temporary disconnection:** A 6-hour disconnection produces a duration-based deduction of **100 × (6 / 12) = 50 points** when the validator reconnects. If the validator was also disconnected at an epoch boundary during that interval, the additional **100-point** epoch-end penalty brings the total deduction to **150 points**, subject to the minimum score of 1.

## N.3 Validator Key Generation

Before a new validator set can participate in consensus, its members complete a collaborative process to generate the threshold encryption key for the upcoming epoch.

### N.3.1 Pending Validator Selection

Approximately **5 minutes before the start of a new epoch**, the network begins selecting the next validator set. Selected validators enter the **pending** state and must complete key generation before transitioning to the **active** state.

### N.3.2 Key Generation Rounds

A successful round proceeds through the following stages:

1. **PARTs submission:** Each pending validator submits its keygen PARTs transaction within the designated timeframe.
2. **ACKs submission:** Once all required PARTs have been submitted, each pending validator submits its keygen ACKs transaction within the designated timeframe.
3. **Completion:** When all required ACKs have been submitted, threshold key generation completes and the pending set can become the active validator set for the new epoch.

### N.3.3 Failures and Retries

Missing the deadline for either PARTs or ACKs is handled in the same way: the failing validator loses Bonus Score, is marked unavailable, and is removed from the pending set. Replacement validators are selected, previous submissions are cleared, and the round counter is incremented for a new key generation round.

Validators that fulfilled their submission requirements remain in the pending set, but the restarted round requires new submissions. If **all pending validators fail and no replacements are available**, the pending set remains unchanged.

Keygen transactions are large and remain in the blockchain database even though their operational purpose relates to the corresponding epoch. Avoiding unnecessary retries reduces additional transaction data and repeated preparation work.
