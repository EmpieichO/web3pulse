
In this document we discuss its major features, types, use cases of blockchains, and estimate its cost implications.

This document guides you through the complexities of choosing the right blockchain technology for your business needs.

## Common blockchain features

Blockchain technology, the foundation of cryptocurrencies, is clearly growing in popularity and gaining trust largely due to its design features and favourable properties – like decentralization, immutability and transparency – which offer many significant advantages such as resistance to corruption.

On the 13th of April, 2025, the global cryptocurrency market cap was 2.69T USD, mostly dominated by Bitcoin at 62% (1.676T USD).[^5]

The global blockchain technology market was valued at approximately $27.85 billion for 2024, and projected to be 44.29 billion in 2025.[^6] 



### Distributed

Blockchains are in fact distributed ledgers because all network participants (full nodes of the blockchain network) keep a copy of the ledger. 

The ledger contains complete information about all the participants on the network and data related to processed transactions. 

The information and data include public addresses of senders and recipients, amounts of values transferred, smart contract code, etc. 

Blockchain is an increasingly growing record of chronologically linked blocks, where a block is a package of validated transactions.

A new block is added to the blockchain and propagated every 12 seconds on Ethereum, while the same occurs every 10 minutes on Bitcoin.

Each full node on the network updates its copy of the ledger as soon as a new block is propagated.



### Decentralization

There is no central authority controlling a blockchain network.

Control and decision-making -- on which blocks are valid, and therefore approved to be added to the blockchain -- is not left upon one entity but distributed across participants of the blockchain network.

After validating transactions and adding them to a block, the validator proposes the new block to be part of the blockchain.

The new block must first be verified by the majority of participating nodes, following a specific consensus protocol preset for the network, before it is added to the blockchain. 

More on consensus algorithms a little later. 

Advantages of decentralization:

- Resilience to single points of failure or manipulation.

- Safe from censorship of user transactions.
- Makes it extremely difficult for hackers to compromise the integrity of the data.



### Consensus

Every blockchain network needs to have a standard procedure to adding new blocks to the blockchain.

Some kind of protocol, specified at the beginning of the blockchain, for every participating node to follow when:

- Validating transactions, adding them to blocks, and proposing blocks to be added to the blockchain.
- And, other participating nodes voting on the proposed blocks.  

Since this is a way for participating nodes to collectively reach an agreement, such a mechanism is referred to as the _consensus protocol_.

It is an algorithm adopted by the network to make quick and unbiased decisions.

Nodes might not trust each other but they can trust the integrity of the consensus algorithm used to reach decisions.

It is central to the blockchain's client software that each node of the network runs.

**Various types**

There are several consensus algorithms to consider when planning to build your own blockchain. 

Commonly utilised consensus algorithms are:

- Proof of Work (PoW), Proof of Stake (PoS), Delayed Proof of Work (dPoW), Delegated Proof of Stake (dPoS), and more.

These protocols ensure that no node receives preferential treatment from the network.

Every node has to follow the consensus protocol, especially when validating transactions and forming new blocks.

**Penalties and rewards**

Also, no invalid transaction must be added to blocks. In fact, there are penalties for dishonest validators.

Otherwise, Ethereum validators are rewarded for their contributions to the network by receiving both,

- Consensus layer rewards: These are rewards from Ethereum for performing validator duties correctly -- duties such as proposing blocks or voting for validity of proposed blocks.
- Execution layer rewards: These are _priority fees_ (aka 'tips') and fees for transaction processing, paid by users whose transactions are processed and included in the block the validator proposes for inclusion in the blockchain[^7] 

All validators earn _staking rewards_ for staking a minimum of 32 ETH to the network.

Blockchain technology therefore thrives through collective consensus of nodes on the network.



### Security

Blockchains use cryptography and network architecture for security. 

By network architecture we are referring to features such as _distributed_ and _decentralization_, as discussed above.

