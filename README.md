# NEONEXUS — NFT Marketplace

NEONEXUS is a full-stack NFT marketplace built on Ethereum (ERC-721). Users can explore, submit, buy, sell, and auction digital collectibles — all powered by Solidity smart contracts, a lightweight Express backend, and a React frontend.

> **Visual Guide:** Open [`docs/blockchain-explained.html`](docs/blockchain-explained.html) in your browser for an interactive visual explanation of how blockchain, NFTs, minting, and the marketplace work.

---

## Architecture

```
nft-marketplace/
├── blockchain/            Hardhat project (Solidity smart contracts)
│   ├── contracts/
│   │   ├── NFTMarketplace.sol   Marketplace logic (list, buy, auction, bid)
│   │   └── SampleNFT.sol       ERC-721 token for demo NFTs
│   ├── scripts/
│   │   ├── deploy.js            Deploys both contracts to the network
│   │   └── samples.js           Mints 26 sample NFTs + lists some for sale/auction
│   └── hardhat.config.js
├── server/                Express.js REST API
│   ├── server.js              API + static file server (port 8080)
│   └── db.json                JSON database (created by deploy/samples scripts)
├── frontend/              React + Vite UI
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Welcome.jsx    Landing page with featured NFTs
│   │   │   ├── Explore.jsx    Browse all NFTs with filters + pagination
│   │   │   ├── Submit.jsx     Register existing NFTs to the platform
│   │   │   ├── NFTPage.jsx    NFT detail view (buy, bid, list, transfer history)
│   │   │   └── Portfolio.jsx  View NFTs owned by connected wallet
│   │   ├── utils.js           Blockchain data fetching helpers
│   │   ├── abi.json           Contract ABIs for ethers.js
│   │   └── App.jsx            Router + wallet connection logic
│   └── public/imgs/           Sample NFT images
└── docs/
    └── blockchain-explained.html   Interactive visual guide
```

### How it works

1. **Smart Contracts** are the source of truth — ownership, prices, auctions, and bids live on-chain.
2. **Backend (server/db.json)** indexes which NFTs exist so the frontend doesn't need to scan the entire blockchain.
3. **Frontend** reads the index from the backend, then queries the smart contracts directly for real-time data (owner, price, auction status, metadata).

Transactions (buying, listing, bidding) are signed by the user's wallet and sent directly to the blockchain.

---

## Prerequisites

- **Node.js** v18 or newer
- **npm**
- **MetaMask** browser extension (for interacting with the marketplace)

---

## Quick Start

Run these commands from the project root (`nft-marketplace/`):

```bash
# 1. Install all dependencies (blockchain + server + frontend)
npm run install-all

# 2. Start the local blockchain (keep this terminal open)
npm run node

# 3. In a new terminal — compile the smart contracts
npm run compile

# 4. Deploy contracts to the local blockchain
npm run deploy

# 5. Mint sample NFTs and list some for sale/auction
npm run samples

# 6. Build the frontend and start the server on http://localhost:8080
npm run serve
```

Open **http://localhost:8080** in your browser.

---

## All Commands

| Command | What it does |
|---|---|
| `npm run install-all` | Installs dependencies for blockchain, server, and frontend |
| `npm run node` | Starts the local Hardhat blockchain at `http://127.0.0.1:8545` |
| `npm run compile` | Compiles Solidity contracts to `blockchain/artifacts/` |
| `npm run deploy` | Deploys NFTMarketplace + SampleNFT to local network |
| `npm run samples` | Mints 26 sample NFTs, lists 2 for sale, puts 2 on auction |
| `npm run build` | Builds the React frontend for production |
| `npm run serve` | Builds frontend + starts Express server on **port 8080** |
| `npm run dev` | Starts Vite dev server on port 5173 (hot reload) |

---

## MetaMask Setup (Local Network)

1. Open MetaMask → **Settings → Networks → Add a network manually**
2. Fill in:
   - **Network name:** Hardhat Localhost
   - **RPC URL:** `http://127.0.0.1:8545`
   - **Chain ID:** `31337`
   - **Currency symbol:** ETH
3. Import a test account using one of the private keys printed by `npm run node`
   - Example — Account #0: `0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80`
   - Each test account has 10,000 ETH

---

## Sample NFTs

After running `npm run samples`, the following NFTs are created:

| Token ID | Status | Notes |
|---|---|---|
| #0 | For sale at 1 ETH | Direct purchase available |
| #1 | For sale at 2 ETH | Direct purchase available |
| #2 | On auction (min 0.5 ETH) | 24-hour auction |
| #3 | On auction (min 0.1 ETH) | 48-hour auction |
| #4 | In wallet (not listed) | Viewable, not for sale |
| #5 | In wallet (not listed) | Viewable, not for sale |
| #6–#25 | Minted but **not in database** | Use the Submit page to add them |

