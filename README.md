# TrustVote – Blockchain Voting System

TrustVote is a secure, decentralized voting platform built on blockchain principles to prevent tampering and preserve voter anonymity. Smart contracts deployed on the Polygon network record every vote on an immutable ledger, so elections stay transparent, auditable and free of single points of failure.

---

## Features

- **Tamper-proof voting:** Every vote is stored as an immutable ledger record that cannot be changed after it is cast.
- **Voter anonymity:** Votes are recorded without exposing who cast them.
- **Transparency and auditability:** The record of votes can be inspected and verified across the whole election process.
- **Decentralized verification:** Votes are verified on-chain, which removes single points of failure and strengthens system integrity.
- **Secure authentication:** Email and password login using JWT.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Smart contracts | Solidity, Hardhat (local blockchain), Polygon (Amoy testnet) |
| Frontend | React, JavaScript, CSS |
| Backend | Node.js |
| Database | MongoDB |
| Auth | JWT |

## Project Structure

This is an npm workspaces monorepo:

```
GenCodez/
├── client/        # Frontend (React)
├── server/        # Backend API
├── contracts/     # Smart contracts, compile and test scripts
├── .env.example   # Environment variable template
└── package.json   # Workspace scripts
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB running locally (or a MongoDB connection string)

### 1. Clone and install

```bash
git clone https://github.com/srithvik179-svg/GenCodez.git
cd GenCodez
npm install
```

### 2. Configure environment variables

Copy the template and fill in your values:

```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `PORT` | Backend port (default `5000`) |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` / `JWT_EXPIRES_IN` | Secret and expiry for login tokens |
| `RPC_URL` | Blockchain RPC (local Hardhat by default, Polygon Amoy for testnet) |
| `PRIVATE_KEY` | Wallet key used to send transactions |
| `CONTRACT_ADDRESS` | Deployed voting contract address |
| `VITE_API_URL` | Backend API URL used by the frontend |
| `VITE_CONTRACT_ADDRESS` | Contract address used by the frontend |

> Never commit your real `.env` file or a real wallet private key. Use a fresh test wallet for the Polygon testnet.

### 3. Compile the smart contracts

```bash
npm run dev:contracts
```

### 4. Run the app

```bash
npm run dev
```

This starts the backend and the frontend together.

## Available Scripts

| Command | What it does |
|---------|--------------|
| `npm run dev` | Runs the server and client together |
| `npm run dev:client` | Runs only the frontend |
| `npm run dev:server` | Runs only the backend |
| `npm run dev:contracts` | Compiles the smart contracts |
| `npm run test:contracts` | Runs the smart contract tests |
| `npm run build` | Builds the frontend for production |

## How It Works

1. A voter signs in and opens an election in the web app.
2. The vote is sent to the smart contract on the blockchain.
3. The contract records it on the immutable ledger and the network verifies it.
4. Results can be audited at any time, and no single party can alter them.

## License

MIT

## Author

**Rithvik S**
[GitHub](https://github.com/srithvik179-svg) | [LinkedIn](https://www.linkedin.com/in/rtvk/)