Cryptography (the Mathematics underpinning encryption) comes in the form of hash functions and signature schemes.



#### Hash example

Think of a hash function as a black box into which you can input a text message of any length, and it returns a hexadecimal number of a specific length (e.g., 256 bits, or equivalently 32 bytes). 

Consider the _Keccak-256_ hash function, which you can test online by typing any text message.

Go to the _Online Tools_ webpage: [Keccak-256](https://emn178.github.io/online-tools/keccak_256.html).

Type in a text message, and observe the output.

Change one letter in the input message, and see how the output differs from the first output.

**Example**:

- The first text message, "Me encanta mucho blockchain." yields this output: `3193be4a84a849f4560ed3b9650b5481c3cc30e4bdec7cbeaa9042db6c998ab4`

- The second text message, "Me encanta mucha blockchain." results in a totally different number: `e25fc040fcd6eb73a4cec466b01dc23ab1067db59a8f784cdf3a377aba756e73` 

This shows how a minor change in the input message can drastically alter the final output.



#### Uniqueness of hashes

The output of a hash function, known as the _hash_ of the input message, is uniquely determined by its input.

Thus, a hash serves as the input message’s fingerprint: distinct and unforgeable.

Hash functions are also irreversible – given a hash output, it is computationally infeasible to determine the original input message.

Blockchains leverage these two properties of hash functions – uniqueness and irreversibility – to enhance security.



#### Deriving public addresses

The Keccak-256 hash function is employed in deriving Ethereum addresses – generally known as *public addresses*.

The process starts with generating the public key from the user's private key, using a signature scheme called the ECDSA (Elliptic Curve Digital Signature Algorithm).

The public key is then passed through the Keccak-256 hash function as the input message, to produce a 32-byte hash.

The last 20 bytes of the hash output constitute the user's public address.

By applying hash functions, the blockchain guarantees that every piece of data receives a distinct, verifiable digital fingerprint.



#### Forming a linked chain of blocks

Rest assured: Even without a central authority, the system’s design prevents unauthorized data changes.

For example, blocks in a blockchain are chronologically linked by their hashes. That is, each block must contain the hash of the previous one. 

This recursive embedding of each block's hash into its successor guarantees data immutability. 

It ensures that any attempt to modify the data (like deleting any block or inserting a new one in the middle of the chain) would require altering the entire chain of hashes, a computationally infeasible task.

Constructing blockchains this way makes them tamperproof.



### Immutability

This blockchain property results from three key features: distributed ledger technology, collective consensus mechanisms, and cryptographic hash functions.

Once a transaction is added to a block and the block is part of the hash-linked chain of blocks, which happens by collective consensus of active nodes, the blockchain becomes unalterable. 

This means blockchains are permanent and irreversible.

Immutability turns blockchains into tamper-proof distributed ledgers, and thus provides a high degree of security and trust in the network.



### Transparency

Every transaction on the blockchain is recorded and made publicly visible to anyone accessing the network.

Ordinary blockchain users can view blockchain data via block explorers, like [etherscan.io](https://etherscan.io/).  

A block explorer is a user-friendly web interface for browsing and searching blockchain data: transactions, blocks, addresses, etc. 

Each transaction is assigned a unique identifier (transaction hash), enabling users to search for transactions in a block explorer by simply pasting the hash.

Also, all nodes on the network have access to all transactions records, ensuring a high level of transparency.

For instance, developers can utilise Application Programming Interfaces (APIs), like the [Blockscout API](https://docs.blockscout.com/devs/apis) to access blockchain data to be integrated into dApps.

The picture below, depicts the etherscan webpage, where users can view the latest transactions and blocks on the Ethereum blockchain.

Users can search for transactions or blocks by pasting their corresponding hashes in the `All Filters` field.



![Figure: Etherscan ... ](../img/etherscan-txs-blocks-display.png)



## Types of blockchains

The are mainly three distinct types of blockchains:

- Public blockchain: A permissionless, non-restrictive, distributed ledger system, where anyone can join and participate in the blockchain network.
- Private blockchain: A permissioned and restrictive blockchain that operates in a closed network. Such blockchain are mostly used within an organization where only certain members are participants.
- Consortium blockchain architecture is a collaboration of several entities. And it is best suited for organizations that need a bit of both public and private blockchain worlds.
- Hybrid blockchain: Merges the characteristics of private and public blockchains. It allows organizations to set up a unique framework where a private, permission-based system coexists with a public, permissionless one.[^8]  Best for data-centric use cases. 



The table below gives a brief summary of how the types of blockchains compare.

|                  | Public Blockchains                | Private Blockchains                     | Consortium Blockchains                      | Hybrid Blockchains |
| :--------------- | :---------------------------------------------- | :-------------------------------- | :---------------------------------- | :----------------- |
| **_Ownership_**  | No single person or entity owns these type of P2P networks.  | Owned and controlled by one or more individuals, or an entity. | Owned by a conglomeration of entities and their shareholders. | Strikes a balance between decentralized ethos of public blockchains and the control of private ones. |
| **_Permission_** | Permissionless. Anyone can join and participate in the P2P network. | Permissioned. Owners reserve the right to allow or disallow others (or entities) to join the network. | The owners determine the criteria for who can join and participate in the network. | Members enjoy full access to the network to select which transactions are made public, and who is authorized to access the blockchain. |
| **_Consensus_**  | They use: MEV to incentivise miners for PoW, or staking rewards for PoS. | Owners can choose their preferred consensus protocol. e.g., PoW, PoS, PoE, etc. | Owners can choose their preferred consensus protocol. e.g., PoW, PoS, PoE, etc. | Every transaction is kept private but always open for verifiability when required. |
| **_Pros_**       | Decentralization, transparency, high security, immutability, tokenization. | Privacy, confidentiality, efficiency, regulatory compliance, scalability. | Shared control, enhanced privacy,  efficiency and speed, cost saving, customization and flexibility. | Versatility, privacy, fairly interacts with 3rd parties, cost effective, scalability, operates within a closed ecosystem, shielded from attacks like the _51% attack_. |
| **_Cons_**       | Scalability issues, privacy concerns, regulatory challenges, transaction costs, and contentious governance processes for upgrades. | Centralization concerns, limited transparency, prone to censorship, lower security, ineffective incentivization. | Limited decentralization, complex governance structures, complex integrationn issues, less secure, dependency on a few key members. | Selective transparency, complex management and governance, system upgrade challenges, lacks incentives for user contributions. |
| **Use cases** | Cryptocurrencies, Document validation, Non-fungible tokens (NFTs) | Internal usage: Logistics, Accounting, Payroll, Sensitive record-keeping. | Secure data sharing: Supply chain, Banking, Logistics, and Research. | Enterprises requiring selective data-sharing. e.g., Finance, Healthcare, Real estate, Retail. |
| **_Examples_**   | Bitcoin, Ethereum, Polkadot, Polygon, Solana, and more.      | Hyperledger, Corda, Ripple, and more.                        | Contour, TradeLens, Energy Web Foundation, IBM Food Trust, and more. | Aergo by Blocko, [XinFin](https://xinfin.org/), [IBM’s Blockchain Platform](https://www.ibm.com/products/blockchain-platform-hyperledger-fabric) |




## Footnotes


[^5]: Source: CoinMarketCap https://coinmarketcap.com/ 
[^6]: Source: Fortune Business Insights https://www.fortunebusinessinsights.com/industry-reports/blockchain-market-100072 
[^7]: Source: Crypto Council for Innovation https://cryptoforinnovation.org/ethereum-staking-mechanics-a-step-by-step-explanation/ 

[^8]: Source: Emeritus https://emeritus.org/blog/types-of-blockchain/ 

