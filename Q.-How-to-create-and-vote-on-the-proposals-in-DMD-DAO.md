# **Q.1 Guide to Creating Proposals in DMD Diamond DAO**

## **Q.1.1 Introduction**

To create a proposal in the DMD Diamond DAO governance system, you must first connect your wallet. Ensure that you have a MetaMask, Walletconnect, Brave or Coinbase account with coins to interact with the Diamond UI.

DMD Diamond DAO operates in two phases:

1. **Proposal Phase** (12 hours for beta and 14 days for mainnet) – DMD Diamond holders create proposals.  
2. **Voting Phase** (12 hours for beta and 14 days for mainnet) – Validator Candidates vote on proposals. Please note that DMD Diamond coin holders indirectly influence voting results, as their staked DMD contributes to the validator candidate's total DAO weight percentage. They can allocate their delegated stake to the validator candidate who aligns with their preferences.

Each proposal type has specific requirements.

## **Q.1.2 Proposal types**

### **1\. Open Proposal Without Payout**

**Purpose**

An open proposal without payout is the simplest proposal type. It is used for:

* Suggesting platform improvements  
* Proposing community events or collaborations  
* General governance discussions

**Steps to Create**

1. **Click "Create Proposal"** during the proposal phase.  
2. **Choose "Open Proposal"** from the dropdown  
3. **Enter Title and Description**  
   * Example title: *"Collaboration with Project X"*  
   * Provide detailed reasoning and supporting information.  
4. **Add a Discussion Link (Optional)**  
   * Link to a forum, Discord, or external discussion source.  
5. **Pay Proposal Fee**  
   * The proposal fee is 50 DMD on the Mainnet (10 DMD on Beta) for all proposal types. It can be changed by submitting an ecosystem parameter proposal.  
6. **Submit Proposal**

If the proposal is accepted and executed, the proposer gets their proposal fee refunded. If rejected, the fee remains in the governance pot.

### **2\. Open Proposal With Payout**

**Purpose**

An open proposal with payout requests funds for a specific purpose.

* Rewarding a contributor  
* Funding for a community project  
* Development-related expenses

**Steps to Create**

1. **Click "Create Proposal"**  
2. **Choose "Open Proposal"** from the dropdown  
3. **Enter Title and Description**  
   * Example title: *"Fund User A for the help with Website Development"*  
   * Provide detailed reasoning and supporting information.  
4. **Specify Payout Details**  
   * **Payout Address:** Enter the recipient’s externally owned account (EOA) address. An Open Proposal is subject to the balance of the Low Majority Contract. You can request funds up to the amount available in that balance. If your request stays within this limit, the standard Open Proposal rules apply. If the requested amount exceeds the Low Majority balance, the funding must come from the Governance Pot, which requires a higher participation and approval threshold.  
   * **Amount:** Specify the amount of DMD requested.  
   * (Optional) Add multiple payout addresses.  
5. **Pay Proposal Fee**  
   * Same as open proposal without payout.  
6. **Submit Proposal**

If approved, the requested amount is sent to the specified address upon execution. If the proposal is accepted and executed, the proposer gets their proposal fee refunded. If rejected, the fee remains in the governance pot.

### **3\. Ecosystem Parameter Change Proposal**

**Purpose**

This proposal type changes predefined governance parameters within Diamond DAO.

* Existing parameters on DAO launch:  
  * Proposal fee  
  * Delegator minimum stake  
  * Minimum gas price  
  * Block gas limit  
  * Governance pot share  
  * Report disallowed period
  * Score gain per Epoch (for valid candidate)

The list will be updated with the new parameters once the community has the necessity in them.

**Steps to Create**

1. **Click "Create Proposal"**  
2. **Choose "Ecosystem Parameter Change Proposal"** from the dropdown  
3. **Select Parameter to Change**  
   * Choose from the predefined list.  
4. **Set New Value**  
   * Must be within the allowed min-max range.  
5. **Enter Justification and Discussion Link (Optional)**  
   * Example: *"Increase proposal fee to 20 DMD to prevent spam."*  
6. **Pay Proposal Fee**  
   * The proposal fee is 50 DMD on the Mainnet (10 DMD on Beta) for all proposal types.  
7. **Submit Proposal**

