---
title: Bridge Issues
description: Solutions to USDC bridge problems
---

# Bridge Issues

## Bridge Takes Too Long

**Problem:** Bridge has been pending for 30+ minutes.

**Solution:**
1. Check blockchain explorer (Somnia explorer)
2. Paste wallet address
3. If transaction shows: It went through, just slow
4. If not showing: May have failed
5. Check wallet balance on receiving side
6. If received: Great, wait for UI to update
7. If not received: Contact bridge support

---

## Bridge Shows Error

**Problem:** Bridge gives error message.

**Solution:**
1. Note the exact error message
2. Refresh page
3. Try again
4. If same error:
   - Check amount (not too small, not too large)
   - Check you have gas on source chain
   - Try smaller amount
   - Try different time

---

## Bridge Won't Connect Wallet

**Problem:** Can't connect wallet to bridge.

**Solution:**
1. Make sure you're on source blockchain (e.g., Ethereum for ETH bridge)
2. Check wallet is connected
3. Disconnect and reconnect wallet
4. Try different browser
5. Try different wallet (MetaMask vs WalletConnect)

---

## Bridged USDC But Don't See It

**Problem:** Bridge said success but USDC doesn't show in wallet.

**Solution:**
1. Check you're on Somnia network in wallet
2. If not on Somnia: Switch network in MetaMask
3. Add USDC token to wallet if needed:
   - MetaMask → Import tokens
   - Contract: [USDC Somnia address]
   - USDC should appear
4. If still not showing: Wait 5 minutes and refresh
5. If still missing: Check explorer (did it actually arrive?)

---

## "Insufficient Liquidity"

**Problem:** Bridge says not enough liquidity.

**Solution:**
1. Amount is too large for bridge to handle
2. Try smaller amount
3. Bridge one portion, wait, bridge another
4. Or try different time when more liquidity available

---

## "Slippage Too High"

**Problem:** Slippage error on bridge.

**Solution:**
1. Price movement during bridge transaction
2. Decrease amount
3. Wait for prices to stabilize
4. Try during less volatile time
5. Increase slippage tolerance if option exists

---

## Accidentally Sent Wrong Token

**Problem:** Sent wrong token to bridge (not USDC).

**Solution:**
1. If sent to wrong bridge: **May be lost**
2. Check contract address matched before sending
3. If it's your mistake: Contact bridge support (unlikely to recover)
4. Always test with small amount first

---

## Bridge Fee is Too High

**Problem:** Bridge fee costs more than expected.

**Solution:**
1. Bridge fees vary by network
2. Ethereum → Somnia is cheaper
3. Polygon → Somnia is very cheap
4. Try Polygon bridge instead
5. Or wait for network congestion to decrease

---

## Received Wrapped Token

**Problem:** Got wrapped USDC instead of actual USDC.

**Solution:**
1. Some bridges deliver wrapped versions
2. Check token address
3. If wrapped: Unwrap to actual USDC
4. Or use elsewhere (some DEXs accept wrapped)
5. Or re-bridge to get actual USDC

---

## Double Bridged Accidentally

**Problem:** Clicked bridge twice, now seeing two transactions.

**Solution:**
1. Don't panic
2. Both should arrive
3. Check blockchain explorer
4. Both transactions should show
5. Both amounts will arrive on Somnia
6. You can then combine in wallet

---

## Can't Withdraw from Bridge

**Problem:** Received USDC on Somnia but can't send back.

**Solution:**
1. Check you have USDC on Somnia (not Ethereum)
2. Try sending small amount first
3. May need small USDC amount for gas
4. Approve token if first time
5. Try different bridge if available

---

**Still stuck?** [Discord support](https://discord.gg/dreamdex) can help trace the transaction.
