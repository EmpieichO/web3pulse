

The aim with this article is to highlight the infrastructure required to build and maintain a fully fledged blockchain. 


## What is blockchain infrastructure?

Blockchain infrastructure is a general term that encompasses: the systems, components, tools, and processes, that enable the functioning of a blockchain network, in ensuring data integrity, transaction verification, and network security.

Although infrastructure may differ from one blockchain-type to another, and specific dApps that developers intend to integrate with the blockchain, the common denominator for building a business blockchain is to leverage robust properties of the blockchain technology.

Most businesses choose to build blockchains in order to decentralize their operations, enhance security, and improve efficiency and transparency. 

We present blockchain infrastructure as a comprehensive list of key elements of the blockchain system.



### Hardware

This includes physical computers (nodes) used by participating actors in the blockchain network, as well as clusters of nodes necessary for ensuring high availability and efficiency. 



#### Nodes

- **Full nodes**: These are also called _validator nodes_ as they are used by validators to participate in the running and governance of the blockchain network.

- **Light nodes**: Operate with a trimmed-down version of the blockchain. They store only the bare essential transaction history, a snapshot of the current blockchain state. This allows users to interact with the blockchain without the overhead of storing the entire ledger.[^c] 

- **RPC nodes**: Provide access to blockchain data and facilitate submission of users' transactions.

- **Sentry nodes**: Serve as the security layer that protects validator nodes from attacks by acting as gateways to the network.

- **Relay nodes**: Play the role of forwarding data from one part of the network to the other. 



#### Clusters

- **Load balancers**: Tools responsible for evenly distributing network traffic across multiple servers, and thus enhance individual node responsiveness. 

- **Failover protection**: A feature that safeguards a node from prolonged downtime when its operating system becomes unavailable. 

- **Monitoring and alerting services**: Services that ensure healthy and optimal participation of all nodes in the network. They keep check on each node's CPU usage and sends alarms in cases of sudden spikes in CPU usage as this might be an indication of a DDoS attack or an error in the code. 

- **Container services**: These services facilitate large-scale actions within a cluster. They enable bundling of applications and their packages into a form that can be version controlled. Container services are beneficial for managing multiple clusters and supporting Blockchain client APIs.[^b] 



### Software

The software element of the blockchain infrastructure encompasses software protocols, algorithms, and applications that govern how the blockchain operates.



#### Consensus mechanism

A protocol for governing decision-making in the blockchain network. 

Developers have to choose a consensus algorithm most suitable for their specific use case.

Examples: Proof of Work (PoW), Proof of Stake (PoS), Delegated Proof of Stake (DPoS), and more.



#### Clients

A client, in Ethereum, is the software that enables users to run nodes. 

"An Ethereum client is a software application that implements the Ethereum specification and communicates over the peer-to-peer network with other Ethereum clients."[^d]

Since switching to the PoS, Ethereum has two layers: Execution and Consensus layers. 

Examples: 

- Execution clients: Geth, Erigon, Besu, Nethermind, and Reth. 
- Consensus clients: Lodestar, Nimbus, Prysm, Lighthouse, Teku and Grandine.[^e]



#### Wallets

A wallet is a piece of software that stores users' private keys, and therefore can authenticate users to blockchains. 

It also acts as a user interface (UI) for submitting transactions to the blockchain network. 

Examples: MetaMask, Fantom wallet, Coinbase wallet, Exodus, 1inch, and many more.



#### Programming languages

The primary language for writing smart contracts on Ethereum is Solidity. 

Ethereum clients differ mostly by the programming language they are written in.

Examples: Go, Rust, C\#, Java, .NET, Typescript, Nim. 



#### Smart contract IDEs

Integrated development environment (IDE) for smart contracts provides a platform for writing, developing, deploying, debugging and testing Ethereum and EVM-compatible smart contracts. 

