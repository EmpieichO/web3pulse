In this document we briefly describe blockchains and their associated networks, highlight their robust properties, as well as explore blockchain's main building blocks.


## Blockchain as a ledger

A blockchain is defined as a special distributed ledger.

"_Blockchain_ is a shared, immutable ledger that facilitates the process of recording transactions and tracking assets in a business network."[^a] 

It is important to distinguish between a blockchain and its associated network of nodes.

While a _blockchain_ refers to a record of transactions, hence a ledger, in the form of serially linked blocks, its associated _blockchain network_ is a peer-to-peer (P2P) network of nodes (literally, computers connected over the internet) participating in buiding the blockchain.

So, a blockchain is said to be _distributed_ if every node in the network keeps the same copy of the ledger.

These nodes participate by either submitting transactions to the blockchain network, or validating and adding transactions to blocks.

We right away notice two types of actors in a blockchain network: 

- Users who simply submit transactions to a blockchain network, using crypto wallets.
- Validators involved in the blockchain network by validating transactions, adding valid transactions to blocks, and distributing blocks to other nodes.



### Full nodes and RPC nodes

Validators utilise full nodes: These are nodes with the capacity to store the entire blockchain history, and have the capacity to participate in validating transactions, creating blocks, and maintaining network consensus.

Now, how does a crypto wallet enable a user to submit transactions to a blockchain network?

Wallets rely on RPC nodes to communicate with blockchain networks.

RPC, stands for Remote Procedure Call, a protocol that enables applications to request services from programs on other computers.

Such services include; login verification, file downloads, and database queries. 

An RPC node is therefore a server that acts as an intermediary between external applications, like crypto wallets, and blockchain networks.

A wallet sends a request, referred to as an RPC call, over the network to an RPC server. The RPC server processes the requests, fetches data from the blockchain network, and returns a response. 

Thus RPC nodes facilitate communication between wallets and blockchain networks.



### Blockchain properties

Compared to other systems, blockchains come with advantageous properties:

- **Distributed**: Blockchains being distributed ledgers, means every full node on the P2P blockchain network has a copy of the ledger, in its latest state.

- **Decentralized**: Control and decision-making are spread across participating nodes on the P2P blockchain network. This is done by employing a stipulated consensus protocol. 

- **Consensus**: A specified consensus algorithm is utilised to enable collective agreement on which blocks should be added to the blockchain. A majority of participating nodes must agree in all decisions. 

- **Security**: Blockchains implement cryptographically secure primitives, like hash functions, to link blocks chronologically as they are added to a blockchain. This guarantees integrity of the information stored in blockchains.

- **Immutability**: The above-mentioned properties ensure that data stored in a blockchain is tamperproof, and therefore unalterable. 
- **Transparency**: All transaction data is made public, allowing interested party to access it through block explorers and APIs. 

Take a look at "[Understanding Blockchain]()" document for an in-depth discussion on these properties. 



### Blockchain building blocks 

There are a few components a blockchain cannot do without. 

We delve into a few details so as to hint at the resources required to run a functional blockchain network.



#### Nodes

These are computers connected via the internet to form the P2P network called the _blockchain network_.

All nodes participating in a blockchain network must install its core software. 

- That is, the blockchain protocol, its dependencies, and everything each node needs to effectively collaborate with its peers.

An elaborate exposition on the different kinds of blockchain nodes is the subject of a separate document.

The most essential nodes are: full nodes and RPC nodes. 

As discussed above, their functions are as follows, 

- Full nodes: Store the ledger, validate transactions, add transactions to blocks, update the distributed ledger, relay data to other nodes on the network, and participate in the network consensus.
- RPC nodes: Although RPC nodes can act as full nodes, they typically assume the role of intermediaries between wallets and the blockchain network.



#### Transactions

Fundamental to most blockchains is the concept of a transaction.

A transaction literally refers to value being moved from one wallet address to another.

But the concept of a transaction is more robust than that, especially in the Ethereum context:

- Any creation of a smart contract is in itself a transaction.  
- Transacting with a smart contract is also a transaction. i.e., Triggering a smart contract to carry out any action it is programmed to perform when the right conditions are met. 

Therefore, any change of state within a smart contract constitutes a transaction.

Users use wallets to send transactions to the blockchain network for processing. 

A transaction is considered finalized when the block it is added to is recorded in the blockchain.




#### Blocks 

A block is a package of collated valid transactions. 

Randomly selected validators validate transactions and add them into block, up to a maximum of about 30 million gas limit.

Selected validator propose completed blocks for addition to the blockchain. 

A two-thirds majority of the Ethereum network validators must attest to the validity of a proposed block for it to be permanently added to the blockchain.

