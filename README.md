# 🧪 Learn Solidity with Practical Examples

Teaching material created and taught by [Djairo Dantas](https://github.com/djairofilho)
in an introductory Solidity course.

Welcome! This is a progressive mini-course with 12 contracts organized into
3 difficulty levels covering essential Solidity fundamentals through real
production patterns.

## 🎯 Learning Path in 3 Levels

**Level 1: Basics** (7 contracts) — essential concepts  
**Level 2: Intermediate** (5 contracts) — bridge to advanced concepts  
**Level 3: Tokens** (2 contracts) — production patterns (ERC20 and ERC721)

## 📚 Suggested Class Order

| # | Contract | Concepts | Difficulty |
|---|----------|-----------|-------------|
| 1️⃣ | **Counter** | State • Functions | ⭐ Basic |
| 2️⃣ | **Voting** | Mapping • Logic | ⭐ Basic |
| 3️⃣ | **Piggy Bank** | Payable • Real ETH | ⭐⭐ Beginner |
| 4️⃣ | **Admin** | msg.sender • Modifier | ⭐⭐ Beginner |
| 5️⃣ | **Faucet** | Timestamp • Control | ⭐⭐ Beginner |
| 6️⃣ | **Coin Flip** | Hash • Pseudo-Random | ⭐⭐⭐ Intermediate |
| 7️⃣ | **Registry** | Struct • Arrays | ⭐⭐⭐ Intermediate |

---

## 📖 Essential Beginner Guides

Before the practical contracts, follow this study order:

1. Fundamentals (types, `uint`, `mapping`, `require`, `msg.sender`): [docs/fundamentos-tipos-dados-solidity.md](docs/fundamentos-tipos-dados-solidity.md)
2. Visibility (`public`, `private`, `internal`, `external`): [docs/visibilidade-solidity.md](docs/visibilidade-solidity.md)
3. Functions, events, and modifiers: [docs/funcoes-eventos-modifiers-solidity.md](docs/funcoes-eventos-modifiers-solidity.md)
4. Solidity naming conventions: [docs/nomenclatura-solidity-underscore.md](docs/nomenclatura-solidity-underscore.md)
5. Practical Remix guide: [docs/remix-guia-pratico.md](docs/remix-guia-pratico.md)
6. FAQ on common errors: [docs/faq-erros-comuns-solidity.md](docs/faq-erros-comuns-solidity.md)

---

## 🎯 What each contract teaches

### 🧮 1. Counter (Ultra Basic)

**Problem:** How do you store a number that persists on the blockchain and
is accessible to everyone?

**Concepts:**
- State variable (`uint256`)
- Automatic reading (`public`)
- Simple state change
- Basic functions without a return value

**Use case:** Learning the bare minimum

---

### 🗳️ 2. Voting

**Problem:** How do you record votes fairly, preventing anyone from voting
twice?

**Concepts:**
- `mapping` (blockchain dictionary)
- Business logic (`require`)
- Simple access control
- Conditional structure

**Use case:** Engagement • Real-world logic

---

### 💰 3. Piggy Bank (Deposit/Withdraw ETH)

**Problem:** How do you manage different user balances and allow
deposits/withdrawals?

**Concepts:**
- `payable` function
- `msg.value` (received ETH)
- `msg.sender` (who called)
- ETH transfer (`.transfer()`)
- Basic security

**Use case:** First contact with real money

---

### 🔐 4. Admin (Ownership Control)

**Problem:** How do you ensure only the contract owner can run critical
actions?

**Concepts:**
- `msg.sender` (identity)
- `constructor()` (initialization)
- `modifier` (reusable)
- The **ownership** pattern (VERY common in Web3)

**Use case:** Protecting administrative functions

---

### 🎁 5. Faucet (Distributor)

**Problem:** How do you distribute resources periodically, preventing
someone from withdrawing multiple times within minutes?

**Concepts:**
- `block.timestamp` (blockchain time)
- Rate limiting
- Token integration
- Real DeFi logic

**Use case:** Practical Web3 application

---

### 🎲 6. Coin Flip

**Problem:** How do you build a raffle/game in a deterministic environment
like the blockchain?

**Concepts:**
- Pseudo-randomness with `keccak256()`
- Data hashing
- Blockchain limitations (determinism)
- Fun! 🎉

**Use case:** Keeping the class light • Learning about randomness

---

### 🧾 7. Registry (Notary)

**Problem:** How do you store multiple records with structured data and a
full history?

**Concepts:**
- `struct` (custom types)
- `arrays` (lists)
- Blockchain persistence
- Data iteration

**Use case:** Real-world application • Notarization

---

## 🧠 What these 7 contracts cover

✅ **State & Variables** — how data persists  
✅ **Functions & Logic** — basic programming  
✅ **Payable & ETH** — handling real money  
✅ **Security** — modifiers, require, access control  
✅ **Real Patterns** — ownership, rate limiting, tokenomics  
✅ **Data Types** — uint, mapping, struct, arrays  
✅ **Blockchain Primitives** — msg.sender, block.timestamp, keccak256

---

## 📂 File Structure

```
MentoriaBlockchain/
├── README.md
├── basicos/
│   ├── 1_Contador.sol
│   ├── 2_Votacao.sol
│   ├── 3_Cofrinho.sol
│   ├── 4_Admin.sol
│   ├── 5_Faucet.sol
│   ├── 6_CaraOuCoroa.sol
│   └── 7_Registro.sol
├── intermediarios/
│   ├── 8_Whitelist.sol
│   ├── 9_Leilao.sol
│   ├── 10_MultiSig.sol
│   ├── 11_Staking.sol
│   └── 12_Marketplace.sol
└── tokens/
    ├── MyERC20.sol
    └── MyERC721.sol
```

---

## 🌉 Bridge Contracts (Intermediate)

After mastering the 7 basics, explore these contracts that connect
concepts in preparation for tokens and DeFi.

| # | Contract | Concepts | Difficulty |
|---|----------|-----------|-------------|
| 8️⃣ | **Whitelist** | Array • Mapping • Access Control | ⭐⭐ Intermediate |
| 9️⃣ | **Auction** | Bid tracking • Refund logic | ⭐⭐ Intermediate |
| 🔟 | **MultiSig** | Voting • Proposals • Execution | ⭐⭐⭐ Advanced |
| 1️⃣1️⃣ | **Staking** | Lock period • Rewards • Claim | ⭐⭐⭐ Advanced |
| 1️⃣2️⃣ | **Marketplace** | Inventory • Fees • Sales | ⭐⭐⭐ Advanced |

### 🏳️ 8. Whitelist (Access Control)

**Problem:** How do you run a presale restricted to approved addresses?

**Concepts:**
- Array of addresses
- Mapping for fast verification
- Access control pattern

**Use case:** Presales, launch whitelists

---

### 🏛️ 9. Auction (Bidding System)

**Problem:** How do you implement an auction where the highest bid wins?

**Concepts:**
- Bid tracking
- Value comparison
- Refund logic
- Time-based logic

**Use case:** NFT auctions, presales

---

### 🗝️ 10. Simple MultiSig (Multiple Signatures)

**Problem:** How do you require approval from multiple signers before
executing an action?

**Concepts:**
- Voting pattern
- Proposals
- Threshold logic
- Execution control

**Use case:** Shared treasuries, DAOs, production-grade secure contracts

---

### 💎 11. Staking (Lock & Reward)

**Problem:** How do you incentivize users who lock their funds with
rewards?

**Concepts:**
- Lock period
- Time-based rewards
- Claim mechanism
- APY/rate calculations

**Use case:** Yield farming, staking pools, incentives

---

### 🛍️ 12. Marketplace (Buy/Sell)

**Problem:** How do you build a P2P marketplace with multiple sellers and
a platform fee?

**Concepts:**
- Inventory management
- Fees
- Seller tracking
- Withdraw pattern

**Use case:** NFT marketplaces, peer-to-peer trading, Web3 e-commerce

---

## 🪙 Token Patterns (Advanced)

After mastering the examples, you can explore real token implementations!

### 🔷 ERC20 (Fungible — Cryptocurrencies)
A complete implementation of the ERC20 standard for creating your own
cryptocurrencies.

**Concepts:**
- `transfer()` and `transferFrom()` — sending tokens
- `balanceOf()` — balance of an address
- `approve()` and `allowance()` — delegated authorization
- Events (`Transfer`, `Approval`)
- Decimals and total supply

**Use case:** Creating your own token (like your own "Bitcoin")

### 🎨 ERC721 (Non-Fungible — NFTs)
A complete implementation of the ERC721 standard for creating NFT
collections.

**Concepts:**
- `tokenURI()` — NFT metadata (image, properties)
- `ownerOf()` — who owns a specific token
- `mint()` and `burn()` — creating and destroying NFTs
- `safeTransferFrom()` — safe transfer
- Events (`Transfer`, `Approval`)

**Use case:** Creating your first NFT collection (digital art,
certificates, collectibles)

---

## 🚀 How to Test

Copy the code from any `.sol` file and:

1. Open [Remix IDE](https://remix.ethereum.org)
2. Create a new file
3. Paste the code
4. Compile (`Ctrl+S`)
5. Deploy and interact!

For a full walkthrough of the environment, accounts, sending ETH, and
reading logs:

- [docs/remix-guia-pratico.md](docs/remix-guia-pratico.md)

## ❓ Frequently Asked Questions

If students get stuck on compilation/revert errors, see:

- [docs/faq-erros-comuns-solidity.md](docs/faq-erros-comuns-solidity.md)

---

Let's code! 🎓
