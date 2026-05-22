---
title: CLOB Explained
description: How Central Limit Order Books work
---

# CLOB Explained

## What is a CLOB?

**CLOB = Central Limit Order Book**

It's the system that matches **buyers and sellers** of prediction market shares.

Think of it like a restaurant reservation system:
- You request a table at 7pm
- Restaurant puts you on a list
- When 7pm comes and someone cancels, you get seated
- Orders are matched as they become available

---

## How It Works

### Order Book Structure

```
SELL SIDE (People selling YES)     |     BUY SIDE (People buying YES)
Price  Volume                      |     Price  Volume
$0.75  500 shares                  |     $0.70  1000 shares
$0.74  300 shares                  |     $0.65  500 shares
$0.73  200 shares                  |     $0.60  1000 shares
```

### Spread
**The gap between best buy and best sell**

In example above:
- Best buyer wants to pay: $0.70
- Best seller wants: $0.75
- **Spread = $0.05** (gap between them)

---

## Placing Orders

### Market Order (Buy NOW)
You want YES immediately:
1. You click "Buy 100 YES"
2. System takes best available prices
3. Fills against sellers at $0.75, $0.74, $0.73, etc.
4. Your 100 shares are purchased instantly
5. **You paid:** Average ~$0.74 per share

### Limit Order (Buy at MY price)
You want YES but only at $0.70:
1. You click "Buy 100 YES at $0.70"
2. Order goes on the book
3. Waits for someone to sell at $0.70
4. If price drops to $0.70, you auto-fill
5. If price never drops, order sits open

---

## Order Matching

### Scenario: Your Limit Order

```
Step 1: You place order "Buy 100 YES at $0.70"
SELL SIDE                    |     BUY SIDE
$0.75  500                   |     $0.70  100 (YOUR ORDER)
$0.74  300                   |     $0.65  500
$0.73  200                   |     $0.60  1000

Step 2: Another trader sells 100 at $0.70
Your order matches their sell!

Step 3: Order executes
SELL SIDE                    |     BUY SIDE
$0.75  500                   |     $0.65  500
$0.74  300                   |     $0.60  1000
$0.73  200                   |     
```

**Result:** You got 100 YES at exactly $0.70 as intended.

---

## Price Priority

Orders are matched by:
1. **Price Priority** — Best price gets matched first
2. **Time Priority** — If same price, earliest order gets matched first

**Example:**
```
Three sellers at $0.70:
1. Seller A: posted 5 min ago
2. Seller B: posted 2 min ago
3. Seller C: just posted

Buyer comes in: Gets matched with Seller A first (earliest)
```

---

## Order Types & Strategies

### Aggressive Buying (Market Order)
- Pay more to buy immediately
- Useful when you need to get in NOW
- **You sacrifice price for speed**

### Passive Buying (Limit Order)
- Wait for better price
- Order might not fill
- **You sacrifice speed for better price**

---

## Advantages of CLOB

✅ **Price Control**
- You set your limit price
- Know exactly what you'll pay (if it fills)

✅ **Transparency**
- See entire order book
- Know what other traders are doing
- Fair matching by price/time

✅ **Efficiency**
- Direct matching of buyers/sellers
- No middleman taking big spread
- Better prices overall

✅ **Flexibility**
- Market or limit orders
- Partial fills
- Cancel anytime

---

## Disadvantages to Understand

❌ **Slippage**
- Market order might fill at worse price than you see
- Big orders can move the market
- Spread can widen during volatility

❌ **Liquidity Risk**
- If no sellers at your price, order doesn't fill
- Low-volume markets can have big spreads
- May need to wait for liquidity

❌ **Complexity**
- More options than simple "buy now" system
- Requires understanding order types
- Can be confusing for beginners

---

## Real-World Example

**Scenario:** You want to buy YES shares in "BTC > $100k by Dec 31"

```
Current order book:
Price: $0.65
Spread: $0.03 (buyers at $0.65, sellers at $0.68)

Option 1: Market Order
- You: "Buy 100 YES"
- System: Matches against best sellers
- You pay: ~$0.68 per share = $68 total
- Speed: Instant ✅
- Price: Market price (more expensive)

Option 2: Limit Order at $0.65
- You: "Buy 100 YES at $0.65"
- System: Puts your order on book
- Wait: For price to drop to $0.65
- If it does: Get 100 at $0.65 = $65 total (save $3!)
- If it doesn't: Order never fills ❌
- Speed: Slower ⏱️
- Price: Your target price ✅
```

**Which to use?**
- **Market order:** Need YES now, don't care about price
- **Limit order:** Patient, want specific price, willing to wait

---

## Canceling Orders

You can cancel **any open limit order** anytime:

1. Go to "Orders"
2. Find your pending order
3. Click "Cancel"
4. Collateral is returned immediately

---

## Key Takeaway

**CLOB = Transparent price discovery**

You see the market, choose your price, and let the system match you fairly. Better control than traditional betting, more efficient than old prediction market designs.

---

**Next:** Learn about [Fees & Rewards](./fees-rewards.md) and how you earn on Dream Dex.
