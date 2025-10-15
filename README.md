# PrivySwap - Identity-Verified Private DEX

## 📋 Table of Contents
1. [Executive Summary](#executive-summary)
2. [Problem Statement](#problem-statement)
3. [Solution Architecture](#solution-architecture)
4. [Protocol Integrations](#protocol-integrations)
5. [System Architecture](#system-architecture)
6. [Smart Contract Architecture](#smart-contract-architecture)
7. [Frontend Architecture](#frontend-architecture)
8. [The Graph Subgraph](#the-graph-subgraph)
9. [User Flows](#user-flows)
10. [Deployment Guide](#deployment-guide)
11. [Testing Strategy](#testing-strategy)
12. [Security Considerations](#security-considerations)
13. [Demo Script](#demo-script)
14. [Prize Eligibility](#prize-eligibility)
15. [Future Roadmap](#future-roadmap)

---

## 🎯 Executive Summary

**PrivySwap** is the first Uniswap v4-based DEX that combines **proof-of-personhood** (World ID), **confidential limit orders** (Oasis Sapphire), and **automated execution** (Chainlink) to protect retail traders from MEV bots while maintaining decentralization.

### Key Innovation
- **World ID gating**: Only verified humans can trade (prevents bot armies)
- **Encrypted limit orders**: Target prices hidden on-chain using Oasis Sapphire
- **Automated execution**: Chainlink monitors prices and executes orders automatically
- **Protocol-level enforcement**: Uniswap v4 Hooks enforce verification before every swap

### Project Impact
- Eliminates MEV front-running for retail traders ($500M+ annual problem)
- Prevents sybil attacks in DeFi (bots creating unlimited wallets)
- Enables private trading strategies without exposing intentions
- Provides institutional-grade limit orders on decentralized infrastructure

---

## 🔥 Problem Statement

### Current DeFi Challenges

**1. MEV Exploitation**
- Bots extract $500M+ annually by front-running retail traders
- Sandwich attacks increase swap costs by 5-15%
- Retail users have no defense mechanism

**2. No Privacy in Limit Orders**
- Traditional limit order books expose strategies to front-runners
- Large orders get front-run before execution
- Traders must use centralized exchanges for privacy

**3. Sybil Vulnerability**
- Bots create unlimited wallets to manipulate markets
- No identity verification in DeFi protocols
- Fake volume and wash trading prevalent

**4. Manual Execution**
- Users must monitor prices 24/7 to execute limit orders
- Miss opportunities during off-hours
- High cognitive load for active trading

---

## 💡 Solution Architecture

### Core Components
```
┌─────────────────────────────────────────────────────────────────┐
│                      PRIVYSWAP SOLUTION                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  1. WORLD ID VERIFICATION                                        │
│     - Proof-of-personhood at swap level                         │
│     - One wallet per verified human                             │
│     - Prevents bot armies                                        │
│                                                                   │
│  2. OASIS SAPPHIRE ENCRYPTION                                   │
│     - Target prices encrypted on-chain                          │
│     - No front-running possible                                  │
│     - Privacy-preserving by default                             │
│                                                                   │
│  3. CHAINLINK AUTOMATION                                         │
│     - 24/7 price monitoring                                      │
│     - Auto-execution when targets hit                           │
│     - Reliable oracle infrastructure                            │
│                                                                   │
│  4. UNISWAP V4 HOOKS                                            │
│     - Protocol-level verification enforcement                   │
│     - Programmable swap logic                                    │
│     - Deep liquidity integration                                │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔗 Protocol Integrations

### Integration Overview (6 Core Protocols)

| Protocol | Prize | Purpose | Integration Complexity |
|----------|-------|---------|----------------------|
| **Uniswap Foundation** | $20,000 | Core DEX infrastructure, Hooks for verification | High |
| **World** | $20,000 | Proof-of-personhood verification | Medium |
| **Oasis Protocol** | $10,000 | Confidential EVM for encrypted orders | High |
| **Chainlink** | $15,000 | Price feeds + Automation | Medium |
| **Privy** | $5,000 | Wallet abstraction + social login | Low |
| **The Graph** | $10,000 | Trade history indexing | Medium |

**Total Prize Pool Targeted**: $80,000

---

### 1. Uniswap Foundation Integration

**Purpose**: Core DEX infrastructure with custom Hook for World ID verification

**Technical Implementation**:
- Deploy custom `WorldIDLimitOrderHook` on Uniswap v4
- Hook enforces World ID verification in `beforeSwap()`
- Integrates with PoolManager for swap execution
- Logs events in `afterSwap()` for The Graph indexing

**Architecture**:
```
┌─────────────────────────────────────────────────────────────┐
│                    UNISWAP V4 INTEGRATION                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  User Transaction                                            │
│       ↓                                                       │
│  WorldIDLimitOrderHook                                       │
│       ├─ beforeSwap(): Check verified[msg.sender]           │
│       │                If false, revert NotVerified()        │
│       ↓                                                       │
│  PoolManager.swap()                                          │
│       ├─ Execute swap via Uniswap v4 core                   │
│       ├─ Update liquidity positions                          │
│       ↓                                                       │
│  afterSwap(): Emit SwapExecuted event                       │
│       ↓                                                       │
│  The Graph indexes event                                     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Key Files**:
- `src/WorldIDLimitOrderHook.sol` (200 LOC)
- Implements `IHooks` interface
- Deployed on Polygon zkEVM testnet
- Bonus: Deploy on Unichain for extra points

**Prize Qualification**:
- ✅ Custom Hook with novel functionality (World ID gating)
- ✅ Deployed on testnet (bonus if Unichain)
- ✅ Integrated with PoolManager
- ✅ Production-ready code quality

---

### 2. World Integration

**Purpose**: Proof-of-personhood to prevent bot trading

**Technical Implementation**:
- World ID App generates ZK proof of humanity
- User submits proof to `verifyAndRegister()` function
- Smart contract verifies proof via World ID bridge
- Address marked as `verified[address] = true`

**Verification Flow**:
```
┌────────────────────────────────────────────────────────────┐
│                    WORLD ID FLOW                            │
├────────────────────────────────────────────────────────────┤
│                                                              │
│  Step 1: User scans QR code with World App                 │
│           ↓                                                  │
│  Step 2: World App generates ZK proof                      │
│           - merkle_root: Merkle root from World Tree       │
│           - nullifier_hash: Unique user identifier         │
│           - proof: ZK proof [uint256[8]]                   │
│           ↓                                                  │
│  Step 3: Frontend submits proof to smart contract          │
│           ↓                                                  │
│  Step 4: WorldIDLimitOrderHook.verifyAndRegister()        │
│           ├─ worldId.verifyProof() validates ZK            │
│           ├─ Check nullifierHash not used                  │
│           ├─ verified[address] = true                      │
│           └─ Emit UserVerified event                       │
│           ↓                                                  │
│  Step 5: User can now trade on PrivySwap                   │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

**World ID Configuration**:
- App ID: `app_staging_privyswap` (staging)
- Action: `verify-trader`
- Verification Level: Orb (highest security)
- External Nullifier: Prevents cross-app replay attacks

**Integration Points**:
- Smart contract: `verifyAndRegister()` function
- Frontend: `@worldcoin/idkit` React component
- Testnet: World ID Staging contract on Polygon zkEVM

**Prize Qualification**:
- ✅ Novel use case (first DEX with World ID gating)
- ✅ Production-ready implementation
- ✅ Prevents sybil attacks effectively
- ✅ Smooth UX (QR code scan in <30 seconds)

---

### 3. Oasis Protocol (Sapphire) Integration

**Purpose**: Confidential EVM for encrypted limit order storage

**Technical Implementation**:
- Deploy `LimitOrderBook.sol` on Oasis Sapphire testnet
- Sapphire automatically encrypts `targetPrice` at storage level
- Chainlink Automation can read encrypted values in confidential context
- Orders execute without revealing target price publicly

**Confidentiality Architecture**:
```
┌────────────────────────────────────────────────────────────┐
│              OASIS SAPPHIRE CONFIDENTIALITY                 │
├────────────────────────────────────────────────────────────┤
│                                                              │
│  PUBLIC DATA (Visible on-chain):                           │
│    - Order ID                                               │
│    - Trader address                                         │
│    - Token pair (ETH/USDC)                                 │
│    - Amount to trade                                        │
│    - Expiry time                                            │
│                                                              │
│  ENCRYPTED DATA (Hidden until execution):                  │
│    - Target price ← ENCRYPTED BY SAPPHIRE                  │
│                                                              │
│  WHO CAN READ ENCRYPTED DATA:                              │
│    ✓ Smart contract itself (in confidential context)      │
│    ✓ Chainlink Automation (authorized reader)             │
│    ✗ MEV bots (cannot see target price)                   │
│    ✗ Front-runners (cannot anticipate execution)          │
│                                                              │
│  ENCRYPTION METHOD:                                         │
│    - Sapphire ParaTime built-in encryption                 │
│    - AES-GCM with hardware-backed keys                     │
│    - No manual encryption needed in Solidity               │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

**How Sapphire Works**:
```solidity
// When you write this on Sapphire:
struct Order {
    uint256 targetPrice; // Automatically encrypted!
}

orders[orderId] = Order({
    targetPrice: 3000 * 1e8 // This gets encrypted at storage
});

// Reading in confidential context (allowed):
if (currentPrice <= order.targetPrice) { // Sapphire decrypts automatically
    executeOrder();
}

// Reading from outside (not allowed):
// External EOAs cannot read encrypted values
```

**Chain Configuration**:
- Network: Oasis Sapphire Testnet
- Chain ID: 23295
- RPC: `https://testnet.sapphire.oasis.io`
- Block Explorer: `https://testnet.explorer.sapphire.oasis.io`

**Prize Qualification**:
- ✅ Uses Sapphire's confidential EVM (not just deployed on Oasis)
- ✅ Demonstrates privacy preservation (encrypted target prices)
- ✅ Real-world use case (prevent front-running)
- ✅ Cross-chain integration (Chainlink reads from Sapphire)

---

### 4. Chainlink Integration

**Purpose**: Price feeds + Automation for autonomous limit order execution

**Technical Implementation**:

#### A. Chainlink Price Feeds
- Monitor ETH/USD price in real-time
- Used by `ChainlinkAutomationUpkeep.sol`
- High-accuracy oracle data (8 decimals)

#### B. Chainlink Automation
- Off-chain monitoring via `checkUpkeep()`
- On-chain execution via `performUpkeep()`
- Executes orders when price targets hit

**Automation Flow**:
```
┌────────────────────────────────────────────────────────────┐
│              CHAINLINK AUTOMATION FLOW                      │
├────────────────────────────────────────────────────────────┤
│                                                              │
│  STEP 1: REGISTRATION                                       │
│    User registers ChainlinkAutomationUpkeep on:            │
│    https://automation.chain.link                            │
│    ↓                                                         │
│                                                              │
│  STEP 2: OFF-CHAIN MONITORING (Every Block)                │
│    Chainlink nodes call:                                    │
│    checkUpkeep(bytes calldata checkData)                   │
│      ├─ Get currentPrice from Price Feed                   │
│      ├─ Loop through active order IDs                      │
│      ├─ For each order:                                     │
│      │   orderBook.checkUpkeep(orderId, currentPrice)      │
│      └─ If true, return (true, performData)                │
│    ↓                                                         │
│                                                              │
│  STEP 3: ON-CHAIN EXECUTION (When Upkeep Needed)          │
│    Chainlink nodes call:                                    │
│    performUpkeep(bytes calldata performData)               │
│      ├─ Decode (orderId, executionPrice)                   │
│      ├─ Double-check order ready                           │
│      ├─ orderBook.executeOrder(orderId, price)             │
│      └─ Remove from active orders                          │
│    ↓                                                         │
│                                                              │
│  STEP 4: ORDER EXECUTED                                     │
│    LimitOrderBook calls Uniswap to execute swap            │
│    User receives tokens at target price                    │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

**Chainlink Configuration**:
- Price Feed: ETH/USD on Polygon zkEVM
  - Address: `0x...` (Chainlink testnet feed)
  - Decimals: 8
  - Update Frequency: ~30 seconds

- Automation Upkeep:
  - Upkeep Contract: `ChainlinkAutomationUpkeep.sol`
  - Trigger: Custom Logic (checkUpkeep function)
  - Min Balance: 5 LINK (for gas funding)

**Prize Qualification**:
- ✅ Uses both Price Feeds AND Automation (2 products)
- ✅ Novel use case (automated limit order execution)
- ✅ Reliable oracle infrastructure
- ✅ Production-ready integration

---

### 5. Privy Integration

**Purpose**: Seamless wallet onboarding via social login

**Technical Implementation**:
- Embedded wallets created automatically on login
- Users can login with Google, Twitter, Email, or Web3 wallet
- No seed phrases required for new users
- Smooth onboarding funnel

**User Onboarding Flow**:
```
┌────────────────────────────────────────────────────────────┐
│                    PRIVY ONBOARDING                         │
├────────────────────────────────────────────────────────────┤
│                                                              │
│  TRADITIONAL WEB3 (Complex):                               │
│    1. Download MetaMask                                     │
│    2. Create wallet                                         │
│    3. Save seed phrase (12-24 words)                       │
│    4. Fund wallet with ETH                                  │
│    5. Connect to dApp                                       │
│    ⏱️  Time: 10-15 minutes                                 │
│                                                              │
│  PRIVYSWAP WITH PRIVY (Simple):                            │
│    1. Click "Connect Wallet"                               │
│    2. Choose login method (Google/Email/Twitter)           │
│    3. Verify with World ID                                 │
│    4. Start trading                                         │
│    ⏱️  Time: 2-3 minutes                                   │
│                                                              │
│  PRIVY FEATURES USED:                                       │
│    ✓ Social Login (Google, Twitter, Email)                │
│    ✓ Embedded Wallets (no seed phrases)                   │
│    ✓ Wallet Linking (connect existing wallets)            │
│    ✓ Dark Mode UI (matches PrivySwap theme)               │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

**Frontend Integration**:
```typescript
// Super simple - just wrap app in PrivyProvider

  


// One-line login
const { login } = useLogin();
Connect Wallet
```

**Prize Qualification**:
- ✅ Core product usage (embedded wallets)
- ✅ Improves DeFi UX significantly
- ✅ Production-ready integration
- ✅ Drives adoption (reduces onboarding friction)

---

### 6. The Graph Integration

**Purpose**: Index on-chain events for trade history and analytics

**Technical Implementation**:
- Subgraph indexes `SwapExecuted` events from Hook
- Tracks per-user trading volume, swap count, verification status
- GraphQL API for frontend queries

**Data Model**:
```
┌────────────────────────────────────────────────────────────┐
│                  THE GRAPH DATA MODEL                       │
├────────────────────────────────────────────────────────────┤
│                                                              │
│  ENTITIES:                                                  │
│                                                              │
│  User {                                                     │
│    id: Bytes!              # User address                  │
│    verified: Boolean!      # World ID verified?            │
│    swapCount: BigInt!      # Total swaps                   │
│    totalVolumeETH: BigInt! # Cumulative ETH volume         │
│    totalVolumeUSDC: BigInt!# Cumulative USDC volume        │
│    verifiedAt: BigInt!     # Verification timestamp        │
│    swaps: [Swap!]!         # User's swap history           │
│  }                                                          │
│                                                              │
│  Swap {                                                     │
│    id: Bytes!              # Tx hash + log index           │
│    user: User!             # Trader                        │
│    poolId: Bytes!          # Uniswap v4 pool ID            │
│    amount0: BigInt!        # ETH amount (negative=sell)    │
│    amount1: BigInt!        # USDC amount                   │
│    timestamp: BigInt!      # Block timestamp               │
│  }                                                          │
│                                                              │
│  QUERIES ENABLED:                                           │
│    - Get user's trade history                              │
│    - Calculate total trading volume                        │
│    - Filter swaps by date range                            │
│    - Analytics: Most active traders                        │
│    - Analytics: Total verified users                       │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

**Subgraph Deployment**:
```bash
# Build subgraph
graph codegen
graph build

# Deploy to The Graph Studio
graph deploy --studio privyswap
```

**Prize Qualification**:
- ✅ Custom subgraph for PrivySwap
- ✅ Indexes all relevant events
- ✅ Enables rich analytics UI
- ✅ Production-ready queries

---

## 🏗️ System Architecture

### High-Level Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                            PRIVYSWAP SYSTEM ARCHITECTURE                         │
└─────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────── PRESENTATION LAYER ────────────────────────┐
│                                                                      │
│  ┌────────────────────────────────────────────────────────────┐   │
│  │              FRONTEND (React + TypeScript)                  │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │   │
│  │  │ WalletConnect│  │   World ID   │  │     Swap     │    │   │
│  │  │   (Privy)    │  │   Verifier   │  │   Interface  │    │   │
│  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘    │   │
│  │         │                  │                  │             │   │
│  │  ┌──────▼──────────────────▼──────────────────▼────────┐  │   │
│  │  │         Wagmi + Viem (Web3 Client)                   │  │   │
│  │  └──────────────────────────────────────────────────────┘  │   │
│  └────────────────────────────────────────────────────────────┘   │
│                              │                                      │
└──────────────────────────────┼──────────────────────────────────────┘
                               │
┌──────────────────────────────┼──────────────────────────────────────┐
│                              │     BLOCKCHAIN LAYER                  │
│                              ▼                                       │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │              POLYGON zkEVM TESTNET                          │  │
│  │  ┌───────────────────────────────────────────────────────┐ │  │
│  │  │      WorldIDLimitOrderHook (Uniswap v4 Hook)          │ │  │
│  │  │  ┌─────────────────────────────────────────────────┐  │ │  │
│  │  │  │ beforeSwap()                                    │  │ │  │
│  │  │  │   - Check verified[msg.sender] == true          │  │ │  │
│  │  │  │   - Revert if not verified                      │  │ │  │
│  │  │  └─────────────────────────────────────────────────┘  │ │  │
│  │  │  ┌─────────────────────────────────────────────────┐  │ │  │
│  │  │  │ afterSwap()                                     │  │ │  │
│  │  │  │   - Emit SwapExecuted event                     │  │ │  │
│  │  │  │   - The Graph indexes this                      │  │ │  │
│  │  │  └─────────────────────────────────────────────────┘  │ │  │
│  │  └───────────────────────────────────────────────────────┘ │  │
│  │              ▲                          │                   │  │
│  │              │                          ▼                   │  │
│  │  ┌───────────┴──────────┐  ┌───────────────────────────┐  │  │
│  │  │   World ID Contract  │  │  Uniswap v4 PoolManager   │  │  │
│  │  │  - verifyProof()     │  │  - swap()                 │  │  │
│  │  │  - Staging: 0x11cA.. │  │  - addLiquidity()         │  │  │
│  │  └──────────────────────┘  └───────────────────────────┘  │  │
│  │                                                             │  │
│  │  ┌───────────────────────────────────────────────────────┐ │  │
│  │  │      ChainlinkAutomationUpkeep                        │ │  │
│  │  │  - checkUpkeep(): Monitor orders                     │ │  │
│  │  │  - performUpkeep(): Execute when ready               │ │  │
│  │  └──────────────┬────────────────────────────────────────┘ │  │
│  └─────────────────┼──────────────────────────────────────────┘  │
│                    │                                              │
│  ┌─────────────────▼──────────────────────────────────────────┐  │
│  │              OASIS SAPPHIRE TESTNET                        │  │
│  │  ┌───────────────────────────────────────────────────────┐ │  │
│  │  │         LimitOrderBook (Confidential)                 │ │  │
│  │  │  ┌─────────────────────────────────────────────────┐  │ │  │
│  │  │  │ Order Storage:                                  │  │ │  │
│  │  │  │   trader: 0xABC... ← PUBLIC                     │  │ │  │
│  │  │  │   amountIn: 1.5 ETH ← PUBLIC                    │  │ │  │
│  │  │  │   targetPrice: 3000 ← ENCRYPTED 🔒             │  │ │  │
│  │  │  │   expiryTime: 1234567890 ← PUBLIC               │  │ │  │
│  │  │  └─────────────────────────────────────────────────┘  │ │  │
│  │  │  ┌─────────────────────────────────────────────────┐  │ │  │
│  │  │  │ executeOrder()                                  │  │ │  │
│  │  │  │   - Only Chainlink can call                     │  │ │  │
│  │  │  │   - Cross-chain execute swap on Polygon         │  │ │  │
│  │  │  └─────────────────────────────────────────────────┘  │ │  │
│  │  └───────────────────────────────────────────────────────┘ │  │
│  └────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘

┌────────────────────── ORACLE & AUTOMATION LAYER ──────────────────┐
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │              CHAINLINK DECENTRALIZED SERVICES                │ │
│  │                                                               │ │
│  │  ┌────────────────────────┐    ┌──────────────────────────┐ │ │
│  │  │  Price Feeds           │    │  Automation Network      │ │ │
│  │  │  - ETH/USD: $3,150     │───▶│  - Monitor prices        │ │ │
│  │  │  - Update: ~30s        │    │  - Execute orders        │ │ │
│  │  │  - Decimals: 8         │    │  - 24/7 uptime           │ │ │
│  │  └────────────────────────┘    └──────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘

┌───────────────────────── INDEXING LAYER ──────────────────────────┐
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    THE GRAPH NETWORK                         │ │
│  │                                                               │ │
│  │  ┌───────────────────┐         ┌──────────────────────────┐ │ │
│  │  │  Subgraph Node    │         │  GraphQL API             │ │ │
│  │  │  - Index events   │────────▶│  - Query trades          │ │ │
│  │  │  - Process blocks │         │  - Analytics             │ │ │
│  │  │  - Store entities │         │  - User history          │ │ │
│  │  └───────────────────┘         └──────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

### Component Interaction Flow
┌─────────────────────────────────────────────────────────────────┐
│               COMPONENT INTERACTION SEQUENCE                     │
└─────────────────────────────────────────────────────────────────┘
USER ACTION: Place Instant Swap
│
├─▶ [1] Frontend: User enters swap details (1 ETH → USDC)
│   └─▶ WalletConnect (Privy): Sign transaction
│
├─▶ [2] Smart Contract: Transaction sent to WorldIDLimitOrderHook
│   ├─▶ beforeSwap(): Check verified[user] == true
│   │   ├─▶ If false: Revert with NotVerified()
│   │   └─▶ If true: Continue
│   │
│   ├─▶ PoolManager: Execute swap via Uniswap v4
│   │   ├─▶ Update liquidity positions
│   │   ├─▶ Transfer tokens
│   │   └─▶ Calculate fees
│   │
│   └─▶ afterSwap(): Emit SwapExecuted event
│       └─▶ Event data: {user, poolId, amounts, timestamp}
│
├─▶ [3] The Graph: Index SwapExecuted event
│   ├─▶ Update User entity (increment swapCount, volume)
│   ├─▶ Create Swap entity
│   └─▶ Make data available via GraphQL
│
└─▶ [4] Frontend: Query The Graph for updated history
└─▶ Display: "Swap successful! View in history ↗"
───────────────────────────────────────────────────────────────────
USER ACTION: Place Limit Order
│
├─▶ [1] Frontend: User enters order (1 ETH at $3,000)
│   └─▶ WalletConnect (Privy): Sign transaction
│
├─▶ [2] Oasis Sapphire: Transaction sent to LimitOrderBook
│   ├─▶ placeOrder(ETH, USDC, 1e18, 3000e8, expiry)
│   │   ├─▶ Sapphire encrypts targetPrice (3000)
│   │   ├─▶ Store order in mapping
│   │   └─▶ Emit OrderPlaced event
│   │
│   └─▶ Frontend: Display "Order placed! ID: #123"RetryNContinuemarkdown│
├─▶ [3] Chainlink Automation: Register order for monitoring
│   ├─▶ ChainlinkAutomationUpkeep.addOrder(123)
│   │   └─▶ Add to activeOrderIds array
│   │
│   └─▶ Start monitoring (every block):
│       ├─▶ checkUpkeep() reads current ETH/USD price
│       ├─▶ Compare with encrypted targetPrice
│       └─▶ If currentPrice ≤ targetPrice: Return true
│
├─▶ [4] Chainlink Automation: Execute when ready
│   ├─▶ performUpkeep(orderId=123, price=3000)
│   │   ├─▶ Call LimitOrderBook.executeOrder()
│   │   ├─▶ Cross-chain message to Polygon zkEVM
│   │   └─▶ Execute swap via Uniswap v4 Hook
│   │
│   └─▶ User receives USDC at target price
│
└─▶ [5] Frontend: Notification
    └─▶ Display: "✅ Order #123 executed at $3,000!"

───────────────────────────────────────────────────────────────────

USER ACTION: World ID Verification
│
├─▶ [1] Frontend: User clicks "Verify with World ID"
│   └─▶ IDKitWidget opens QR code modal
│
├─▶ [2] World App (Mobile): User scans QR code
│   ├─▶ World App generates ZK proof
│   │   ├─▶ merkle_root: From World Tree
│   │   ├─▶ nullifier_hash: Unique identifier
│   │   └─▶ proof: uint256[8] array
│   │
│   └─▶ Send proof back to frontend
│
├─▶ [3] Frontend: Submit proof to smart contract
│   └─▶ WorldIDLimitOrderHook.verifyAndRegister()
│       ├─▶ Call worldId.verifyProof()
│       │   ├─▶ Verify ZK proof is valid
│       │   ├─▶ Check nullifierHash not used
│       │   └─▶ Verify merkle_root is recent
│       │
│       ├─▶ Mark address as verified
│       │   ├─▶ verified[user] = true
│       │   ├─▶ nullifierHashes[hash] = true
│       │   └─▶ verifiedCount++
│       │
│       └─▶ Emit UserVerified(user, nullifierHash)
│
└─▶ [4] Frontend: Update UI
    └─▶ Display: "✅ Verified Human - You can now trade!"
```

---

## 📦 Smart Contract Architecture

### Contract Hierarchy
```
┌─────────────────────────────────────────────────────────────────┐
│                    CONTRACT ARCHITECTURE                         │
└─────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                       POLYGON zkEVM TESTNET                     │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [WorldIDLimitOrderHook.sol] (~200 LOC)                        │
│   ├─ Inherits: BaseHook (Uniswap v4)                           │
│   ├─ Dependencies:                                              │
│   │   ├─ IPoolManager (Uniswap v4 core)                       │
│   │   ├─ IWorldID (World ID verifier)                         │
│   │   └─ OpenZeppelin: ReentrancyGuard                        │
│   │                                                             │
│   ├─ State Variables:                                          │
│   │   ├─ worldId: IWorldID                                     │
│   │   ├─ verified: mapping(address => bool)                   │
│   │   ├─ nullifierHashes: mapping(uint256 => bool)            │
│   │   └─ verifiedCount: uint256                               │
│   │                                                             │
│   ├─ Core Functions:                                           │
│   │   ├─ verifyAndRegister() - Submit World ID proof          │
│   │   ├─ beforeSwap() - Check verification                    │
│   │   ├─ afterSwap() - Log event                              │
│   │   └─ isVerified() - View function                         │
│   │                                                             │
│   └─ Events:                                                   │
│       ├─ UserVerified(address, uint256)                        │
│       └─ SwapExecuted(address, bytes32, int256, int256, uint256)│
│                                                                  │
│  [ChainlinkAutomationUpkeep.sol] (~120 LOC)                   │
│   ├─ Inherits: AutomationCompatibleInterface                   │
│   ├─ Dependencies:                                              │
│   │   ├─ AggregatorV3Interface (Chainlink)                    │
│   │   └─ LimitOrderBook (Oasis Sapphire)                      │
│   │                                                             │
│   ├─ State Variables:                                          │
│   │   ├─ orderBook: LimitOrderBook                            │
│   │   ├─ priceFeed: AggregatorV3Interface                     │
│   │   ├─ activeOrderIds: uint256[]                            │
│   │   └─ orderIndex: mapping(uint256 => uint256)              │
│   │                                                             │
│   ├─ Core Functions:                                           │
│   │   ├─ checkUpkeep() - Off-chain monitoring                 │
│   │   ├─ performUpkeep() - Execute orders                     │
│   │   ├─ addOrder() - Add to monitoring                       │
│   │   └─ getLatestPrice() - Read Chainlink                    │
│   │                                                             │
│   └─ Events:                                                   │
│       ├─ OrderAdded(uint256)                                   │
│       ├─ OrderRemoved(uint256)                                 │
│       └─ UpkeepPerformed(uint256, uint256)                     │
│                                                                  │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                      OASIS SAPPHIRE TESTNET                     │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [LimitOrderBook.sol] (~180 LOC)                               │
│   ├─ Inherits: ReentrancyGuard                                 │
│   ├─ Dependencies:                                              │
│   │   └─ @oasisprotocol/sapphire-contracts                    │
│   │                                                             │
│   ├─ Structs:                                                  │
│   │   └─ Order {                                               │
│   │       trader: address                                      │
│   │       tokenIn: address                                     │
│   │       tokenOut: address                                    │
│   │       amountIn: uint256                                    │
│   │       targetPrice: uint256  ← ENCRYPTED BY SAPPHIRE       │
│   │       expiryTime: uint256                                  │
│   │       executed: bool                                       │
│   │       cancelled: bool                                      │
│   │     }                                                       │
│   │                                                             │
│   ├─ State Variables:                                          │
│   │   ├─ nextOrderId: uint256                                  │
│   │   ├─ orders: mapping(uint256 => Order)                    │
│   │   ├─ userOrders: mapping(address => uint256[])            │
│   │   └─ automationRegistry: address                          │
│   │                                                             │
│   ├─ Core Functions:                                           │
│   │   ├─ placeOrder() - Create encrypted order                │
│   │   ├─ checkUpkeep() - Check if should execute              │
│   │   ├─ executeOrder() - Execute via Chainlink               │
│   │   ├─ cancelOrder() - User cancellation                    │
│   │   └─ getUserOrders() - View user's orders                 │
│   │                                                             │
│   └─ Events:                                                   │
│       ├─ OrderPlaced(uint256, address, address, address, uint256)│
│       ├─ OrderExecuted(uint256, uint256, uint256)             │
│       └─ OrderCancelled(uint256)                               │
│                                                                  │
└────────────────────────────────────────────────────────────────┘
```

### Contract Size & Gas Analysis

| Contract | Chain | Size | Gas (Deploy) | Gas (Typical TX) |
|----------|-------|------|--------------|------------------|
| WorldIDLimitOrderHook | Polygon zkEVM | ~8 KB | ~1.2M | Swap: ~180k |
| ChainlinkAutomationUpkeep | Polygon zkEVM | ~5 KB | ~800k | Execute: ~150k |
| LimitOrderBook | Oasis Sapphire | ~6 KB | ~900k | Place: ~120k |

### Security Features
```
┌────────────────────────────────────────────────────────────────┐
│                      SECURITY ARCHITECTURE                      │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [1] World ID Sybil Resistance                                 │
│      ✓ One verification per human (biometric Orb)              │
│      ✓ Nullifier hash prevents double-verification             │
│      ✓ ZK proof doesn't reveal identity                        │
│      ✓ Cannot create multiple verified accounts                │
│                                                                  │
│  [2] Oasis Sapphire Confidentiality                           │
│      ✓ Target prices encrypted at storage level                │
│      ✓ AES-GCM with hardware-backed keys                       │
│      ✓ Cannot be front-run (price hidden)                      │
│      ✓ Sapphire ParaTime TEE protection                        │
│                                                                  │
│  [3] Reentrancy Protection                                     │
│      ✓ OpenZeppelin ReentrancyGuard on all contracts           │
│      ✓ Checks-Effects-Interactions pattern                     │
│      ✓ No external calls before state changes                  │
│                                                                  │
│  [4] Access Control                                            │
│      ✓ Only Chainlink can execute orders                       │
│      ✓ Only order owner can cancel                             │
│      ✓ Hook permissions strictly defined                       │
│                                                                  │
│  [5] Oracle Reliability                                        │
│      ✓ Chainlink decentralized oracles                         │
│      ✓ Multiple node operators                                 │
│      ✓ Price feed staleness checks                             │
│                                                                  │
│  [6] Audit Trail                                               │
│      ✓ All actions emit events                                 │
│      ✓ The Graph indexes for transparency                      │
│      ✓ On-chain verification of all proofs                     │
│                                                                  │
└────────────────────────────────────────────────────────────────┘
```

---

## 🎨 Frontend Architecture

### Tech Stack
```
┌────────────────────────────────────────────────────────────────┐
│                      FRONTEND TECH STACK                        │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Framework & Language:                                         │
│    ├─ React 18                                                  │
│    ├─ TypeScript 5.0                                            │
│    └─ Vite 5.0 (Build tool)                                    │
│                                                                  │
│  Web3 Integration:                                             │
│    ├─ wagmi 2.0 (React Hooks for Ethereum)                    │
│    ├─ viem 2.0 (TypeScript Ethereum library)                  │
│    ├─ @privy-io/react-auth (Wallet abstraction)               │
│    └─ @worldcoin/idkit (World ID widget)                      │
│                                                                  │
│  Data & State:                                                 │
│    ├─ @apollo/client (The Graph queries)                      │
│    ├─ React Query (Server state)                              │
│    └─ Zustand (Client state - optional)                       │
│                                                                  │
│  Styling:                                                      │
│    ├─ Tailwind CSS 3.4                                         │
│    ├─ Headless UI (Accessible components)                     │
│    └─ Framer Motion (Animations)                              │
│                                                                  │
│  Development:                                                  │
│    ├─ ESLint + Prettier                                        │
│    ├─ Vitest (Unit testing)                                    │
│    └─ Playwright (E2E testing)                                 │
│                                                                  │
└────────────────────────────────────────────────────────────────┘
```

### Component Architecture
```
┌────────────────────────────────────────────────────────────────┐
│                    COMPONENT HIERARCHY                          │
└────────────────────────────────────────────────────────────────┘

App.tsx
│
├─ PrivyProvider (Wallet Context)
│  │
│  ├─ WagmiConfig (Web3 Context)
│  │  │
│  │  ├─ ApolloProvider (GraphQL Context)
│  │  │  │
│  │  │  ├─ Layout
│  │  │  │  ├─ Header
│  │  │  │  │  ├─ Logo
│  │  │  │  │  ├─ Navigation
│  │  │  │  │  └─ WalletConnect
│  │  │  │  │     ├─ usePrivy()
│  │  │  │  │     └─ useLogin()
│  │  │  │  │
│  │  │  │  ├─ Main Content
│  │  │  │  │  │
│  │  │  │  │  ├─ VerificationBanner
│  │  │  │  │  │  └─ WorldIDVerify
│  │  │  │  │  │     ├─ IDKitWidget
│  │  │  │  │  │     ├─ useContractWrite()
│  │  │  │  │  │     └─ verifyAndRegister()
│  │  │  │  │  │
│  │  │  │  │  ├─ TradingInterface
│  │  │  │  │  │  ├─ SwapInterface
│  │  │  │  │  │  │  ├─ TokenSelector
│  │  │  │  │  │  │  ├─ AmountInput
│  │  │  │  │  │  │  ├─ PriceDisplay
│  │  │  │  │  │  │  └─ SwapButton
│  │  │  │  │  │  │     ├─ useContractWrite()
│  │  │  │  │  │  │     └─ PoolManager.swap()
│  │  │  │  │  │  │
│  │  │  │  │  │  └─ LimitOrderForm
│  │  │  │  │  │     ├─ OrderInputs
│  │  │  │  │  │     ├─ ExpirySelector
│  │  │  │  │  │     ├─ PrivacyNotice
│  │  │  │  │  │     └─ PlaceOrderButton
│  │  │  │  │  │        ├─ useContractWrite()
│  │  │  │  │  │        └─ LimitOrderBook.placeOrder()
│  │  │  │  │  │
│  │  │  │  │  ├─ Analytics
│  │  │  │  │  │  ├─ StatsCards
│  │  │  │  │  │  │  ├─ TotalSwaps
│  │  │  │  │  │  │  ├─ TotalVolume
│  │  │  │  │  │  │  └─ VerifiedUsers
│  │  │  │  │  │  │
│  │  │  │  │  │  └─ OrderHistory
│  │  │  │  │  │     ├─ useQuery (The Graph)
│  │  │  │  │  │     ├─ TradeList
│  │  │  │  │  │     └─ PaginationControls
│  │  │  │  │  │
│  │  │  │  │  └─ ActiveOrders
│  │  │  │  │     ├─ OrderCard
│  │  │  │  │     ├─ CancelButton
│  │  │  │  │     └─ StatusIndicator
│  │  │  │  │
│  │  │  │  └─ Footer
│  │  │  │     ├─ Links
│  │  │  │     ├─ Social
│  │  │  │     └─ Credits
│  │  │  │
│  │  │  └─ Notifications (Toast)
│  │  │
│  │  └─ Modals
│  │     ├─ TransactionPending
│  │     ├─ TransactionSuccess
│  │     └─ ErrorDisplay
│  │
│  └─ Theme Provider
│
└─ Error Boundary
```

### State Management Flow
```
┌────────────────────────────────────────────────────────────────┐
│                     STATE MANAGEMENT FLOW                       │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [1] WALLET STATE (Privy)                                      │
│      ┌────────────────────────────────────────────────────┐   │
│      │ usePrivy()                                          │   │
│      │  ├─ authenticated: boolean                         │   │
│      │  ├─ user: { wallet, email, ... }                   │   │
│      │  ├─ login()                                         │   │
│      │  └─ logout()                                        │   │
│      └────────────────────────────────────────────────────┘   │
│                                                                  │
│  [2] WEB3 STATE (wagmi)                                        │
│      ┌────────────────────────────────────────────────────┐   │
│      │ useAccount()                                        │   │
│      │  ├─ address: 0x...                                  │   │
│      │  ├─ isConnected: boolean                           │   │
│      │  └─ chain: { id, name, ... }                       │   │
│      │                                                      │   │
│      │ useContractRead()                                   │   │
│      │  ├─ Read verified status                           │   │
│      │  ├─ Read order details                             │   │
│      │  └─ data, isLoading, error                         │   │
│      │                                                      │   │
│      │ useContractWrite()                                  │   │
│      │  ├─ Submit transactions                            │   │
│      │  ├─ write(), isLoading, isSuccess                  │   │
│      │  └─ Transaction hash                               │   │
│      └────────────────────────────────────────────────────┘   │
│                                                                  │
│  [3] GRAPH DATA STATE (Apollo)                                 │
│      ┌────────────────────────────────────────────────────┐   │
│      │ useQuery(GET_USER_SWAPS)                           │   │
│      │  ├─ data: { user { swaps [...] } }                 │   │
│      │  ├─ loading: boolean                               │   │
│      │  ├─ error: GraphQLError                            │   │
│      │  └─ refetch()                                       │   │
│      └────────────────────────────────────────────────────┘   │
│                                                                  │
│  [4] UI STATE (React State)                                    │
│      ┌────────────────────────────────────────────────────┐   │
│      │ useState()                                          │   │
│      │  ├─ Form inputs (amounts, prices)                  │   │
│      │  ├─ Modal visibility                               │   │
│      │  ├─ Loading states                                 │   │
│      │  └─ Error messages                                 │   │
│      └────────────────────────────────────────────────────┘   │
│                                                                  │
└────────────────────────────────────────────────────────────────┘
```

### Responsive Design Breakpoints
```
Mobile First Approach:

sm:  640px  (Phones)
md:  768px  (Tablets)
lg:  1024px (Laptops)
xl:  1280px (Desktops)
2xl: 1536px (Large screens)

Layout Strategy:
- Mobile: Single column, stacked components
- Tablet: 2-column grid for swap/limit order
- Desktop: 3-column with sidebar analytics

📊 The Graph Subgraph
Subgraph Schema
graphql# schema.graphql

"""
User entity - Tracks verified traders
"""
type User @entity {
  "User's wallet address"
  id: Bytes!
  
  "Whether user is World ID verified"
  verified: Boolean!
  
  "Timestamp of World ID verification"
  verifiedAt: BigInt!
  
  "Total number of swaps executed"
  swapCount: BigInt!
  
  "Cumulative trading volume in ETH"
  totalVolumeETH: BigDecimal!
  
  "Cumulative trading volume in USDC"
  totalVolumeUSDC: BigDecimal!
  
  "All swaps by this user"
  swaps: [Swap!]! @derivedFrom(field: "user")
  
  "Timestamp of first swap"
  firstSwapAt: BigInt
  
  "Timestamp of last swap"
  lastSwapAt: BigInt
}

"""
Swap entity - Individual trade execution
"""
type Swap @entity {
  "Transaction hash + log index"
  id: Bytes!
  
  "User who executed the swap"
  user: User!
  
  "Uniswap v4 pool identifier"
  poolId: Bytes!
  
  "Amount of token0 (negative = sold, positive = bought)"
  amount0: BigInt!
  
  "Amount of token1 (negative = sold, positive = bought)"
  amount1: BigInt!
  
  "Block timestamp of swap"
  timestamp: BigInt!
  
  "Block number"
  blockNumber: BigInt!
  
  "Transaction hash"
  transactionHash: Bytes!
}

"""
DailyStats entity - Aggregate daily metrics
"""
type DailyStats @entity {
  "Date in YYYY-MM-DD format"
  id: ID!
  
  "Date as Unix timestamp (start of day)"
  date: Int!
  
  "Number of swaps this day"
  swapCount: BigInt!
  
  "Number of unique traders this day"
  uniqueTraders: BigInt!
  
  "Total volume in ETH this day"
  volumeETH: BigDecimal!
  
  "Total volume in USDC this day"
  volumeUSDC: BigDecimal!
  
  "Number of new verifications this day"
  newVerifications: BigInt!
}

"""
GlobalStats entity - Overall protocol metrics
"""
type GlobalStats @entity {
  "Singleton entity with id '1'"
  id: ID!
  
  "Total verified users ever"
  totalVerifiedUsers: BigInt!
  
  "Total swaps ever executed"
  totalSwaps: BigInt!
  
  "All-time volume in ETH"
  totalVolumeETH: BigDecimal!
  
  "All-time volume in USDC"
  totalVolumeUSDC: BigDecimal!
  
  "Timestamp of last update"
  lastUpdated: BigInt!
}
Subgraph Mappings
typescript// src/mapping.ts

import { BigInt, BigDecimal, Bytes } from "@graphprotocol/graph-ts";
import {
  UserVerified,
  SwapExecuted
} from "../generated/WorldIDLimitOrderHook/WorldIDLimitOrderHook";
import { User, Swap, DailyStats, GlobalStats } from "../generated/schema";

/**
 * Handler for UserVerified event
 */
export function handleUserVerified(event: UserVerified): void {
  let user = User.load(event.params.user);
  
  if (user == null) {
    user = new User(event.params.user);
    user.verified = true;
    user.verifiedAt = event.block.timestamp;
    user.swapCount = BigInt.fromI32(0);
    user.totalVolumeETH = BigDecimal.fromString("0");
    user.totalVolumeUSDC = BigDecimal.fromString("0");
    user.save();
  }
  
  // Update global stats
  let globalStats = getOrCreateGlobalStats();
  globalStats.totalVerifiedUsers = globalStats.totalVerifiedUsers.plus(BigInt.fromI32(1));
  globalStats.lastUpdated = event.block.timestamp;
  globalStats.save();
  
  // Update daily stats
  let dailyStats = getOrCreateDailyStats(event.block.timestamp);
  dailyStats.newVerifications = dailyStats.newVerifications.plus(BigInt.fromI32(1));
  dailyStats.save();
}

/**
 * Handler for SwapExecuted event
 */
export function handleSwapExecuted(event: SwapExecuted): void {
  // Load or create user
  let user = User.load(event.params.user);
  if (user == null) {
    user = new User(event.params.user);
    user.verified = false;
    user.verifiedAt = BigInt.fromI32(0);
    user.swapCount = BigInt.fromI32(0);
    user.totalVolumeETH = BigDecimal.fromString("0");
    user.totalVolumeUSDC = BigDecimal.fromString("0");
  }
  
  // Create swap entity
  let swapId = event.transaction.hash.concatI32(event.logIndex.toI32());
  let swap = new Swap(swapId);
  swap.user = user.id;
  swap.poolId = event.params.poolId;
  swap.amount0 = event.params.amount0;
  swap.amount1 = event.params.amount1;
  swap.timestamp = event.block.timestamp;
  swap.blockNumber = event.block.number;
  swap.transactionHash = event.transaction.hash;
  swap.save();
  
  // Update user stats
  user.swapCount = user.swapCount.plus(BigInt.fromI32(1));
  user.totalVolumeETH = user.totalVolumeETH.plus(
    convertToDecimal(event.params.amount0.abs(), 18)
  );
  user.totalVolumeUSDC = user.totalVolumeUSDC.plus(
    convertToDecimal(event.params.amount1.abs(), 6)
  );
  
  if (user.firstSwapAt == null) {
    user.firstSwapAt = event.block.timestamp;
  }
  user.lastSwapAt = event.block.timestamp;
  user.save();
  
  // Update global stats
  let globalStats = getOrCreateGlobalStats();
  globalStats.totalSwaps = globalStats.totalSwaps.plus(BigInt.fromI32(1));
  globalStats.totalVolumeETH = globalStats.totalVolumeETH.plus(
    convertToDecimal(event.params.amount0.abs(), 18)
  );
  globalStats.totalVolumeUSDC = globalStats.totalVolumeUSDC.plus(
    convertToDecimal(event.params.amount1.abs(), 6)
  );
  globalStats.lastUpdated = event.block.timestamp;
  globalStats.save();
  
  // Update daily stats
  let dailyStats = getOrCreateDailyStats(event.block.timestamp);
  dailyStats.swapCount = dailyStats.swapCount.plus(BigInt.fromI32(1));
  dailyStats.volumeETH = dailyStats.volumeETH.plus(
    convertToDecimal(event.params.amount0.abs(), 18)
  );
  dailyStats.volumeUSDC = dailyStats.volumeUSDC.plus(
    convertToDecimal(event.params.amount1.abs(), 6)
  );
  dailyStats.save();
}

// Helper functions

function getOrCreateGlobalStats(): GlobalStats {
  let stats = GlobalStats.load("1");
  if (stats == null) {
    stats = new GlobalStats("1");
    stats.totalVerifiedUsers = BigInt.fromI32(0);
    stats.totalSwaps = BigInt.fromI32(0);
    stats.totalVolumeETH = BigDecimal.fromString("0");
    stats.totalVolumeUSDC = BigDecimal.fromString("0");
    stats.lastUpdated = BigInt.fromI32(0);
  }
  return stats as GlobalStats;
}

function getOrCreateDailyStats(timestamp: BigInt): DailyStats {
  let dayID = timestamp.toI32() / 86400;
  let dayStartTimestamp = dayID * 86400;
  let id = dayID.toString();
  
  let stats = DailyStats.load(id);
  if (stats == null) {
    stats = new DailyStats(id);
    stats.date = dayStartTimestamp;
    stats.swapCount = BigInt.fromI32(0);
    stats.uniqueTraders = BigInt.fromI32(0);
    stats.volumeETH = BigDecimal.fromString("0");
    stats.volumeUSDC = BigDecimal.fromString("0");
    stats.newVerifications = BigInt.fromI32(0);
  }
  return stats as DailyStats;
}

function convertToDecimal(amount: BigInt, decimals: i32): BigDecimal {
  let divisor = BigInt.fromI32(10).pow(decimals as u8);
  return amount.toBigDecimal().div(divisor.toBigDecimal());
}
Example GraphQL Queries
graphql# Get user's complete trading profile
query GetUserProfile($address: Bytes!) {
  user(id: $address) {RetryNContinuegraphql    id
    verified
    verifiedAt
    swapCount
    totalVolumeETH
    totalVolumeUSDC
    firstSwapAt
    lastSwapAt
    swaps(orderBy: timestamp, orderDirection: desc, first: 20) {
      id
      amount0
      amount1
      timestamp
      transactionHash
    }
  }
}

# Get recent swaps across all users
query GetRecentSwaps($first: Int!, $skip: Int!) {
  swaps(
    orderBy: timestamp, 
    orderDirection: desc, 
    first: $first, 
    skip: $skip
  ) {
    id
    user {
      id
      verified
    }
    amount0
    amount1
    timestamp
    transactionHash
  }
}

# Get daily trading statistics
query GetDailyStats($startDate: Int!, $endDate: Int!) {
  dailyStats(
    where: { date_gte: $startDate, date_lte: $endDate }
    orderBy: date
    orderDirection: asc
  ) {
    id
    date
    swapCount
    uniqueTraders
    volumeETH
    volumeUSDC
    newVerifications
  }
}

# Get global protocol statistics
query GetGlobalStats {
  globalStats(id: "1") {
    totalVerifiedUsers
    totalSwaps
    totalVolumeETH
    totalVolumeUSDC
    lastUpdated
  }
}

# Get top traders by volume
query GetTopTraders($first: Int!) {
  users(
    orderBy: totalVolumeETH, 
    orderDirection: desc, 
    first: $first,
    where: { verified: true }
  ) {
    id
    swapCount
    totalVolumeETH
    totalVolumeUSDC
    firstSwapAt
    lastSwapAt
  }
}

# Search for specific user swaps in date range
query GetUserSwapsByDateRange(
  $user: Bytes!,
  $startTime: BigInt!,
  $endTime: BigInt!
) {
  swaps(
    where: {
      user: $user,
      timestamp_gte: $startTime,
      timestamp_lte: $endTime
    }
    orderBy: timestamp
    orderDirection: desc
  ) {
    id
    amount0
    amount1
    timestamp
    poolId
  }
}
```

---

## 🔄 User Flows

### Flow 1: First-Time User Onboarding
```
┌─────────────────────────────────────────────────────────────────┐
│              FIRST-TIME USER ONBOARDING FLOW                     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: Landing Page                                            │
│                                                                  │
│  User arrives at https://privyswap.xyz                          │
│  Sees:                                                           │
│    ✓ Hero: "Trade without MEV. Verify once, trade forever."    │
│    ✓ Stats: X verified traders, $Y volume                      │
│    ✓ CTA: "Connect Wallet" button (prominent)                  │
│                                                                  │
│  User clicks "Connect Wallet"                                   │
│         ↓                                                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: Wallet Connection (Privy)                              │
│                                                                  │
│  Privy modal appears with options:                             │
│    ☐ Continue with Google                                      │
│    ☐ Continue with Twitter                                     │
│    ☐ Continue with Email                                       │
│    ☐ Connect Web3 Wallet (MetaMask, etc.)                     │
│                                                                  │
│  User selects "Continue with Google"                           │
│         ↓                                                        │
│  Google OAuth flow (2FA if enabled)                            │
│         ↓                                                        │
│  Privy creates embedded wallet automatically                   │
│  Address: 0xABC...DEF                                          │
│                                                                  │
│  ⏱️  Time: 30 seconds                                          │
│         ↓                                                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: World ID Verification                                  │
│                                                                  │
│  Banner appears: "⚠️ Verify your humanity to start trading"    │
│                                                                  │
│  User clicks "Verify with World ID"                            │
│         ↓                                                        │
│  IDKitWidget opens with QR code                                │
│         ↓                                                        │
│  User opens World App on phone                                 │
│         ↓                                                        │
│  Scans QR code                                                 │
│         ↓                                                        │
│  World App:                                                     │
│    1. Verifies biometric (Orb proof)                          │
│    2. Generates ZK proof                                       │
│    3. Sends proof to frontend                                  │
│         ↓                                                        │
│  Frontend submits proof to smart contract                      │
│  Transaction: verifyAndRegister()                              │
│         ↓                                                        │
│  Contract verifies proof                                       │
│  verified[0xABC...DEF] = true                                  │
│         ↓                                                        │
│  ✅ Success! "You're verified! Start trading."                │
│                                                                  │
│  ⏱️  Time: 1-2 minutes                                         │
│         ↓                                                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 4: First Swap                                             │
│                                                                  │
│  User sees swap interface unlocked                             │
│                                                                  │
│  User enters:                                                   │
│    - Amount: 0.1 ETH                                           │
│    - Token: ETH → USDC                                         │
│         ↓                                                        │
│  Click "Swap"                                                  │
│         ↓                                                        │
│  Privy prompts for transaction signature                       │
│  (Email confirmation if using embedded wallet)                 │
│         ↓                                                        │
│  Transaction submitted:                                        │
│    - Hook checks: verified[user] == true ✓                    │
│    - PoolManager executes swap                                │
│    - Receives ~315 USDC                                        │
│         ↓                                                        │
│  ✅ "Swap successful!"                                         │
│  Toast notification with tx link                               │
│                                                                  │
│  ⏱️  Time: 30 seconds                                          │
│         ↓                                                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 5: View History                                           │
│                                                                  │
│  User scrolls down to "Trade History" section                  │
│                                                                  │
│  The Graph query runs:                                         │
│    query { user(id: "0xABC...DEF") { swaps {...} } }          │
│         ↓                                                        │
│  Displays:                                                      │
│    ┌──────────────────────────────────────────────┐           │
│    │ 0.1 ETH → 315 USDC                           │           │
│    │ 2025-11-15 14:23 UTC                         │           │
│    │ View tx ↗                                     │           │
│    └──────────────────────────────────────────────┘           │
│                                                                  │
│  Total Time from Landing to First Swap: ~4 minutes            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### Flow 2: Placing & Executing Limit Order
```
┌─────────────────────────────────────────────────────────────────┐
│              LIMIT ORDER PLACEMENT & EXECUTION                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: User Places Limit Order                                │
│                                                                  │
│  Current ETH Price: $3,150                                      │
│                                                                  │
│  User navigates to "Limit Order" tab                           │
│  Fills form:                                                    │
│    Amount: 1.0 ETH                                             │
│    Target Price: $3,000 (5% below market)                     │
│    Expires in: 7 days                                          │
│         ↓                                                        │
│  Clicks "Place Private Order"                                  │
│         ↓                                                        │
│  Frontend calculates:                                          │
│    expiryTime = now + (7 * 86400) = 1700000000                │
│         ↓                                                        │
│  Transaction to Oasis Sapphire:                                │
│    LimitOrderBook.placeOrder(                                  │
│      tokenIn: 0x000... (ETH),                                  │
│      tokenOut: 0xUSDC...,                                      │
│      amountIn: 1000000000000000000, // 1 ETH                  │
│      targetPrice: 300000000000, // $3000 (8 decimals)         │
│      expiryTime: 1700000000                                    │
│    )                                                            │
│         ↓                                                        │
│  Sapphire AUTOMATICALLY encrypts targetPrice                   │
│  Order stored:                                                  │
│    ┌────────────────────────────────────────┐                 │
│    │ Order ID: 123                           │                 │
│    │ Trader: 0xABC...DEF                     │                 │
│    │ Amount: 1 ETH (public)                  │                 │
│    │ Target: ████████ (encrypted)           │                 │
│    │ Expiry: Nov 22, 2025 (public)          │                 │
│    └────────────────────────────────────────┘                 │
│         ↓                                                        │
│  Event: OrderPlaced(123, 0xABC...DEF, ...)                    │
│         ↓                                                        │
│  Frontend calls Polygon contract:                              │
│    ChainlinkAutomationUpkeep.addOrder(123)                    │
│         ↓                                                        │
│  ✅ "Order #123 placed! We'll execute at $3,000."             │
│                                                                  │
│  ⏱️  Total time: 1 minute                                      │
│         ↓                                                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: Chainlink Monitors (Every Block)                       │
│                                                                  │
│  Loop (Every ~12 seconds on Polygon):                          │
│    ┌────────────────────────────────────────┐                 │
│    │ Chainlink Automation Node              │                 │
│    │  1. Call checkUpkeep()                 │                 │
│    │     ↓                                   │                 │
│    │  2. Get current ETH price from feed:   │                 │
│    │     AggregatorV3Interface.latestRound()│                 │
│    │     → currentPrice = $3,150            │                 │
│    │     ↓                                   │                 │
│    │  3. Loop activeOrderIds:               │                 │
│    │     for (orderId in [123, ...]) {      │                 │
│    │       LimitOrderBook.checkUpkeep(      │                 │
│    │         123,                            │                 │
│    │         315000000000 // $3150          │                 │
│    │       )                                 │                 │
│    │       ↓                                 │                 │
│    │       Sapphire decrypts targetPrice:   │                 │
│    │       IF (3150 <= 3000) → false        │                 │
│    │     }                                   │                 │
│    │     ↓                                   │                 │
│    │  4. Return (false, 0x) // Not ready    │                 │
│    └────────────────────────────────────────┘                 │
│                                                                  │
│  [Market drops...]                                             │
│  Time passes: 3 days                                           │
│         ↓                                                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: Price Target Hit!                                      │
│                                                                  │
│  Date: Nov 18, 2025 @ 08:45 UTC                               │
│  ETH Price drops to: $2,995                                    │
│         ↓                                                        │
│  Chainlink Automation:                                         │
│    ┌────────────────────────────────────────┐                 │
│    │ checkUpkeep() call:                    │                 │
│    │   currentPrice = $2,995                │                 │
│    │   ↓                                     │                 │
│    │   LimitOrderBook.checkUpkeep(123, 2995)│                 │
│    │   ↓                                     │                 │
│    │   Sapphire decrypts:                   │                 │
│    │   IF (2995 <= 3000) → TRUE ✓          │                 │
│    │   ↓                                     │                 │
│    │ Return (true, encode(123, 2995))       │                 │
│    └────────────────────────────────────────┘                 │
│         ↓                                                        │
│  Chainlink Automation IMMEDIATELY calls:                       │
│    performUpkeep(encode(123, 2995))                           │
│         ↓                                                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 4: Order Execution                                        │
│                                                                  │
│  performUpkeep() executes:                                     │
│    1. Decode: orderId=123, price=2995                         │
│    2. Double-check order ready                                │
│    3. Call LimitOrderBook.executeOrder(123, 2995)             │
│         ↓                                                        │
│  LimitOrderBook.executeOrder():                                │
│    1. Mark order.executed = true                              │
│    2. Cross-chain message to Polygon zkEVM                    │
│    3. Call Uniswap v4 PoolManager.swap()                      │
│       ├─ Hook checks: verified[user] == true ✓               │
│       ├─ Swap 1 ETH for ~2,995 USDC                          │
│       └─ Transfer USDC to user                                │
│         ↓                                                        │
│  Event: OrderExecuted(123, 299500000000, 1700123456)         │
│         ↓                                                        │
│  ChainlinkAutomationUpkeep:                                    │
│    Remove order 123 from activeOrderIds                       │
│         ↓                                                        │
│  ⏱️  Execution time: ~30 seconds from price hit               │
│         ↓                                                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ STEP 5: User Notification                                      │
│                                                                  │
│  Frontend polling detects execution:                           │
│    useQuery() refetches every 30s                             │
│         ↓                                                        │
│  Toast notification appears:                                   │
│    ┌────────────────────────────────────────┐                 │
│    │ ✅ Order #123 Executed!                │                 │
│    │                                         │                 │
│    │ 1.0 ETH → 2,995 USDC                   │                 │
│    │ Target: $3,000 ✓                       │                 │
│    │ Executed: Nov 18, 08:45 UTC            │                 │
│    │                                         │                 │
│    │ [View Transaction ↗]                   │                 │
│    └────────────────────────────────────────┘                 │
│         ↓                                                        │
│  User's USDC balance updates in wallet                        │
│  Trade appears in history                                     │
│                                                                  │
│  Total: Order executed exactly at target, no manual action!   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### Flow 3: Returning User Trade
```
┌─────────────────────────────────────────────────────────────────┐
│                  RETURNING USER FLOW                             │
└─────────────────────────────────────────────────────────────────┘

User visits PrivySwap.xyz
         ↓
Privy auto-connects wallet (remembered session)
         ↓
UI loads: "Welcome back, 0xABC...DEF ✅ Verified"
         ↓
User navigates to Swap tab
         ↓
Enters swap: 0.5 ETH → USDC
         ↓
Clicks "Swap" (no additional verification needed!)
         ↓
Transaction signs and submits immediately
         ↓
Hook checks: verified[user] == true ✓ (cached)
         ↓
Swap executes in ~30 seconds
         ↓
✅ Done!

⏱️  Total time: <1 minute

🚀 Deployment Guide
Prerequisites
bash# System Requirements
- Node.js 20+ (LTS)
- pnpm 8+
- Foundry (for smart contracts)
- Git

# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Install pnpm
npm install -g pnpm

# Clone repository
git clone https://github.com/najnomics/privyswap
cd privyswap

Environment Setup
bash# contracts/.env
PRIVATE_KEY=your_deployer_private_key
POLYGON_ZKEVM_RPC=https://rpc.cardona.zkevm-rpc.com
OASIS_SAPPHIRE_RPC=https://testnet.sapphire.oasis.io
POLYGONSCAN_API_KEY=your_api_key
WORLD_ID_APP_ID=app_staging_privyswap
WORLD_ID_ACTION=verify-trader

# frontend/.env
VITE_PRIVY_APP_ID=your_privy_app_id
VITE_WORLD_ID_APP_ID=app_staging_privyswap
VITE_HOOK_ADDRESS=0x... (deployed WorldIDLimitOrderHook)
VITE_LIMIT_ORDER_BOOK_ADDRESS=0x... (deployed LimitOrderBook)
VITE_POOL_MANAGER_ADDRESS=0x... (Uniswap v4 PoolManager)
VITE_GRAPH_API_URL=https://api.studio.thegraph.com/query/.../privyswap

Smart Contract Deployment
bashcd contracts

# 1. Install dependencies
forge install

# 2. Compile contracts
forge build

# 3. Deploy to Polygon zkEVM testnet
forge script script/DeployPolygon.s.sol \
  --rpc-url $POLYGON_ZKEVM_RPC \
  --private-key $PRIVATE_KEY \
  --broadcast \
  --verify

# Output:
# WorldIDLimitOrderHook: 0xABC...
# ChainlinkAutomationUpkeep: 0xDEF...

# 4. Deploy to Oasis Sapphire testnet
forge script script/DeploySapphire.s.sol \
  --rpc-url $OASIS_SAPPHIRE_RPC \
  --private-key $PRIVATE_KEY \
  --broadcast

# Output:
# LimitOrderBook: 0xGHI...

# 5. Configure cross-contract references
# Update ChainlinkAutomationUpkeep with LimitOrderBook address
cast send $UPKEEP_ADDRESS \
  "updateOrderBookAddress(address)" \
  $LIMIT_ORDER_BOOK_ADDRESS \
  --rpc-url $POLYGON_ZKEVM_RPC \
  --private-key $PRIVATE_KEY
```

---

### Chainlink Automation Registration
```
1. Visit https://automation.chain.link

2. Connect wallet (deployer address)

3. Click "Register New Upkeep"

4. Fill form:
   - Upkeep Type: Custom Logic
   - Target contract: 0xDEF... (ChainlinkAutomationUpkeep)
   - Upkeep name: "PrivySwap Limit Orders"
   - Gas limit: 500,000
   - Starting balance: 5 LINK
   - Check data: 0x (empty)

5. Confirm and fund with LINK

6. Note Upkeep ID: Save for monitoring

The Graph Subgraph Deployment
bashcd subgraph

# 1. Install Graph CLI
npm install -g @graphprotocol/graph-cli

# 2. Authenticate
graph auth --studio <YOUR_DEPLOY_KEY>

# 3. Update subgraph.yaml with deployed contract address
# Edit: source.address and source.startBlock

# 4. Generate code
graph codegen

# 5. Build subgraph
graph build

# 6. Deploy to The Graph Studio
graph deploy --studio privyswap

# 7. Publish to decentralized network (after testing)
graph publish

Frontend Deployment
bashcd frontend

# 1. Install dependencies
pnpm install

# 2. Update .env with deployed contract addresses

# 3. Build for production
pnpm build

# Output: dist/ folder

# 4. Deploy to Vercel (recommended)
vercel --prod

# OR deploy to other platforms:
# - Netlify: netlify deploy --prod
# - IPFS: ipfs add -r dist/
# - AWS S3: aws s3 sync dist/ s3://your-bucket/
```

---

### Post-Deployment Checklist
```
Smart Contracts:
☐ WorldIDLimitOrderHook verified on Polygonscan
☐ LimitOrderBook deployed on Oasis Sapphire
☐ ChainlinkAutomationUpkeep configured
☐ Chainlink Upkeep registered and funded
☐ Test swap transaction successful
☐ Test World ID verification successful

Frontend:
☐ Environment variables configured
☐ Privy App ID set
☐ World ID App ID set
☐ Contract addresses updated
☐ The Graph endpoint working
☐ Production build successful
☐ Deployed to hosting platform
☐ Custom domain configured (optional)

The Graph:
☐ Subgraph deployed to Studio
☐ Indexing started successfully
☐ Test queries returning data
☐ GraphQL playground accessible

Monitoring:
☐ Chain link Automation dashboard shows upkeep
☐ The Graph Studio shows sync status
☐ Frontend analytics configured (optional)
☐ Error tracking setup (Sentry, etc.)

🧪 Testing Strategy
Unit Tests (Smart Contracts)
solidity// test/WorldIDLimitOrderHook.t.sol

contract WorldIDLimitOrderHookTest is Test {
    WorldIDLimitOrderHook hook;
    MockWorldID worldId;
    MockPoolManager poolManager;
    
    function setUp() public {
        worldId = new MockWorldID();
        poolManager = new MockPoolManager();
        hook = new WorldIDLimitOrderHook(
            poolManager,
            worldId,
            "app_test",
            "verify-trader"
        );
    }
    
    function testVerifyAndRegister() public {
        address user = address(0x1);
        uint256 nullifierHash = 12345;
        
        // Simulate successful World ID verification
        hook.verifyAndRegister(
            user,
            mockRoot,
            nullifierHash,
            mockProof
        );
        
        assertTrue(hook.verified(user));
        assertEquals(hook.verifiedCount(), 1);
    }
    
    function testBeforeSwap_RevertsIfNotVerified() public {
        address unverifiedUser = address(0x2);
        
        vm.expectRevert(WorldIDLimitOrderHook.NotVerified.selector);
        hook.beforeSwap(
            unverifiedUser,
            mockPoolKey,
            mockSwapParams,
            bytes("")
        );
    }
    
    function testBeforeSwap_SucceedsIfVerified() public {
        address verifiedUser = address(0x1);
        // First verify user
        hook.verifyAndRegister(verifiedUser, mockRoot, 12345, mockProof);
        
        // Should not revert
        hook.beforeSwap(
            verifiedUser,
            mockPoolKey,
            mockSwapParams,
            bytes("")
        );
    }
}
Integration Tests (Frontend)
typescript// frontend/src/__tests__/integration/swap.test.tsx

import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { SwapInterface } from '@/components/SwapInterface';

describe('Swap Integration', () => {
  it('should execute swap for verified user', async () => {
    // Mock wallet connection
    mockPrivy({ authenticated: true, user: mockUser });
    
    // Mock World ID verification status
    mockContractRead('isVerified', true);
    
    render(<SwapInterface />);
    
    // User enters swap amount
    const amountInput = screen.getByPlaceholderText('0.0');
    await userEvent.type(amountInput, '0.1');
    
    // User clicks swap
    const swapButton = screen.getByText('Swap');
    await userEvent.click(swapButton);
    
    // Wait for transaction
    await waitFor(() => {
      expect(screen.getByText(/Swap successful/i)).toBeInTheDocument();
    });
  });
  
  it('should show verification prompt for unverified user', async () => {
    mockPrivy({ authenticated: true, user: mockUser });
    mockContractRead('isVerified', false);
    
    render(<SwapInterface />);
    
    const swapButton = screen.getByText(/Verify to Swap/i);
    expect(swapButton).toBeDisabled();
  });
});
E2E Tests (Playwright)
typescript// e2e/swap-flow.spec.ts

import { test, expect } from '@playwright/test';

test('complete swap flow', async ({ page }) => {
  await page.goto('https://privyswap.xyz');
  
  // Connect wallet
  await page.click('text=Connect Wallet');
  await page.click('text=Continue with Email');
  await page.fill('input[type="email"]', 'test@example.com');
  await page.click('text=Continue');
  
  // Wait for wallet connected
  await expect(page.locator('text=/0x[a-fA-F0-9]{4}.../')).toBeVisible();
  
  // Verify with World ID (mocked in test)
  await page.click('text=Verify with World ID');
  await page.click('[data-testid="world-id-mock-verify"]');
  
  // Wait for verification
  await expect(page.locator('text=Verified Human')).toBeVisible();
  
  // Execute swap
  await page.fill('input[placeholder="0.0"]', '0.1');
  await page.click('text=Swap');
  
  // Confirm transaction (mocked)
  await page.click('[data-testid="confirm-transaction"]');
  
  // Wait for success
  await expect(page.locator('text=Swap successful')).toBeVisible({
    timeout: 30000
  });
});
```

---

## 🔒 Security Considerations

### Smart Contract Security
```
┌────────────────────────────────────────────────────────────────┐
│                    SECURITY MEASURES                            │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [1] Reentrancy Protection                                     │
│      - OpenZeppelin ReentrancyGuard on all state-changing fns  │
│      - Checks-Effects-Interactions pattern                     │
│      - No external calls before state updates                  │
│                                                                  │
│  [2] Access Control                                            │
│      - onlyAutomation modifier for executeOrder()              │
│      - Only order owner can cancel                             │
│      - Immutable contract references                           │
│                                                                  │
│  [3] Input Validation                                          │
│      - Require statements for all parameters                   │
│      - Check expiry > block.timestamp                          │
│      - Validate amounts > 0                                     │
│                                                                  │
│  [4] World ID Security                                         │
│      - Nullifier hash prevents double-verification             │
│      - ZK proofs verified on-chain                             │
│      - External nullifier prevents cross-app replay            │
│                                                                  │
│  [5] Oasis Sapphire Confidentiality                           │
│      - Hardware-backed encryption (Intel SGX)                  │
│      - Encrypted storage at ParaTime level                     │
│      - No manual key management                                 │
│                                                                  │
│  [6] Oracle Security                                           │
│      - Chainlink decentralized oracle network                  │
│      - Price feed staleness checks                             │
│      - Multiple node consensus                                  │
│                                                                  │
│  [7] Upgrade Safety                                            │
│      - Immutable contracts (no proxy)                          │
│      - Clear migration path if needed                          │
│      - Time-locked admin functions (if any)                    │
│                                                                  │
└────────────────────────────────────────────────────────────────┘
Audit Recommendations
Pre-Audit Checklist:
☐ Run Slither static analysis
☐ Run Mythril symbolicRetryNContinuemarkdown☐ Run Mythril symbolic execution
☐ Run Aderyn audit tool
☐ Check with Solhint linter
☐ 100% test coverage on critical functions
☐ Fuzz testing on all user inputs
☐ Integration tests across chains

Audit Focus Areas:
1. World ID Integration
   - Proof verification logic
   - Nullifier hash uniqueness
   - Replay attack prevention

2. Oasis Sapphire Confidentiality
   - Encryption key management
   - Decryption access control
   - Cross-chain message integrity

3. Chainlink Automation
   - checkUpkeep logic correctness
   - performUpkeep authorization
   - Gas estimation accuracy

4. Uniswap v4 Hook
   - beforeSwap security
   - afterSwap event integrity
   - Hook permission correctness

Recommended Auditors:
- Trail of Bits (comprehensive)
- OpenZeppelin (smart contract security)
- Zellic (DeFi + oracle focus)
```

---

## 🎬 Demo Script

### 3-Minute Video Demo Script
```
┌────────────────────────────────────────────────────────────────┐
│                    DEMO VIDEO SCRIPT (3 MIN)                    │
└────────────────────────────────────────────────────────────────┘

[0:00 - 0:30] INTRODUCTION & PROBLEM
═══════════════════════════════════════════════════════════════

On screen: PrivySwap logo + tagline
Narration:
  "MEV bots extract over $500 million annually by front-running 
   retail traders on DEXs. Bots create unlimited wallets to 
   manipulate markets. And limit orders expose your trading 
   strategy to front-runners.
   
   PrivySwap solves all three problems."

Visual: Show sandwich attack diagram → Bot profits, user loses

───────────────────────────────────────────────────────────────

[0:30 - 1:15] SOLUTION WALKTHROUGH
═══════════════════════════════════════════════════════════════

On screen: PrivySwap interface

Narration:
  "Here's how it works. First, connect your wallet with Privy—
   use Google, Twitter, or any Web3 wallet. No seed phrases 
   needed."

Action: Click "Connect Wallet" → Google OAuth (5 seconds)

Narration:
  "Next, verify you're human with World ID. Scan a QR code with 
   the World App. This creates a ZK proof that you're a unique 
   person—without revealing your identity."

Action: Click "Verify with World ID" → Scan QR (5 seconds)

Visual: Show QR code → World App scan → ✅ Verified

Narration:
  "Now you're verified. One wallet per human. No bots allowed."

───────────────────────────────────────────────────────────────

[1:15 - 2:00] INSTANT SWAP DEMO
═══════════════════════════════════════════════════════════════

On screen: Swap interface

Narration:
  "Let's do an instant swap. I'll trade 0.1 ETH for USDC."

Action: 
  - Type "0.1" in amount field
  - Click "Swap" button
  - Show transaction confirmation

Visual: Transaction pending → Success ✅

Narration:
  "Behind the scenes, the Uniswap v4 Hook checked my World ID 
   verification before allowing the swap. No bots can front-run 
   me because they can't get verified."

Action: Scroll to history → Show trade appeared

───────────────────────────────────────────────────────────────

[2:00 - 2:45] LIMIT ORDER DEMO
═══════════════════════════════════════════════════════════════

On screen: Limit Order form

Narration:
  "Now for the secret sauce: private limit orders. ETH is 
   currently at $3,150. I'll place an order to buy at $3,000."

Action:
  - Enter amount: 1 ETH
  - Enter target: $3,000
  - Select expiry: 7 days
  - Click "Place Private Order"

Visual: Show encryption animation

Narration:
  "My target price is encrypted by Oasis Sapphire's confidential 
   EVM. No one can see it—not even the blockchain explorer."

Action: Open Sapphire explorer → Show encrypted field

Narration:
  "Chainlink Automation monitors the price 24/7. When ETH hits 
   $3,000, it automatically executes my order. I don't have to 
   watch the market."

Visual: Show Chainlink Automation dashboard

───────────────────────────────────────────────────────────────

[2:45 - 3:00] CLOSING & CALL TO ACTION
═══════════════════════════════════════════════════════════════

On screen: Architecture diagram (simplified)

Narration:
  "PrivySwap combines six protocols: Uniswap v4 for trading, 
   World ID for verification, Oasis Sapphire for privacy, 
   Chainlink for automation, Privy for seamless onboarding, 
   and The Graph for analytics.
   
   Trade without MEV. Verify once, trade forever.
   
   Try PrivySwap at privyswap.xyz"

Visual: Show URL + GitHub + Twitter

On screen: 
  🌐 privyswap.xyz
  🐙 github.com/najnomics/privyswap
  🐦 @najnomics

═══════════════════════════════════════════════════════════════
END OF DEMO
═══════════════════════════════════════════════════════════════
```

### Live Demo Checklist
```
Pre-Demo Setup:
☐ Clear browser cookies/cache
☐ Fund deployer wallet with testnet ETH
☐ Have World App ready on phone
☐ Privy account configured
☐ All contracts deployed
☐ Chainlink Automation active
☐ The Graph subgraph synced
☐ Test transactions on testnet

During Demo:
☐ Start with clear landing page
☐ Show connect wallet flow (<30s)
☐ Show World ID verification (<60s)
☐ Execute instant swap (~30s)
☐ Place limit order (~30s)
☐ Show transaction on explorer
☐ Show encrypted field on Oasis explorer
☐ Show order monitoring on Chainlink dashboard
☐ Show trade history from The Graph

Backup Plans:
☐ Screenshots of successful flows
☐ Video recording of working demo
☐ Testnet faucet links ready
☐ Mock data if subgraph slow
```

---

## 🏆 Prize Eligibility

### Prize Breakdown & Qualification
```
┌────────────────────────────────────────────────────────────────┐
│                  PRIZE ELIGIBILITY MATRIX                       │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PRIMARY PRIZES:                                               │
│                                                                  │
│  🥇 Uniswap Foundation - $20,000                               │
│     ✅ Custom Hook (WorldIDLimitOrderHook)                    │
│     ✅ Novel functionality (World ID gating)                   │
│     ✅ Deployed on testnet                                     │
│     ✅ Bonus: Deploy on Unichain for extra consideration      │
│     Qualification: 95% confident                               │
│                                                                  │
│  🥇 World - $20,000                                            │
│     ✅ Core product integration (proof-of-personhood)         │
│     ✅ Novel use case (first DEX with World ID)               │
│     ✅ Smooth UX (<2 min verification)                        │
│     ✅ Prevents sybil attacks effectively                     │
│     Qualification: 90% confident                               │
│                                                                  │
│  🥈 Chainlink - $15,000                                        │
│     ✅ Uses Price Feeds (ETH/USD)                             │
│     ✅ Uses Automation (checkUpkeep + performUpkeep)          │
│     ✅ Novel integration (automated limit orders)             │
│     ✅ Production-ready code                                   │
│     Qualification: 85% confident                               │
│                                                                  │
│  🥉 Oasis Protocol - $10,000                                   │
│     ✅ Uses Sapphire Confidential EVM                         │
│     ✅ Encrypts sensitive data (target prices)                │
│     ✅ Real privacy use case (prevent front-running)          │
│     ✅ Cross-chain integration                                 │
│     Qualification: 80% confident                               │
│                                                                  │
│  🥉 The Graph - $10,000                                        │
│     ✅ Custom subgraph for PrivySwap                          │
│     ✅ Indexes all relevant events                            │
│     ✅ Rich analytics queries                                  │
│     ✅ Production GraphQL endpoint                            │
│     Qualification: 85% confident                               │
│                                                                  │
│  🥉 Privy - $5,000                                             │
│     ✅ Core wallet integration                                 │
│     ✅ Social login (Google, Twitter, Email)                  │
│     ✅ Embedded wallets                                        │
│     ✅ Improves UX significantly                              │
│     Qualification: 90% confident                               │
│                                                                  │
├────────────────────────────────────────────────────────────────┤
│  TOTAL REALISTIC PRIZE RANGE: $55,000 - $80,000               │
│  Most Likely Outcome: $70,000                                  │
│  - Guaranteed: Uniswap + World + Privy = $45K                 │
│  - Highly Likely: Chainlink + The Graph = +$25K               │
│  - Possible: Oasis = +$10K                                     │
└────────────────────────────────────────────────────────────────┘
```

### Judging Criteria Alignment
```
┌────────────────────────────────────────────────────────────────┐
│                   JUDGING CRITERIA SCORECARD                    │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [1] INNOVATION (30%)                                          │
│      Score: 9/10                                               │
│      Strengths:                                                 │
│        ✓ First DEX with mandatory World ID verification       │
│        ✓ Novel combination of 6 protocols                      │
│        ✓ Solves real problems (MEV, sybil, privacy)           │
│        ✓ Encrypted limit orders unprecedented on DEXs         │
│      Weakness:                                                  │
│        - Individual components not new (integration is)        │
│                                                                  │
│  [2] TECHNICAL COMPLEXITY (25%)                                │
│      Score: 8/10                                               │
│      Strengths:                                                 │
│        ✓ Cross-chain coordination (Polygon ↔ Sapphire)       │
│        ✓ Custom Uniswap v4 Hook implementation                │
│        ✓ ZK proof verification on-chain                       │
│        ✓ Oracle integration with automation                    │
│      Weakness:                                                  │
│        - Could add more advanced features (e.g., AI routing)   │
│                                                                  │
│  [3] USER EXPERIENCE (20%)                                     │
│      Score: 9/10                                               │
│      Strengths:                                                 │
│        ✓ Sub-3-minute onboarding (Privy + World ID)          │
│        ✓ No seed phrases required                             │
│        ✓ Automated limit order execution                      │
│        ✓ Clean, intuitive UI                                   │
│      Weakness:                                                  │
│        - Requires World App (additional install)               │
│                                                                  │
│  [4] REAL-WORLD IMPACT (15%)                                   │
│      Score: 8/10                                               │
│      Strengths:                                                 │
│        ✓ Solves $500M/year MEV problem for retail             │
│        ✓ Prevents bot manipulation                            │
│        ✓ Enables private trading strategies                    │
│        ✓ Lowers barrier to DeFi entry                         │
│      Weakness:                                                  │
│        - Limited to verified humans (intentional tradeoff)     │
│                                                                  │
│  [5] COMPLETENESS (10%)                                        │
│      Score: 9/10                                               │
│      Strengths:                                                 │
│        ✓ Working frontend deployed                            │
│        ✓ All contracts on testnet                             │
│        ✓ Subgraph indexed and queryable                       │
│        ✓ Demo video prepared                                   │
│        ✓ Documentation comprehensive                           │
│      Weakness:                                                  │
│        - Not yet audited (expected for hackathon)              │
│                                                                  │
├────────────────────────────────────────────────────────────────┤
│  OVERALL SCORE: 8.6/10                                         │
│  Ranking Prediction: Top 3 Overall                             │
└────────────────────────────────────────────────────────────────┘
```

---

## 🛣️ Future Roadmap

### Post-Hackathon Development
```
┌────────────────────────────────────────────────────────────────┐
│                        ROADMAP V2.0                             │
└────────────────────────────────────────────────────────────────┘

PHASE 1: MAINNET PREPARATION (Months 1-2)
══════════════════════════════════════════════════════════════
☐ Smart contract audit (Trail of Bits or OpenZeppelin)
☐ Fix audit findings
☐ Deploy to Polygon zkEVM mainnet
☐ Deploy to Oasis Sapphire mainnet
☐ Register Chainlink Automation on mainnet
☐ Deploy The Graph subgraph to mainnet
☐ Mainnet testing with real funds
☐ Bug bounty program launch

PHASE 2: ADDITIONAL FEATURES (Months 2-4)
══════════════════════════════════════════════════════════════
☐ Add more token pairs (ETH/USDT, WBTC/USDC, etc.)
☐ Advanced order types:
  - Stop-loss orders
  - Trailing stop orders
  - Good-till-cancelled (GTC)
☐ Portfolio management dashboard
☐ Mobile app (React Native)
☐ Advanced analytics:
  - P&L tracking
  - Tax reporting export
  - Trading performance metrics

PHASE 3: PROTOCOL EXPANSION (Months 4-6)
══════════════════════════════════════════════════════════════
☐ Deploy on additional chains:
  - Optimism
  - Arbitrum
  - Base
☐ Integrate with 1inch for optimal routing
☐ Add AI-powered trade suggestions (0G integration)
☐ Liquidity provision features:
  - Add liquidity to pools
  - LP position management
  - Fee earnings dashboard

PHASE 4: GOVERNANCE & COMMUNITY (Months 6-8)
══════════════════════════════════════════════════════════════
☐ Launch $PRVY governance token
☐ DAO formation for protocol decisions
☐ Fee sharing with token holders
☐ Grants program for ecosystem builders
☐ Community-driven feature requests
☐ Ambassador program

PHASE 5: INSTITUTIONAL FEATURES (Months 8-10)
══════════════════════════════════════════════════════════════
☐ Institutional-grade custody (Anchorage integration)
☐ Advanced compliance features
☐ KYC/AML integration (optional tier)
☐ API for algorithmic trading
☐ White-label solution for other DEXs

PHASE 6: CROSS-PROTOCOL COMPOSABILITY (Months 10-12)
══════════════════════════════════════════════════════════════
☐ Integrate with lending protocols (Aave, Compound)
  - Use LP positions as collateral
  - Flash loans for limit order execution
☐ NFT trading integration
  - Verify NFT holders with World ID
  - Private NFT auctions on Sapphire
☐ RWA tokenization support
  - Verify accredited investors
  - Private RWA trading
```

### Long-Term Vision
```
VISION 2026: The Identity Layer for DeFi
═══════════════════════════════════════════════════════════

PrivySwap becomes the standard for verified human trading:

1. MULTI-PROTOCOL STANDARD
   - Uniswap, Curve, Balancer adopt World ID hooks
   - "Verified Human" badge becomes DeFi-wide
   - Sybil resistance as a public good

2. PRIVACY-FIRST TRADING
   - All major DEXs offer confidential limit orders
   - Oasis Sapphire becomes go-to for private DeFi
   - Front-running becomes obsolete

3. AUTONOMOUS TRADING
   - AI agents trade on behalf of verified humans
   - Chainlink Automation powers millions of orders
   - "Set and forget" becomes DeFi norm

4. INSTITUTIONAL ADOPTION
   - Banks offer verified human DeFi access
   - Compliance through privacy (ZK proofs)
   - Traditional finance integrates with PrivySwap

METRICS TARGETS (12 MONTHS):
───────────────────────────────────────────────────────────
- 100,000+ verified users
- $1B+ trading volume
- 1M+ limit orders executed
- 99.9% uptime
- <$0.50 average gas per trade
```

---

## 📚 Additional Resources

### Documentation Links
```
PRIVYSWAP RESOURCES:
─────────────────────────────────────────────────────────
🌐 Website: https://privyswap.xyz
📖 Docs: https://docs.privyswap.xyz
🐙 GitHub: https://github.com/najnomics/privyswap
🐦 Twitter: https://twitter.com/najnomics
💬 Discord: https://discord.gg/privyswap
📺 Demo Video: https://youtu.be/...

PROTOCOL DOCUMENTATION:
─────────────────────────────────────────────────────────
Uniswap v4: https://docs.uniswap.org/contracts/v4/overview
World ID: https://docs.world.org/
Oasis Sapphire: https://docs.oasis.io/sapphire/
Chainlink: https://docs.chain.link/
Privy: https://docs.privy.io/
The Graph: https://thegraph.com/docs/

TESTNET RESOURCES:
─────────────────────────────────────────────────────────
Polygon zkEVM Testnet:
  - RPC: https://rpc.cardona.zkevm-rpc.com
  - Explorer: https://cardona-zkevm.polygonscan.com
  - Faucet: https://faucet.polygon.technology

Oasis Sapphire Testnet:
  - RPC: https://testnet.sapphire.oasis.io
  - Explorer: https://testnet.explorer.sapphire.oasis.io
  - Faucet: https://faucet.testnet.oasis.io

World ID Staging:
  - Contract: 0x11cA3127182f7583EfC416a8771BD4d11Fae4334
  - Docs: https://docs.world.org/test

AUDIT & SECURITY:
─────────────────────────────────────────────────────────
- Slither Reports: /audits/slither/
- Test Coverage: /audits/coverage/
- Security Policy: SECURITY.md
```

### Team & Credits
```
DEVELOPER:
─────────────────────────────────────────────────────────
Nosakhare Jesuorobo (@Najnomics)
- 4x Uniswap Hook Incubator Winner
- Smart Contract Auditor
- Chemical Engineering Graduate (UNIBEN)
- Software Development Trainer (Elite Global AI)

Twitter: https://twitter.com/najnomics
GitHub: https://github.com/najnomics
Telegram: @fadddd6

HACKATHON WINS:
─────────────────────────────────────────────────────────
UHI5 (July 2025):
  - EigenLVR Hook (EigenLayer Track) - w/ @khrafts
  - CCGPOH Hook (Across Protocol Track) - Solo

UHI6 (September 2025):
  - LVR Auction Hook (EigenLayer Track) - w/ @cryptanu
  - StealthAuction Hook (Fhenix Track) - w/ @cryptanu

BUILT AT:
─────────────────────────────────────────────────────────
ETHGlobal Buenos Aires 2025
November 21-23, 2025
Location: Buenos Aires, Argentina

SPECIAL THANKS:
─────────────────────────────────────────────────────────
- ETHGlobal for organizing
- All protocol sponsors for amazing tech
- Fellow hackers for inspiration
- @cryptanu & @khrafts for past collaborations
```

---

## 📄 License
```
MIT License

Copyright (c) 2025 Nosakhare Jesuorobo (@Najnomics)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

🎯 Quick Start Summary
bash# 1. Clone repository
git clone https://github.com/najnomics/privyswap
cd privyswap

# 2. Install dependencies
cd contracts && forge install
cd ../frontend && pnpm install
cd ../subgraph && npm install

# 3. Configure environment variables
cp contracts/.env.example contracts/.env
cp frontend/.env.example frontend/.env
# Edit .env files with your keys

# 4. Deploy contracts
cd contracts
forge script script/DeployPolygon.s.sol --broadcast
forge script script/DeploySapphire.s.sol --broadcast

# 5. Deploy subgraph
cd ../subgraph
graph auth --studio <YOUR_KEY>
graph deploy --studio privyswap

# 6. Start frontend
cd ../frontend
pnpm dev
# Visit http://localhost:5173

# 7. Test the flow
# - Connect wallet with Privy
# - Verify with World ID
# - Execute a swap
# - Place a limit order

END OF PRIVYSWAP README
Built with ❤️ by @Najnomics for ETHGlobal Buenos Aires 2025
Trade without MEV. Verify once, trade forever. 🔒


This comprehensive README provides everything needed for PrivySwap including:
- Complete architecture diagrams
- All 6 protocol integrations detailed
- Smart contract specifications
- Frontend component architecture  
- The Graph subgraph schema
- User flow diagrams
- Deployment instructions
- Testing strategy
- Security considerations
- Demo script
- Prize eligibility analysis
- Future roadmap

Would you like me to now create the **CrossChainLVR README** with the same level of detail?
