## Builder Track Weekly Report — Week 2

**Name:** Ferdinand Ramdhani

**Week Ending:** 12-16-2026

### Courses Completed

- [**CKB Academy lesson 3: Getting Started With NFTs**](https://academy.ckb.dev/courses/nft-getting-started) - NFT standards on CKB L1, comparing CoTA (low cost) and Spore (fully on-chain content)
- [**CKB Academy lesson 4: L1 Developer Training Course**](https://nervos.gitbook.io/developer-training-course/) - transactions in depth: inputs and outputs, valid transaction rules, transaction lifecycle, cell collection, storing and updating data in a cell
- [**Transfer CKB**](https://docs.nervos.org/docs/dapp/transfer-ckb) - build a dApp with CCC that checks a balance and transfers CKB between accounts
- [**Store Data on Cell**](https://docs.nervos.org/docs/dapp/store-data-on-cell) - write a text message into the data field of a cell and read it back from the live cell
- [**Run a Light Client Node**](https://docs.nervos.org/docs/node/run-light-client-node) - build the CKB light client from source, run it with the testnet config, and check its tip header against the public testnet

### Key Learnings

- NFTs on Ethereum (ERC721, ERC1155) have two drawbacks: high fees when the network is busy, and weak permanence. Most NFTs only store a URL to their content (hosted on S3 or IPFS), so an NFT can outlive the content it points to.
- CKB L1 has two NFT standards, CoTA (*Compact Token Aggregator*) and Spore.
  - CoTA keeps ownership data off-chain and stores only a sparse Merkle tree (SMT) root on-chain, in each user's CoTA cell. This makes it cheap.
  - Spore uses one cell per NFT and stores the content fully on-chain, so it does not rely on an external host.
- **Transactions**
  - `ckb-cli` (`wallet transfer --from-account ... --to-address ... --capacity 1000`), output: tx hash.
  - `rpc get_transaction --hash <tx>` shows the inputs and outputs (first output = the amount sent, second output = the change of the transaction).
  - Valid transaction rules: at least one input cell, all inputs are authorized, all scripts execute successfully, capacity requirements are met, and the fee is adequate.
  - Transaction lifecycle: create an empty transaction > add input cells > add output cells > add change and fee > add dependencies > sign > broadcast via RPC > wait for confirmation.
- **Storing and updating data**
  - Images, music, video, and PDFs are not suited for on-chain storage, because 1 MB requires holding 1,048,576 CKB (held, not paid, and released when the cell is consumed).
  - Updating data = consume the old cell + create a new cell.

### Practical Progress

- Started a local devnet with `offckb node` and listed the pre-funded accounts with `offckb accounts` (42,000,000 CKB each in the genesis block).  
![](devnet-accounts.png)
- **Transfer CKB on devnet.** Ran the `simple-transfer` example and sent 62 CKB from account #0 to account #1. Transaction hash: `0x80f6485e3ce19f075420c460604eb17ecb8b2e439c96b5bb761d22791d419e2f`.  
![](transfer-devnet-before.png)
![](transfer-devnet-after.png)
- Inspected that transaction with `get_transaction` on the devnet RPC. It is committed (block `0x155e`) and has 1 input and 2 outputs, with a `dep_group` in `cell_deps`:
  - input 0: a genesis cell of 42,000,000 CKB
  - output 0: 62 CKB locked to account #1
  - output 1: 41,999,937.99999535 CKB, the change cell back to account #0
  - fee = input − outputs = 465 shannons  
  ![](transfer-devnet-rpc.png)
- **Store Data on Cell on devnet.** Wrote the message "hello common knowledge base!" into a cell. Transaction hash: `0x99707bb72ff7dd446d5a1b0ca050e36553909c53c9970a778f8fb7b1a472c128`.  
![](store-data-devnet.png)
- Inspected that transaction. `outputs_data[0]` is `0x68656c6c6f20636f6d6d6f6e206b6e6f776c65646765206261736521`, which decodes to the message. Output 0 holds 89 CKB, and its input is the change cell `0x80f6485e…#1` from the transfer above. The fee is 493 shannons.  
![](store-data-devnet-rpc.png)
- **Testnet faucet.** Created two testnet-only accounts (kept outside the repo):
  - account 1: `ckt1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsqfv3c2g2vvehgkhm8zj5cpmfjvsp8xnlec23xx0k`
  - account 2: `ckt1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsqgr729thrl0q4n0kweu3u2jn98ys0a8g3sxhug3x`
  - The faucet sent 10,000 CKB to account 1 (block 23,397,432).  
  ![](faucet-balance.png)
- **Transfer CKB on testnet.** Ran the same example with `npm run start:testnet` and sent 1,010 CKB from account 1 to account 2. Transaction hash: `0xbe713357b3cb65c2656caf3a394c92707f60c9ebb59946d23ab8a86bb1e2fd63`. Explorer: [https://testnet.explorer.nervos.org/transaction/0xbe713357b3cb65c2656caf3a394c92707f60c9ebb59946d23ab8a86bb1e2fd63](https://testnet.explorer.nervos.org/transaction/0xbe713357b3cb65c2656caf3a394c92707f60c9ebb59946d23ab8a86bb1e2fd63)  
![](testnet-transfer-dapp.png)
![](testnet-transfer-explorer.png)
  - block 23,397,467, outputs 1,010 CKB and 8,989.99999535 CKB (change), fee 0.00000465 CKB (465 shannons)
- **Own node.** My disk does not have enough free space for a full testnet node (the docs recommend at least 200 GB), so I ran a light client instead. I built `ckb-light-client` v0.5.5 from source (`cargo build --release`, about 4.5 minutes), copied `config/testnet.toml`, and started it. It connected to peers.  
![](light-client-run.png)
- Checked the light client with `get_tip_header` on `localhost:9000`: its tip is block 23,397,565, and the public testnet RPC (`https://testnet.ckb.dev`) reports 23,397,567, so it is 2 blocks behind. The data folder is 2.2 MB.  
![](light-client-tip.png)

### Environment

- macOS 27.0.1
- Node.js v22.22.3 (devnet) and v22.23.4 (dApps)
- OffCKB 0.4.13 (devnet node) and 0.5.1 (dApp scripts)
- CKB node 0.208.0 (devnet)
- CKB Light Client 0.5.5, built from source (testnet)
- @ckb-ccc/core 1.5.3

### Plan for Next Week

- CKB Academy lessons 5-6.
- Complete the Create Fungible Token and Create DOB tutorials.