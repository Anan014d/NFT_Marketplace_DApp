# NFT Marketplace DApp

> A comprehensive, production-ready decentralized NFT marketplace built with Solidity, Hardhat, and Next.js

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Solidity](https://img.shields.io/badge/Solidity-0.8.7-green)
![Node](https://img.shields.io/badge/Node.js-16%2B-green)
![Next.js](https://img.shields.io/badge/Next.js-12.2.3-black)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Smart Contracts](#smart-contracts)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [API Reference](#api-reference)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

This project implements a fully functional **Decentralized NFT Marketplace (DApp)** where users can:

- Discover and browse all available NFTs without authentication
- Purchase NFTs directly from sellers
- List their own NFTs for sale
- Manage their portfolio of owned and listed NFTs
- Track transaction history

The application leverages blockchain technology for secure, transparent, and trustless transactions between buyers and sellers.

### Key Metrics

- **Listing Fee**: 0.025 ETH per NFT listing
- **Network**: Ethereum (Rinkeby Testnet)
- **Smart Contract Architecture**: ERC-721 based with marketplace logic

---

## 🏗️ Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph Blockchain["Blockchain Layer"]
        NFT["NFT Contract<br/>(ERC-721)"]
        Marketplace["Marketplace Contract<br/>(Business Logic)"]
    end

    subgraph Backend["IPFS Storage"]
        IPFS["IPFS<br/>(Metadata & Images)"]
    end

    subgraph Frontend["Frontend Layer"]
        NextApp["Next.js Application"]
        Web3Modal["Web3Modal<br/>(Wallet Connection)"]
        Ethers["Ethers.js<br/>(Blockchain Interaction)"]
    end

    User["User Browser"]

    User -->|Web3 Wallet| Web3Modal
    Web3Modal -->|Connect| Ethers
    Ethers -->|Transaction Signing| NFT
    Ethers -->|Contract Calls| Marketplace
    Marketplace -->|Reads/Writes| NFT
    NextApp -->|Uploads Metadata| IPFS
    NextApp -->|Reads Metadata| IPFS
    User -->|Interact| NextApp
```

### User Flow Diagram

```mermaid
sequenceDiagram
    participant User as User/Seller
    participant Frontend as Next.js Frontend
    participant IPFS as IPFS Storage
    participant Wallet as Web3 Wallet
    participant Marketplace as Marketplace Contract
    participant NFT as NFT Contract

    User->>Frontend: Upload NFT Image & Metadata
    Frontend->>IPFS: Store Metadata & Image
    IPFS-->>Frontend: Return IPFS Hash

    User->>Frontend: Click "List NFT"
    Frontend->>Wallet: Request Signature
    Wallet-->>Frontend: Signed Transaction
    Frontend->>Marketplace: Call listItem()
    Marketplace->>Marketplace: Check Listing Fee
    Marketplace->>NFT: Transfer NFT from User
    NFT-->>Marketplace: NFT Received
    Marketplace-->>Frontend: ItemListed Event
    Frontend-->>User: Listing Confirmed
```

---

## ✨ Features

### For Buyers

- 🔍 **Browse All NFTs**: View all available listings without authentication
- 💳 **Purchase NFTs**: Secure, decentralized transactions using smart contracts
- 👝 **Wallet Integration**: Connect with MetaMask or other Web3 wallets
- 📊 **View Details**: Comprehensive NFT information including metadata and pricing history

### For Sellers

- 📤 **List NFTs**: Simple interface to mint and list NFTs for sale
  - Upload image to IPFS
  - Add name, description, and price
  - Pay listing fee (0.025 ETH)
- 👀 **Track Listings**: Monitor active and sold listings
- 💰 **Earnings Dashboard**: View revenue from sold NFTs
- 🔄 **Manage Inventory**: Resell owned NFTs

### General Features

- 🎨 **Responsive UI**: Beautiful, Tailwind CSS-based design
- ⚡ **Fast Loading**: Next.js optimization and static generation
- 🔒 **Security**: Reentrancy guards and proper access controls
- 🌐 **Web3 Integration**: Full wallet connectivity and transaction management
- 📝 **Error Handling**: Comprehensive error messages and validation

---

## 🛠️ Tech Stack

### Frontend

| Technology           | Purpose                                 | Version |
| -------------------- | --------------------------------------- | ------- |
| **Next.js**          | React framework for production          | 12.2.3  |
| **React**            | UI library                              | 18.2.0  |
| **Ethers.js**        | Web3 library for blockchain interaction | 5.6.9   |
| **Web3Modal**        | Wallet connection abstraction           | 1.9.8   |
| **Tailwind CSS**     | Utility-first CSS framework             | 3.1.6   |
| **IPFS HTTP Client** | Decentralized storage                   | 50.1.2  |
| **Axios**            | HTTP client                             | 0.27.2  |

### Blockchain

| Technology               | Purpose                         | Version |
| ------------------------ | ------------------------------- | ------- |
| **Solidity**             | Smart contract language         | 0.8.7   |
| **Hardhat**              | Development environment         | 2.10.1  |
| **OpenZeppelin**         | Secure smart contract libraries | 4.7.1   |
| **Ethers.js**            | Ethereum interaction            | 5.6.9   |
| **Hardhat Deploy**       | Deployment framework            | 0.11.11 |
| **Hardhat Gas Reporter** | Gas optimization analysis       | 1.0.8   |

---

## 📁 Project Structure

```
NFT_Marketplace_DApp/
│
├── blockchain/                    # Smart contracts & deployment
│   ├── contracts/
│   │   ├── NFT.sol               # ERC-721 NFT contract
│   │   └── NFTMarketplace.sol    # Marketplace logic
│   ├── deploy/
│   │   ├── 01-deploy-nft-marketplace.js
│   │   └── 02-deploy-nft.js
│   ├── scripts/
│   │   └── deploy.js             # Deployment script
│   ├── utils/
│   │   └── verify.js             # Contract verification utilities
│   ├── hardhat.config.js         # Hardhat configuration
│   └── package.json
│
├── frontend/                      # Next.js application
│   ├── components/
│   │   ├── dashboard/            # NFT listing displays
│   │   ├── layouts/              # Page layouts
│   │   ├── navbar/               # Navigation
│   │   ├── nft-info/             # NFT details
│   │   ├── my-items/             # User's inventory
│   │   └── seller-items/         # Seller listings
│   ├── pages/
│   │   ├── index.js              # Home/Dashboard
│   │   ├── sell.jsx              # List NFT page
│   │   ├── my-items/             # Owned NFTs
│   │   ├── my-listed-items/      # Listed NFTs
│   │   └── [itemid]/             # NFT detail pages
│   ├── config/
│   │   └── networkAddress.js     # Contract addresses
│   ├── abi/                       # Contract ABIs
│   ├── styles/                    # Global styles
│   ├── tailwind.config.js         # Tailwind configuration
│   └── package.json
│
└── README.md                      # This file
```

---

## 🔗 Smart Contracts

### NFT Contract (ERC-721)

**Address (Rinkeby)**: `0x1Ea39cEd6b34471f5081749751aBE0e1C3867E27`

**Purpose**: Mints and manages individual NFTs

**Key Functions**:

```solidity
mintToken(string memory _tokenURI) → uint256
```

- Mints a new NFT with metadata URI
- Sets marketplace approval
- Returns token ID

**State Variables**:

- `s_tokenIds`: Counter for unique token IDs
- `s_marketplaceAddress`: Approved marketplace address

### Marketplace Contract

**Address (Rinkeby)**: `0xa0da870859847DAeae4A291fd0606b3525eE154F`

**Purpose**: Manages buying, selling, and tracking of NFTs

**Key Functions**:

#### View Functions

```solidity
getListingPrice() → uint256
// Returns: 0.025 ETH

getAllListedItems() → Item[]
// Returns all unsold NFTs

getMyNFTs() → Item[]
// Returns all NFTs owned by caller

getMyListedItems() → Item[]
// Returns all NFTs listed by caller
```

#### State-Changing Functions

```solidity
listItem(address nftContract, uint256 tokenId, uint256 price)
// Lists an NFT for sale (requires listing fee)

buyItem(address nftContract, uint256 itemId)
// Purchases an NFT (requires price payment)

resellItem(address nftContract, uint256 itemId, uint256 price)
// Re-lists a previously sold NFT
```

**Contract Structure Diagram**:

```mermaid
classDiagram
    class NFTMarketplace {
        -uint256 listingPrice
        -address owner
        -mapping Items
        -Counter s_nftIds
        -Counter s_nftSold
        +listItem()
        +buyItem()
        +resellItem()
        +getAllListedItems()
        +getMyNFTs()
        +getMyListedItems()
        +getListingPrice()
    }

    class Item {
        +uint itemId
        +address nftContract
        +uint256 tokenId
        +address seller
        +address owner
        +uint256 price
        +bool sold
    }

    class NFT {
        -Counter s_tokenIds
        -address s_marketplaceAddress
        +mintToken()
    }

    NFTMarketplace "1" --> "*" Item: manages
    NFTMarketplace "1" --> "1" NFT: interacts with
```

**Security Features**:

- ✅ Reentrancy guards on all payable functions
- ✅ Owner validation for access control
- ✅ Safe integer operations
- ✅ Event logging for all state changes

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v16 or higher
- **Yarn** or **npm** package manager
- **MetaMask** or compatible Web3 wallet
- **Infura/Alchemy** account for RPC endpoints

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/NFT_Marketplace_DApp.git
cd NFT_Marketplace_DApp
```

#### 2. Setup Blockchain Environment

```bash
cd blockchain

# Install dependencies
yarn install

# Create .env file
echo "RINKEBY_RPC_URL=https://rinkeby.infura.io/v3/YOUR_INFURA_KEY" > .env
echo "PRIVATE_KEY=YOUR_WALLET_PRIVATE_KEY" >> .env
echo "ETHERSCAN_API_KEY=YOUR_ETHERSCAN_KEY" >> .env
echo "COINMARKETCAP_API_KEY=YOUR_API_KEY" >> .env

# Compile contracts
yarn hardhat compile

# Deploy to local network
yarn hardhat run scripts/deploy.js

# Or deploy to Rinkeby testnet
yarn hardhat run scripts/deploy.js --network rinkeby
```

#### 3. Setup Frontend Environment

```bash
cd ../frontend

# Install dependencies
yarn install

# Update contract addresses in config/networkAddress.js with deployment addresses
# Update the following:
# - nftMarketplaceAddress
# - nftAddress

# Start development server
yarn dev

# Build for production
yarn build && yarn start
```

The frontend will be available at `http://localhost:3000`

### Environment Variables

**Blockchain (.env)**:

```
RINKEBY_RPC_URL=<Your Infura/Alchemy RPC endpoint>
PRIVATE_KEY=<Your wallet private key>
ETHERSCAN_API_KEY=<Your Etherscan API key>
COINMARKETCAP_API_KEY=<Optional: For gas reporting>
```

**Frontend (.env.local)**:

```
NEXT_PUBLIC_NFT_MARKETPLACE_ADDRESS=<Deployed marketplace address>
NEXT_PUBLIC_NFT_ADDRESS=<Deployed NFT contract address>
```

---

## 📦 Deployment

### Network Configuration

**Rinkeby Testnet** (Deprecated - Use Sepolia instead)

- Chain ID: 4
- Block Confirmations: 6
- Faucet: https://www.rinkeby.io/

**Alternative: Sepolia Testnet** (Recommended)

- Chain ID: 11155111
- Block Confirmations: 6
- Faucet: https://sepolia-faucet.pk910.de/

### Deployment Steps

```bash
cd blockchain

# 1. Compile contracts
yarn hardhat compile

# 2. Run tests (optional)
yarn hardhat test

# 3. Deploy to testnet
yarn hardhat run scripts/deploy.js --network rinkeby

# 4. Verify on Etherscan (optional)
yarn hardhat verify --network rinkeby <CONTRACT_ADDRESS> <CONSTRUCTOR_ARGS>
```

### Deployment Checklist

- [ ] Environment variables configured
- [ ] Account has sufficient test ETH
- [ ] Private key stored securely
- [ ] Contracts compiled without errors
- [ ] Tests passing
- [ ] Gas estimates reviewed
- [ ] Contract verified on block explorer
- [ ] Frontend addresses updated
- [ ] IPFS configuration ready

---

## 📡 API Reference

### Frontend Components

#### AllNFTs Component

Displays all available NFTs in a grid layout with purchase functionality.

#### MyItems Component

Shows NFTs owned by the current user with resale options.

#### SellerItems Component

Displays NFTs listed by a specific seller.

### Smart Contract Events

```solidity
event ItemList(
    uint indexed itemId,
    address indexed nftAddress,
    uint256 indexed tokenId,
    address seller,
    address owner,
    uint256 price,
    bool sold
);

event ItemBought(
    address indexed nftAddress,
    uint256 indexed tokenId,
    address seller,
    address owner,
    uint256 price,
    bool sold
);
```

---

## 🔐 Security Considerations

### Implemented Security Measures

1. **Reentrancy Protection**: ReentrancyGuard used on all external functions
2. **Access Control**: Only owner can modify listing price
3. **Safe Math**: Uses OpenZeppelin's safe integer operations
4. **Event Logging**: All critical state changes emit events
5. **Escrow System**: Marketplace holds NFTs during sale process

### Best Practices

- ⚠️ Never expose private keys in code or version control
- ⚠️ Test thoroughly on testnet before mainnet deployment
- ⚠️ Use hardware wallets for significant transactions
- ⚠️ Verify contract addresses before transactions
- ⚠️ Keep dependencies updated

---

## 📊 Transaction Flow

```mermaid
graph LR
    A["User Lists NFT"] --> B["Pay 0.025 ETH Fee"]
    B --> C["Approve NFT Transfer"]
    C --> D["Marketplace Receives NFT"]
    D --> E["Listing Created"]

    F["Buyer Views Listing"] --> G["Clicks Buy"]
    G --> H["Sends Payment"]
    H --> I["Marketplace Receives Payment"]
    I --> J["NFT Transferred to Buyer"]
    J --> K["Payment Sent to Seller"]

    style A fill:#e1f5ff
    style G fill:#fff3e0
    style K fill:#e8f5e9
```

---

## 🧪 Testing

### Run Smart Contract Tests

```bash
cd blockchain
yarn hardhat test
```

### Run with Coverage

```bash
yarn hardhat coverage
```

### Generate Gas Report

```bash
yarn hardhat run scripts/deploy.js
```

---

## 🌐 Deployment Options

### Option 1: IPFS + Fleek (Recommended)

- Decentralized hosting
- No single point of failure
- [Fleek Deployment Guide](https://docs.fleek.co/hosting/hosting-a-nextjs-site/)

### Option 2: Vercel

- Integrated with Next.js
- Simple deployment pipeline
- [Vercel Deployment Guide](https://vercel.com/docs/concepts/deployments/overview)

### Option 3: Traditional VPS

- Full control
- Custom domain
- Requires DevOps knowledge




## 👥 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow existing code style
- Write meaningful commit messages
- Test thoroughly before submitting PR
- Update documentation as needed

---

## 🐛 Troubleshooting

### Common Issues

**Issue**: "Network not found" error

- **Solution**: Verify RPC URL in hardhat.config.js and .env file

**Issue**: "Contract not deployed" error

- **Solution**: Update contract addresses in `frontend/config/networkAddress.js`

**Issue**: "Insufficient gas"

- **Solution**: Check account balance and increase gas limit if needed

**Issue**: "MetaMask connection fails"

- **Solution**: Ensure wallet is on correct network and has unlocked

---

## 📚 Resources

- [Solidity Documentation](https://docs.soliditylang.org/)
- [Hardhat Documentation](https://hardhat.org/docs)
- [Next.js Documentation](https://nextjs.org/docs)
- [Ethers.js Documentation](https://docs.ethers.io/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)
- [Web3Modal Documentation](https://github.com/WalletConnect/web3modal)

---

## 📧 Support

For questions or issues:

- Open an issue on GitHub
- Check existing documentation
- Review smart contract code comments

---

## 🙏 Acknowledgments

- OpenZeppelin for secure smart contract libraries
- Hardhat team for excellent development tools
- Next.js team for amazing React framework
- Web3Modal for wallet integration simplicity

---

**Last Updated**: December 2024  
**Version**: 1.0.0  

## Technologies/Frameworks Used :-

### Frontend

1. **Next.js**
2. **Tailwind CSS** (For styling)
3. **ethers.js** For integration of blockchain

## Blockchain

1. **Solidity** (To develop Smart Contract)
2. **Javascript** (For deploying scripts)
3. **Chai** (For testing Smart Contract)
4. **Openzeppelin** For minting NFT
5. **Hardhat**
