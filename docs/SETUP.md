# Cascata Development Setup Guide

## 🎯 What We're Building

Cascata is a decentralized AI workflow orchestration platform that demonstrates production-grade architecture combining:

- **AI Orchestration** (ChatGTM) - Automated workflows using AI agents
- **Web3 Payments** (DeSub) - Blockchain-based subscription infrastructure  
- **Event Processing** (RightHook) - High-performance webhook delivery in Rust

Our MVP focus: **Smart Treasury Alert System** - An intelligent monitoring system that watches blockchain treasuries, analyzes transactions with AI, and delivers alerts via webhooks.

## 📋 Prerequisites Check

Let's verify your system is ready:

```bash
# Check macOS version (should be 10.15+)
sw_vers

# Verify Docker Desktop is installed and running
docker --version
docker compose version

# Check available disk space (need ~30GB free)
df -h

# Install/Update Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew update && brew upgrade
```

## 🏗️ Part 1: Core Development Tools

### 1.1 Node.js and Package Managers

```bash
# Install Node.js v24 (becomes LTS October 2025)
brew install node  # This installs the latest stable version

# Or specifically install Node 24 if available
# brew install node@24

# Verify Node 24 is installed
node --version  # Should show v24.x.x

# Update npm to latest
npm install -g npm@latest

# Install pnpm (efficient for monorepos)
npm install -g pnpm@latest

# Install yarn as backup
npm install -g yarn

# Verify installations
node --version  # Should show v24.x.x
pnpm --version  # Should show 9.x.x or higher
npm --version   # Should show 10.x.x or higher
```

### 1.2 Rust (for Event Processing & Webhook Delivery)

**Note: These instructions are for zsh (default on modern macOS)**

```bash
# Install Rust via rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Choose option 1 (default installation)
# If you get a permission error about .bash_profile, that's OK - we'll configure zsh manually

# Add Rust to your zsh configuration
echo 'source "$HOME/.cargo/env"' >> ~/.zshrc

# Load the changes immediately
source ~/.zshrc

# Set the default Rust toolchain
rustup default stable

# Verify installation
rustc --version  # Should show 1.80+ 
cargo --version  # Should show matching version

# Install useful Rust tools (after Rust is working)
cargo install cargo-watch cargo-nextest
cargo install sqlx-cli --no-default-features --features postgres,rustls
```

**Troubleshooting for zsh:**

```bash
# If rustc/cargo commands aren't found, manually add to PATH:
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# If rustup says no toolchain is configured:
rustup default stable
```

### 1.3 Development Utilities

```bash
# Git and GitHub CLI
brew install git gh

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# PostgreSQL client tools (for psql command)
brew install postgresql@17
# Add to PATH for zsh
echo 'export PATH="/opt/homebrew/opt/postgresql@17/bin:$PATH"' >> ~/.zshrc

# Redis CLI
brew install redis

# HTTP testing tools
brew install httpie
# Note: curl installation optional if you have a recent version (8.0+)
# Check with: curl --version
# brew install curl  # Only if needed

# JSON processing
brew install jq

# Python (needed for some blockchain tools)
brew install python@3.12  # Latest stable Python for 2025
```

### 1.4 Kubernetes Tools (Optional but Valuable for Career)

```bash
# Install Minikube for local Kubernetes
brew install minikube

# Install kubectl
brew install kubectl

# Install Helm package manager
brew install helm

# Install Skaffold for development workflow
brew install skaffold

# Start Minikube (do this after Docker Desktop is running)
minikube start --cpus=4 --memory=8192

# Verify Kubernetes is running
kubectl get nodes

# Optional: Enable useful addons
minikube addons enable ingress
minikube addons enable metrics-server
```

> **Why Kubernetes?** While not required for Cascata, K8s is in high demand. We've created a Kubernetes architecture that makes sense for our microservices (ChatGTM, DeSub, RightHook). See `docs/KUBERNETES_ARCHITECTURE.md` for full implementation guide.

### 1.5 VS Code Extensions

