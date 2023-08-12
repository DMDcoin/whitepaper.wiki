**The Components of DMD Diamond v4 Blockchain**



The DMDv4 is based on an Open Ethereum node client software with EVM abilities customized by the DMD team. The team has added the ability to support the implementation of the Honey Badger Byzantine Fault Tolerant consensus protocol combined with the implementation of a POSDAO, a dPOS-like mechanic to choose the active validator nodes that create a higher level of decentralization than fixed consensus node protocols. The repository for DMD can be found on GitHub

Diamond DMDv4 uses a suite of technologies that integrate the latest proven technologies, allowing for fast transaction times, full smart contract support, and on-chain governance. In this version of DMD, coin holders can take part in the governance and staking mechanisms without running a full node as described in the Network Participants section.

**The components of the DMD blockchain include**:

![Screenshot_20230812_201104_Drive](https://github.com/DMDcoin/whitepaper/assets/122611862/62163ee3-45ee-4257-bd29-126b1dbec500)

● **Ethereum Virtual Machine (EVM)** based on Open Ethereum is responsible for executing the smart contracts. See the Bytecode article for more information about the EVM14.

● A smart contract language code used by programmers is used to create smart contracts. DMDv4 is a Turing-complete solution that allows the development of any kind of dApp that can be supported on the blockchain. The DMDv4 supports Solidity and the other languages that are supported by the Ethereum blockchain.

● Node selection, in this case, is based on POSDAO for the selection of nodes for validation in HBBFT. The core code is a set of smart contracts that determines the default functionality of the DMDv4 blockchain. The POSDAO is what makes the blockchain work true decentral by random rotation of power, staking upon different validators and distributing rewards between the active participants, both stakers and validators.

● When the DAO Governance structure is implemented, POSDAO supports it via providing the voters’ weight (total staked coins on a validator candidate) which allows the coin holders to vote for (and potentially have automated implementation of) changes such as block gas limit and minimum gas fees and similar changes in the network.

● The consensus mechanism, in this case, the Honey Badger Byzantine Fault Tolerant (HBBFT) protocol, determines the transaction validation rules. HBBFT is used in combination with a POSDAO election of nodes for distributed and secure transaction validation.

![Screenshot_20230812_201104_Drive](https://github.com/DMDcoin/whitepaper/assets/122611862/62163ee3-45ee-4257-bd29-126b1dbec500)