How many transactions can be packed into a block?

Except for a few outliers, a block can consist of 70 to 400 transactions (as seen in blocks 22225130 to 22225318, cf. Etherscan.io).  

Average block sizes for the 6 months period depicted in the figure below, ranged between 62,286 to 121,177 bytes.



![Figure: Ethereum Average Block Size](../img/ethereum-average-block-s.svg)



#### Blockchain: The ledger

As mentioned before, a blockchain is a distributed ledger, a chain of chronologically linked blocks.

Selected validators propose blocks, and a majority of validators need to attest to the validity of the blocks before they can be permanently recorded in the blockchain.

The first block to constitute the chain is called the _genesis block_, and it is of _block height_ 0. 

Each time a block is added to the blockchain, the block height increases by 1. 

So the height reflects the position of the block in the blockchain. 

The block height 22225317, observed on the 8th of April 2025 in Etherscan.io, indicates the Ethereum blockchain consisted of 22225318 blocks at that time.

The _height_ of the blockchain is always 1 less than the number of blocks. 



#### Validators or miners

Blockchains that reach consensus through Proof-of-Stake rely on validators, while those using Proof-of-Work need miners.

A validator refers both to a full node used for validator functions for the blockchain network, and a person who sets up and runs a full node to validate transactions. 

You need to stake 32 ETH to become a validator on the Ethereum network.

Similarly, a miner refers to both a node used for mining, and a person who sets up a node for mining purposes. 

Mining involves solving complex mathematical puzzles. And, miners utilise specialised, powerful computers for this purpose.

These two actors are vital in reaching blockchain consensus.



#### Consensus protocol

The consensus protocol forms part of the core software that each participating node on the network has to install and run.

Participanting nodes of any blockchain must follow specified rules (that is, protocols) in their interaction with each other, as well as how they can contribute to the network's consensus.

These include how transactions are processed, stored in the shared ledger, and how to deploy and execute smart contracts. 

This protocol needs to be secure against attacks such as the [51% attack](), where a single or few entities gain control of more than half (51%) of network's staking capacity (or computational power in the PoW case).



#### Public-key cryptography

The presumption with blockchain networks is that they are insecure, and no participant bestows trust on others. 

- There is a possibility that someone will try to have unauthorised access to other parties' assets, in an attempt to spend or hijack them.

- And, no one is assumed innocent. Some users may try to double-spend their tokens. 

For this reason, we need mechanisms that prevent such fraudulent activities.

That’s why we need mechanisms that protect the network from such fraud.

This is where cryptography comes in. In particular, public-key cryptography.

With public-key cryptography, participants can generate a pair of keys: A *private key* and a *public key*.

- A *public key* is publicised and used to identify the user in the network, while the *private key* must be kept secret.
- A *public key* is unique to the *private key*. And, it is impossible to derive the *private key* from its corresponding *public key*.

Due to the uniqueness of a *public key* to its *private key*, and the infeasibility to deduce a *private key* from its matching *public key*,

- Public keys can be used as *signatures* that users can attach to their transactions.

This prevents fraud, and solves repudiation issues.

Ethereum uses the *Elliptic Curve Digital Signature Algorithm* (ECDSA) to sign transactions.

And the Keccak-256 hash function to compute public addresses and hashes of blocks.

A public address, which is the last 20 bytes of the public key’s hash, is what you share with others as a *wallet address* to receive payments.



#### Smart contracts

A smart contract refers to a self-executing program that performs a desired function, or carries out a specific action, when predetermined conditions are met.

These actions could include:

- Transfer of value from one wallet address to another. 
- Updating of records.
- Triggering other actions as defined in the contract.

Smart contracts are stored on the blockchain, execute deterministically, and their outcome is stored on the blockchain.

They therefore inherit blockchain's characteristics such as immutability, security, and transparency.

For example, the terms of agreement are stipulated within the code, which is written in the Solidity language. 

This ensures transparency and reduces the risk of disputes.



**Benefits for using smart contracts**:

- Since smart contracts automate processes, they reduce the need for intermediaries and human intervention.
- All transactions are recorded on the blockchain, making them transparent and verifiable.
- The decentralized and cryptographic nature of the blockchain makes smart contracts highly secure and resistant to tampering.
- Smart contracts can streamline processes, leading to faster and more efficient transactions.



**One disadvantage**

The downside of smart contracts is in their immutability. 

Once a smart contract is deployed, its code cannot be altered. This means any modification requires a new smart contract to be implemented. 



## Footnotes


[^a]: Source: IBM.com <https://www.ibm.com/think/topics/blockchain> 