**Token #6** is the recommended test case for the Submit page — it exists on-chain but isn't in the marketplace database yet.

---

## Testing the Application

### 1. Browse and Buy

1. Go to **http://localhost:8080**
2. Click **Explore** to see all listed NFTs
3. Click on NFT #0 → click **Buy Now** → confirm in MetaMask
4. Check your **Portfolio** — the purchased NFT appears there

### 2. Submit an NFT

1. Copy the SampleNFT contract address from the terminal output (or from `server/db.json` → `contracts.sampleNFT`)
2. Go to the **Submit** page
3. Paste the contract address, enter Token ID **6**
4. Click **Add to Marketplace** — it now appears on the Explore page

### 3. List for Sale

1. Go to your **Portfolio**, click on an NFT you own
2. Enter a price in ETH, click **List for Sale**
3. Approve the marketplace contract in MetaMask, then confirm the listing

### 4. Auction

1. From an owned NFT's page, set a minimum price and duration
2. Click **Create Auction** → approve + confirm in MetaMask
3. Other accounts can place bids; when the timer expires, anyone can click **Settle Auction**

### 5. Buy with Another Account

1. In MetaMask, switch to a different imported test account
2. Go to the Explore page, find the listed NFT, and buy it

---

## Wallet Connection

The marketplace supports two connection methods:

- **Browser Wallet (MetaMask)** — click "Connect Wallet" → "Browser Wallet"
- **Mobile Wallet (WalletConnect QR)** — click "Connect Wallet" → "Mobile Wallet (QR)"

For WalletConnect to show the QR code, create `frontend/.env`:
```env
VITE_WALLETCONNECT_PROJECT_ID=your_project_id_here
```
Get a free Project ID at [cloud.reown.com](https://cloud.reown.com/).

---

## Testnet Deployment (Sepolia)

1. Create `blockchain/.env`:
   ```env
   RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY
   PRIVATE_KEY=your_metamask_private_key_here
   ```
   Get a free RPC URL from [Alchemy](https://www.alchemy.com/) or [Infura](https://www.infura.io/).

   > **Warning:** Never use a private key that holds real mainnet funds.

2. Deploy:
   ```bash
   npm run deploy --prefix blockchain -- --network sepolia
   npm run samples --prefix blockchain -- --network sepolia
   ```

3. Get free testnet ETH from [sepoliafaucet.com](https://sepoliafaucet.com/) if needed.

---

## Features

### Core
- Welcome page with featured NFTs (for-sale + random)
- Explore page with pagination and filters (All / For Sale / On Auction)
- Submit page to register existing ERC-721 tokens (single or range)
- NFT detail page with image, metadata, owner, and transfer history
- Portfolio page showing all NFTs owned by the connected wallet
- Buy NFTs at fixed price
- List owned NFTs for sale at a chosen price
- Wallet connection (MetaMask + WalletConnect)

### Bonus
- **Filters** on the Explore page (For Sale / On Auction)
- **Auctions** with minimum price, time duration, bidding, and settlement
- **Transfer history** on each NFT's detail page

---

## Smart Contracts

### NFTMarketplace.sol
- `listNFT(contract, tokenId, price)` — List an NFT for direct sale
- `buyNFT(contract, tokenId)` — Buy a listed NFT (send ETH with the call)
- `createAuction(contract, tokenId, minPrice, duration)` — Start a timed auction
- `bid(contract, tokenId)` — Place a bid on an active auction
- `endAuction(contract, tokenId)` — Settle an auction after the timer expires
- `withdraw()` — Claim pending returns (outbid refunds, auction proceeds)

### SampleNFT.sol
- `mint(to, tokenURI)` — Mint a new NFT with metadata URI

Both contracts use OpenZeppelin libraries (ERC721, ReentrancyGuard).

---

## Troubleshooting

| Error | Fix |
|---|---|
| `ECONNREFUSED 127.0.0.1:8545` | The Hardhat node isn't running — run `npm run node` first |
| `HH700 — Artifact not found` | Run `npm run compile` before deploying |
| MetaMask nonce error | Reset MetaMask account: Settings → Advanced → Clear activity tab data |
| NFT images not loading | Make sure the Hardhat node is running (images are served via tokenURI) |
| WalletConnect QR not showing | Add `VITE_WALLETCONNECT_PROJECT_ID` to `frontend/.env` |

---

## Built With

- **Blockchain:** Solidity 0.8.28 · Hardhat · OpenZeppelin
- **Backend:** Express.js · JSON file database
- **Frontend:** React · Vite · Ethers.js v6 · WalletConnect
- **Theme:** Custom dark neon/glassmorphism CSS
