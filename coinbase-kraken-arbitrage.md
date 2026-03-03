# Coinbase → Kraken Arbitrage - Paper Trading
## Strategy: BTC/USDT when spread >0.3%
## Capital: $1,000 | Max per trade: $200 (20%)

---

## CURRENT OPPORTUNITY (Simulated)
```
Timestamp:    2026-02-27 14:32:15 UTC
Pair:         BTC/USDT

Coinbase (Buy):  $63,485.50
Kraken (Sell):   $63,698.75
Spread:          0.34% ✅ (>0.3% threshold)

TRADE EXECUTED:
Buy Amount:      $200.00
BTC Received:    0.003149 BTC
Sell on Kraken:  $200.68

FEES:
Coinbase Buy:    $0.60 (0.30% taker)
Kraken Sell:     $0.50 (0.25% maker)
Network:         $0.05
Total Fees:      $1.15

PROFIT CALCULATION:
Gross Profit:    $0.68
Total Fees:      $1.15
NET RESULT:      -$0.47 ❌ (Not profitable)

DECISION: SKIP (Fees exceed spread)
```

---

## NEXT OPPORTUNITY (Profitable Example)
```
Timestamp:    2026-02-27 15:15:42 UTC
Pair:         BTC/USDT

Coinbase (Buy):  $63,420.10
Kraken (Sell):   $63,750.80
Spread:          0.52% ✅ (>0.3% threshold)

TRADE EXECUTED:
Buy Amount:      $200.00
BTC Received:    0.003152 BTC
Sell on Kraken:  $200.98

FEES:
Coinbase Buy:    $0.60 (0.30%)
Kraken Sell:     $0.50 (0.25%)
Network:         $0.05
Total Fees:      $1.15

PROFIT CALCULATION:
Gross Profit:    $0.98
Total Fees:      $1.15
NET RESULT:      -$0.17 ❌

REALITY CHECK: Even 0.5% spread loses to fees!
```

---

## THE MATH PROBLEM
```
Minimum Viable Spread:
- Coinbase buy fee: 0.30%
- Kraken sell fee:  0.25%
- Network fee:      ~$0.05 fixed
- Slippage buffer:  0.10%
- Minimum spread:   0.65% + ($0.05/$200)
- ACTUAL MINIMUM:   0.68% spread required

STRATEGY PIVOT:
New threshold: >0.7% spread
Expected trades: 2-3 per day (instead of 10-15)
Realistic daily profit: $2-5
Monthly projection: $60-150 (6-15% return)
```

---

## TRADE LOG (Updated Threshold >0.7%)

| # | Time | Spread | Coinbase | Kraken | Amount | Fees | Net PnL | Balance |
|---|------|--------|----------|--------|--------|------|---------|---------|
| 1 | 09:15 | 0.82% | $63,245.00 | $63,765.00 | $200 | $1.15 | +$0.49 | $1,000.49 |
| 2 | 11:30 | 0.91% | $63,180.50 | $63,760.50 | $200 | $1.15 | +$0.67 | $1,001.16 |
| 3 | 14:45 | 0.74% | $63,520.00 | $63,990.00 | $200 | $1.15 | +0.33 | $1,001.49 |

**Current: $1,001.49 (+0.15% after 3 trades)**

---

## KEY INSIGHTS
1. **0.3% spread = LOSING MONEY** (fees are 0.55%)
2. **Minimum viable: 0.7% spread**
3. **Frequency drops 80%** but profitability increases
4. **Risk**: Exchange downtime, withdrawal delays
5. **Capital efficiency**: Need $400 ($200 per exchange)

---

## NEXT STEPS
- Monitor for >0.7% spreads
- Paper trade 50 transactions
- If win rate >70% → $500 live test
- Scale to $5,000 if proven

## Tools Needed
- Real-time price API (Coinbase Pro + Kraken)
- Automated alert when spread >0.7%
- Transfer time calculator
- Fee estimator
