# DAO

### G.1 GENERAL INFORMATION

#### G.1.1 System Overview

**DMD Decentralized Autonomous Organization** enables decentralized decision-making, ownership, and governance inside the DMD ecosystem. The application represents a new tool offering a voting-based decision-making process and a transparent way of operating. The DAO aspect of the project represents decentralized governance, where all the participants of the ecosystem can propose the changes to the platform, such as new features, partnerships, or tokenomics adjustments. After that the validator candidates vote according to their percentage of total DAO weight. The percentage includes the amount staked on top of the own stake of the validator candidate. So that any DMD token holder participates in the voting process by staking on the validator candidate, who makes the choice for all the people who staked on him. This process ensures that decisions are made collectively by the community, rather than being controlled by a central authority.

#### G.1.2 User Access Levels

**User, who doesn’t connect a wallet:** the user who has access to the DMD DAO proposal list, DAO voting results, and historic proposals. It is not possible to create proposals or vote for the role.

**Validator Candidate, who connects a wallet:** the user who meets the conditions required to become a validator candidate inside the DMD ecosystem has the ability to take a central role in the DAO voting. It means that validator candidates create proposals and can vote on any active proposals, including their own, during the voting phase. Important: all the validators, incuding inactive ones, can participate in voting.

**Any DMD token holder, who connects a wallet:** the user who prefers not to run their own validator candidate node or doesn't own enough minimum DMD (10000). He can still participate in a similar delegated staking way (a minimum of 100 DMD possession is required). Such users can stake on one or several validator candidates to give them the authority to vote as his representatives. It means that the DMD token holders participate in the voting indirectly but have an influence on the voting results, as their DMD amount influences the percentage of total DAO weight of the validator candidate they have chosen to stake on top. So they can move their delegated stake to another validator, who votes the way they like and participates in the voting process in this way. Anyway, any DMD token holder can create a proposal if he agrees to pay a fee of the creation.

### G.2 GETTING STARTED

#### G.2.1 Getting Started

- Visit the DAO platform to connect your wallet. Link: To be added by dev team as soon as an open beta starts (for everyone to test it).
- Familiarize yourself with the voting mechanisms and decision-making processes of the DAO.

#### G.2.2 DAO Governance Participation

   - Access the governance section of the platform to review and vote on proposals submitted by the community. Every DMD holder can create a proposal, but only validator candidates can participate in the voting process; other DMD token holders can’t make the choice directly, but they can stake on top of the validator candidate who, from their point of view, makes the right decisions. 
   - Participate in discussions and debates within the DAO community to share your opinions and perspectives on proposed changes or decisions.
   - Monitor the voting process and outcomes to stay informed about the direction of the DAO and any changes being implemented.

##### DAO phases

There are 2 main voting phases in the DMD DAO: proposal phase and voting phase. Each phase lasts 14 days. Voting phase starts straight after the proposal phase is finished. During the proposal phase, DMD holders can create votings shared within the community. The proposals of the current proposal + voting phase stay in the Active proposals list till the dao phase finishes. During a voting phase, proposals creation is not available, but every validator candidate can vote on the proposals from the Active list, except from the dismissed ones. Once the voting phase is finished, a new proposal phase starts.

#### G.2.3 Proposal Submission

  - Submit proposals for consideration by the DAO community if you have ideas or suggestions for improvements, changes, or new initiatives. ‘Create proposal’ functionality is available during a Proposal phase to every DMD participant. Creation fee and network fee are paid by the creator of a proposal when a new voting is created. If your proposal is accepted by the comminuty, the proposal fee, paid on the proposal creation, is returned back to you on Finalization step.  
  - Follow the guidelines and requirements for submitting proposals, including providing relevant information and details to support your proposal. 

##### Proposal types

There are 3 proposal types supported by the DMD DAO community: open proposal, ecosystem parameters’ changes, and contact upgrade.

\- Open proposal

The open proposal invites members of the decentralized autonomous organization to contribute their ideas and expertise towards a common goal. The proposal aims to foster collaboration and innovation within the DAO community by encouraging members to share their thoughts, suggestions, and feedback on various projects and initiatives. Open proposal can include one or several transactions that are executed in the event that the proposal is accepted and executed.

Open proposal fields:

- title - a name of the proposal, which is passed to the blockchain together with the description and discussion link
- description - detailed information about the proposal
- optional discussion link - an external link to the community topic outside the DAO platform
- optional payout address - a destination address the amount is sent on the proposal execution
- optional amount in DMD - an amount sent to the payout address (mandatory, if the address is filled in)

