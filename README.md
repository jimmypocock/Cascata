# Cascata 🌊

> Decentralized AI workflow orchestration platform - Execute complex business logic across Web2 and Web3 with AI intelligence, blockchain guarantees, and zero vendor lock-in.

[![Node Version](https://img.shields.io/badge/node-v24.8.0-brightgreen)](https://nodejs.org)
[![pnpm Version](https://img.shields.io/badge/pnpm-v10.17.0-brightgreen)](https://pnpm.io)
[![License](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

## 🎯 What is Cascata?

Cascata is a hybrid Web2/Web3 workflow automation platform that enables users to create intelligent, cross-domain workflows combining AI agents, blockchain events, and traditional webhooks. Think of it as "If Zapier and Uniswap had a baby, and that baby was raised by GPT-4."

### Core Features

- **Unified Event Bus**: Listen to blockchain, webhooks, and databases in one place
- **AI Agent Marketplace**: Pre-built, composable AI agents with cost tracking
- **Smart Contract Enforced Workflows**: Atomic payment, execution, and verification across chains
- **Visual Workflow Designer**: Drag-and-drop interface for building complex automations
- **Multi-Chain Support**: Works with Polygon, Ethereum, and EVM-compatible chains

### MVP: Smart Treasury Alert System

Our initial focus is an intelligent monitoring system that:
1. **Monitors** blockchain treasuries for unusual activity
2. **Analyzes** transactions using AI to assess risk
3. **Alerts** stakeholders via webhooks (Discord/Telegram/Email)
4. **Records** analysis on-chain for audit trails

## 🚀 Quick Start

### Prerequisites

- **macOS** 10.15+ (or Linux/WSL2)
- **Node.js** v24.8.0
- **pnpm** v10.17.0
- **Docker Desktop** (running)
- **Git**

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/cascata.git
cd cascata

# Install dependencies
pnpm install

# Copy and configure environment variables
cp .env.example .env
# Edit .env with your API keys:
# - OPENAI_API_KEY (required)
# - ALCHEMY_API_KEY (required)
# - WALLET_ADDRESS (from MetaMask)

# Start Docker services (PostgreSQL, Redis, Anvil)
pnpm docker:up

# Run development servers
pnpm dev

# Open browser
open http://localhost:3000
```

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                   Frontend                       │
│          Next.js + TypeScript + Wagmi            │
└─────────────────────────────────────────────────┘
                        │
┌─────────────────────────────────────────────────┐
│              Orchestration Layer                 │
│     Node.js - Workflow Engine & AI Router        │
└─────────────────────────────────────────────────┘
                        │
┌─────────────────────────────────────────────────┐
│              Performance Layer                   │
│    Rust - Event Processing & Webhook Delivery    │
└─────────────────────────────────────────────────┘
                        │
┌─────────────────────────────────────────────────┐
│                  Data Layer                      │
│         PostgreSQL + Redis + Vector DB           │
└─────────────────────────────────────────────────┘
```

### Component Responsibilities

- **Frontend (Next.js)**: Visual workflow designer, dashboard, Web3 wallet integration
- **Orchestration (Node.js)**: Business logic, AI agent coordination, cost tracking
- **Performance (Rust)**: High-throughput event processing, guaranteed webhook delivery
- **Smart Contracts (Solidity)**: Workflow registry, payment escrow, execution proofs

## 📁 Project Structure

```
cascata/
├── apps/
│   ├── web/                 # Next.js frontend
│   └── api/                 # Node.js API server
├── services/
│   ├── chatgtm/            # AI workflow orchestration
│   ├── desub/              # Web3 subscription management
│   └── righthook/          # Rust webhook delivery
├── packages/
│   ├── shared/             # Shared TypeScript types
│   └── ui/                 # Shared UI components
├── contracts/
│   └── treasury-monitor/   # Solidity smart contracts
├── docs/                   # Documentation
│   ├── SETUP.md           # Detailed setup guide
│   ├── PROJECT_OVERVIEW.md # Original project spec
│   └── KUBERNETES_ARCHITECTURE.md
├── k8s/                    # Kubernetes manifests
├── docker-compose.yml      # Local services
├── turbo.json             # Monorepo build config
└── pnpm-workspace.yaml    # Workspace configuration
```

## 🛠️ Development

### Essential Commands

```bash
# Development
pnpm dev              # Start all services
pnpm dev:web         # Frontend only (localhost:3000)
pnpm dev:api         # API only (localhost:3001)

# Docker Services
pnpm docker:up       # Start PostgreSQL, Redis, Anvil
pnpm docker:down     # Stop services
pnpm docker:logs     # View logs
pnpm docker:reset    # Reset and restart

# Testing
pnpm test            # Run all tests
pnpm test:e2e       # End-to-end tests
pnpm typecheck      # TypeScript checking
pnpm lint           # ESLint

# Building
pnpm build          # Build all packages
pnpm clean          # Clean all builds

# Database
pnpm db:migrate     # Run migrations
pnpm db:seed        # Seed sample data
pnpm db:reset       # Reset database
```

### Environment Variables

Create a `.env` file with:

```bash
# Core Services
NODE_ENV=development
DATABASE_URL=postgresql://cascata_user:cascata_dev_password@localhost:5432/cascata
REDIS_URL=redis://localhost:6379

# AI Providers (Required)
OPENAI_API_KEY=sk-...        # Get from platform.openai.com

# Blockchain (Required for Web3 features)
ALCHEMY_API_KEY=...           # Get from alchemy.com
WALLET_ADDRESS=0x...          # Your MetaMask address
NETWORK=amoy                  # Polygon testnet

# Optional Services
ANTHROPIC_API_KEY=...         # For Claude AI
GROQ_API_KEY=...             # For Groq inference

# Ports
API_PORT=3001
WEB_PORT=3000
```

### Setting Up Web3 Development

1. **Install MetaMask**
   - Download from [metamask.io](https://metamask.io)
   - Create a DEVELOPMENT ONLY wallet
   - Save seed phrase (label: "CASCATA DEV - NO REAL FUNDS")

2. **Add Polygon Amoy Testnet**
   ```
   Network Name: Polygon Amoy Testnet
   RPC URL: https://rpc-amoy.polygon.technology/
   Chain ID: 80002
   Currency: POL
   Explorer: https://amoy.polygonscan.com/
   ```

3. **Get Test Tokens**
   - Visit [faucet.polygon.technology](https://faucet.polygon.technology)
   - Select Amoy network
   - Request test POL tokens

4. **Get Alchemy API Key**
   - Sign up at [alchemy.com](https://alchemy.com)
   - Create app for "Polygon Amoy"
   - Copy API key to `.env`

## 🔧 Technology Stack

### Core Technologies

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | Next.js 14, TypeScript, TailwindCSS | UI & UX |
| **Web3** | Wagmi, Viem, RainbowKit | Blockchain interaction |
| **Backend** | Node.js 24, Express, Bull | API & orchestration |
| **Performance** | Rust, Tokio, Axum | Event processing |
| **Blockchain** | Solidity, Foundry | Smart contracts |
| **Database** | PostgreSQL 17, Redis 7 | Data & caching |
| **AI** | OpenAI, Anthropic, LangChain | Intelligence layer |
| **Infrastructure** | Docker, Kubernetes (optional) | Deployment |

### Development Tools

- **Foundry** v1.3.5 - Smart contract development
- **Turborepo** v2.3.0 - Monorepo orchestration
- **pnpm** v10.17.0 - Package management
- **TypeScript** v5.7.0 - Type safety

## 🎯 Implementation Roadmap

### Phase 1: Foundation (Current)
- [x] Monorepo setup
- [x] Docker services
- [x] Environment configuration
- [ ] Basic workflow designer UI
- [ ] Smart contract skeleton

### Phase 2: Core Features
- [ ] Workflow execution engine
- [ ] AI agent integration
- [ ] Blockchain event monitoring
- [ ] Webhook delivery system
- [ ] Treasury monitoring contract

### Phase 3: Integration
- [ ] The Graph indexing
- [ ] Multi-provider AI routing
- [ ] Cost tracking system
- [ ] Error handling & retries

### Phase 4: Production
- [ ] Authentication system
- [ ] Dashboard analytics
- [ ] Deployment scripts
- [ ] Documentation
- [ ] Demo workflows

## 🧪 Testing

```bash
# Unit tests
pnpm test

# Integration tests (requires Docker)
pnpm test:integration

# E2E tests (requires all services)
pnpm test:e2e

# Smart contract tests
cd contracts && forge test
```

### Sample Test Workflow

```typescript
// Test workflow for development
{
  name: "Treasury Alert Demo",
  trigger: {
    type: "blockchain",
    event: "Transfer",
    filter: "value > 10000 USDC"
  },
  actions: [
    {
      type: "ai_analysis",
      provider: "openai",
      prompt: "Analyze transaction risk"
    },
    {
      type: "webhook",
      url: "DISCORD_WEBHOOK_URL",
      condition: "risk_score > 70"
    }
  ]
}
```

## 🚢 Deployment

### Local Development

Everything runs locally with Docker:

```bash
# Start all services
pnpm docker:up
pnpm dev

# Stop everything
pnpm docker:down
```

### Production Deployment

```bash
# Build for production
pnpm build

# Deploy smart contracts
pnpm contracts:deploy:polygon

# Deploy to cloud (Railway/Vercel)
pnpm deploy
```

### Kubernetes (Optional)

For production-grade deployment:

```bash
# Start Minikube
minikube start --cpus=4 --memory=8192

# Deploy to Kubernetes
kubectl apply -f k8s/

# See docs/KUBERNETES_ARCHITECTURE.md for details
```

## 🔒 Security Considerations

- **API Keys**: Never commit keys to Git. Use `.env` file
- **Private Keys**: Never store wallet private keys in code
- **Smart Contracts**: Audit before mainnet deployment
- **Data Privacy**: No PII storage, 30-day log retention
- **Rate Limiting**: 100 AI calls/day per user

## 🐛 Troubleshooting

### Common Issues

**Docker not starting:**
```bash
# Ensure Docker Desktop is running
# Reset if needed:
pnpm docker:reset
```

**Port conflicts:**
```bash
# Find process using port
lsof -i :3000
# Kill if needed
kill -9 [PID]
```

**MetaMask connection issues:**
- Clear activity tab data in MetaMask settings
- Switch networks and back
- Ensure you're on Amoy testnet

**Database issues:**
```bash
# Reset database
pnpm db:reset
# Check logs
docker logs cascata-postgres
```

## 📚 Additional Documentation

- [Detailed Setup Guide](./docs/SETUP.md) - Step-by-step environment setup
- [Project Overview](./docs/PROJECT_OVERVIEW.md) - Original specification
- [Kubernetes Guide](./docs/KUBERNETES_ARCHITECTURE.md) - K8s deployment
- [AI Assistant Guide](./CLAUDE.md) - Instructions for Claude Code

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your fork
5. Open a Pull Request

## 📄 License

MIT License - see [LICENSE](./LICENSE) file

## 🆘 Support

- **Documentation**: Check `/docs` folder
- **Issues**: [GitHub Issues](https://github.com/yourusername/cascata/issues)
- **Discord**: [Join our community](#)

## 🎯 Why Cascata?

Cascata solves real problems:
- **Web2/Web3 Silos**: Businesses need both but can't automate across them
- **AI Integration Complexity**: Every app reimplements the same AI patterns
- **Trust in Automation**: No guarantees complex workflows execute correctly
- **Cost Opacity**: AI costs spiral without visibility

Our solution: Smart Contract-Enforced AI Workflows where payment, execution, and verification happen atomically across chains and AI providers.

---

Built with ❤️ by the Cascata team