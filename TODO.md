# Cascata MVP Todo List 📋

## 🎯 MVP Goal: Smart Treasury Alert System

**Definition of Done**: A working system that:

1. ✅ Monitors a Polygon treasury address for transactions > $10k
2. ✅ Analyzes the transaction with AI to assess risk
3. ✅ Sends Discord/webhook alerts when risk > threshold
4. ✅ Shows a dashboard of recent alerts and analysis
5. ✅ Can be demoed end-to-end in under 5 minutes

**Success Metrics**:

- [ ] Can detect a test transaction within 30 seconds
- [ ] AI provides meaningful risk analysis (not just "transaction detected")
- [ ] Alert arrives in Discord with formatted message
- [ ] Dashboard shows last 10 treasury events
- [ ] Total cost per alert < $0.10

---

## 📅 Week 1: Foundation (Start Tomorrow)

### Day 1: Smart Contract & Local Blockchain

**Goal**: Deploy a simple treasury contract that we can monitor

- [ ] Create `contracts/treasury-monitor/TreasuryMonitor.sol`
  - [ ] Simple contract that emits events on deposits/withdrawals
  - [ ] Test with Foundry: `forge test`
- [ ] Deploy to local Anvil
  - [ ] Create deployment script
  - [ ] Get contract address for monitoring
- [ ] Verify with test transaction
  - [ ] Send test ETH using `cast send`
  - [ ] Confirm event is emitted

**Definition of Done**: Can see "Transfer" event in logs when sending ETH to contract

### Day 2: Event Listener Service

**Goal**: Rust service that catches blockchain events

- [ ] Set up `services/righthook/` with basic Rust structure
  - [ ] Create `Cargo.toml` with ethers-rs dependency
  - [ ] Basic `main.rs` with Tokio runtime
- [ ] Connect to local Anvil blockchain
  - [ ] Subscribe to Transfer events
  - [ ] Log events to console
- [ ] Store events in PostgreSQL
  - [ ] Create `treasury_events` table
  - [ ] Insert events as they arrive

**Definition of Done**: Database has rows when transactions occur on contract

### Day 3: AI Analysis Engine

**Goal**: Analyze transactions with OpenAI

- [ ] Create `apps/api/` Node.js service
  - [ ] Set up Express server on port 3001
  - [ ] Add OpenAI SDK
- [ ] Create `/analyze` endpoint
  - [ ] Accepts transaction data
  - [ ] Sends to GPT-3.5 with risk assessment prompt
  - [ ] Returns risk score (0-100) and explanation
- [ ] Test with sample transaction

  ```bash
  curl -X POST localhost:3001/analyze \
    -d '{"from":"0x...", "to":"0x...", "value":"50000"}'
  ```

**Definition of Done**: API returns `{"risk_score": 75, "analysis": "Large transfer to new address..."}`

### Day 4: Webhook Delivery

**Goal**: Send alerts to Discord

- [ ] Create Discord webhook URL (test server)
- [ ] Add webhook delivery to Rust service
  - [ ] When event detected → call AI analysis
  - [ ] If risk_score > 70 → send to Discord
- [ ] Format Discord message nicely

  ```
  🚨 Treasury Alert
  Amount: 50,000 USDC
  Risk: HIGH (85/100)
  Analysis: Unusual transfer pattern detected...
  Transaction: [link]
  ```

**Definition of Done**: Discord shows formatted alert when test transaction occurs

### Day 5: Basic Frontend Dashboard

**Goal**: Show treasury status and recent alerts

- [ ] Create Next.js app in `apps/web/`
  - [ ] Install with TypeScript and Tailwind
  - [ ] Set up basic layout
- [ ] Create dashboard page
  - [ ] Connect to API endpoint
  - [ ] Show last 10 events table
  - [ ] Display current treasury balance
- [ ] Add MetaMask connection
  - [ ] Install Wagmi/RainbowKit
  - [ ] Connect wallet button

**Definition of Done**: Can see treasury events at <http://localhost:3000>

---

## 📅 Week 2: Integration & Polish

### Day 6-7: End-to-End Integration

**Goal**: Everything working together

- [ ] Create workflow configuration
  - [ ] Store monitoring config in database
  - [ ] Treasury address, threshold, webhook URL
- [ ] Add queue system (Bull/Redis)
  - [ ] Event detection → Queue → AI analysis → Webhook
  - [ ] Retry logic for failures
- [ ] Error handling
  - [ ] What if AI fails?
  - [ ] What if webhook is down?
  - [ ] What if blockchain RPC disconnects?

**Definition of Done**: Can run for 1 hour without crashes, handles errors gracefully

### Day 8-9: Testing & Refinement

**Goal**: Make it production-ready