```bash
# Essential extensions for our stack
code --install-extension rust-lang.rust-analyzer          # Rust support
code --install-extension JuanBlanco.solidity              # Solidity support
code --install-extension NomicFoundation.hardhat-solidity # Enhanced Solidity
code --install-extension esbenp.prettier-vscode           # Code formatting
code --install-extension dbaeumer.vscode-eslint           # JavaScript linting
code --install-extension bradlc.vscode-tailwindcss        # Tailwind CSS
code --install-extension graphql.vscode-graphql           # GraphQL support
code --install-extension ms-azuretools.vscode-docker      # Docker support
code --install-extension apollographql.vscode-apollo      # Apollo GraphQL
```

## 🌐 Part 2: Web3 Development Setup

### 2.1 Understanding Web3 (Your Quick Primer)

**Web3 Concepts You Need:**

- **Wallet**: Your identity on the blockchain (like a username + password combined)
- **Private Key**: Your actual password (NEVER share this)
- **Public Address**: Your username (safe to share, starts with 0x...)
- **Gas**: Transaction fees paid in cryptocurrency
- **Smart Contract**: Code that runs on the blockchain
- **Testnet**: Fake blockchain for development (no real money)

### 2.2 Install MetaMask Wallet

⚠️ **IMPORTANT**: We'll create a DEVELOPMENT-ONLY wallet. Never use this for real money!

1. **Install MetaMask**
   - Open Chrome, Firefox, or Brave
   - Go to <https://metamask.io/download/>
   - Install the browser extension

