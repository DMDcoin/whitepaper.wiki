# DAO

### G.1 GENERAL INFORMATION

#### G.1.1 System Overview

**DMD Decentralized Autonomous Organization** facilitates decentralized decision-making, ownership, and governance within the DMD ecosystem. The platform introduces a new tool that supports a voting-based decision-making process and promotes transparency in operations. The DAO aspect of this project signifies decentralized governance, where all ecosystem participants can propose platform changes, such as new features, partnerships, or adjustments in tokenomics. Following the proposals, validator candidates cast their votes based on their percentage of the total DAO weight, which includes the amount staked in addition to their own stake. This setup allows any DMD coin holder to take part in the voting process by staking on validator candidates, who then make decisions on behalf of all those who staked with them. This process ensures that decisions are made collectively by the community rather than being controlled by a central authority.

User guide how to create and vote on the proposals with the steps can be found [here](https://github.com/DMDcoin/whitepaper/wiki/Q.-How-to-create-and-vote-on-the-proposals-in-DMD-DAO).

#### G.1.2 User Access Levels

_**User without a connected wallet:**_ This user has access to the DMD DAO proposal list, DAO voting results, and historical proposals. However, they are unable to create proposals or vote in the decision-making process.

_**Validator Candidate with a connected wallet:**_ This user meets the criteria to become a validator candidate within the DMD ecosystem and takes a central role in DAO voting. Validator candidates can create proposals and vote on any active proposals, including their own, during the voting phase. It’s important to note that all validators, including inactive ones, can participate in voting.

_**DMD coin holder with a connected wallet:**_ This user prefers not to run their own validator candidate node or does not own the minimum required 10,000 DMD. They can still participate through delegated staking, provided they possess at least 100 DMD. These users can stake on one or several validator candidates, granting them the authority to vote on their behalf. Consequently, DMD coin holders indirectly influence voting results, as their staked DMD contributes to the validator candidate's total DAO weight percentage. They can reallocate their delegated stake to another validator who aligns with their preferences. Additionally, any DMD coin holder can create a proposal if they agree to pay the creation fee.

### G.2 GETTING STARTED

#### G.2.1 Getting Started

1. Visit the DAO platform to connect your wallet. Testnet URL: https://testnet-ui.bit.diamonds/dao Mainnet URL: https://ui.bit.diamonds/dao
> Diamond UI supports Metamask native wallet, Walletconnect, Brave and Coinbase wallets. To view your balance in DMD instead of USD in Metamask, navigate to Settings -> General and enable the 'Show native token as main balance' checkbox.

2. Learn about the voting mechanisms and decision-making processes of the DAO.

#### G.2.2 DAO Governance Participation

1. Access the governance section of the platform to review and vote on proposals submitted by the community. While every DMD holder can create a proposal, only validator candidates can directly participate in the voting process. Other DMD coin holders can influence the outcome by staking on validator candidates whom they believe will make the right decisions.
2. Engage in discussions and debates within the DAO community to share your opinions and perspectives on proposed changes or decisions.
3. Keep track of the voting process and outcomes to stay informed about the direction of the DAO and any changes being implemented.

##### G.2.2.1 DAO phases

There are two main voting phases in the DMD DAO: the proposal phase and the voting phase. Each phase lasts 14 days (mainnet) or 12 hours (for beta testing), with the voting phase starting immediately after the proposal phase concludes. 

During the proposal phase, DMD holders can create proposals that are shared within the community. These proposals remain in the Active proposals list until the DAO phase ends. During the voting phase, the creation of new proposals is not allowed. However, every validator candidate can vote on the proposals from the Active list, except for the dismissed ones. Once the voting phase ends, a new proposal phase begins.

#### G.2.3 Proposal Submission

1. Submit proposals to the DAO community if you have ideas or suggestions for improvements, changes, or new initiatives. The 'Create Proposal' functionality is available to every DMD participant during the Proposal phase. The creator of a proposal is responsible for paying the creation fee and network fee when a new voting is initiated. If your proposal is accepted by the community, the proposal fee paid at the time of creation is refunded to you during the Finalization step.
2. Follow the guidelines and requirements for submitting proposals, including providing relevant information and details to support your proposal.

##### G.2.3.1 Proposal types

There are three types of proposals supported by the DMD DAO community: open proposals, ecosystem parameter change proposals, and contract upgrade proposals.

\- Open proposal

An open proposal enables members of a decentralized autonomous organization (DAO) to collaboratively share their ideas and expertise to achieve a common goal. By encouraging feedback, suggestions, and insights on various projects and initiatives, it fosters community engagement, innovation, and collective decision-making. Open proposals can be utilized when funding is requested to an EOA address, allowing the community to financially support new initiatives.

To create an open proposal, simply provide a title and a description outlining your idea. Once submitted, the proposal can be further discussed on social media or other communication channels to gather community input. Moreover, you can request funding for one or more Externally Owned Accounts (EOAs) by specifying the payout address and the amount during the open proposal creation process. Once approved and executed, the transaction will be sent, and the funds will be distributed. An Open Proposal is subject to the balance of the Low Majority Contract. You can request funds up to the amount available in that balance. If your request stays within this limit, the standard Open Proposal rules apply. If the requested amount exceeds the Low Majority balance, the funding must come from the Governance Pot, which requires a higher participation and approval threshold. The Low Majority Contract can be topped up by creating a "Low Majority Fill" proposal. This is treated as a subtype of the Contract Upgrade proposal, and it follows the same approval rules as any other contract upgrade. 

Open proposal fields:

* Title: A name for the proposal, which is passed to the blockchain along with the description and discussion link.
* Description: Detailed information about the proposal.
* Optional Discussion Link: An external link to the community topic outside the DAO platform.
* Optional Payout Address: A destination address for the amount to be sent upon proposal execution (please use a native address not a contract address).
* Optional Amount in DMD: The amount sent to the payout address (mandatory if the address is provided).

An open proposal requires 1/3 of total DAO weight participation and 1/3 of exceeding yes votes. If requested funds exceed the Low Majority Contract balace, 1/2 of total DAO weight participation and 1/2 of exceeding yes votes are required. For more details, see section G.2.4 Voting results calculation

\- Ecosystem parameter change proposal

This proposal type allows members of the DMD ecosystem to propose, discuss, and vote on adjustments to key parameters that govern the network. It empowers the community to suggest modifications to critical settings such as gas price, proposal fee, block gas limit, and other factors that influence the ecosystem's performance and functionality.

Changes to these parameters can be made within predefined limits by increasing or decreasing the values within the allowed threshold. The current list of configurable parameters is provided in the table below and may be updated in the future as needed by creating a Contract upgrade proposal.

Ecosystem parameter change fields:

* Title: The name of the proposal, which is passed to the blockchain along with the description and discussion link.
* Description: Detailed information about the proposal.
* Optional Discussion Link: An external link to the community topic outside the DAO platform.
* Parameter Type Dropdown: A list of predefined parameters that can be proposed for change.
* Current Value + Min/Max Values Chart: Displays the current parameter value and the possible minimum and maximum values defined by the community.
* Threshold +/-: The current value can be adjusted by the threshold amount, allowing one proposal to move the value up or down by the threshold amount.

The full list of ecosystem parameters with values:
> The maximum and minimum block time parameters will be implemented in future releases.

| **Parameter**                      | Meaning                                                                   | **Min possible value** | **Max possible value** | **Steps**                                    | **Startvalue (On the DAO launch)** |
|-----|---------------------------------------------------------------------------|------------------------|------------------------|---------------------------------------------|-----------------------------------|
| delegateMinStake, DMD              | Minimum stake required for a delegator to participate                     | 50                     | 250                    | 50, 100, 150, 200, 250                          | 100                               |
| minimumGasPrice, Gwei              | The lowest gas price allowed for transactions                             | 0.1                    | 10                     | 0.1, 0.2, 0.4, 0.6, 0.8, 1, 2, 4, 6, 8, 10             | 1                                 |
| blockGasLimit, mGas                | Maximum gas allowed per block                                             | 100                    | 1000                   | 100, 200, 300, 400, 500, 600, 700, 800, 900, 1000    | 300                               |
| minBlockTime, minutes              | Minimum time it takes to add a new block to the chain                     | 1                      | 5                      | 1, 2, 3, 4, 5                                   | 3                                 |
| maxBlockTime, minutes              | Maximum time it takes to add a new block to the chain                     | 60                     | 1800                   | 60, 300, 600, 1200, 1800                        | 600                               |
| proposalFee, DMD                   | Fee required to create a governance proposal                              | 10                     | 90                     | 10, 20, 30, 40, 50, 60, 70, 80, 90                  | 50                                |
| governancePotShareNominator, %     | The portion of the governance pot allocated to rewards                    | 10                     | 20                     | 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20             | 10                                |
| reportDisallowPeriod, minutes      | Timeframe during which a node announces maintenance to avoid penalties    | 3                      | 30                     | 3, 6, 9, 12, 15, 18, 21, 24, 27, 30                   | 15                                |
| scoreGainPerEpoch, points      | Fixed number of points added to a candidate's score for each Epoch they meet the eligibility criteria.    | 10                      | 50                     | 10, 15, 20, 25, 30, 35, 40, 45, 50                   | 20                                |

> New ladder steps for the minimumGasPrice ecosystem parameter
> ([Issue in progress](https://github.com/DMDcoin/diamond-contracts-dao/issues/75)):
> * 15 gwei
> * 20 gwei
> * 30 gwei
> * 40 gwei
> * 50 gwei - set as active right now 

An ecosystem parameters' change proposal requires 1/3 of total DAO weight participation and 1/3 of yes votes exceeding no votes. For more details, refer to section G.2.4 Voting results calculation. Each parameter from the list can be changed only once a month. If there are multiple proposals to change the same parameter, all with enough "yes" votes and participation during the DAO phase, the community will decide which proposal will be finalized and executed.

> From the user interface, restrictions prevent the creation of Ecosystem Parameter Change proposals with values that fall outside the predefined range. If someone circumvents the UI and directly submits a proposal on the contract with out-of-range parameters, it will be classified as a Contract Upgrade type (which requires a higher participation percentage and a higher exceeding yes percentage). Upon community acceptance and execution, the new value will be implemented and/or the range of values will be updated.

\- Contract upgrade proposal

Members can collaborate on potential upgrades by sharing technical insights, discussing improvements, and proposing changes to enhance the functionality, security, and efficiency of smart contracts. Through transparent voting processes, the community can collectively determine which upgrades should be implemented, ensuring that DMD’s smart contracts stay current and aligned with the evolving needs of the ecosystem.

Contract upgrade proposals allow for updates to any contract owned by the DAO. To submit a proposal, you need to specify the target contract and provide the calldata for the upgrade. The "Low Majority Fill" proposal is a subtype of the Contract Upgrade proposal. Its purpose is to top up the Low Majority Contract to make funding for Open proposals. It follows the same approval rules as any standard contract upgrade. 

> The technical guide explaining how to create the proposal type can be found [here](https://github.com/DMDcoin/whitepaper/wiki/O.-How-to-Create-a-%22Contract-Upgrade%22-Proposal-Using-the-Diamond-UI).
WARNING: Do NOT vote "Yes" for Contract Upgrade proposals created with the "create2" opcode. Please check the proposal details carefully to ensure that no vulnerabilities to the DMD smart contracts are introduced.

Contract upgrade proposal fields:

* Title: The name of the proposal, passed to the blockchain along with the description and discussion link.
* Description: Detailed information about the proposal.
* GitHub Link: An external link to the code changes.
* Target Address: The contract address to be upgraded.
* Calldata: The encoded function selector and arguments used to tell the target contract which function to execute and with what parameters.

A contract upgrade proposal requires 1/2 of total DAO weight participation and 1/2 of yes votes exceeding no votes. For more details, refer to section Voting results calculation.

##### G.2.3.2 Proposal fee

The initial proposal fee is 50 DMD (on mainnet) for all proposal types. This amount can be changed by submitting an Ecosystem Parameter Change proposal.

* If the proposal is approved, the fee is refunded to the proposer.
* If the proposal is rejected, the fee is transferred to the Reinsert Pot.

##### G.2.3.3 Dismiss proposal

A proposal can be dismissed by its creator during the proposal phase; however, both the creation (proposal) fee and the network fee will be forfeited.

#### G.2.4 Voting process

The voting begins immediately after the Proposal phase ends, marking the start of the Voting phase. Only validator candidates can participate directly in the voting process. Other community members can participate indirectly by staking on validator candidates who they believe will make the right decisions.

There are two voting options: to vote for or against a decision. It is possible to change your vote during the Voting phase.

##### G.2.4.1 Voting results calculation

Voting results are based on two main indexes:

* Exceeding Yes Answers %
* Participation %

Each validator candidate has their own Voting Power (%), which depends on the weight of their stake within the entire DAO DMD possession. For each decision, it is possible to calculate the % of the total DAO weight that answered 'yes' and the % that answered 'no'. The difference between these percentages is the ‘Exceeding Yes Answers’. Each proposal type has a minimum required Exceeding Yes Answers value that must be reached for the proposal to be accepted:

* Open Proposal - 1/3 of total DMD possesion (funding from Low Majority contract balance); 1/2 of total DMD possesion (funding from Governance pot)
* Ecosystem Parameters' Change - 1/3 of total DMD possesion
* Contract Upgrade - 1/2 of total DMD possesion

Participation % represents the mandatory % of participants required for each proposal to be accepted. This is based on the Voting Weight (%) of each validator candidate and varies by proposal type:

* Open Proposal - 1/3 of total DMD possesion (funding from Low Majority contract balance); 1/2 of total DMD possesion (funding from Governance pot)
* Ecosystem Parameters' Change - 1/3 of total DMD possesion
* Contract Upgrade - 1/2 of total DMD possesion

If both conditions are met by the end of the Voting phase, the decision is considered accepted and moves to finalization and execution (see sections G.2.5 Finalization and G.2.6 Execution). If not, the decision is not accepted by the community but still needs to be finalized.

_Example of voting results calculation:_

1. OPEN PROPOSAL

Participation: 700000 DMD (let’s consider 1 million coins to be 100%) = 70% (1/3 required for Open proposal type)

Positive answers: 600000 DMD (60% from the total staked coins)

Negative answers: 100000 DMD (10% from the total staked coins)

60%-10% = 50% exceeding Yes (1/3 required for Open proposal type)

Result: the majority of the community agrees with the decision, the participation is rather high, the difference between Yes and No answers is inside the defined range so the proposal is accepted.

2. OPEN PROPOSAL

Participation: 600000 DMD (let’s consider 1 million coins to be 100%) = 60% (1/3 required for Open proposal type)

Positive answers: 350000 DMD (35% from the total staked coins)

Negative answers: 250000 DMD (25% from the total staked coins)

35%-25% = 10% exceeding Yes (1/3 required for Open proposal type)

Result: the majority of the community agrees with the decision, the participation is high, the difference between Yes and No answers is out of the defined range so the proposal is not accepted.

3. OPEN PROPOSAL

Participation: 100000 DMD (let’s consider 1 million coins to be 100%) = 10% (1/3 required for Open proposal type)

Positive answers: 90000 DMD (9% from the total staked coins)

Negative answers: 10000 DMD (1% from the whole participation)

9%-1% = 8% exceeding Yes (1/3 required for Open proposal type)

Result: the majority agrees with the decision, but the participation is low, the difference between Yes and No answers is out of the defined range so the proposal is not accepted.

##### G.2.4.2 Change decision

Every validator candidate can change their vote on a proposal they previously participated in if discussions about the topic bring new ideas or facts. The decision can only be changed to the opposite vote, not dismissed. Delegates should monitor their validator's voting behavior and switch to a validator who maintains consistent opinions. Validators are encouraged to make early decisions and stick with them to attract delegates seeking predictable voting results. Delegates are encouraged to stake their funds on active validators who align with their preferences.

#### G.2.5 Proposal finalization

Finalization is required for each accepted or declined proposal. Once a voting phase ends and a new proposal phase begins, no new proposals can be created until all proposals from the previous phase are finalized. Finalization of a proposal does not equate to its execution. During this step, proposal fees paid for proposal creation are refunded to the creator for accepted proposals only. If the proposer fails to finalize their voting, any other ecosystem participant can finalize it by accessing the Historic Proposals list (see G.2.7 Historic Proposals).

Finalization requires the payment of network fees.

#### G.2.6 Proposal execution

Every accepted proposal needs to be executed to implement the decision. Execution can occur during the new DAO phase following the phase in which the proposal was created and finalized. New proposals can be created and voted on even if there are unexecuted proposals from the previous DAO phase. There is a 28-day timeframe for proposal execution (the duration of the next proposal and voting phase). After this period, proposals cannot be executed. Contract upgrades can be finalized like other proposals, but the execution must be carried out by the proposer.

Execution requires the payment of network fees.

#### G.2.7 Historic proposals

The history of proposals is stored on the blockchain and is accessible in a separate tab of the DAO UI. Users can inspect historic proposals and finalize or execute those that require action.