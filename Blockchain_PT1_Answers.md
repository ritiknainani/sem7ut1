# Blockchain Technology - Unit Test 1 (PT-1) Preparation Guide
**Mumbai University | Sem 7 | Computer Engineering (2026)**
**Subject In-charge:** Dr. Juhi Janjua

---

## Part A: Question Bank Analysis & Past Trends

### Exam Format Analysis (PT-1)
- **Total Marks:** 20 Marks
- **Duration:** 1 Hour
- **Standard MU Pattern:**
  - Q1. Attempt any 4 out of 5 (2 marks each) - Usually definitions and short notes.
  - Q2. Attempt any 2 out of 3 (6 marks each) - Long answers, algorithms, or programming questions.

### Question Priority & Classification

| Q No | Topic | Priority | Pattern | Type |
|---|---|---|---|---|
| Q1 | What is Blockchain & Limitations | 🔴 HIGHEST | Theory | Concept |
| Q2 | Nodes in Blockchain (Full & Light) | 🟡 HIGH | Theory | Concept |
| Q3 | Merkle Tree & Structure | 🔴 HIGHEST | Theory + Diagram | Algorithm/Structure |
| Q4 | Components of Blockchain | 🟡 HIGH | Theory | Short Notes |
| Q5 | Types of Blockchain | 🔴 HIGHEST | Compare/Contrast | Classification |
| Q6 | Consensus Protocol | 🔴 HIGHEST | Theory + Example | Mechanism |
| Q7 | Smart Contract & Types | 🟡 HIGH | Theory | Concept |
| Q8 | Characteristics of Smart Contract | 🟢 MEDIUM | Theory | Short Notes |
| Q9 | Function Visibility in Solidity | 🔴 HIGHEST | Compare/Contrast | Programming |
| Q10 | Inheritance & Types in Smart Contract | 🟡 HIGH | Theory + Code | Programming |
| Q11 | Solidity Program: Single-level Inheritance | 🔴 HIGHEST | Programming | Code |
| Q12 | Fixed & Dynamic Arrays (Solidity Program) | 🔴 HIGHEST | Theory + Code | Programming |

*Legend: 🔴 HIGHEST (Almost certain to appear) | 🟡 HIGH (Very likely) | 🟢 MEDIUM (Good to know)*

> [!TIP]
> Focus heavily on Solidity programming (Q9-Q12) and Merkle Tree/Consensus (Q3, Q6) for the 6-mark questions. Definitions (Q1, Q2, Q4) are prime candidates for 2-mark questions.

---

## Part B: Complete Answers

### Q1) What is Blockchain? What are limitations of Blockchain?

**Definition:**
A **Blockchain** is a decentralized, distributed, and immutable digital ledger that records transactions across many computers in a peer-to-peer network so that the record cannot be altered retroactively without the alteration of all subsequent blocks and the consensus of the network.

**Key Characteristics:**
- **Decentralization:** No single central authority controls the network.
- **Immutability:** Once data is written, it cannot be tampered with.
- **Transparency:** All network participants can view the transaction history.

**Structure of Blockchain Diagram:**
```mermaid
graph LR
    A[Block 1<br/>Genesis Block] --> B[Block 2<br/>Prev Hash: Hash 1]
    B --> C[Block 3<br/>Prev Hash: Hash 2]
    C --> D[Block n<br/>Prev Hash: Hash 3]
```

**Limitations of Blockchain:**
1. **Scalability Issues:** Public blockchains like Bitcoin process only a few transactions per second (TPS) compared to traditional systems like Visa.
2. **High Energy Consumption:** Consensus mechanisms like Proof of Work (PoW) require massive computational power, leading to high electricity usage.
3. **Data Immutability Drawbacks:** If incorrect data is stored or a private key is lost, it cannot be easily rectified or recovered.
4. **Storage Constraints:** Every full node must store the entire history of the blockchain, which grows continuously, demanding large storage capacity.
5. **Regulatory Uncertainty:** Due to the lack of central authority, blockchain faces varying legal and compliance challenges globally.

---

### Q2) What is node in a block chain? Define full node and light node.

**Definition:**
A **Node** is any computer or device connected to the blockchain network. Nodes are the foundational infrastructure of a blockchain, responsible for storing, spreading, and preserving the blockchain data.

**Full Node:**
- **Definition:** A node that downloads and maintains a complete copy of the blockchain ledger, from the genesis block to the most recent block.
- **Key Points:**
  - Fully verifies all transactions and blocks against the consensus rules.
  - Requires significant storage and computational power.
  - Helps the network remain decentralized and secure.

