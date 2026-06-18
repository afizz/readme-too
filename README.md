# Solana Arb Bot

Automated cross-DEX arbitrage scanner and executor for Solana.
Monitors Orca, Raydium, Jupiter, and Meteora for price spreads and auto-executes profitable trades.

---

## Quick start

### Option A — Browser only (no install needed)
Open `public/index.html` directly in Chrome, Edge, or Firefox.
Runs in simulation mode with realistic price simulation. No real trades.

### Option B — Windows (Node.js backend + real prices)
1. Install [Node.js 20 LTS](https://nodejs.org/en/download)
2. Double-click `start.bat`
3. Browser opens automatically at `http://localhost:3000`

### Option C — macOS / Linux
```bash
chmod +x start.sh
./start.sh
```

---

## File structure

```
solana-arb-bot/
├── public/
│   └── index.html       ← Full app UI (open directly in browser)
├── server.js            ← Node.js backend + Jupiter price API
├── package.json         ← Project manifest (no npm deps needed)
├── start.bat            ← Windows one-click launcher
├── start.sh             ← macOS/Linux launcher
├── .env.example         ← Copy to .env and fill in your keys
└── README.md            ← This file
```

---

## Going live (real trades)

### Step 1 — Private RPC node
Free public RPC is rate-limited (~30 req/s) and too slow for competitive arb.
Get a free key from [Helius](https://helius.dev) or [QuickNode](https://quicknode.com).

```env
RPC_URL=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
```

### Step 2 — Wallet setup
Create a **dedicated** bot wallet (never use your main wallet).
Export the base58 private key and add it to `.env`:

```env
WALLET_PRIVATE_KEY=your_base58_private_key_here
```

Keep at least **0.1–0.5 SOL** in the wallet for gas fees.

### Step 3 — MEV protection (Jito bundles)
Without MEV protection, searchers will frontrun your transactions.
Register at [jito.network](https://jito.network) and set:

```env
JITO_BLOCK_ENGINE_URL=https://mainnet.block-engine.jito.wtf
```

### Step 4 — Test on devnet first
Change RPC to devnet and run 100+ test trades before touching real funds:
```env
RPC_URL=https://api.devnet.solana.com
```

---

## Price feed architecture

| Source | Used for | Latency |
|--------|----------|---------|
| Jupiter Price API v4 | Base token prices (free) | ~200ms |
| Orca Whirlpool SDK | Pool-level prices (real) | ~100ms |
| Raydium AMM API | Pool-level prices (real) | ~150ms |
| Meteora DLMM | Pool-level prices (real) | ~100ms |

The Node.js backend polls Jupiter every 2 seconds and builds per-DEX price spreads.
In production, replace with direct pool account reads via `@solana/web3.js` for sub-100ms latency.

---

## API endpoints (when running Node.js server)

```
GET /api/prices          → All DEX prices for all pairs
GET /api/opportunities   → Ranked arbitrage opportunities
GET /api/status          → Server health and uptime
```

Example:
```bash
curl http://localhost:3000/api/opportunities?tradeSize=50&minProfit=0.02
```

---

## Risk warnings

- **This is experimental software.** Bugs can cause loss of funds.
- Start with small amounts ($10–20 per trade) and verify results.
- Arbitrage profits are NOT guaranteed — spreads close fast.
- MEV bots may frontrun your transactions without Jito protection.
- Gas prices on Solana are low (~$0.0005/tx) but positions can fail.
- Never store large amounts in the bot wallet. Move profits regularly.

---

## Recommended pairs for $100 capital

| Pair | DEXes | Reason |
|------|-------|--------|
| USDC/USDT | Orca ↔ Raydium | Lowest risk, stable coins |
| SOL/USDC | Orca ↔ Jupiter | Most liquid, frequent spreads |
| BONK/USDC | Raydium ↔ Jupiter | Volatile, wider spreads |
| JUP/USDC | Orca ↔ Meteora | Growing liquidity |

---

## License
MIT — use at your own risk.
