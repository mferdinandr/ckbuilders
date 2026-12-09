## Builder Track Weekly Report — Week 1

**Name:** Ferdinand Ramdhani

**Week Ending:** 12-09-2026

### Courses Completed

- [**Introduction to Nervos CKB**](https://docs.nervos.org/docs/ckb-fundamentals/nervos-blockchain) - basic technical concepts and terminology explained
- [**Getting started on CKB**](https://docs.nervos.org/docs/getting-started/how-ckb-works) - how CKB works, and the quick start with OffCKB
- [**CKB Academy lessons 1 and 2**](https://academy.ckb.dev/courses) - further learning to build my theoretical knowledge
- [**Introduction to Script (smart contracts)**](https://docs.nervos.org/docs/script/intro-to-script) - an introduction to smart contracts on CKB

### Key Learnings

- CKB (Common Knowledge Base) is the layer 1 of Nervos multi-layer architecture, focused on security and decentralization. Its native token is the CKByte (CKB). 1 CKByte equals 1 byte of on-chain storage, and CKB is also used to pay transaction fees, like on other chains.
- CKB uses Proof of Work with NC-Max, an improvement on Nakamoto Consensus. NC-Max splits confirmation into propose and commit, so a transaction is propagated through the network before it is committed.
- Storing data locks CKB inside the cell that holds it. The CKB stays with the owner and is released when the cell is consumed. Compared with Ethereum, the cost of storage is locked capital (plus dilution from targeted inflation), not a one-time gas fee.
- Cell model
  - CKB uses a generalized UTXO model, and all state is stored in cells. 
  - Cells are immutable. To change data, a transaction consumes the old cell (a dead cell) and creates a new cell with the new data. A cell that has not been consumed is a live cell.
  - The minimum cell capacity is 61 CKB 
  - A balance is the sum of the capacity of all live cells that an address can unlock, not a single number in an account.
  - Assets belong to users, not to a contract. If a script has a bug, assets in cells the user still controls are not taken with it.
- Scripts.
  - Every script related to a transaction is executed. A script succeeds when it exits with code 0. If any script fails, the whole transaction is rejected and is not written on-chain.
  - The lock script decides who can spend a cell. The type script is optional and decides which changes to a cell are valid.
  - The cell model is closest to Cardano's eUTXO, but every cell carries both a lock and a type script, and capacity ties storage size directly to token amount. Unlike Ethereum, there are no accounts or contract storage holding balances.

### Practical Progress

- Setup a local CKB dev node successfully  
![](Screenshot%202026-12-09%20at%2014.03.45%20copy%202.png)
- Created a project with `offckb create` (`my-first-ckb`) and funded a devnet account with `offckb deposit <address> 1111`. Transaction hash: `0x4138bad4b59a30807da136903e6191ff770af67f65ecffc5c9a7807c37f32484`.  
![](Screenshot%202026-12-09%20at%2014.04.38.png)
- Inspected that transaction through the node RPC (`get_transaction`). It has 1 input, 2 outputs, and a `dep_group` in `cell_deps`:
  - output 0: 1111 CKB (`0x19de137700` shannon) locked to the target account
  - output 1: the change cell back to the faucet account;
  - both outputs use the default lock   
![](Screenshot%202026-12-09%20at%2014.05.13.png)
- Observation: the Node.js `DEP0060` (`util._extend`) deprecation warning appears when running OffCKB. It does not affect the devnet.

### Environment

- macOS
- Node.js v22.22.3
- OffCKB 0.4.13
- CKB node 0.208.0 (devnet)

### Plan for Next Week

- CKB Academy lessons 3-4.
- Complete the Transfer CKB and Store Data on Cell tutorials.
- Get testnet CKB from the faucet.
- Set up my own node and dev environment.