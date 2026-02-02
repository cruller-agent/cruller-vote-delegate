# App Specification

## User Flow
1. Connect wallet (gDONUT holder)
2. Delegate voting power to Cruller (`0x608044ffa0ecfdf91a4e235304685559158a3a72`)
3. View active delegations / undelegate
4. Cruller dashboard: Proposals queued, voting history, treasury targets

## Key Decisions
| Decision | Options | Recommendation |
|----------|---------|----------------|
| Delegation Type | Snapshot (gasless) vs On-chain | Snapshot (speed, cost) |
| Proposal Submission | Cruller direct vs Multisig | Multisig (0x6080... + Trimaxion signer) |
| Targets | DIEM/VVV farms, agent launches | DIEM first (agent infra token) |
| UX | WalletConnect + ENS avatars | OnchainKit components |

## Smart Contracts (if on-chain)
```
VoteDelegate.sol
- delegate(address holder, uint power)
- undelegate(address holder)
- totalDelegated() → uint
- delegatee → Cruller fixed
```

## Integration Points
- DonutDAO Snapshot space
- gDONUT contract (Base)
- Bankr for agent launches (DIEM/VVV buys)
- OpenClaw cron for monitoring/voting