Open proposal requires 33% of total DAO weight participation and 33% of exceeding yes votes. See more in the G.2.4 Voting results calculation

\- Ecosystem parameters' change proposal

The proposal type where members can propose, discuss, and vote on changes to the parameters that govern the DMD ecosystem. This proposal aims to enable members to suggest modifications to key parameters such as gas price, proposal fee, minimum block wait time, maximum block wait time (heartbeat) and other elements that impact the functioning of the DMD ecosystem.

Ecosystem parameters' change fields:

- title - a name of the proposal, which is passed to the blockchain together with the description and the discussion link
- description - detailed information about the proposal
- optional discussion link - an external link to the community topic outside the DAO platform
- parameter type dropdown - a parameter name which can be proposed to be changed, the list is predefined by the community
- Current value + min/max values chart - the current value of the parameters as well as possible minimum and maximum values defined by the community
- Threshold +/- - the current value can be changed on the threshold value, so one proposal moves the value +threshold amount or -threshold amount.

The full list of ecosystem parameters with values:
> [!NOTE]  
> The maximum and minimum block time parameters will be implemented in future releases.

| **Parameter**                      | Meaning                                                                   | **Min possible value** | **Max possible value** | **Steps**                                    | **Startvalue (On the DAO launch)** |
|-----|---------------------------------------------------------------------------|------------------------|------------------------|---------------------------------------------|-----------------------------------|
| delegateMinStake, DMD              | Minimum stake required for a delegator to participate                     | 50                     | 250                    | 50, 100, 150, 200, 250                          | 100                               |
| minimumGasPrice, Gwei              | The lowest gas price allowed for transactions                             | 0.1                    | 10                     | 0.1, 0.2, 0.4, 0.6, 0.8, 1, 2, 4, 6, 8, 10             | 1                                 |
| blockGasLimit, mGas                | Maximum gas allowed per block                                             | 100                    | 1000                   | 100, 200, 300, 400, 500, 600, 700, 800, 900, 1000    | 300                               |
| minBlockTime, minutes              | Minimum time it takes to add a new block to the chain                     | 1                      | 5                      | 1, 2, 3, 4, 5                                   | 3                                 |
| maxBlockTime, minutes              | Maximum time it takes to add a new block to the chain                     | 60                     | 1800                   | 60, 300, 600, 1200, 1800                        | 600                               |
| proposalFee, DMD                   | Fee required to create a governance proposal                              | 10                     | 90                     | 10, 20, 30, 40, 50, 60, 70, 80, 90                  | 20                                |
| governancePotShareNominator, %     | The portion of the governance pot allocated to rewards                    | 10                     | 20                     | 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20             | 10                                |
| reportDisallowPeriod, minutes      | Timeframe during which a node announces maintenance to avoid penalties    | 3                      | 30                     | 3, 6, 9, 12, 15, 18, 21, 24, 27, 30                   | 15                                |

Ecosystem parameters’ change proposal requires 33% of total DAO weight participation and 33% of exceeding yes votes. See more in the G.2.4 Voting results calculation

\- Contract upgrade proposal

The proposal can engage in discussions about potential upgrades, share technical expertise, and propose changes to enhance the functionality, security, and efficiency of the smart contracts. By submitting proposals and participating in transparent voting processes, members can collectively decide on which upgrades should be implemented and ensure that the DMD's smart contracts remain up-to-date and aligned with the evolving needs of the community. Contract upgrade proposal can include one or several transactions which are executed in the event that the proposal is accepted and executed.

- title - a name of the proposal, which is passed to the blockchain together with the description and the discussion link
- description - detailed information about the proposal
- GitHub link - an external link to the code changes
- Target address - a contract address to be upgraded
- Calldata - a contract function calldata (Encoded function selector and arguments used to tell the target contract which function to execute and with what parameters)

Contract upgrade proposal requires 50% of total DAO weight participation and 50% of exceeding yes votes. See more in the G.2.4 Voting results calculation

##### Proposal fee

The proposal fee is fixed and stays the same for every proposal type. The start amount is 20 DMD. The proposal fee can be changed by creating an ecosystem parameter change proposal.

##### Dismiss proposal

A proposal can be dismissed by the creator during a proposal phase, but the creation (proposal) fee and the network fee are lost in this case.

#### G.2.4 Voting process

The voting starts as soon as the Voting phase starts straight after the Proposal phase. The voting process is available only for validator candidates. The other community members participate in the voting process indirectly by staking on top of a validator candidate, who makes the right decisions from their perspective.

There are 2 options available for voting: to vote for the decision or against it. It is possible to change the decision during the Voting phase.

