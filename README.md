# Build Decentralized Exchange with Automated Market Maker Protocol

# DEX AMM Project

## Overview
This project is a simplified Decentralized Exchange (DEX) implemented using the Automated Market Maker (AMM) model, inspired by Uniswap V2.  
It allows users to add and remove liquidity, swap between two ERC-20 tokens, and earn trading fees as liquidity providers — all without relying on order books or centralized intermediaries.

The entire system is implemented using Solidity smart contracts, tested with Hardhat, and containerized using Docker.

---

## Features
- Initial and subsequent liquidity provision
- Liquidity removal with proportional share calculation
- Token swaps using the constant product formula (x * y = k)
- 0.3% trading fee distributed to liquidity providers
- LP token accounting via internal liquidity tracking
- Fully tested with 25+ automated test cases
- Dockerized environment for reproducible builds

---

## Architecture

### Smart Contracts
- **DEX.sol**
  - Core AMM logic
  - Handles liquidity management, swaps, fee accumulation, and reserve tracking
- **MockERC20.sol**
  - Simple ERC-20 token used for testing purposes

### Key Design Decisions
- Integrated LP accounting directly inside `DEX.sol` instead of a separate LP token contract for simplicity
- Used OpenZeppelin libraries (`SafeERC20`, `ReentrancyGuard`) for security
- Explicit reserve tracking instead of relying on token balances
- Strict ratio enforcement for subsequent liquidity providers

---

## Mathematical Implementation

### Constant Product Formula

The pool maintains the invariant:

    reserveA * reserveB = k


During swaps, this invariant is preserved (and slightly increased due to fees).

---

### Fee Calculation

A 0.3% fee is applied to every swap:

amountInWithFee = amountIn * 997
numerator = amountInWithFee * reserveOut
denominator = (reserveIn * 1000) + amountInWithFee
amountOut = numerator / denominator


The fee remains in the pool, increasing the total pool value and benefiting liquidity providers.

---

### LP Token Minting

#### Initial Liquidity

For the first liquidity provider:

    liquidityMinted = sqrt(amountA * amountB)


This sets the initial price of the pool.

#### Subsequent Liquidity

For later providers, liquidity is minted proportionally:

    liquidityMinted = (amountA * totalLiquidity) / reserveA


The token ratio must match the current pool ratio.

---

### Liquidity Removal

When LP tokens are burned, assets are returned proportionally:
    amountA = (liquidityBurned * reserveA) / totalLiquidity
    amountB = (liquidityBurned * reserveB) / totalLiquidity


---

## Setup Instructions

### Prerequisites

- Docker & Docker Compose
- Node.js (optional for local runs)
- Git

---

### Installation (Docker)


1. Clone the repository:
```bash
git clone <your-repo-url>
cd dex-amm

```
2. Start Docker environment:
```bash
docker-compose up -d
```

3. Run tests inside Docker:
```bash
docker-compose exec app npm test
```

### Running Locally (Without Docker)
```bash
npm install --legacy-peer-deps
npx hardhat compile
npx hardhat test
```

### Contract Addresses

- Not deployed to a public testnet.
- Contracts are tested locally using Hardhat’s in-memory   blockchain.

### Known Limitations

* Supports only a single token pair

* No slippage protection (minAmountOut)

* No deadline parameter for swaps

* No frontend UI

* Direct token transfers to the contract are not tracked in reserves

### Security Considerations

* Reentrancy protection via ReentrancyGuard

* Safe token transfers using SafeERC20

* Strict input validation (non-zero amounts, sufficient liquidity)

* No external price oracles used

* Reserves updated only through controlled contract functions

### Testing & Coverage

- 27 automated test cases

- Covers liquidity management, swaps, pricing, fees, events, and edge cases

- All tests pass both locally and inside Docker

- Designed to achieve ≥ 80% code coverage

## Conclusion

This project demonstrates a complete, secure, and well-tested implementation of a Uniswap-style AMM DEX.
It reflects real-world DeFi design principles, including invariant-based pricing, fee distribution, and permissionless liquidity provision.

