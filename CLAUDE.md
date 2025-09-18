# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Cascata is a decentralized AI workflow orchestration platform combining three major components:
- **ChatGTM**: AI-powered workflow automation for sales/marketing teams using visual builders and AI agents
- **DeSub**: Web3 subscription platform with smart contracts for recurring payments on Polygon
- **RightHook**: High-performance webhook delivery service written in Rust with database triggers

The MVP focuses on a **Smart Treasury Alert System** that monitors blockchain treasuries, analyzes transactions with AI, and delivers alerts via webhooks.

## Architecture

### Three-Layer Architecture
1. **Frontend (Next.js + TypeScript)**: Visual workflow designer, dashboard, Web3 integration with Wagmi/Viem
2. **Orchestration Layer (Node.js)**: Workflow execution, AI agent coordination, cost tracking, queue management with Bull/BullMQ
3. **Performance Layer (Rust)**: High-throughput event processing, webhook delivery, blockchain event monitoring

### Technology Stack Decisions
- **Node.js v24.8.0** for orchestration - handles business logic and AI coordination
- **pnpm v10.17.0** for package management - efficient monorepo handling
- **npm v11.6.0** available as backup
- **Rust** for performance-critical paths - event processing and webhook delivery
- **Foundry v1.3.5** (forge, cast, anvil) - Solidity development toolkit
  - forge: Contract compilation and testing
  - cast: Blockchain interactions and queries
  - anvil: Local blockchain for development
- **PostgreSQL** as primary database with Redis for queuing/caching
- **Docker Compose** for local development services
- **The Graph** for blockchain data indexing
- **Hybrid approach**: Local development + cloud services (Alchemy, OpenAI APIs)

## Environment Configuration

**Important**: We use `.env` (not `.env.local`) for environment variables.
- `.env` - Actual environment variables (git-ignored)
- `.env.example` - Template for reference (committed)

## Development Commands

### Initial Setup (Once)
```bash
# Prerequisites: Node 24, Rust, Docker Desktop running
cp .env.example .env  # Copy and fill in your keys
pnpm install
pnpm run docker:up
./verify-setup.sh
```

### Daily Development
```bash
# Start all services
pnpm run docker:up
pnpm run dev  # Runs all apps with Turborepo

# Individual services
cd apps/web && pnpm dev                    # Frontend (http://localhost:3000)
cd apps/orchestrator && pnpm dev           # API (http://localhost:3001)
cd services/event-processor && cargo watch -x run  # Rust service

# Docker management
docker compose ps                          # Check service status
docker compose logs -f [service]           # View logs
docker compose down                        # Stop all services
```

### Smart Contract Development
```bash
cd packages/contracts
forge build                   # Compile contracts
forge test                    # Run tests
forge test -vvv              # Verbose test output
forge test --gas-report      # With gas optimization report
anvil                        # Start local blockchain (separate terminal)
forge create --rpc-url http://localhost:8545 --private-key [KEY] src/Contract.sol:ContractName
```

### Testing
```bash
pnpm test                    # All tests via Turbo
cd packages/contracts && forge test  # Smart contract tests
cd services/event-processor && cargo test  # Rust tests
cd apps/web && pnpm test     # Frontend tests
```

### Database Operations
```bash
# Connect to PostgreSQL
docker compose exec postgres psql -U cascata -d cascata

# Useful queries for treasury monitoring
SELECT * FROM cascata.treasury_events ORDER BY created_at DESC LIMIT 10;
SELECT * FROM cascata.treasury_events WHERE risk_score >= 70;
```

## Monorepo Structure

```
Cascata/
├── apps/
│   ├── web/                 # Next.js frontend with Web3 integration
│   └── orchestrator/        # Node.js API for workflow orchestration
├── services/
│   ├── event-processor/     # Rust service for blockchain event processing
│   └── webhook-delivery/    # Rust service for reliable webhook delivery
├── packages/
│   ├── contracts/           # Solidity smart contracts (Foundry)
│   ├── subgraph/           # The Graph indexing configuration
│   ├── shared/             # Shared TypeScript utilities
│   └── database/           # Prisma schema and migrations
└── scripts/                # Deployment and utility scripts
```