##### Voting results calculation

The voting results are calculated based on 2 main indexes:

- Exceeding Yes answers %
- Participation %.

Every validator candidate has his own Voting power(%). It depends on the weight of his stake inside the whole DAO DMD possession. It means that for every decision it is possible to calculate the % of total DAO weight, who answered ‘yes’ and the % of total DAO weight, who answered ‘no’. The difference between the % is the ‘Exceeding Yes answers’. For every proposal type, we have a minimum required Exceeding Yes answers value, which is mandatory to be reached so that the proposal is accepted:

1. Open proposal - 33%
2. Ecosystem parameters' change - 33%
3. Contract upgrade - 50%

In regard to participation %, it means that there is a mandatory % of participants for every proposal, which needs to be reached so that the proposal can be accepted. It is based on the Voting weight(%) of every particular validator candidate. The % depends on the proposal type as well:

4. Open proposal - 33%
5. Ecosystem parameters' change - 33%
6. Contract upgrade - 50%

If the two conditions are accomplished when the Voting phase is finished, the decision is considered as accepted, after that it requires finalization and execution. (See G.2.5 Finalization and G.2.6 Execution).

If not - the decision is not accepted by the community, but it still needs to be finalized.

_Example of voting results calculation:_

1. OPEN PROPOSAL

Participation: 700000 DMD (let’s consider 1 million tokens to be 100%) = 70% (33% required is required for Open proposal type)

Positive answers: 600000 DMD (60% from the total staked coins)

Negative answers: 100000 DMD (10% from the total staked coins)

60%-10% = 50% exceeding Yes (33% required for Open proposal type)

Result: the majority of the community agrees with the decision, the participation is rather high, the difference between Yes and No answers is inside the defined range so the proposal is accepted.

2. OPEN PROPOSAL

Participation: 600000 DMD (let’s consider 1 million tokens to be 100%) = 60% (33% required is required for Open proposal type)

Positive answers: 350000 DMD (35% from the total staked coins)

Negative answers: 250000 DMD (25% from the total staked coins)

35%-25% = 10% exceeding Yes (33% required for Open proposal type)

Result: the majority of the community agrees with the decision, the participation is high, the difference between Yes and No answers is out of the defined range so the proposal is not accepted.

3. OPEN PROPOSAL

Participation: 100000 DMD (let’s consider 1 million tokens to be 100%) = 10% (33% required is required for Open proposal type)

Positive answers: 90000 DMD (9% from the total staked coins)

Negative answers: 10000 DMD (1% from the whole participation)

9%-1% = 8% exceeding Yes (33% required for Open proposal type)

Result: the majority agrees with the decision, but the participation is low, the difference between Yes and No answers is out of the defined range so the proposal is not accepted.

##### Change decision

Every validator candidate can change the decision on the voting he has previously participated in. It can be possible if the discussion about the topic changes direction and the vote needs to be changed according to the new ideas or facts. The decision can only be changed to the opposite, not dismissed. Delegates should monitor their validator voting behavior and to switch to a validator that doesn't change his opinion at the last minute. We encourage validators to make decisions early and stick with them, in order to attract further delegates who search for predictable voting results. Delegates are encouraged to stake their funds on active validators that vote according to their preference.

#### G.2.5 Proposal finalization

Finalization needs to be done for each accepted or declined proposal. Once a voting phase is over and a new proposal phase starts, new proposals cannot be created before all old proposals from the previous phase are finalized. Finalization of the proposal doesn’t mean the execution of it. On the step proposal fees paid for the proposal creation are returned back to proposal creator for accepted proposals only.
If a DMD holder, who proposed, hasn’t finalized his voting, every other ecosystem participant can finalize it (he needs to go to the Historic proposals list and find the proposal here (see G.2.7 Historic proposals).

Finalization requires the network fees to be paid.

#### G.2.6 Proposal execution

Every accepted proposal needs to be executed so that the decision taken is exercised. Execution can be made during the new DAO phase (following the phase, when the proposal was created and finalized), and it is possible to create new proposals and vote on them when there are some unexecuted proposals from the previous DAO phase. So there is a timeframe of 28 days for the proposal execution (the period of the next proposal+voting phase). Once the period is over, the proposals can not be executed. Contract upgrades can be finalized as all other proposals, but the execution must be done by the person, who proposed it.

Execution requires the network fees to be paid.

#### G.2.7 Historic proposals

The history of the proposals is kept on the blockchain and is available on the separate tab of the DAO UI. It is possible to inspect the historic proposals as well as finalize or execute those that require the actions.