# Solana Arbitrage Framework

An educational implementation of an arbitrage bot on Solana, built with Rust, Anchor, and off-chain monitoring logic.  
This repository demonstrates how to detect and execute arbitrage opportunities across multiple decentralized exchanges (DEXs) including **Raydium, Orca (Whirlpool), Meteora, Serum, Aldrin, Saber, Mercurial**, and optional integration with **Jito-MEV**.

---

## Overview

This project illustrates an **arbitrage architecture** designed for Solana.  
It includes both **on-chain program modules** and **off-chain client logic**.

- **On-Chain Program**: Smart contract written in Rust using Anchor, supporting cross-program invocation (CPI) with Solana DEXs.  
- **Off-Chain Client**: Price monitoring, strategy calculation, and transaction submission logic.  
- **Educational Focus**: Not production-ready. Designed for developers to understand arbitrage design patterns on Solana.  

---

## Supported DEXs
- Raydium  
- Orca (Whirlpool)  
- Meteora  
- Serum  
- Aldrin  
- Saber  
- Mercurial  

---

## On-Chain Arbitrage: Limitations
- **MEV Competition**: Validators and searchers may front-run transactions.  
- **Execution Control**: Limited control over transaction timing and ordering.  
- **Technical Constraints**: Compute unit and transaction size restrictions.  
- **Latency**: Higher execution delays compared to off-chain solutions.  

---

## Recommended Architecture
- Perform **off-chain monitoring and price calculation**.  
- Use **MEV-aware RPCs** and consider integration with **Jito-MEV**.  
- Implement **slippage controls, profit thresholds, and fallback routes**.  

---

## Core Components

### 1. Price Monitoring System
- WebSocket-based real-time updates  
- Liquidity depth analysis  
- Price impact calculations  

### 2. Strategies
- **Two-Hop Arbitrage** (e.g., Meteora → Raydium)  
- **Triangle Arbitrage** (A → B → C → A)  
- **Multi-DEX Arbitrage** (Orca Whirlpool + Raydium routes)  

### 3. Execution Methods
- Priority queue for profitable trades  
- Slippage checks and gas cost estimation  
- Route optimization (liquidity, efficiency, historical success)  

### 4. Risk Management
- Slippage protection (max 1%)  
- Transaction monitoring & retries  
- Dynamic position sizing  

---

## Performance Targets
- Minimum profit per trade: **0.5%**  
- Max gas cost: **0.0027 SOL**  
- Success rate: **>95%**  

---

## Implementation

### On-Chain Program (Rust / Anchor)
- Program entrypoint for initialization and execution  
- CPI integration with Raydium, Orca, and Meteora  
- State management for routes, thresholds, and positions  

### Off-Chain Client (Rust)
- WebSocket-based price monitoring  
- Arbitrage route calculation  
- Transaction builder & submitter  

### Error Handling
- Retry failed routes  
- Fallback strategies  
- Circuit breaker on consecutive failures  

---

## Example Configuration

```javascript
const config = {
  minProfitThreshold: 0.005, // 0.5%
  maxSlippage: 0.01,         // 1%
  gasLimit: 900000,
  dexPriority: ['meteora', 'raydium', 'orca-whirlpool', 'jupiter'],
  monitoringInterval: 1000,  // 1 second
  retryAttempts: 3
};
