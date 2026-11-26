# Energy Trading DApp

## Overview
A decentralized peer-to-peer energy trading system built on the Ethereum blockchain. Users can deposit ETH balances, list surplus energy units as sellers, and purchase energy directly from other participants via smart contracts.

## Tech Stack
- **Smart Contracts & Local Node:** Solidity (0.8.28), Hardhat
- **Frontend:** React.js, Ethers.js
- **Wallet Integration:** MetaMask

## Features
- **Energy Listing & Purchasing:** Smart contract (`EnergyTrading.sol`) manages seller listings, pricing, and automated ETH-for-energy settlement.
- **Account Balance Management:** Deposit ETH and track real-time balances on-chain.
- **Wallet & Real-Time UI:** Connect MetaMask to interact with local Hardhat accounts and view live state updates in React.

## Project Structure
```text
energy-blockchain/
├── contracts/
│   └── EnergyTrading.sol       # Core peer-to-peer energy trading smart contract
├── scripts/
│   ├── deploy.js               # Hardhat deployment script
│   └── interact.js             # CLI script for testing contract interactions
├── energy-frontend/            # React + Ethers.js web interface
│   └── src/
│       ├── App.js              # Main DApp UI and MetaMask wallet integration
│       └── EnergyTrading.json  # Compiled contract ABI
└── hardhat.config.js           # Hardhat configuration (Solidity 0.8.28)
```

## How to Run

### 1. Start Local Blockchain & Deploy Contract
```bash
npm install
npx hardhat node
```
In a second terminal, deploy the smart contract to the local network:
```bash
npx hardhat run scripts/deploy.js --network localhost
```

### 2. Start the Frontend
```bash
cd energy-frontend
npm install
npm start
```