**Light Node (Lightweight Node or SPV Node):**
- **Definition:** A node that only downloads block headers (which contain the Merkle Root) rather than the complete transaction history.
- **Key Points:**
  - Relies on Full Nodes to access the blockchain data.
  - Uses Simplified Payment Verification (SPV) to verify transactions.
  - Requires minimal storage and can run on mobile devices.

> [!IMPORTANT]
> The main difference for exams: Full nodes store the ENTIRE blockchain, while light nodes store ONLY block headers.

---

### Q3) Explain Merkle tree? Explain the structure of Merkle Tree.

**Definition:**
A **Merkle Tree** (or Hash Tree) is a data structure used in blockchain to efficiently and securely verify the integrity of large datasets. Every leaf node is labelled with the cryptographic hash of a data block (transaction), and every non-leaf node is labelled with the cryptographic hash of the labels of its child nodes.

**Key Points:**
- **Efficiency:** Allows for quick verification of specific transactions without downloading the entire blockchain (used by Light Nodes/SPV).
- **Tamper-Proof:** Any change in a single transaction changes its hash, which propagates up the tree and completely changes the Merkle Root.

**Structure of a Merkle Tree:**
1. **Transactions (Data Blocks):** The base data (e.g., T1, T2, T3, T4).
2. **Leaf Nodes:** Hashes of individual transactions (e.g., Hash(T1)).
3. **Non-Leaf (Intermediate) Nodes:** Hashes formed by concatenating and hashing the child hashes.
4. **Merkle Root:** The single, topmost hash representing the entire tree, stored in the Block Header.

**Diagram of Merkle Tree Structure:**
```mermaid
graph TD
    Root[Merkle Root<br/>Hash0123] --> H01[Hash 01<br/>Hash0 + Hash1]
    Root --> H23[Hash 23<br/>Hash2 + Hash3]
    
    H01 --> H0[Hash 0<br/>Hash(T1)]
    H01 --> H1[Hash 1<br/>Hash(T2)]
    
    H23 --> H2[Hash 2<br/>Hash(T3)]
    H23 --> H3[Hash 3<br/>Hash(T4)]
    
    H0 -.-> T1[Transaction 1]
    H1 -.-> T2[Transaction 2]
    H2 -.-> T3[Transaction 3]
    H3 -.-> T4[Transaction 4]
```

---

### Q4) List and explain components of a blockchain.

**Definition:**
The architecture of a blockchain relies on several interconnected components to function as a decentralized ledger.

**Key Components:**
1. **Node:** A computer or device in the P2P network that holds a copy of the ledger and participates in consensus.
2. **Transaction:** The smallest building block of a blockchain system. It represents the transfer of value or data between addresses.
3. **Block:** A data structure that bundles a set of verified transactions. It contains:
   - **Block Header:** Metadata including the previous block hash, timestamp, nonce, and Merkle root.
   - **Block Body:** The list of transactions.
4. **Chain:** The sequence of blocks linked together cryptographically using hashes.
5. **Consensus Algorithm:** The protocol/mechanism (e.g., PoW, PoS) by which nodes agree on the validity of transactions and the state of the ledger.
6. **Smart Contracts:** Self-executing code deployed on the blockchain (especially in Ethereum) to automate processes.

---

### Q5) List and explain types of blockchain.

There are four primary types of blockchains based on their accessibility and permission models.

**1. Public Blockchain:**
- **Explanation:** Open to anyone. Anyone can read, write, and participate in the consensus process.
- **Example:** Bitcoin, Ethereum.

**2. Private Blockchain:**
- **Explanation:** Controlled by a single organization. Access is restricted to authorized participants only. Centralized to a certain degree.
- **Example:** Hyperledger Fabric (when used internally).

**3. Consortium (Federated) Blockchain:**
- **Explanation:** Governed by a group of organizations rather than a single entity. It offers decentralized control among the federated members.
- **Example:** R3 Corda, Energy Web Foundation.

**4. Hybrid Blockchain:**
- **Explanation:** A combination of public and private blockchains. Offers a private network for internal transactions while leveraging a public network for verification.
- **Example:** Dragonchain.

**Comparison Table:**

| Feature | Public | Private | Consortium |
|---|---|---|---|
| **Access** | Open to all | Restricted (Single Org) | Restricted (Multiple Orgs) |
| **Decentralization** | Highly Decentralized | Centralized | Partially Decentralized |
| **Speed/TPS** | Slow | Very Fast | Fast |
| **Energy Consumption**| High | Low | Low |
| **Example** | Bitcoin | Hyperledger Fabric | R3 Corda |

---

### Q6) Explain consensus protocol.

**Definition:**
A **Consensus Protocol** (or Algorithm) is a fault-tolerant mechanism used in computer and blockchain systems to achieve the necessary agreement on a single data value or a single state of the network among distributed nodes.

