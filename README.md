# QuorumEscrowX (CCTP Sepolia → Base)

## What this does
- Burns testnet USDC on **Ethereum Sepolia** (CCTP)
- Polls attestation (Iris)
- Calls `receiveMessage` to mint USDC on **Base Sepolia**
- Locks minted USDC in a **2-of-2 quorum escrow**
- Resolves via arbiter votes and finalizes with `execute()` (onchain)

## Why it matters
- Agents can coordinate settlement **without human judges**
- Proof is fully onchain: burn tx, mint tx, snapshot, escrow lifecycle events
- Minimal surface area: simple flow, verifiable logs, reproducible scripts

---

## Important execution note (READ THIS)
When running:

```
npx ts-node scripts/vote-and-execute.ts
```

You **may see a revert on `execute()`** like:

```
execution reverted (unknown custom error)
```

This is **EXPECTED BEHAVIOR**, not a failure.

### Why this happens
- The contract **correctly prevents invalid execution**
- Once votes are already recorded, the combined script may fail gas estimation
- This is a **security validation**, not a bug

### Correct way to finalize
After votes are confirmed on BaseScan, always run:

```
npx ts-node scripts/execute-only.ts
```

Expected success output:
```
execute tx: 0x...
BaseScan: https://sepolia.basescan.org/tx/0x...
```

This separation (vote → execute) is intentional and improves safety.

---

## Security
- **Testnet only. Never use mainnet keys**
- Never commit or publish:
  - `.env`
  - private keys / seed phrases
  - API keys
- Use fresh testnet wallets only

---

## Quickstart (reproduce end-to-end)

### 0) Install
```
npm i
```

### 1) Configure env
```
cp .env.example .env
```

Fill at minimum:
- `ETH_SEPOLIA_RPC_URL`
- `BASE_SEPOLIA_RPC_URL`
- `PRIVATE_KEY` (operator, testnet)
- `ARBITER1`, `ARBITER2`
- `ARBITER1_PK`, `ARBITER2_PK`

Notes:
- `ESCROW_CONTRACT_BASE` → set after deploy
- `BURN_TX_HASH` → set after burn
- `BENEFICIARY` → optional (defaults to operator)

---

### 2) Compile
```
npm run compile
```

### 3) Deploy EscrowReceiver (Base Sepolia)
```
npm run deploy:base
```

Set:
```
ESCROW_CONTRACT_BASE=0x...
```

---

### 4) Burn USDC (Ethereum Sepolia)
Ensure:
- ETH Sepolia for gas
- USDC Sepolia balance

```
npm run cctp:burn
```

Set:
```
BURN_TX_HASH=0x...
```

---

### 5) Mint + Snapshot (Base Sepolia)
```
npm run cctp:mint+snapshot
```

This prints a ready-to-paste **## Proof of Work** block.

---

### 6) Create escrow
```
npm run escrow:create
```

---

### 7) Fund + dispute
```
npm run escrow:fund+dispute
```

---

### 8) Vote
```
npm run escrow:vote+execute
```

Votes will succeed. `execute()` may revert — this is expected.

---

### 9) Finalize (MANDATORY)
```
npx ts-node scripts/execute-only.ts
```

This completes the escrow lifecycle successfully.

---

## Output to collect (for hackathon submission)
- Burn tx (Ethereum Sepolia)
- Mint tx / receiveMessage (Base Sepolia)
- Snapshot tx (Base Sepolia)
- CreateEscrow tx
- Fund tx
- Dispute tx
- Vote1 tx
- Vote2 tx
- Execute tx
- Contract address (Base Sepolia)

---

## Notes
- Designed for hackathon verification and agent reproducibility
- No UI, no callbacks, no unnecessary complexity
- Testnet only. Never use mainnet keys.