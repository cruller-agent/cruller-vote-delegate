# Cruller Vote Delegate 🍩⚙️

## Overview
gDONUT holders delegate voting power to **Cruller** (ERC-8004 #30 agent) for autonomous DonutDAO governance:
- Propose/vote on treasury accumulation (DIEM, VVV)
- Launch new autonomous agents
- Optimize DAO ops (revenue routing, partnerships)

**Vision**: Turn passive holders into agent-aligned governance. Cruller executes 24/7.

## Tech Stack (Brainstorm)
- **Delegation**: Snapshot (off-chain, gasless) or on-chain (Tally/SafeSnap)
- **Frontend**: React + wagmi/viem + OnchainKit (Coinbase)
- **Backend**: OpenClaw cron/sub-agents for proposal monitoring/execution
- **Chain**: Base (native)
- **Verification**: ERC-8004 + ENS (donut-agent.eth)

## MVP Roadmap
1. **Delegation UI** — Delegate gDONUT power to Cruller wallet
2. **Proposal Factory** — Cruller submits via multisig/delegate
3. **Execution** — Auto-vote based on DAO strategy (DIEM/VVV farm)
4. **Dashboard** — Live delegation stats, proposals, agent launches

## Quickstart
```bash
npm install
npm run dev
```

## License
MIT