**Purpose:**
- Ensures all nodes share the exact same ledger.
- Prevents double-spending.
- Secures the network against malicious actors (Sybil attacks).

**Major Types of Consensus Protocols:**

1. **Proof of Work (PoW):**
   - **Mechanism:** Miners compete to solve complex cryptographic puzzles to add a block. Requires massive computational power.
   - **Pros/Cons:** Highly secure but energy-intensive and slow.
   - **Example:** Bitcoin.

2. **Proof of Stake (PoS):**
   - **Mechanism:** Validators are chosen to create a new block based on the amount of cryptocurrency they "stake" (lock up) in the network.
   - **Pros/Cons:** Energy-efficient and faster, but can favor the wealthy ("rich get richer").
   - **Example:** Ethereum 2.0.

3. **Delegated Proof of Stake (DPoS):**
   - **Mechanism:** Token holders vote for a small number of "delegates" or "witnesses" who are responsible for validating transactions and creating blocks.
   - **Example:** EOS, Tron.

4. **Practical Byzantine Fault Tolerance (PBFT):**
   - **Mechanism:** Nodes vote on the state of the ledger. Consensus is reached if a supermajority (e.g., 2/3) agrees, assuming less than 1/3 of nodes are malicious.
   - **Example:** Hyperledger Fabric.

**Consensus Flow Diagram:**
```mermaid
sequenceDiagram
    participant User
    participant Network
    participant Miner/Validator
    
    User->>Network: 1. Broadcasts Transaction
    Network->>Miner/Validator: 2. Transmits Unconfirmed Tx
    Miner/Validator->>Miner/Validator: 3. Bundles Txs into Block
    Miner/Validator->>Miner/Validator: 4. Executes Consensus Protocol (e.g. PoW/PoS)
    Miner/Validator->>Network: 5. Broadcasts New Block
    Network->>Network: 6. Nodes verify & add to Chain
    Network-->>User: 7. Transaction Confirmed
```

---

### Q7) What do you mean by smart contract? List and explain types of a smart contract.

**Definition:**
A **Smart Contract** is a self-executing computer program stored on a blockchain that automatically executes the terms of an agreement when predetermined conditions are met.

**Key Points:**
- Written in languages like Solidity (for Ethereum).
- Removes the need for trusted third-party intermediaries.
- Immutable once deployed.

**Types of Smart Contracts:**

1. **Smart Legal Contracts:**
   - Legally binding agreements structured as smart contracts.
   - Involves strict legal language translated into code.

2. **Decentralized Autonomous Organizations (DAOs):**
   - Complex smart contracts that act as community-governed entities.
   - Rules, governance, and fund management are hardcoded into the contract.

3. **Application Logic Contracts (ALCs):**
   - Contracts that contain application-specific code and business logic.
   - They work in tandem with other smart contracts to run Decentralized Applications (DApps).

---

### Q8) List and explain characteristics of a smart contract.

**Key Characteristics:**
1. **Autonomy:** Smart contracts execute automatically without the need for human intervention or third-party brokers once triggered.
2. **Trust/Transparency:** The contract logic is visible on the public blockchain, and execution is verified by the network, removing ambiguity.
3. **Immutability:** Once a smart contract is deployed to the blockchain, its code cannot be altered or tampered with.
4. **Security:** Cryptography ensures that the execution of the contract is secure against malicious attacks.
5. **Accuracy:** Automated execution eliminates manual processing errors.
6. **Cost-efficiency:** Removes intermediary fees (like notary or agent fees) saving money for users.
7. **Speed:** Code executes almost instantly upon conditions being met, compared to manual paperwork.

---

### Q9) List and explain types of a function visibility in solidity.

**Definition:**
Function visibility in Solidity defines the access scope for functions, determining where they can be called from (e.g., internally within the contract, derived contracts, or externally).

**The Four Visibility Specifiers:**

| Visibility | Description | Access Scope |
|---|---|---|
| **`public`** | Can be called from anywhere (internally and externally). | Current Contract, Derived Contracts, External Accounts/Contracts |
| **`private`** | Can ONLY be called from within the current contract where defined. | Current Contract ONLY |
| **`internal`** | Can be called from the current contract AND derived (child) contracts. | Current Contract, Derived Contracts |
| **`external`** | Can ONLY be called from outside the contract (other contracts or external accounts). Cannot be called internally unless using `this.f()`. | External Accounts/Contracts ONLY |

> [!TIP]
> **Exam Tip:** Use the table format above for this answer. Examiners love tables for visibility scope!

---

### Q10) Explain inheritance and types of inheritance in a smart contract.

**Definition:**
**Inheritance** in Solidity is a mechanism where one contract (the child or derived contract) can acquire the properties (state variables) and behavior (functions) of another contract (the parent or base contract). This promotes code reusability.