2. **Create Development Wallet**
   - Click MetaMask icon → "Create a new wallet"
   - Create a password (for the browser extension only)
   - **CRITICAL**: Write down your 12-word seed phrase on paper
   - Label it: "CASCATA DEV - NO REAL FUNDS"
   - Store it safely (you'll need it if you reinstall)

3. **Get Your Wallet Address**
   - Click account name to copy address (looks like: 0x742d35Cc6634C...)
   - Save this - you'll need it for configuration

4. **Add Test Networks (Updated September 2025)**

   ⚠️ **Important**: Mumbai testnet was deprecated in April 2024. Use Polygon Amoy or Ethereum Sepolia instead.

   - Click network dropdown → "Add network" → "Add network manually"
   - Add these test networks:

   **Option A: Polygon Amoy Testnet** (Mumbai's replacement - Recommended)
   - Network Name: `Polygon Amoy Testnet`
   - RPC URL: `https://rpc-amoy.polygon.technology/`
   - Chain ID: `80002`
   - Currency Symbol: `POL`
   - Block Explorer: `https://amoy.polygonscan.com/`

   **Option B: Ethereum Sepolia** (Most stable)
   - Network Name: `Sepolia`
   - RPC URL: `https://ethereum-sepolia-rpc.publicnode.com`
   - Chain ID: `11155111`
   - Currency Symbol: `ETH`
   - Block Explorer: `https://sepolia.etherscan.io/`

   **Local Development Network** (we'll use this later)
   - Network Name: `Localhost 8545`
   - RPC URL: `http://localhost:8545`
   - Chain ID: `31337`
   - Currency Symbol: `ETH`

   💡 **Pro tip**: For better reliability, use Alchemy's RPC URLs (free tier):
   - Sign up at <https://alchemy.com>
   - Create apps for Amoy/Sepolia
   - Use: `https://polygon-amoy.g.alchemy.com/v2/YOUR-API-KEY`

5. **Get Test Tokens (Free)**

   You need test tokens to interact with the blockchain. These are FREE and have NO real value.

   **For Polygon Amoy:**
   - Go to <https://faucet.polygon.technology/>
   - Select "Polygon Amoy"
   - Paste your wallet address
   - Complete captcha and submit
   - Receive 0.5 POL (takes ~1 minute)

   **For Ethereum Sepolia:**
   - Go to <https://cloud.google.com/application/web3/faucet/ethereum/sepolia>
   - Or use <https://sepolia-faucet.pk910.de/>
   - Paste your wallet address
   - Receive test ETH

   **Alternative faucets:**
   - <https://www.alchemy.com/faucets> (requires free account)
   - <https://faucets.chain.link/> (supports multiple networks)

### 2.3 Blockchain Development Tools

```bash
# Install Foundry (professional Solidity development toolkit)
curl -L https://foundry.paradigm.xyz | bash

# Add to PATH
echo 'export PATH="$HOME/.foundry/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Update Foundry
foundryup

# Verify installation
forge --version  # Forge for compiling/testing
cast --version   # Cast for blockchain interactions
anvil --version  # Anvil for local blockchain
```

## 🔑 Part 3: API Keys & Service Accounts

We'll set up accounts for all services. Even if you have some, it's good to have dedicated ones for this project.

### 3.1 AI Provider Keys

#### OpenAI (Primary AI)

1. Go to <https://platform.openai.com/signup>
2. Create account or sign in
3. Navigate to API keys: <https://platform.openai.com/api-keys>
4. Click "Create new secret key"
5. Name: "Cascata Development"
6. Copy and save the key (starts with `sk-...`)

#### Anthropic (Backup AI)

1. Go to <https://console.anthropic.com>
2. Sign up or sign in
3. Go to API keys section
4. Create new key for "Cascata"
5. Copy and save the key

#### Groq (Fast inference for simple tasks)

1. Go to <https://console.groq.com>
2. Sign up (free tier available)
3. Create API key
4. Copy and save

### 3.2 Blockchain Infrastructure

#### Alchemy (Blockchain Node Provider)

1. Go to <https://alchemy.com>
2. Sign up (free tier is generous)
3. Create new app:
   - Name: "Cascata Development"
   - Chain: "Polygon"
   - Network: "Polygon Amoy"
4. Get your API key from the dashboard
5. Also create one for "Polygon Mainnet" (for future)

#### Block Explorer API

⏭️ **Skip for MVP** - Alchemy provides all the blockchain data you need for the MVP.

**When you need it, here's how to set up (use Etherscan):**
1. Go to <https://etherscan.io/register>
2. Create account
3. Go to <https://etherscan.io/myapikey>
4. Create new API key: "Cascata"
5. This works for all networks via their Multichain API
6. Copy and save the API key

**When to use Block Explorer API:**
- Contract verification after deployment
- Advanced transaction analytics
- Gas price statistics
- Note: Polygonscan V1 API deprecates August 2025, use Etherscan instead

#### The Graph (Advanced Indexing)

⏭️ **Skip for MVP** - Not needed for treasury monitoring MVP.

**When you need it, here's how to set up:**
1. Go to <https://thegraph.com/studio/>
2. Connect with MetaMask (use your dev wallet)
3. Sign the message to authenticate
4. Create a new subgraph when ready to deploy

**When to use The Graph:**
- Complex historical queries across thousands of events
- Building analytics dashboards
- Multi-contract data aggregation
- Only add when Alchemy's API isn't sufficient

### 3.3 Storage & Infrastructure

#### Pinata (IPFS Storage)

⏭️ **Skip for MVP** - No decentralized storage needed for treasury alerts.

**When you need it, here's how to set up:**
1. Go to <https://pinata.cloud>
2. Sign up (free: 1GB storage)
3. Go to API Keys → New Key
4. Name: "Cascata"
5. Save both API Key and Secret Key

**When to use Pinata:**
- Storing alert history permanently
- NFT metadata storage
- Large files that need decentralized hosting

#### WalletConnect Cloud

⏭️ **Skip for MVP** - MetaMask is sufficient for development.

**When you need it, here's how to set up:**
1. Go to <https://cloud.walletconnect.com>
2. Sign up
3. Create project:
   - Name: "Cascata"
   - Homepage: "<http://localhost:3000>"
4. Copy Project ID

**When to use WalletConnect:**
- Supporting mobile wallets
- QR code wallet connections
- Production app with multiple wallet options

## 🚀 Part 4: Project Initialization

### 4.1 Monorepo Structure

✅ **Already Created!** The monorepo structure has been set up with:

```
cascata/
├── apps/               # Frontend and backend applications
│   ├── web/           # Next.js frontend
│   └── api/           # Node.js API server
├── services/          # Microservices
│   ├── chatgtm/       # AI workflow orchestration
│   ├── desub/         # Web3 subscription management
│   └── righthook/     # Rust webhook delivery
├── packages/          # Shared packages
│   ├── shared/        # TypeScript types & utilities
│   └── ui/            # Shared UI components
├── contracts/         # Smart contracts
│   └── treasury-monitor/
├── scripts/           # Build and deploy scripts
├── k8s/              # Kubernetes manifests (optional)
├── docker-compose.yml # Local development services
├── package.json       # Root package configuration
├── pnpm-workspace.yaml # pnpm workspace config
├── turbo.json        # Turborepo configuration
└── .env.example      # Example environment variables
```

### 4.2 Install Dependencies

```bash
# Navigate to your project directory
cd ~/Projects/Web/Cascata

# Install all dependencies
pnpm install
```

### 4.3 Environment Configuration

```bash
# Copy the example environment file
cp .env.example .env.local

# Edit .env.local with your actual values:
# - Add your Alchemy API key
# - Add your OpenAI API key
# - Add your wallet address (from MetaMask)
# - Keep private key empty for now (never commit!)
nano .env.local  # or use your preferred editor
```

## 🐳 Part 5: Docker Development Environment

### 5.1 Start Docker Services

✅ **Docker Compose Already Created!** Now let's start the services:

```bash
# Make sure Docker Desktop is running first!

# Start all services (PostgreSQL, Redis, Anvil blockchain)
pnpm docker:up

# Check that services are running
docker compose ps

# View logs if needed
pnpm docker:logs

# To stop services later
pnpm docker:down
```

### 5.2 Verify Docker Services

```bash
# Start core services (without Graph Node for now)
docker compose up -d postgres redis anvil chromadb

# Verify services are running
docker compose ps

# Check logs if needed
docker compose logs -f

# To start with full stack including The Graph (optional)
# docker compose --profile full up -d
```

## 🔐 Part 6: Environment Configuration

### 6.1 Create Environment Files

```bash
# Create root .env.example as documentation
cat > .env.example << 'EOF'
# Node Environment
NODE_ENV=development

# Database
DATABASE_URL=postgresql://cascata:cascata-dev-password@localhost:5432/cascata
REDIS_URL=redis://localhost:6379

# AI Providers (get from respective dashboards)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GROQ_API_KEY=gsk_...

# Blockchain
PRIVATE_KEY=your_metamask_private_key_here
ALCHEMY_API_KEY=your_alchemy_key_here
POLYGONSCAN_API_KEY=your_polygonscan_key_here

# Frontend Public Keys (safe to expose)
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=your_walletconnect_id_here
NEXT_PUBLIC_ALCHEMY_API_KEY=your_alchemy_key_here
NEXT_PUBLIC_CHAIN_ID=80001  # Mumbai testnet

# IPFS/Storage
PINATA_API_KEY=your_pinata_key_here
PINATA_SECRET_KEY=your_pinata_secret_here

# The Graph (optional for MVP)
GRAPH_ACCESS_TOKEN=your_graph_token_here

# Security
JWT_SECRET=generate_random_32_char_string_here
WEBHOOK_SECRET=generate_another_random_string_here

# Rate Limiting
AI_RATE_LIMIT_PER_MINUTE=60
WEBHOOK_RATE_LIMIT_PER_MINUTE=100

# Monitoring (optional)
SENTRY_DSN=
DATADOG_API_KEY=
EOF

# Copy to actual .env
cp .env.example .env

# Generate secure secrets
echo "JWT_SECRET=$(openssl rand -hex 32)" >> .env
echo "WEBHOOK_SECRET=$(openssl rand -hex 32)" >> .env
```

### 6.2 Get Test Funds

```bash
# After setting up your wallet and adding Mumbai network:

# 1. Get test MATIC for gas fees
open "https://faucet.polygon.technology/"
# Connect wallet, select Mumbai, request 0.5 MATIC

# 2. Alternative faucet if the first is down
open "https://mumbaifaucet.com/"
# Enter your wallet address, complete captcha

# Note: Test funds have no real value and are only for development
```

## 🏃 Part 7: Quick Verification

### 7.1 Create Verification Script

```bash
cat > verify-setup.sh << 'EOF'
#!/bin/zsh

echo "🔍 Verifying Cascata Development Environment..."
echo ""

# Colors for output
GREEN='\033[0;32m'
RED='\033[0;31m'
NC='\033[0m' # No Color

check_command() {
    if command -v $1 &> /dev/null; then
        echo -e "${GREEN}✓${NC} $2: $($1 --version 2>&1 | head -n1)"
    else
        echo -e "${RED}✗${NC} $2 not found"
    fi
}

echo "📦 Core Tools:"
check_command "node" "Node.js"
check_command "pnpm" "pnpm"
check_command "git" "Git"
check_command "docker" "Docker"

echo ""
echo "🦀 Rust Tools:"
check_command "rustc" "Rust"
check_command "cargo" "Cargo"

echo ""
echo "🔗 Blockchain Tools:"
check_command "forge" "Forge"
check_command "cast" "Cast"
check_command "anvil" "Anvil"

echo ""
echo "🐳 Docker Services:"
docker compose ps --services --filter status=running 2>/dev/null | while read service; do
    echo -e "${GREEN}✓${NC} $service running"
done

echo ""
echo "🌍 Test Blockchain Connection:"
if cast block-number --rpc-url http://localhost:8545 &> /dev/null; then
    BLOCK=$(cast block-number --rpc-url http://localhost:8545)
    echo -e "${GREEN}✓${NC} Local blockchain running (block: $BLOCK)"
else
    echo -e "${RED}✗${NC} Local blockchain not accessible"
fi

echo ""
echo "📁 Project Structure:"
if [ -f "pnpm-workspace.yaml" ]; then
    echo -e "${GREEN}✓${NC} Monorepo configured"
else
    echo -e "${RED}✗${NC} Monorepo not configured"
fi

echo ""
echo "🔐 Environment:"
if [ -f ".env" ]; then
    echo -e "${GREEN}✓${NC} .env file exists"
    # Count how many API keys are configured
    CONFIGURED=$(grep -c "=." .env)
    echo "   $CONFIGURED environment variables configured"
else
    echo -e "${RED}✗${NC} .env file missing"
fi

echo ""
echo "🎉 Setup verification complete!"
EOF

chmod +x verify-setup.sh
./verify-setup.sh
```

## 🎯 Part 8: MVP - Smart Treasury Alert System

Now let's create the basic structure for our MVP. This will demonstrate all three components working together:

### 8.1 Initialize Frontend (Next.js + Web3)

```bash
cd apps/web

# Initialize Next.js with TypeScript and Tailwind
pnpm create next-app@latest . --typescript --tailwind --app --src-dir --import-alias "@/*"

# Install Web3 dependencies
pnpm add wagmi viem @rainbow-me/rainbowkit @tanstack/react-query

# Install UI components
pnpm add lucide-react class-variance-authority clsx tailwind-merge
pnpm add @radix-ui/react-dialog @radix-ui/react-label @radix-ui/react-slot

# Install GraphQL for The Graph integration
pnpm add @apollo/client graphql

cd ../..
```

### 8.2 Initialize Orchestrator (Node.js)

```bash
cd apps/orchestrator

# Initialize Node.js project
pnpm init
pnpm add express @types/express
pnpm add bull bullmq ioredis
pnpm add prisma @prisma/client
pnpm add openai anthropic
pnpm add -D typescript @types/node nodemon ts-node

# Create basic TypeScript config
cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "moduleResolution": "node",
    "allowJs": true,
    "noEmit": false,
    "incremental": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
EOF

# Create package.json scripts
pnpm pkg set scripts.dev="nodemon src/index.ts"
pnpm pkg set scripts.build="tsc"
pnpm pkg set scripts.start="node dist/index.js"

cd ../..
```

### 8.3 Initialize Event Processor (Rust)

```bash
cd services/event-processor

# Initialize Rust project
cargo init --name cascata-event-processor

# Update Cargo.toml
cat > Cargo.toml << 'EOF'
[package]
name = "cascata-event-processor"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "1", features = ["full"] }
axum = "0.7"
sqlx = { version = "0.8", features = ["runtime-tokio-rustls", "postgres", "json", "chrono", "uuid"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
anyhow = "1.0"
dotenvy = "0.15"
ethers = "2.0"
reqwest = { version = "0.12", features = ["json"] }
uuid = { version = "1.10", features = ["v4", "serde"] }
chrono = { version = "0.4", features = ["serde"] }

[dev-dependencies]
pretty_assertions = "1.4"
EOF

cd ../..
```

### 8.4 Initialize Smart Contracts

```bash
cd packages/contracts

# Initialize Foundry project
forge init --force

# Install OpenZeppelin
forge install OpenZeppelin/openzeppelin-contracts

# Create remappings
echo '@openzeppelin/=lib/openzeppelin-contracts/' > remappings.txt

# Install Hardhat for deployment scripts
pnpm init
pnpm add -D hardhat @nomicfoundation/hardhat-toolbox @nomicfoundation/hardhat-foundry

cd ../..
```

## 🚦 Part 9: Next Steps & Development Workflow

### 9.1 Daily Development Flow

```bash
# 1. Start your development environment
pnpm run docker:up         # Start Docker services
pnpm install               # Install any new dependencies

# 2. Start development servers (in separate terminals)
pnpm run dev               # Starts all apps with Turbo

# Or start individually:
cd apps/web && pnpm dev                    # Frontend on http://localhost:3000
cd apps/orchestrator && pnpm dev           # API on http://localhost:3001
cd services/event-processor && cargo watch -x run  # Rust service

# 3. Run tests
pnpm test                  # Run all tests
cd packages/contracts && forge test  # Smart contract tests
```

### 9.2 Your First Features to Build

1. **Smart Contract (Treasury Monitor)**
   - Create a simple contract that emits events for treasury changes
   - Deploy to local Anvil blockchain

2. **Event Processor (Rust)**
   - Listen to blockchain events
   - Queue them for AI analysis

3. **AI Orchestrator (Node.js)**
   - Receive events from queue
   - Analyze with OpenAI/Anthropic
   - Determine risk score

4. **Webhook Delivery**
   - Send alerts for high-risk transactions
   - Store in database

5. **Frontend Dashboard**
   - Connect wallet
   - Show treasury status
   - Display recent alerts

## 📚 Learning Resources

### Web3 Fundamentals (Start Here!)

- [Web3 University](https://www.web3.university/) - Free comprehensive courses
- [SpeedRun Ethereum](https://speedrunethereum.com/) - Learn by building
- [Solidity by Example](https://solidity-by-example.org/) - Practical examples

### Video Tutorials

- [Patrick Collins YouTube](https://www.youtube.com/@PatrickAlphaC) - Best Solidity tutorials
- [Dapp University](https://www.youtube.com/@DappUniversity) - Full stack Web3

### Documentation

- [Wagmi](https://wagmi.sh) - React hooks for Web3
- [Viem](https://viem.sh) - TypeScript Ethereum library
- [OpenAI API](https://platform.openai.com/docs) - AI integration
- [The Graph](https://thegraph.com/docs/) - Blockchain indexing

## 🔧 Troubleshooting

### Common Issues

**Docker not starting:**

```bash
# Reset Docker
docker compose down -v
docker system prune -a
docker compose up -d
```

**MetaMask connection issues:**

```bash
# In MetaMask: Settings → Advanced → Clear activity tab data
# Switch networks and switch back
```

**Port conflicts:**

```bash
# Find what's using a port (e.g., 3000)
lsof -i :3000
kill -9 [PID]
```

**Rust compilation errors:**

```bash
cargo clean
cargo update
cargo build
```

## 🎯 Success Checklist

- [ ] All verification checks pass (`./verify-setup.sh`)
- [ ] Docker services running (`docker compose ps`)
- [ ] Can connect to local blockchain (`cast block-number --rpc-url http://localhost:8545`)
- [ ] MetaMask connected to Amoy testnet
- [ ] Have test POL in wallet
- [ ] Frontend starts (`cd apps/web && pnpm dev`)
- [ ] Can see app at <http://localhost:3000>

## 🚀 You're Ready

You now have a professional Web3 + AI development environment that matches what teams use at companies like Uniswap, OpenSea, and Coinbase. This hybrid setup (local development + cloud services) is the industry standard.

**Next immediate step:** Let's implement the Smart Treasury Alert System MVP. Start by creating the treasury monitoring smart contract, then we'll build each component to demonstrate the full stack working together.

Remember:

- **Ask questions** - Web3 is complex, no question is too basic
- **Start small** - Get basic features working before adding complexity
- **Test everything** - Blockchain transactions are irreversible
- **Save your keys** - But never commit them to git!

Welcome to the world of decentralized development! 🎉
