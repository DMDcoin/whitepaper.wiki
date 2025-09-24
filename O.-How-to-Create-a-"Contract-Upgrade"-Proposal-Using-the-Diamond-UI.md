## O.1 Getting Started

1.  **Visit the DAO platform**  
    Go to [this link](https://testnet-ui.bit.diamonds/#/dao) and connect your wallet.
    
2.  **Create a Proposal**  
    Click on **‘Create Proposal’**, which will redirect you to [this page](https://testnet-ui.bit.diamonds/dao/create).  
    _Note: If there are any unfinalized proposals from previous phases, they must be finalized before creating a new one. Anyone can finalize proposals._
    
3.  **Select Proposal Type**  
    On the "Create a Proposal" page, choose **“Contract Upgrade”** from the proposal types dropdown.

<img width="352" alt="image" src="https://github.com/user-attachments/assets/48d4abc6-7a64-454c-8238-4ebb0a2cdcd2" />
    
4.  **Fill in the Proposal Details**  
    Complete the following fields:
    
    -   **Title**
    -   **Description**
    -   **Discussion URL (optional)**
5.  **Enter Contract Information**  
    You will then see two additional fields:
    
    -   **Contract Address**: The address of the contract to be upgraded.
    -   **Contract Calldata**: This is the encoded function selector and parameters that specify the upgrade operation.

## O.2 Understanding the Contract Calldata

### O.2.1 What is Contract Calldata?

The **calldata** is a byte-encoded message used to invoke functions in a contract. When upgrading a smart contract, it is crucial to prepare the calldata, which will include:

-   **Function Selector**: Specifies which function in the contract is being called.
-   **Encoded Parameters**: Specifies the arguments to be passed to the function.

### O.2.2 Steps to Prepare Calldata for Contract Upgrade

1. **Identify the Function Selector**

The function selector is the first part of the calldata, derived from the function signature. Here’s how to derive it:

-   **Write the function signature**:  
    Example: `upgrade(address newImplementation)`
    
-   **Hash the function signature**:  
    Use Keccak-256 hashing.  
    Example: `keccak256("upgrade(address)")`
    
-   **Extract the first 4 bytes of the hash**:  
    Example: If `keccak256("upgrade(address)")` results in `0x6f8315bb3c401c3383e24fd0b9ea0de174c4d09e0d007cfc0ab8906892a6011`, the first 4 bytes (`0x6f8315bb`) are the function selector.

**Example of Function Selectors**:

-   `transfer(address recipient, uint256 amount)` → `0xa9059cbb`
-   `mint(address to, uint256 amount)` → `0x40c10f19`
-   `approve(address spender, uint256 amount)` → `0x095ea7b3`

2. **Encode Function Parameters**

After the function selector, encode the parameters as per the Ethereum ABI (Application Binary Interface) specification.

**Types of Encodings**:

-   **Static Types (Fixed-size)**:
    
    -   `uint256`: 32 bytes  
        Example: `uint256 100` → `0x0000000000000000000000000000000000000000000000000000000000000064`
    -   `address`: 32 bytes  
        Example: `address 0x1234567890abcdef1234567890abcdef12345678` → `0x0000000000000000000000001234567890abcdef1234567890abcdef12345678`
    -   `bool`: 32 bytes  
        Example: `bool true` → `0x0000000000000000000000000000000000000000000000000000000000000001`
-   **Dynamic Types (Variable-size)**:
    
    -   `string`: Length (32 bytes) followed by the string  
        Example: `string "hello"` → `0x0000000000000000000000000000000000000000000000000000000000000005 + 0x68656c6c6f`
    -   `bytes`: Length (32 bytes) followed by the data  
        Example: `bytes "0x1234"` → `0x0000000000000000000000000000000000000000000000000000000000000004 + 0x1234`

3. **Construct the Calldata**

The calldata is the full message to be sent to the Ethereum network. It consists of:

-   **Function Selector** (first 4 bytes)
-   **Encoded Parameters** (following bytes, based on the parameter types)

**Example**:  
For `upgrade(address newImplementation)` with `newImplementation = 0x1234567890abcdef1234567890abcdef12345678`, the final calldata would be:

```
0x6f8315bb0000000000000000000000001234567890abcdef1234567890abcdef12345678
```
### O.2.3 Tools for Encoding Calldata

You can use several tools to generate calldata for contract upgrades:

-   **Ethers.js**: The `encodeFunctionData` method allows you to encode function selectors and parameters easily.
-   **Web3.js**: Use the `encodeABI` function for encoding.
-   **Hardhat**: A development framework that integrates with Ethers.js and Web3.js for contract deployment and upgrades.
-   **Remix IDE**: A browser-based IDE that allows users to write, test, and deploy smart contracts directly from the browser. You can simply deploy the contract in its local environment, choose the function you want to call, input the parameters, and then click on the arrow to reveal the **"Copy calldata to clipboard"** button. This is especially useful for non-technical users or those new to Ethereum development, as it abstracts away the complexities of ABI encoding and makes contract interactions more accessible through a graphical interface.