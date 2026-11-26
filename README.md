# ⚡ Energy Trading DApp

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

## 🚀 How to Run

### Backend (Hardhat)
```bash
npx hardhat node
npx hardhat run scripts/deploy.js --network localhost
```

### Frontend
```bash
cd energy-frontend
npm install
npm start
```