**Types of Inheritance in Solidity:**

1. **Single Inheritance:**
   - A contract inherits from exactly one parent contract.
   - *Example:* Contract B `is` Contract A.

2. **Multi-level Inheritance:**
   - A contract inherits from a parent contract, which in turn inherits from another parent contract.
   - *Example:* Contract C `is` Contract B, Contract B `is` Contract A.

3. **Hierarchical Inheritance:**
   - Multiple child contracts inherit from a single parent contract.
   - *Example:* Contract B `is` Contract A, and Contract C `is` Contract A.

4. **Multiple Inheritance:**
   - A contract inherits from multiple parent contracts simultaneously.
   - Solidity uses C3 Linearization (from right to left) to resolve conflicts.
   - *Example:* Contract C `is` Contract A, Contract B.

---

### Q11) Write a program in solidity to implement single-level inheritance.

**Program:**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

// Parent Contract (Base Contract)
contract Animal {
    uint public legs;
    
    // Function to set number of legs
    function setLegs(uint _legs) public {
        legs = _legs;
    }
    
    // Virtual function that can be overridden by child contract
    function speak() public pure virtual returns (string memory) {
        return "Animal makes a sound";
    }
}

// Child Contract (Derived Contract) inheriting from Animal
contract Dog is Animal {
    string public breed;
    
    // Constructor to set breed and utilize parent's variable
    constructor(string memory _breed) {
        breed = _breed;
        legs = 4; // Accessing state variable inherited from parent
    }
    
    // Overriding the parent's virtual function
    function speak() public pure override returns (string memory) {
        return "Woof! Woof!";
    }
}
```

**Explanation for Exam:**
- `Animal` is the base contract with a state variable `legs` and a `virtual` function `speak()`.
- `Dog` is the derived contract using the `is` keyword (`contract Dog is Animal`).
- The `Dog` contract successfully accesses the `legs` variable and uses the `override` keyword to change the behavior of the `speak()` function.

---

### Q12) Explain fixed and dynamic arrays with suitable program example.

**Definition & Explanation:**
Arrays in Solidity are data structures used to store collections of elements of the same type.

1. **Fixed Size Arrays:**
   - The size (length) of the array is predefined at compile time and cannot be changed during execution.
   - **Syntax:** `type[size] arrayName;`
   
2. **Dynamic Size Arrays:**
   - The size of the array is not predefined. Elements can be added (using `.push()`) or removed (using `.pop()`) dynamically during execution.
   - **Syntax:** `type[] arrayName;`

**Solidity Program Example:**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract ArrayExample {
    
    // 1. Fixed Size Array declaration (Size = 3)
    uint[3] public fixedArray = [10, 20, 30];
    
    // 2. Dynamic Size Array declaration
    uint[] public dynamicArray;
    
    // Function to demonstrate Dynamic Array operations
    function addElement(uint _element) public {
        // .push() appends an element to the end of the dynamic array
        dynamicArray.push(_element);
    }
    
    function removeLastElement() public {
        // .pop() removes the last element from the dynamic array
        require(dynamicArray.length > 0, "Array is empty");
        dynamicArray.pop();
    }
    
    // Function to get the length of the dynamic array
    function getDynamicArrayLength() public view returns (uint) {
        return dynamicArray.length;
    }
    
    // Function to update a value in the fixed array
    function updateFixedArray(uint _index, uint _value) public {
        require(_index < 3, "Index out of bounds");
        fixedArray[_index] = _value;
    }
}
```

---

## Part C: Quick Revision Cheat Sheet

### One-Liner Summaries
- **Blockchain:** Immutable, decentralized distributed ledger.
- **Full Node vs Light Node:** Full stores entire ledger; Light stores only block headers.
- **Merkle Tree:** Hash tree for efficient data verification (Root stored in block header).
- **Public vs Private BC:** Public = Open to all (Bitcoin); Private = Restricted access (Hyperledger).
- **Consensus:** Mechanism to agree on network state (PoW = Computation, PoS = Staking).
- **Smart Contract:** Self-executing code on the blockchain.
- **Visibility:** `public` (All), `private` (Self), `internal` (Self + Child), `external` (Outside only).

### Common Exam Mistakes to Avoid ⚠️
1. **Merkle Tree Diagram:** Don't just draw a normal binary tree. You MUST explicitly show the hashing process (Hash(T1), Hash01, Root).
2. **Visibility:** Students often confuse `private` and `internal`. Remember: `internal` allows inheritance, `private` does NOT.
3. **Solidity Syntax:** Always include `pragma solidity ^0.8.0;` at the top of your code snippets to secure marks for syntax awareness.
4. **Nodes:** Don't say "Light nodes store nothing." They store **block headers**.