[Remix](https://remix-project.org/?lang=en) is a prime such IDE. 

[Openzeppelin wizard](https://wizard.openzeppelin.com/) is an interactive smart contract generator. The output smart contract can be ported to Remix for deployment.



### Data storage and retrieval 

Infrastructure elements in this category are methods used to store and retrieve data from the blockchain.

Data stored in blockchains is not searchable by default.

To make it searchable and retrievable, it must first be indexed. 

Developers use indexers for this purpose. 



#### Indexers and databases

Indexers are tools used for, 

- Extracting transaction data from blockchain nodes.

- Transforming the data into both machine and human-readable formats.
- Loading blockchain data into a database in such a way that it is easy to query. 

Popular databases for storing blockchain data are relational databases like PostgreSQL, and NoSQL databases like MongoDB.



#### Oracles

Smart contracts are deterministic and deliberately designed to be isolated. 

For instance, smart contracts cannot access or retrieve data from external environments. 

Oracles serve as the necessary intermediaries between the off-chain and on-chain worlds.

They provide smart contracts with the required external data, and thus becoming blockchain's gateway to the real world.

"A blockchain oracle is a service that provides external data to smart contracts, enabling them not only to fetch data from other blockchains but also from the outside or off-chain world: sports events, banking data, and much more."[^f] 

Example: 

- [Chainlink](https://www.alchemy.com/dapps/chainlink) is a DeFi oracle that gives Ethereum-based smart contracts access to real-world data and off-chain computation.
- [SEDA](https://www.alchemy.com/dapps/seda) is a decentralized oracle network designed to bring data from the real world onto the blockchain. 



#### Blockchain APIs

A blockchain API is an application programming interface that allows developers to interact with blockchains.[^g]  

Through blockchain APIs, users and developers can,

- Monitor transactions on a blockchain network. 
- Interact with smart contracts.
- Develop dApps, such as decentralized exchanges or supply chain tracking tools.

There are various types of blockchain APIs: Wallet APIs, block explorer APIs, data APIs, nonde APIs, smart contract APIs, exchange APIs, and more.



### Security protocols

Cryptographic schemes are used to protect the blockchain network from fraud. 

in the and ensure the integrity of the data shared among nodes.

These are specifically, 

- **Public-key cryptography**: Enable proof of ownership by using the key pair of a public key and a private key. 
  - Elliptic curve cryptography based on the `secp256k1` elliptic curve.

- **Digital signature scheme**: Provides authentication, and a way to verify that transactions originate from a specific user. 
  - Ethereum uses the Elliptic Curve Digital Signature Algorithm (ECDSA).

- **Hash function**: Secure each block and the integrity of the blockchain by producing unique identities (in the form of hashes) for blocks, and linking each block in a blockchain to its predecessor. 
  - Ethereum utilises the KECCAK-256 hash function, while Bitcoin employs SHA-256. 




#### Signature schemes

These are cryptographic schemes utilised for generating signatures, signing transactions, and verifying signatures.

An example of such a scheme is the Elliptic Curve Digital Signature Algorithm (ECDSA).

User's public key is generated by applying the ECDSA on the user's private key.



#### Hash functions

Hash functions are Mathematical tools that can take a message of any length as input, and produce a hexadecimal number of a specific length as an output. 

Input messages could be transactions, blocks or public keys.

The output of a hash function is,

- Called the _hash_ or _digest_ of the input message. 
- Unique to the input message. 

Hashes, are therefore like fingerprints. They are used as identifiers of their corresponding input messages. 

Transactions, blocks and public keys are identified in the blockchain by their hashes.

Ethereum utilises the KECCAK-256 hash function, while Bitcoin employs SHA-256. 



### Development tools 

Blockchain development is software engineering with lot more complexity depending on the type of a blockchain you wish to build.

You will need development environments, tools (compilers, testing frameworks, and debugging tools) and interfaces most of which are familiar to software engineers.

In the blockchain infrastructure, development environments include tooling to write smart contracts and provide local mock chains for a developer to build on.



## Conclusion

Blockchain technology is fascinating and challenging at the same time. 

It has advantageous properties, and it is the most disruptive technology in many industries. 

Although blockchain projects might be intimidating, support exists in the form of blockchain infrastructure providers and other blockchain services providers. 



## Footnotes


<!-- [^a]: Source: IBM.com https://www.ibm.com/think/topics/blockchain  -->

[^b]: Source: Shardeum <https://shardeum.org/blog/blockchain-infrastructure/> 

[^c]: Source: Sui Foundation <https://blog.sui.io/blockchain-infrastructure-explained/> 

[^d]: Source: oreilly.com <https://www.oreilly.com/library/view/mastering-ethereum/9781491971932/ch03.html> 

[^e]: Source: Ethereum.org <https://ethereum.org/en/developers/docs/nodes-and-clients/> 

[^f]: Source: Hacken.io <https://hacken.io/discover/blockchain-oracles/> 

[^g]: Source: "Top 8 Blockchain APIs for Developers", <https://www.moesif.com/blog/api-product-management/api-analytics/Top-8-Blockchain-APIs-For-Developers/> 