If approved and executed, the new parameter value takes effect immediately. Changes to these parameters can be made within predefined limits by increasing or decreasing the values within the allowed threshold. See full details [here](https://github.com/DMDcoin/whitepaper/wiki/G.-Decentralized-Autonomous-Organization#g231-proposal-types). 

If the proposal is accepted and executed, the proposer gets their proposal fee refunded. If rejected, the fee remains in the governance pot.

Each parameter from the dropdown list can be changed only once a month. If there are multiple proposals to change the same parameter, all with enough "yes" votes and participation during the single DAO phase, the community will decide which proposal will be finalized and executed.

### **4\. Contract Upgrade Proposal**

**Purpose**

Initiatives to update or replace existing smart contracts within the platform. Contract upgrade proposals allow for updates to any contract owned by the DAO. To submit a proposal, you need to specify the target contract and provide the calldata for the upgrade.

**Steps to Create**

The technical guide explaining how to create the proposal type can be found [here](https://github.com/DMDcoin/whitepaper/wiki/O.-How-to-Create-a-%22Contract-Upgrade%22-Proposal-Using-the-Diamond-UI).   
This is the strongest type, which requires technical knowledge; it is tested on beta by the dev team only.

### **5\. Low Majority Fill proposal**

**Purpose**

The proposal is a subtype of the Contract Upgrade proposal. Its purpose is to top up the Low Majority Contract to make funding for Open proposals. It follows the same approval rules as any standard contract upgrade. 

**Steps to Create**

1. **Click "Create Proposal"**  
2. **Choose "Low Majority Fill"** from the dropdown  
3. **Specify Top up Amount**   
   * Choose DMD amount to be moved from Governance pot to Low Majority contract.  
5. **Pay Proposal Fee**  
   * The proposal fee is 50 DMD on the Mainnet (10 DMD on Beta) for all proposal types. 
6. **Submit Proposal**

If approved, the requested amount is sent to the Low Majority Contract balance upon execution. If the proposal is accepted and executed, the proposer gets their proposal fee refunded. If rejected, the fee remains in the governance pot.

## **Q.1.3 Additional Notes**

* Proposal Dismissal: The proposer can cancel their proposal during the Proposal Phase, but the proposal fee remains in the Governance pot.  
* Voting Process for Open (funding from Low Majority Contract only) and Ecosystem parameters change proposals: 1/3 of all coins participation and 1/3 exceeding "Yes" votes to pass.  
* Voting Process for Contract Upgrade proposals: 1/2 of all coins participation and 1/2 exceeding "Yes" votes to pass.  
* Finalization and Execution: Approved proposals must be finalized and executed.

For more details, refer to [the Diamond DAO GitHub documentation](https://github.com/DMDcoin/whitepaper/wiki/G.-Decentralized-Autonomous-Organization).

# **Q.2 How to Vote on Proposals in Diamond DAO**

## **Q.2.1 Overview**

Voting in Diamond DAO is a crucial process that determines the future of proposals within the ecosystem. This guide provides a step-by-step walkthrough of how to participate in the voting process as a validator candidate or a delegator.

**DAO Phases**

1. **Proposal Phase:** Community members submit proposals.  
2. **Voting Phase:** Begins immediately after the proposal phase ends.  
3. **Finalization & Execution Phase:** Concludes the process and implements approved changes.

**Who Can Vote?**

* **Validator Candidates:** Direct participants in the voting process.  
* **Delegators:** Indirect participants who stake their DMD coins on validator candidates and influence voting through them by increasing their voting power.

**Understanding Voting Power**

* **Voting power** is determined by the amount of DMD coins held  
* It is calculated in %  
* It depends on the weight of the validator candidate stake (including the delegated stake on top of him) within the entire DMD possession  
* It represents the weight of a validator candidate’s vote relative to the entire DAO  
* Delegators influence voting by choosing validator candidates who align with their decisions

**How Voting Results Are Calculated**

Voting results are based on two main indexes:

1. **Exceeding Yes Answers %** – The difference between the percentage of "Yes" votes and "No" votes (%s of the yes and no votes are calculated based on the voting power).  
2. **Participation %** – The percentage of total voting weight that participated in the proposal.

Each proposal type has specific thresholds for these two parameters:

| Proposal Type | Required Exceeding Yes Answers | Required Participation |
| ----- | ----- | ----- |
| Open Proposal (funding from Low Majority contract only) | 1/3 of all DMD possesion | 1/3 of all DMD possesion |
| Ecosystem Parameters' Change | 1/3 of all DMD possesion | 1/3 of all DMD possesion |
| Contract Upgrade; Open proposal (funding from Governance pot) | 1/2 of all DMD possesion | 1/2 of all DMD possesion |

A proposal is accepted if both conditions are met by the end of the voting phase. If not, the proposal is declined by the community.

**Example Calculations**

Example: Total DMD supply \= 1,000,000 DMD

**Accepted Proposal**

* **Participation:** 700,000 DMD (70% of total supply, exceeding the 1/3 requirement)  
* **Positive Answers:** 600,000 DMD (60% of total staked coins)  
* **Negative Answers:** 100,000 DMD (10% of total staked coins)  
* **Exceeding Yes Answers:** 60% \- 10% \= 50% (above the 1/3 threshold)  
* **Result:** Proposal is accepted.

**Rejected Proposal (Low Exceeding Yes Answers)**

* **Participation:** 600,000 DMD (60% of total supply, exceeding the 1/3 requirement)  
* **Positive Answers:** 350,000 DMD (35% of total staked coins)  
* **Negative Answers:** 250,000 DMD (25% of total staked coins)  
* **Exceeding Yes Answers:** 35% \- 25% \= 10% (below the 1/3 threshold)  
* **Result:** Proposal is not accepted.

**Rejected Proposal (Low Participation)**

* **Participation:** 100,000 DMD (10% of total supply, below the 1/3 requirement)  
* **Positive Answers:** 90,000 DMD (9% of total staked coins)  
* **Negative Answers:** 10,000 DMD (1% of total staked coins)  
* **Exceeding Yes Answers:** 9% \- 1% \= 8% (below the 1/3 threshold)  
* **Result:** Proposal is not accepted.

## **Q.2.2 How to Vote**

**1\. Access the Voting Page**

* Navigate to the DAO page.  
* Review the list of active proposals.  
* Choose a proposal to vote

**2\. Review Proposal Details**

Each proposal includes:

* Title and description  
* Payout address and amount (if applicable)  
* New parameter and new proposed value (if applicable)  
* Contract upgrade details (if applicable)  
* Wallet that created the proposal  
* Required participation and approval thresholds  
* Voting bar  
* Discussion link (optional)  
* Voting buttons

**3\. Cast Your Vote**

* You can vote **For** or **Against** the proposal.  
* Once a vote is cast, it can only be changed to the opposite (not removed). Validators are encouraged to make early decisions and stick with them to attract delegates seeking predictable voting results.

**4\. Monitor Voting Results**

* Track Participation and Exceeding Yes Answers in real time.  
* Use the Validator Candidate Participation Table on the Validator page to see how validators are voting.

## **Q.2.3 Delegator Participation**

* A **Validator Candidate Participation Table** on Validator page lists active proposals and how each validator voted.  
* Delegators use this data to decide whether to continue supporting a validator candidate.  
* If a validator candidate does not align with a delegator’s preferences, they can re-delegate their stake to another validator.

## **Q.2.4 Finalizing and Executing Proposals**

**1\. Finalization**

* Required for all proposals before new proposals can be created.  
* Involves recording the final decision and updating the blockchain.  
* Can be done by any community member.  
* During this step, proposal fees (paid for an accepted proposal creation) are refunded to the person who created the proposal.  
* It can be done from the Historic proposals list (see ‘Finalize’ button near the proposal in the list)

**2\. Execution**

* Implements the approved changes.  
* Some proposals (e.g., contract upgrades) must be executed by the original proposer.  
* Open and ecosystem parameter change proposals can be executed by anyone.  
* Occur during the new DAO phase following the phase in which the proposal was created and finalized (so there are 24 hours (beta) and 28 days  (mainnet) to do it after the previous DAO phase ends)  
* New proposals can be created and voted on even if there are unexecuted proposals from the previous DAO phase  
* It can be done from the Historic proposals list (see ‘Execute’ button near the proposal in the list)

## **Q.2.5 Voting Timeframes**

* **Voting phase duration:** 12 hours for beta and 14 days for mainnet  
* **Execution period:** 24 hours and 28 days post-approval accordingly  
* Unexecuted proposals expire after this period, but do not block new proposals.

## **Q.2.6 Conclusion**

Voting in Diamond DAO is designed to be transparent and democratic. Validators and delegators play vital roles in shaping the ecosystem’s governance. By understanding the process, you can actively participate and influence decisions that impact the DAO’s future.