- [ ] Add comprehensive logging
  - [ ] Every event, analysis, and alert logged
  - [ ] Execution time tracking
- [ ] Cost tracking
  - [ ] Log OpenAI token usage
  - [ ] Calculate cost per alert
- [ ] Performance testing
  - [ ] Can handle 100 events/minute
  - [ ] AI analysis < 2 seconds
  - [ ] Webhook delivery < 1 second

**Definition of Done**: Dashboard shows costs, logs show full execution trace

### Day 10: Demo Preparation

**Goal**: Smooth 5-minute demo

- [ ] Create demo script
- [ ] Set up test treasury with play money
- [ ] Prepare sample transactions
- [ ] Record demo video
- [ ] Deploy to cloud (optional)

**Definition of Done**: Can demo to someone unfamiliar and they understand value

---

## 🧪 Testing Checklist

Before calling MVP complete, verify:

### Functional Tests

- [ ] Treasury monitoring works on testnet (not just local)
- [ ] AI analysis is meaningful (test with 10 different transaction types)
- [ ] Alerts arrive within 30 seconds
- [ ] Dashboard updates in real-time
- [ ] Can configure different thresholds

### Technical Tests

- [ ] Survives blockchain RPC disconnect/reconnect
- [ ] Handles OpenAI rate limits gracefully
- [ ] Webhook retries on failure
- [ ] Database doesn't grow unbounded
- [ ] No memory leaks after 24 hours

### User Tests

- [ ] Non-technical user can understand dashboard
- [ ] Setup takes < 10 minutes
- [ ] Clear value proposition in demo
- [ ] Costs are transparent and reasonable

---

## 🚀 Daily Routine

**Every Morning**:

1. Check Docker services are running: `pnpm docker:up`
2. Check previous day's code still works
3. Pick tasks for the day from current week
4. Update TODO.md with progress

**Every Evening**:

1. Commit working code (even if incomplete)
2. Update task checkboxes
3. Note any blockers or issues
4. Plan next day's tasks

---

## 📝 Definition of "MVP Complete"

The MVP is complete when you can confidently say:

> "I have a working treasury monitoring system that detects large transactions, analyzes them with AI for risk assessment, and sends formatted alerts to Discord. It has been running for 24 hours without issues, costs less than $0.10 per alert, and can be demoed to a non-technical person who immediately understands its value. The code is documented, tested, and could be deployed to production with minimal changes."

### The Demo Script That Proves It Works

1. **Setup** (30 seconds)
   - "This monitors any blockchain treasury for suspicious activity"
   - Show the dashboard at <http://localhost:3000>

2. **Trigger** (1 minute)
   - "Watch what happens when I transfer $50k from our test treasury"
   - Execute transaction on Polygon testnet
   - Show blockchain explorer confirming transaction

3. **Intelligence** (30 seconds)
   - "Within seconds, our AI analyzes this transaction"
   - Show the analysis appearing in dashboard
   - Point out it's not just "large transaction" but actual risk assessment

4. **Alert** (30 seconds)
   - Discord notification appears
   - "Treasury teams get instant, intelligent alerts"
   - Show the formatted message with risk score and analysis

5. **Value** (30 seconds)
   - "This would have caught [reference recent hack]"
   - "Costs pennies per alert vs losing millions"
   - "Every DAO and protocol needs this"

---

## 🎯 Success Criteria Summary

**Technical Success**:

- [x] Monorepo structure ✅
- [x] Docker services running ✅
- [ ] Smart contract deployed
- [ ] Events being monitored
- [ ] AI analysis working
- [ ] Webhooks delivering
- [ ] Dashboard displaying

**Business Success**:

- [ ] Clear problem solved (treasury security)
- [ ] Obvious value prop (prevent losses)
- [ ] Low operational cost (<$10/month)
- [ ] Easy to understand demo
- [ ] Could sell to real DAOs

**Personal Success**:

- [ ] Learned Rust + blockchain events
- [ ] Integrated AI meaningfully
- [ ] Built production-grade architecture
- [ ] Have impressive portfolio piece
- [ ] Can explain every component

---

## 💡 Remember

- **Start small**: Get one transaction detected before adding features
- **Test often**: Every feature should be verifiable
- **Document wins**: Screenshot successful alerts, save good AI analysis
- **Stay focused**: Treasury monitoring only - no scope creep
- **Ask for help**: When stuck more than 30 minutes

This TODO list is your north star. Every task moves toward the demo. Every day ends with working code. In 10 days, you'll have a production-ready MVP that solves a real problem.

**Tomorrow starts with**: Creating that smart contract. Just a simple contract that emits events. That's it. One small step toward the complete system.

Good luck! 🚀
