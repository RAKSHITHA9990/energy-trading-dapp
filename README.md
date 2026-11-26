# Energy Trading DApp

## 📌 Overview
This project is a decentralized energy trading system built using the Ethereum blockchain. It allows users to:
- Add balance (ETH)
- Add energy (seller)
- Buy energy from another user

## 🛠 Tech Stack
- Solidity (0.8.28)
- Hardhat
- React.js
- Ethers.js
- MetaMask

## ⚙️ Features
- Smart contract (`EnergyTrading.sol`) for peer-to-peer energy trading
- Real-time UI updates
- MetaMask wallet integration
- Automated buyer-seller settlement

## UI Screenshots

| Wallet & Account Setup | Energy Listing & Trading |
| :---: | :---: |
| ![Screen 1](screenshots/screen-1.jpg) | ![Screen 2](screenshots/screen-2.jpg) |
| ![Screen 3](screenshots/screen-3.jpg) | ![Screen 4](screenshots/screen-4.jpg) |

![Screen 5](screenshots/screen-5.jpg)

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

<<<<<<< HEAD
### Backend (Hardhat)
```bash
npx hardhat node
npx hardhat run scripts/deploy.js --network localhost
```

### Frontend
=======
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
>>>>>>> 0f84a5872734138ff86735ece5f4bc4e6ae7f281
```bash
cd energy-frontend
npm install
npm start
<<<<<<< HEAD
```
=======
```
>>>>>>> 0f84a5872734138ff86735ece5f4bc4e6ae7f281
