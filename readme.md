# Company Overview
[Loula](https://getloula.com) is tackling cross-border payments and USD shortages for businesses in high-friction, overlooked emerging markets. We're building an end-to-end platform solving their overseas supplier payment, operations, and credit needs through hybrid fiat and on-chain platform.

# Loula Ripple Service (XRPL) - Complete Guide (Cohort 6)
We're expanding our product offering by integrating Ripple and XRPL.

This document explains the XRPL integration in `ripple.service.ts`, covering wallet management, payment processing, fee handling, escrow and DEX-based cross-currency swaps.

---

## Table of Contents

1. [Creating Wallet](#1-creating-wallet)
2. [Getting Wallet Balance](#2-getting-wallet-balance)
3. [Detecting Incoming Transactions (WebSocket)](#3-detecting-incoming-transactions-websocket)
4. [USDC Payment/Withdrawal](#4-usdc-paymentwithdrawal)
5. [XRP Payment/Withdrawal (outXrp Flow)](#5-xrp-paymentwithdrawal-outxrp-flow)

---

## 1. Creating Wallet

### Overview
When an organization requests wallet details for the first time, a new XRPL wallet is automatically created and funded via testnet faucet, then a USDC trustline is established.

### Database Schema

```prisma
model RippleWallet {
  id             String    @id @default(dbgenerated("gen_random_uuid()"))
  organisationId String    @map("organisation_id")
  address        String    @unique
  createdAt      DateTime  @default(now())
  updatedAt      DateTime  @default(now()) @updatedAt
  Organisation   Organisation @relation(fields: [organisationId], references: [id])
}
```

### Code Flow

```typescript
// Service: RippleService.getWalletDetails(organisationId)

// Step 1: Check if wallet exists
const xrpWallet = await this.db.rippleWallet.findFirst({
  where: { organisationId },
});

if (xrpWallet) {
  // Return existing wallet with balance
  const usdcBalance = await this.getUSDCBalance(client, xrpWallet.address);
  return {
    address: xrpWallet.address,
    usdcBalance,
    rlUSDBalance: 0,
  };
}

// Step 2: Create new wallet (fund via testnet)
const mpc = await mpcClient.newWallet();

// Step 3: Save to database
await this.db.rippleWallet.create({
  data: {
    organisationId,
    address: mpc.address,
  },
});

// Step 4: Add to WebSocket monitoring
await this.addAddressToMonitor(wallet.address, organisationId);

// Step 5: Create USDC trustline
const trustTx = {
  TransactionType: 'TrustSet',
  Account: wallet.address,
  LimitAmount: {
    currency: USDC_CURRENCY,
    issuer: USDC_ISSUER,
    value: '10000000',
  },
};

const prepared = await client.autofill(trustTx);
const signed = wallet.sign(prepared);
await client.submitAndWait(signed.tx_blob);
```

### Result
- New XRPL wallet created
- Funded with testnet XRP (~1000 XRP)
- USDC trustline established
- Wallet monitored for incoming transactions
- Stored in `ripple_wallets` table

---

## 2. Getting Wallet Balance

### Overview
Fetches the USDC balance for a given XRPL address by querying account trust lines.

### Code Flow

```typescript
// Service: RippleService.getUSDCBalance(client, address)

// Query account trust lines
const accountLines = await client.request({
  command: 'account_lines',
  account: address,
  ledger_index: 'validated',
});

// Find USDC trust line
const usdcLine = accountLines.result.lines.find(
  (line) => 
    line.currency === USDC_CURRENCY && 
    line.account === USDC_ISSUER
);

// Return balance or 0
return usdcLine ? usdcLine.balance : 0;
```

### Constants

```typescript
const USDC_ISSUER = 'rHuGNhqTG32mfmAvWA8hUyWRLV3tCSwKQt';
const USDC_CURRENCY = '5553444300000000000000000000000000000000'; // "USDC" in hex
```

---

## 3. Detecting Incoming Transactions (WebSocket)

### Overview
Real-time monitoring of all XRPL wallet addresses using WebSocket subscriptions. Automatically detects USDC payments and updates balances.

### Database Schema

```prisma
model XrplTransactionLog {
  id              String   @id @default(dbgenerated("gen_random_uuid()"))
  transactionHash String   @unique
  transactionType String
  account         String
  destination     String?
  amount          Decimal?
  details         Json?
  createdAt       DateTime @default(now())
  
  @@index([account])
  @@index([destination])
  @@index([transactionType])
}
```

### WebSocket Initialization

```typescript
// On module startup (OnModuleInit)
async onModuleInit() {
  if (ENABLE_MONITORING) {
    // Load all addresses from database
    await this.loadMonitoredAddresses();
    
    // Connect to XRPL WebSocket
    await this.connectWebSocket();
  }
}

// Load addresses with organisation mapping
private async loadMonitoredAddresses() {
  const wallets = await this.db.rippleWallet.findMany({
    select: {
      address: true,
      organisationId: true,
    },
  });

  // Build address → organisationId mapping
  this.addressToOrgMap.clear();
  wallets.forEach((wallet) => {
    this.addressToOrgMap.set(wallet.address, wallet.organisationId);
  });
}
```

### WebSocket Connection & Subscription

```typescript
// Connect to XRPL
private async connectWebSocket() {
  this.wsClient = new xrpl.Client(XRPL_SERVER);

  // Event handlers
  this.wsClient.on('connected', async () => {
    await this.subscribeToAccounts();
  });

  this.wsClient.on('transaction', (message) => {
    this.handleWebSocketMessage(message);
  });

  await this.wsClient.connect();
}

// Subscribe to all monitored addresses
private async subscribeToAccounts() {
  const response = await this.wsClient.request({
    command: 'subscribe',
    accounts: Array.from(this.addressToOrgMap.keys()),
  });
}
```

### Message Handling

```typescript
// Handle incoming WebSocket messages
private handleWebSocketMessage(message: any) {
  if (message.type !== 'transaction' || message.validated !== true) {
    return;
  }

  const tx = {
    ...message.tx_json,
    hash: message.hash,
  };
  const meta = message.meta;

  // Filter to only USDC-related transactions
  const isRelevantTransaction = this.isUSDCRelatedTransaction(tx);
  if (!isRelevantTransaction) return;

  // Get organisation IDs
  const senderOrgId = this.addressToOrgMap.get(tx.Account);
  const recipientOrgId = this.addressToOrgMap.get(tx.Destination);

  if (senderOrgId || recipientOrgId) {
    this.processTransaction(tx, meta, senderOrgId, recipientOrgId);
  }
}
```

### Processing USDC Payments

```typescript
// Handle detected USDC payment
private async handleUSDCPaymentTransaction(
  tx: any,
  meta: any,
  senderOrgId?: string,
  recipientOrgId?: string,
) {
  const from = tx.Account;
  const to = tx.Destination;
  const amount = parseFloat(tx.DeliverMax.value);

  // Credit recipient organisation
  if (recipientOrgId) {
    await this.db.$transaction(async (trx) => {
      const org = await this.db.organisation.findUnique({
        where: { id: recipientOrgId },
        select: { WalletAddresses: true, Wallets: true },
      });
      
      const currencies = await this.queries.currencies.listListedCurrenciesByEnvironment(
        CURRENCY_ENVIRONMENT.EVM
      );
      const currency = currencies.find((c) => c.symbol === 'USDC');
      
      // Create wallet transaction (credit)
      const walletTransaction = await trx.walletTransaction.create({
        data: {
          organisationId: recipientOrgId,
          walletId: org.Wallets[0].id,
          walletAddressId: org.WalletAddresses[0].id,
          currencyId: currency.id,
          amount,
          txHash: tx.hash,
          from,
          to,
          type: BLOCKCHAIN_TRANSACTION_TYPE.CREDIT,
          status: BLOCKCHAIN_TRANSACTION_STATUS.COMPLETED,
          createdAt: new Date(),
        },
      });
      
      // Create transaction record
      await trx.transaction.create({
        data: {
          organisationId: recipientOrgId,
          walletTransactionId: walletTransaction.id,
          sourceAmount: amount,
          destinationAmount: amount,
          sourceCurrencyId: currency.id,
          destinationCurrencyId: currency.id,
          processor: PROCESSOR.BLOCKCHAIN,
          type: TRANSACTION_TYPE.CREDIT,
          status: TRANSACTION_STATUS.COMPLETED,
          createdAt: new Date(),
        },
      });
    });
  }
}
```

---

## 4. USDC Payment/Withdrawal

### Overview
Standard USDC withdrawal where fees are deducted and sent to a fee collector, and the net amount is sent to the destination recipient.

### a. XRP Fee Management (Fee Sponsorship)

**Problem:** XRPL requires XRP for transaction fees, but users should only pay USDC.

**Solution:** Central wallet pre-funds sender with exact XRP needed for fees.

```typescript
// Service: RippleService.sendUsdcWithFeeSponsor(wallet, toAddress, amountValue)

const XRPL_FEE_SPONSOR_SEED = process.env.BLOCKCHAIN_XRPL_FEE_SPONSOR_SEED;
const senderWallet = mpcWallet;
const sponsorWallet = xrpl.Wallet.fromSeed(XRPL_FEE_SPONSOR_SEED);

// Check sender's XRP balance
const current = await getXrpBalanceInDrops(senderWallet.address);
const fee = await getEstimatedFeeDrops();
const required = (parseInt(fee, 10) + 100).toString(); // fee + buffer

// Fund if needed
if (parseInt(current, 10) < parseInt(required, 10)) {
  const deficit = (parseInt(required, 10) - parseInt(current, 10)).toString();
  
  const fundingPayment = {
    TransactionType: 'Payment',
    Account: sponsorWallet.address,
    Destination: senderWallet.address,
    Amount: deficit, // XRP in drops
  };
  
  const prepared = await client.autofill(fundingPayment);
  const signed = sponsorWallet.sign(prepared);
  await client.submitAndWait(signed.tx_blob);
}
```

### b. Fee Deduction in USDC

**Flow:** Total fee (platform fee + spread) is sent to fee collector address in USDC.

```typescript
// Calculate total fee
const totalFeeUsdc = new Big(feeToBeCharged).add(spreadFee || 0).toNumber();

// Send fee to fee collector
const feeRes = await this.sendUsdcWithFeeSponsor(
  xrpWallet,
  FEE_COLLECTOR_ADDRESS, // 'rhs1quXui4yVMaEaUZLPAUWsrUk1GKrbxb'
  totalFeeUsdc.toString(),
);
```

### c. Sending Rest to Destination

```typescript
// Send net amount to recipient
const netRes = await this.sendUsdcWithFeeSponsor(
  xrpWallet,
  recipient.metadata['address'],
  amountToBeTransferred.toString(),
);
```

### Complete USDC Payment Transaction

```typescript
// USDC Payment with fee sponsorship
const paymentTx = {
  TransactionType: 'Payment',
  Account: senderWallet.address,
  Destination: toAddress,
  Amount: {
    currency: USDC_CURRENCY,
    issuer: USDC_ISSUER,
    value: amountValue,
  },
};

const preparedPayment = await client.autofill(paymentTx);
const signedPayment = senderWallet.sign(preparedPayment);
const submit = await client.submitAndWait(signedPayment.tx_blob);
```

### Database Records

```typescript
// Create wallet transaction (debit)
const walletTransaction = await tx.walletTransaction.create({
  data: {
    organisationId: user.organisationId,
    userId,
    walletAddressId: walletAddress.id,
    amount: withdrawalInput.amount,
    from: xrpWallet.address,
    to: recipient.metadata['address'],
    currencyId: withdrawalInput.currencyId,
    status: BLOCKCHAIN_TRANSACTION_STATUS.COMPLETED,
    txHash: xrplTxHash,
    walletId: walletCredential.walletId,
    type: BLOCKCHAIN_TRANSACTION_TYPE.DEBIT,
    recipientId: withdrawalInput.recipientId,
  },
});

// Create transaction record
const transaction = await tx.transaction.create({
  data: {
    organisationId: user.organisationId,
    userId: withdrawalInput.userId,
    walletTransactionId: walletTransaction.id,
    sourceCurrencyId: withdrawalInput.currencyId,
    sourceAmount: withdrawalInput.amount,
    destinationCurrencyId: withdrawalInput.currencyId,
    destinationAmount: nativeAmount,
    fee,
    spreadFee,
    spreadPercentage,
    status: TRANSACTION_STATUS.COMPLETED,
    processor: PROCESSOR.BLOCKCHAIN,
    metadata,
    feeData: {
      directPlatformFeeInUSD,
      feeCharged: fee,
      discounted: discountedAmount,
      feePercentage,
      discountPercentage: referralCodeDiscountPercentage,
      chargeType,
    },
    recipientId: withdrawalInput.recipientId,
    type: TRANSACTION_TYPE.DEBIT,
    remarks,
    executedAt: new Date(),
  },
});
```

---

## 5. XRP Payment/Withdrawal (outXrp Flow)

### Overview
When `outXrp: true` is set, the system:
1. Sends full USDC amount to fee collector (synchronous)
2. Converts `amountToBeTransferred` to XRP via DEX and sends to recipient (asynchronous)
3. Uses ESCROW + OFFER pattern for guaranteed delivery

### Exchange Rate
- **Fixed Rate:** 1 XRP = 2.5 USDC
- **Calculation:** XRP amount = USDC amount ÷ 2.5

### Sequence Diagram

```
┌─────────────────────────────────────────────────────────┐
│ 1. Send Full USDC to Fee Collector (Synchronous)       │
│    - Amount: withdrawalInput.amount                     │
│    - From: User's XRPL Wallet                          │
│    - To: rhs1quXui4yVMaEaUZLPAUWsrUk1GKrbxb            │
│    - DB Write: Create walletTransaction + transaction  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 2. Async DEX Conversion (setImmediate)                 │
│    - Amount: amountToBeTransferred                      │
│    - Conversion: USDC → XRP                            │
│    - To: Recipient's XRP Address                       │
└─────────────────────────────────────────────────────────┘
```

---

### a. Creating ESCROW

**Purpose:** We use Escrow to prevent transaction failures on the DEX, ensuring fail-safe supplier payments through supplementary Escrow mechanisms. Lock XRP amount as guarantee. If DEX fails, finish escrow to deliver XRP. If DEX succeeds, cancel escrow. 

```typescript
// Step 1: Calculate target XRP
const targetXrp = (amountUsdc / 2.5).toFixed(6);

// Step 2: Create time-based escrow
const nowUnix = Math.floor(Date.now() / 1000);
const finishAfterUnix = nowUnix + 5;  // Can finish after 5s
const cancelAfterUnix = nowUnix + 7;  // Can cancel after 7s

const escrowCreate = {
  TransactionType: 'EscrowCreate',
  Account: maker.address,
  Destination: destinationXrpAddress,
  Amount: xrpl.xrpToDrops(targetXrp),
  FinishAfter: rippledEpochFromUnix(finishAfterUnix),
  CancelAfter: rippledEpochFromUnix(cancelAfterUnix),
};

const escrowPrepared = await client.autofill(escrowCreate);
const escrowSigned = maker.sign(escrowPrepared);
const escrowRes = await client.submitAndWait(escrowSigned.tx_blob);

// Store escrow identifiers
const escrowOwner = maker.address;
const escrowSeq = escrowPrepared.Sequence;
```

**Helper Function:**
```typescript
function rippledEpochFromUnix(unix: number) {
  return unix - 946684800; // Ripple epoch starts 2000-01-01
}
```

---

### b. Creating OFFER

**Purpose:** Create DEX liquidity by offering to sell XRP for USDC at the fixed rate.

```typescript
// Create DEX offer: Sell targetXrp for amountUsdc USDC
const offer = {
  TransactionType: 'OfferCreate',
  Account: maker.address,
  TakerGets: xrpl.xrpToDrops(targetXrp), // Selling XRP
  TakerPays: {
    currency: USDC_CURRENCY,
    issuer: USDC_ISSUER,
    value: amountUsdc.toString(), // Wants USDC
  },
};

const offerPrepared = await client.autofill(offer);
const offerSigned = maker.sign(offerPrepared);
const offerRes = await client.submitAndWait(offerSigned.tx_blob);

// Store offer sequence for cancellation
const offerSequence = offerPrepared.Sequence;
```

**Offer Direction:**
- **TakerGets:** XRP (what the offer creator is giving/selling)
- **TakerPays:** USDC (what the offer creator wants to receive)
- **Maker:** Must have sufficient XRP balance
- **Trader:** Must have USDC and trustline

---

### c. Payment (Cross-Currency DEX)

**Purpose:** Execute the actual USDC → XRP swap using the DEX offer.

```typescript
// Cross-currency payment (full-fill-or-fail)
const payment = {
  TransactionType: 'Payment',
  Account: trader.address,
  Destination: destinationXrpAddress,
  Amount: xrpl.xrpToDrops(targetXrp), // Exact XRP to receive
  SendMax: {
    currency: USDC_CURRENCY,
    issuer: USDC_ISSUER,
    value: amountUsdc.toString(), // Max USDC to spend
  },
  // No tfPartialPayment flag = full-fill-or-fail
};

const payPrepared = await client.autofill(payment);
const paySigned = trader.sign(payPrepared);
const payRes = await client.submitAndWait(paySigned.tx_blob);

// Check delivered amount
let deliveredXrp = 0;
if (payRes.result.meta.TransactionResult === 'tesSUCCESS') {
  const delivered = payRes.result.meta.delivered_amount;
  deliveredXrp = delivered 
    ? parseFloat(xrpl.dropsToXrp(delivered)) 
    : 0;
}
```

**Payment Modes:**
- **No tfPartialPayment:** Full-fill-or-fail (recipient gets exact `Amount` or transaction fails)
- **With tfPartialPayment:** Allows partial fills (recipient may get less than `Amount`)

---

### d. Cancellation of ESCROW

**When:** After successful DEX payment (delivered exact amount).

**Purpose:** Return escrowed XRP to maker since it's not needed.

```typescript
// If DEX delivered full amount, cancel escrow after CancelAfter
if (deliveredXrp === parseFloat(targetXrp)) {
  // Wait until CancelAfter time
  const deadline = Date.now() + 25_000;
  while (Date.now() < deadline) {
    if (Date.now() >= cancelAfterUnix * 1000) break;
    await sleep(2000);
  }

  // Cancel escrow
  const cancelTx = {
    TransactionType: 'EscrowCancel',
    Account: maker.address,
    Owner: escrowOwner,
    OfferSequence: escrowSeq,
  };
  
  const cancelPrepared = await client.autofill(cancelTx);
  const cancelSigned = maker.sign(cancelPrepared);
  await client.submitAndWait(cancelSigned.tx_blob);
  
  // Funds return to maker
}
```

**Alternative:** If DEX fails (deliveredXrp === 0), finish escrow instead:

```typescript
// If DEX failed, finish escrow to deliver XRP to recipient
if (deliveredXrp === 0) {
  // Wait until FinishAfter time
  const deadline = Date.now() + 15_000;
  while (Date.now() < deadline) {
    if (Date.now() >= finishAfterUnix * 1000) break;
    await sleep(2000);
  }

  // Finish escrow
  const finishTx = {
    TransactionType: 'EscrowFinish',
    Account: maker.address,
    Owner: escrowOwner,
    OfferSequence: escrowSeq,
  };
  
  const finishPrepared = await client.autofill(finishTx);
  const finishSigned = maker.sign(finishPrepared);
  await client.submitAndWait(finishSigned.tx_blob);
  
  // XRP delivered to recipient
  
  // Update DB with escrow tx hash
  await this.db.walletTransaction.update({
    where: { id: walletTransactionId },
    data: { txHash: finishSigned.hash },
  });
}
```

---

### e. Cancellation of OFFER

**When:** After payment completes (success or failure).

**Purpose:** Clean up DEX offer to prevent future unintended matches.

```typescript
// Cancel the DEX offer
if (offerSequence) {
  const cancelOfferTx = {
    TransactionType: 'OfferCancel',
    Account: maker.address,
    OfferSequence: offerSequence,
  };
  
  const cancelOfferPrepared = await client.autofill(cancelOfferTx);
  const cancelOfferSigned = maker.sign(cancelOfferPrepared);
  await client.submitAndWait(cancelOfferSigned.tx_blob);
}
```

---

## Complete outXrp Flow Sequence

### Step-by-Step Execution

```typescript
// STEP 1: Send full USDC to fee collector (Synchronous)
const feeClient = new xrpl.Client(XRPL_SERVER);
await feeClient.connect();

const senderWallet = mpcWallet;
const usdcPayment = {
  TransactionType: 'Payment',
  Account: senderWallet.address,
  Destination: FEE_COLLECTOR_XRP_ADDRESS,
  Amount: {
    currency: USDC_CURRENCY,
    issuer: USDC_ISSUER,
    value: withdrawalInput.amount.toString(),
  },
};

const usdcPrepared = await feeClient.autofill(usdcPayment);
const usdcSigned = senderWallet.sign(usdcPrepared);
const feeTxHash = usdcSigned.hash;
await feeClient.submitAndWait(usdcSigned.tx_blob);

// STEP 2: DB Write (Synchronous)
const { transactionId, walletTransactionId } = await this.db.$transaction(async (tx) => {
  const walletTransaction = await tx.walletTransaction.create({
    data: {
      organisationId: user.organisationId,
      userId: withdrawalInput.userId,
      walletAddressId: walletAddress.id,
      amount: withdrawalInput.amount,
      from: xrpWallet.address,
      to: feeCollectorAddress,
      currencyId: withdrawalInput.currencyId,
      status: BLOCKCHAIN_TRANSACTION_STATUS.COMPLETED,
      txHash: feeTxHash,
      walletId: walletCredential.walletId,
      type: BLOCKCHAIN_TRANSACTION_TYPE.DEBIT,
      recipientId: withdrawalInput.recipientId,
    },
  });
  
  const transaction = await tx.transaction.create({
    data: {
      organisationId: user.organisationId,
      userId: withdrawalInput.userId,
      walletTransactionId: walletTransaction.id,
      sourceCurrencyId: withdrawalInput.currencyId,
      sourceAmount: withdrawalInput.amount,
      destinationCurrencyId: withdrawalInput.currencyId,
      destinationAmount: amountToBeTransferred,
      fee,
      spreadFee,
      spreadPercentage,
      status: TRANSACTION_STATUS.COMPLETED,
      processor: PROCESSOR.BLOCKCHAIN,
      metadata: {
        outXrp: true,
        conversionRate: 2.5,
      },
      feeData: { /* ... */ },
      recipientId: withdrawalInput.recipientId,
      type: TRANSACTION_TYPE.DEBIT,
      remarks,
      executedAt: new Date(),
    },
  });
  
  return {
    transactionId: transaction.transactionId,
    walletTransactionId: walletTransaction.id,
  };
});

// STEP 3: Schedule async DEX swap (Non-blocking)
setImmediate(async () => {
  await this.executeOutXrpFlow({
    walletTransactionId,
    amountToBeTransferred,
    destinationXrpAddress,
    // ... other params
  });
});

// HTTP Response returned immediately after STEP 2
```

### Async DEX Flow (executeOutXrpFlow)

```typescript
// Uses processOutXrpOfferSwapAndSend internally

// 1. OfferCreate (Maker sells XRP for USDC)
// 2. EscrowCreate (Lock XRP as guarantee)
// 3. Payment (Trader pays USDC, gets XRP via DEX)
// 4. Escrow Handling:
//    - Success: EscrowCancel (return XRP to maker)
//    - Failure: EscrowFinish (deliver XRP to recipient)
// 5. OfferCancel (cleanup)
```

---

## Environment Variables Required

```env
# Fee sponsor wallet (pays XRP network fees)
BLOCKCHAIN_XRPL_FEE_SPONSOR_SEED=sEdXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# Market maker wallet (creates DEX offers, holds XRP for outXrp swaps)
BLOCKCHAIN_XRPL_MAKER_SEED=sEdYYYYYYYYYYYYYYYYYYYYYYYYYYYY

# Trader wallet (holds USDC, executes cross-currency payments)
BLOCKCHAIN_XRPL_TRADER_SEED=sEdZZZZZZZZZZZZZZZZZZZZZZZZZZZZ
```

---

## Configuration Constants

```typescript
const XRPL_SERVER = 'wss://s.altnet.rippletest.net:51233'; // Testnet
const USDC_ISSUER = 'rHuGNhqTG32mfmAvWA8hUyWRLV3tCSwKQt';
const USDC_CURRENCY = '5553444300000000000000000000000000000000';
const FEE_COLLECTOR_XRP_ADDRESS = 'rhs1quXui4yVMaEaUZLPAUWsrUk1GKrbxb';

// WebSocket
const RECONNECT_DELAY_MS = 5000;
const MAX_RECONNECT_ATTEMPTS = 10;
const ENABLE_MONITORING = true;
```

---

## Error Handling

### Common Errors

**1. Fee Sponsor Not Configured**
```typescript
if (!XRPL_FEE_SPONSOR_SEED) {
  throw new Error('XRPL fee sponsor seed not configured');
}
```

**2. Insufficient USDC Balance**
```typescript
const walletBalance = await this.getUSDCBalance(client, xrpWallet.address);
if (walletBalance < withdrawalInput.amount) {
  throw new LowTokenBalanceError(currency.symbol);
}
```

**3. Transaction Failed**
```typescript
if (!xrplSuccess) {
  throw new WalletTransactionFailedError();
}
```

**4. DEX Payment Failed**
```typescript
if (result.result.meta.TransactionResult !== 'tesSUCCESS') {
  this.logger.error(`OutXrp Payment failed: ${result.result.meta.TransactionResult}`);
  throw new Error('OutXrp swap payment failed');
}
```

---

## Monitoring & Health Checks

### Get Monitoring Status

```typescript
public getMonitoringStatus() {
  return {
    connected: this.wsClient?.isConnected() ?? false,
    subscribed: this.subscriptionActive,
    monitoredAddresses: this.addressToOrgMap.size,
    reconnectAttempts: this.reconnectAttempts,
  };
}
```

### Get Organisation by Address

```typescript
public getOrganisationIdByAddress(address: string): string | undefined {
  return this.addressToOrgMap.get(address);
}
```

---

## Testing Scripts

### Available Test Scripts in `test-scripts/`

1. **`xrpl-usdc-with-fee-sponsor.js`**
   - USDC transfer with fee sponsorship
   - Fee pool management

2. **`xrpl-websocket-monitor.js`**
   - Real-time WebSocket monitoring
   - Multi-address tracking

3. **`xrpl-cross-currency-payment.js`**
   - Full cross-currency payment examples
   - Path finding and slippage protection

4. **`xrpl-simple-dex-usdc-xrp.js`**
   - Simple DEX offer + payment + escrow
   - Clean example of outXrp flow

5. **`xrpl-usdc-escrow-trigger.js`**
   - XRP escrow as trigger for USDC transfer

6. **`xrpl-usdc-token-escrow.js`**
   - Token escrow (requires TokenEscrow amendment)

---

## Best Practices

### 1. Fee Pool Management
- Pre-fund sender wallets with enough XRP for multiple transactions
- Avoid funding/reclaiming XRP on every transaction
- Maintain minimum XRP balance (e.g., 0.1 XRP = ~8,000 transactions)

### 2. WebSocket Reliability
- Implement automatic reconnection (already done)
- Monitor connection health
- Log all events for audit trail

### 3. DEX Liquidity
- Ensure maker wallet has sufficient XRP for offers
- Create offers before cross-currency payments
- Cancel offers after use to prevent unintended fills

### 4. Escrow Usage
- Use time-based escrow for guarantees
- Set reasonable FinishAfter/CancelAfter windows
- Always clean up (finish or cancel) to avoid locked funds

### 5. Database Integrity
- Always use transactions for atomic DB writes
- Store transaction hashes for audit trail
- Link wallet transactions to main transactions

---

## Troubleshooting

### DEX Payment Fails (tecPATH_DRY)
**Cause:** No liquidity or path available in DEX orderbook.

**Solutions:**
- Ensure maker wallet has sufficient XRP balance
- Verify offer is created and funded
- Check trustlines match (sender, recipient, offer)
- Wait for ledger to close after offer creation

### WebSocket Disconnects
**Cause:** Network issues or server restarts.

**Solutions:**
- Automatic reconnection implemented (up to 10 attempts)
- Check XRPL server status
- Try alternative servers (s1.ripple.com, s2.ripple.com)

### Escrow Stuck
**Cause:** Time conditions not met or wrong sequence.

**Solutions:**
- Wait until FinishAfter before calling EscrowFinish
- Wait until CancelAfter before calling EscrowCancel
- Verify Owner and OfferSequence match

---

## Security Considerations

### 1. Wallet Seeds
- **Never commit seeds to version control**
- Use environment variables
- Rotate seeds periodically
- Use secure key management (AWS Secrets Manager, Vault)

### 2. Fee Sponsor Wallet
- Keep minimum necessary XRP balance
- Monitor for unusual activity
- Set up alerts for large withdrawals

### 3. Rate Limiting
- Implement rate limiting on withdrawal endpoints
- Monitor for suspicious patterns
- Require MFA for large amounts

### 4. Transaction Monitoring
- Log all XRPL transactions
- Set up alerts for failed transactions
- Regular balance reconciliation

---

## API Usage Example

### Withdrawal Request

```typescript
POST /wallet/withdraw

{
  "pin": "user_pin",
  "amount": 100,
  "userId": "uuid",
  "organisationId": "uuid",
  "recipientId": "uuid",
  "currencyId": "uuid",
  "outXrp": true,  // Optional: convert to XRP via DEX
  "purpose": "Payment for services",
  "remarks": "Invoice #12345"
}
```

### Response (Synchronous)

```json
{
  "id": "transaction_id",
  "txHash": "ABCDEF123456...",
  "from": "rSenderAddress...",
  "to": "rhs1quXui4yVMaEaUZLPAUWsrUk1GKrbxb",
  "sourceAmount": 100,
  "destinationAmount": 95,
  "fee": 5,
  "status": "COMPLETED",
  "processor": "BLOCKCHAIN",
  "createdAt": "2025-11-03T..."
}
```

**Note:** For `outXrp: true`, the response returns immediately after USDC is sent to fee collector. DEX swap happens asynchronously in background.

---

## Migration Required

```bash
# Run Prisma migration to add XRP monitoring tables
npx prisma migrate dev --name add_xrpl_monitoring
```

### Migration Includes:
- `ripple_wallets` table updates (lastBalance, lastCheckedAt, unique address)
- `xrpl_transaction_logs` table (audit trail)

---

## References

- [XRPL Documentation](https://xrpl.org/docs.html)
- [xrpl.js Library](https://js.xrpl.org/)
- [Cross-Currency Payments](https://xrpl.org/docs/concepts/payment-types/cross-currency-payments)
- [Escrow](https://xrpl.org/docs/concepts/payment-types/escrow)
- [WebSocket Subscribe](https://xrpl.org/subscribe.html)

---

## Support

For issues or questions:
1. Check logs with `[outXrp]` prefix for DEX flow
2. Verify environment variables are set
3. Ensure wallets are properly funded
4. Check XRPL explorer for transaction details
5. Monitor WebSocket connection status

---

**Last Updated:** November 3, 2025