## Key Implementation Patterns

### AI Agent Orchestration
The system uses a multi-provider fallback pattern for AI reliability:
- Primary: OpenAI GPT-4 for complex analysis
- Secondary: Anthropic Claude for backup
- Tertiary: Groq for simple, fast inference
Cost tracking and rate limiting are implemented at the orchestration layer.

### Blockchain Event Processing
1. Rust service monitors blockchain via Alchemy RPC
2. Events are queued in Redis for processing
3. AI analyzes transaction context and risk
4. High-risk events trigger PostgreSQL NOTIFY
5. Webhook service delivers alerts to configured endpoints

### Web3 Integration
- MetaMask wallet connection via RainbowKit
- Smart contract interaction through Wagmi hooks
- Local Anvil blockchain for development (port 8545)
- Mumbai testnet for staging, Polygon mainnet for production

## Critical Context for Development

### Smart Treasury Alert Workflow
The MVP workflow demonstrates all three components:
1. **Smart Contract** emits treasury change events
2. **Rust processor** captures and queues events
3. **Node.js orchestrator** analyzes with AI
4. **Database trigger** fires for high-risk scores (≥70)
5. **Webhook delivery** sends alerts to Discord/Slack
6. **Frontend** displays treasury status and alert history

### Environment Variables
Always check `.env.example` for required keys. Critical ones:
- `OPENAI_API_KEY`: Required for AI analysis
- `ALCHEMY_API_KEY`: Blockchain RPC access
- `DATABASE_URL`: PostgreSQL connection
- `REDIS_URL`: Queue management
- `PRIVATE_KEY`: Deployment wallet (NEVER commit)

### Database Schema
The `cascata.treasury_events` table is central to the MVP:
- Stores blockchain events with risk analysis
- Triggers PostgreSQL NOTIFY on high-risk events
- JSON columns for flexible AI analysis storage

### Testing Approach
1. Unit tests for business logic (Jest/Vitest for JS, Rust native)
2. Integration tests with Docker services running
3. Smart contract tests with Foundry's fuzzing
4. E2E workflow tests from blockchain event to webhook delivery

## Common Tasks

### Adding a New AI Agent
1. Create agent definition in `apps/orchestrator/src/agents/`
2. Implement cost estimation and validation
3. Add to AI router with fallback logic
4. Update frontend workflow designer nodes

### Deploying Smart Contracts
```bash
cd packages/contracts
# Local deployment
forge script script/Deploy.s.sol --rpc-url http://localhost:8545 --broadcast
# Testnet deployment (requires funded wallet)
forge script script/Deploy.s.sol --rpc-url $MUMBAI_RPC --broadcast --verify
```

### Monitoring Webhook Deliveries
```sql
-- Failed deliveries
SELECT * FROM webhook_deliveries WHERE status = 'failed' ORDER BY created_at DESC;
-- Retry queue
SELECT * FROM webhook_deliveries WHERE status = 'retrying' AND next_retry_at < NOW();
```

## Performance Considerations

- **AI Costs**: Cache responses aggressively, use GPT-3.5 for simple tasks
- **Blockchain Events**: Batch RPC calls, use event filters efficiently
- **Database**: Index on `treasury_address`, `risk_score`, `created_at`
- **Webhooks**: Implement exponential backoff, max 5 retries
- **Frontend**: Use React Query for caching, optimistic updates

## Security Notes

- Private keys are for development only (Anvil mnemonic is hardcoded)
- Production requires separate key management (AWS KMS, HashiCorp Vault)
- All AI responses must be validated before webhook delivery
- Smart contracts need audit before mainnet deployment
- Rate limit all external API calls to prevent cost overruns