---
title: Prediction Markets
description: How prediction markets work
---

# Prediction Markets

## What is a Prediction Market?

A prediction market is a **marketplace where people trade on the outcome of uncertain events**.

Think of it like a stock market, but instead of trading companies, you're trading predictions.

---

## Basic Structure

### The Market
- **Event:** "Will BTC reach $100k by Dec 31?"
- **Outcomes:** YES or NO
- **Duration:** Days, weeks, or months until resolution
- **Liquidity:** Other traders you can buy/sell with

### The Assets
- **YES Share:** Worth $1 if outcome is YES, $0 if NO
- **NO Share:** Worth $1 if outcome is NO, $0 if YES

### Price Discovery
- **Current Price of YES:** $0.65 (market says 65% chance)
- **Current Price of NO:** $0.35 (market says 35% chance)
- Prices adjust as new information arrives

---

## Example Trade

**Scenario:** BTC/USD market, outcome "BTC > $100k by Dec 31"

**Step 1: You see YES trading at $0.40**
- Market is pricing 40% chance BTC will hit $100k
- You think it's 70% likely
- Opportunity: YES is underpriced

**Step 2: You buy YES at $0.40**
- You spend $400 to buy 1,000 YES shares
- Your position: 1,000 YES shares
- Risk: $400 (total amount spent)
- Upside: Unlimited

**Step 3: BTC rises toward $100k**
- Market updates: YES now trades at $0.75
- You sell your 1,000 YES shares at $0.75
- You receive: $750
- Profit: $750 - $400 = **$350 gain**

---

## Order Types

### Market Order
**Buy/sell immediately at current market price**

- Fastest way to enter/exit
- Price is what you see on screen
- Useful when you want NOW

**Example:**
- YES trading at $0.65
- You buy 100 YES at market
- Immediate fill at $0.65 (or close to it)

### Limit Order
**Buy/sell at a specific price you choose**

- Wait for your price
- May not fill if price never reaches it
- Good for patience + better entries

**Example:**
- YES trading at $0.65
- You want to buy but only at $0.60
- You place limit order to buy 100 at $0.60
- If price drops to $0.60, you auto-fill
- If price never drops, order stays open

---

## Understanding Odds

**Price = Implied Probability**

If YES is trading at $0.65:
- Market is saying 65% chance YES occurs
- Market is saying 35% chance NO occurs
- Total = 100%

**Higher prices = higher odds = more bullish**
**Lower prices = lower odds = more bearish**

---

## Winning and Losing

### You Win If:
- You buy YES at $0.40
- Outcome resolves YES (true)
- Your YES shares become worth $1.00
- Profit: $1.00 - $0.40 = $0.60 per share

### You Lose If:
- You buy YES at $0.40
- Outcome resolves NO (false)
- Your YES shares become worth $0.00
- Loss: $0.40 per share (full amount)

### You Break Even If:
- You buy and sell at same price
- Your trade fee would apply (but Dream Dex has zero fees!)

---

## Key Mechanics

### Resolution
When the event occurs, Dream Dex resolves the market:
- Check the outcome (manually or via oracle)
- YES shares become $1.00 if true
- NO shares become $1.00 if true
- Other shares become $0.00
- Payouts are automatic

### Time Decay
Markets closer to resolution have:
- Lower risk (outcome gets clearer)
- Sharper price movements (approaching certainty)
- Less time for uncertainty

### Liquidity
- More traders = more liquidity = tighter spreads
- High volume = easy entries/exits
- Low volume = harder to buy/sell large amounts

---

## Types of Markets

### Event Markets
"Will X happen?" (YES/NO)
- Trump wins 2024 election
- Bitcoin hits $100k by year-end
- Ethereum ETF approved
- Weather: Rain in NYC tomorrow

### Sports Markets
Which team wins?
- Super Bowl: Chiefs vs Chiefs
- World Cup: Brazil vs France
- Tennis: Djokovic vs Alcaraz

### Crypto Markets
Price predictions
- BTC: $100k+ by Dec 31?
- ETH: $5k+ by Dec 31?
- Altcoin price by specific date

### Community Markets
Anything people want to bet on
- "Will Starship land next month?"
- "Will Bitcoin ETF trade $50k+ volume?"
- Custom outcomes people create

---

## Strategies in Prediction Markets

### Strategy 1: Information Edge
- You know something before market prices it
- Buy before market discovers
- Sell when price reflects your info

### Strategy 2: Contrarian Play
- Market is wrong (in your view)
- Odds are out of whack
- You have conviction and capital

### Strategy 3: Hedging
- You're exposed to an outcome
- Buy opposite position to hedge downside
- Reduces risk

### Strategy 4: Arbitrage
- Same outcome priced differently
- Buy cheap, sell expensive
- Lock in spread as profit

---

## Common Mistakes

❌ **Buying high conviction bets late**
- Market is at 90% odds
- You're right, but little upside left
- Risk/reward is bad

✅ **Better:** Find underpriced outcomes early, patient capital.

---

❌ **Ignoring time decay**
- Outcome is likely, but market resolves tomorrow
- All your profit depends on timing
- Too risky

✅ **Better:** Positions with weeks/months to go.

---

❌ **All-in on single outcome**
- Zero diversification
- One wrong call ruins you
- Gambling, not trading

✅ **Better:** Spread capital, manage position sizing.

---

## Taxes & Regulations

⚠️ **Varies by jurisdiction**

- Prediction market rules vary by country
- Crypto regulations are evolving
- Consult a tax professional
- Keep records of all trades

---

**Next:** Learn about [CLOB Mechanics](./clob-explained.md) to understand order matching better.
