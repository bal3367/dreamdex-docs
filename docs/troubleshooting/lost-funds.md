---
title: Lost Funds
description: What to do if you can't find your money
---

# Lost Funds

## "I Can't Find My USDC"

**Step 1: Check Your Balance**
1. Go to app.dreamdex.io
2. Check wallet balance (Portfolio or Dashboard)
3. Does it show any funds?

**If yes:** Skip to "Funds are somewhere" section.
**If no:** Continue below.

---

## "Balance Shows Zero"

**Check the Network**
1. MetaMask: What network are you on?
2. Are you on **Somnia**? (not Ethereum, Polygon, etc.)
3. If not on Somnia: Switch to Somnia
4. Now check balance again

Funds are always on Somnia. You might just be looking at wrong network.

---

## "Still No Funds After Switching Network"

**Check Wallet Address**
1. What wallet are you using? (MetaMask, WalletConnect, etc.)
2. Which account are you connected with?
3. Your USDC might be in different account
4. Switch accounts in MetaMask
5. Check each account for funds

---

## "Switched Networks and Still Nothing"

**Check Blockchain Explorer**
1. Go to: https://explorer.somnia.network
2. Paste your wallet address
3. Look at transaction history
4. Do you see USDC transfers?

**If yes:** USDC arrived, but not showing in app (UI bug)
- Solution: Refresh page, add token manually
- Token address for USDC on Somnia: [check explorer]

**If no:** USDC never arrived at this address
- Solution: Check different wallet address, or check source chain

---

## "I Bridged USDC But Can't Find It"

**Follow the Bridge**
1. What bridge did you use? (Somnia bridge, others?)
2. Go to bridge explorer
3. Paste wallet address
4. Find your transaction
5. Check status:
   - Pending: Wait 5-30 minutes
   - Completed: Check wallet for funds
   - Failed: Need to retry

---

## "Transaction Shows 'Confirmed' But Funds Missing"

**Funds Might Be Stuck**
1. Add USDC token manually to MetaMask:
   - MetaMask → "Import tokens"
   - Token address: [Somnia USDC address]
   - USDC token should appear
2. If still not showing: Contact bridge support

---

## "Funds Are Locked in a Trade"

**Check Your Positions**
1. Portfolio → Open Positions
2. Do you have active orders or trades?
3. Funds locked in trades don't show as "available"
4. Solution:
   - Close positions (sell them)
   - Cancel pending orders
   - Funds will be available again

---

## "I Made a Trade but Can't Find the Profit"

**Check P&L**
1. Portfolio → Performance or P&L
2. Do you see positive profit?
3. If yes: That's your profit (wait for position to close)
4. If no: Maybe the trade went wrong?

Unrealized profit shows in balance after you sell.

---

## "Sent USDC to Wrong Address"

**If You Know the Address**
- Check explorer: See if funds actually arrived
- If yes: Contact that person/wallet owner
- If no: Might have failed (check transaction)

**If You Don't Know**
- **Likely lost permanently**
- Blockchain transactions can't be reversed
- Only recovery: If funds were sent to someone you know

---

## "Used Wrong Bridge**

**Example:** Used Polygon bridge instead of Ethereum bridge.

**Check:**
1. Where did USDC come from? (Polygon, Ethereum, etc.)
2. Which bridge address did you send to?
3. Check blockchain explorer on that source chain
4. Did transaction go through?

If it did: It should have arrived on Somnia (check explorer).

---

## "Think My Wallet Was Hacked"

**Immediate Actions:**
1. Check seed phrase safe (no one has it)
2. Check transaction history (in explorer)
3. If recent unauthorized transactions:
   - Don't use wallet anymore
   - Create new wallet with new seed phrase
   - Transfer any remaining funds out
   - Funds already taken are **gone**

**Prevention:**
- Use hardware wallet
- Never share seed phrase
- Never approve suspicious transactions

---

## "Accidentally Approved a Scam"

**You Approved But No Funds Sent Yet?**
1. Go to etherscan (or Somnia explorer)
2. Find the approval transaction
3. Revoke the approval immediately:
   - Use revoke.cash or similar tool
   - Removes scammer's access
   - Your funds are safe

**Funds Already Sent?**
- Likely lost permanently
- Report to Discord
- Document everything

---

## "Still Can't Find Funds"

**Last Resort Debugging:**
1. Note exact amount you lost
2. Note when you lost it (approximately)
3. Note what wallet address
4. Check blockchain explorer manually
5. Screenshot everything
6. [Join Discord and ask support](https://discord.gg/dreamdex)

**Provide to support:**
- Wallet address
- Amount lost
- When it happened
- What you were doing
- Screenshot of explorer showing transaction

---

## Important Notes

✅ **On-chain transactions are transparent**
- Everything visible in explorer
- Can usually trace what happened

❌ **Blockchain transactions can't be reversed**
- If you sent wrong address: Probably lost
- If scammed: Likely lost
- Prevention is better than recovery

✅ **Most "lost" funds are just hidden**
- Wrong network selected
- Wrong account selected
- Funds locked in trades
- UI not updating

---

**Get help:** [Join Discord #support](https://discord.gg/dreamdex) with details and we'll help trace it.
