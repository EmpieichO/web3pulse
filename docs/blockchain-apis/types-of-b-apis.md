Blockchain APIs come in various types depending on the required user-functionality and how developers wish to interact with blockchains.

For example, when building a dApp that involves processing cryptocurrency payments using Ethereum (ETH), you might use the [web3.js library](https://web3js.readthedocs.io/) - an API for Ethereum development.[^3]  


## RPC APIs

Blockchain RPC APIs (Remote Procedure Call APIs) form the backbone of applications interacting with blockchain networks. 

RPC is the earliest and simplest form of API interaction. Its basic function is to execute a piece of code on another server.

Blockchain RPC APIs are standardized interfaces that allow applications to interact with blockchain networks, 

- Enabling actions like querying blockchain data, 
- Sending transactions to a blockchain, 
- Interacting with smart contracts.

A dApp might use an RPC endpoint to check the balance of a user's wallet, before the user is allowed to make a transaction.

RPC APIs often use [JSON-RPC](https://www.jsonrpc.org/specification), a standard protocol for remote procedure calls. Ethereum clients use [Ethereum JSON-RPC](https://ethereum.github.io/execution-apis/api-documentation/). 

*Examples*: [Blockdaemon RPC API](https://docs.blockdaemon.com/reference/rpc-api-overview),  


Next is the type of API that blockchain users mostly interact with, when submitting transactions and receiving crypto assets via their crypto wallets. 


## Wallet APIs. 

A crypto wallet, such as the MetaMask wallet, should not be confused with its Wallet API. 

Unlike a Wallet API, a crypto wallet is a device (paper, software or hardware) that stores and manages your cryptocurrency keys, allowing you to access and manage your digital assets. 

Note that crypto assets are not stored in wallets, but reside in the blockchain. Making it necessary to have an effective way to interact with the blockchain. 

In order to interact with a blockchain, a crypto wallet needs to be integrated with a Wallet API.

Wallet APIs enable functionalities like creating new wallets, querying balances, submitting transactions, and managing crypto assets.

These APIs allow users to send, receive, and manage their cryptocurrency holdings directly with the application: the wallet.

Wallet APIs capacitate developers to connect their dApps to a crypto wallet, and interact with users' blockchain accounts.

_Examples_: [MetaMask Wallet API](https://docs.metamask.io/wallet/concepts/wallet-api/), [Moralis Wallet API](https://developers.moralis.com/api/wallet/) and [Venly Wallet API](https://docs.venly.io/docs/wallet-api-overview).

### RPC APIs vs. Wallet APIs

What is the difference between an RPC API and Wallet API? 

Firstly, RPC APIs enable software dApps (including wallets) to connect to blockchain networks, whereas Wallet APIs facilitate interactions between dApps and user's wallets.     

Secondly, while a Wallet API is focused on managing accounts and signing transactions, the RPC APIs are concerned with enabling wallets to retrieve transaction data and submit transactions.

Ultimately, RPC APIs form the foundation upon which Wallet APIs are built. That is, every Wallet API is built on top of some RCP API.


## Block Explorer APIs

The next most familiar type of API, to blockchain users, is the Block Explorer API.  

Block Explorer APIs allow users to view and search the contents of a public blockchain.

Explorer APIs are focused on providing user-friendly interfaces for exploring and searching blockchain data (transactions, blocks, and addresses.)[^4] 

_Examples_: Etherscan for Ethereum, Blockchain.com for Bitcoin, Chainlens, Tokenview, and Blocknative.


## Data APIs.

Rather than simply empowering users to browse blockchain data through a web interface, Blockchain Data APIs enable developers to programmatically access and interact with blockchain data.

Blockchain Data APIs are essential for creating analytics tools, tracking transactions, and building blockchain explorers.[^5] 

_Examples_: Crypto APIs, Moralis, OKLink, and Blocknative.


## Data APIs benefits

- Programmable access: APIs allow developers to automate tasks and integrate blockchain data into their applications. 
- Data enrichment: APIs can provide access to enriched data, such as transaction details, address balances, and smart contract information.
- Real-time monitoring: APIs enable developers to monitor blockchain activity in real-time. 
- Scalability: APIs can help developers build scalable applications that can handle large amounts of blockchain data.


## Footnotes

[^3]: Source: SYNTERNET https://www.synternet.com/post/rpc-vs-api 
[^4]: As defined in transak.com's blogpost https://transak.com/blog/what-is-a-blockchain-explorer-a-search-engine-for-blockchains 
[^5]: Thirdweb's blogpost https://blog.thirdweb.com/what-a-blockchain-api-is-and-how-to-use-it/  
<!-- 
[^6]: Source: Infura.io, https://www.infura.io/blog/post/how-to-choose-a-blockchain-node-provider 
[^7]: Source: https://academy.shrimpy.io/post/what-are-exchange-api-keys 

[^8]:  "The Role of Blockchain APIs in the Web3 Ecosystem", a blogpost by Ukezi Ebenezer Nwachukwu on Medium, https://medium.com/@Ukeziebenezer/the-role-of-blockchain-apis-in-the-web3-ecosystem-3cb8d1b3f5ae 
[^9]: Source: webisoft.com https://webisoft.com/articles/how-to-use-blockchain-api/  -->
