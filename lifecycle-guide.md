# Escrow Lifecycle Guide

## Overview

The escrow lifecycle is the structured flow of actions that secure a transaction. Understanding each phase helps you build robust integrations.

---

## Lifecycle Phases

```
┌──────────────┐
│  INITIATION  │ Define roles, amounts, milestones
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   FUNDING    │ Lock assets in escrow
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  MILESTONE   │ Service Provider marks progress
│   UPDATES    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   APPROVAL   │ Approver validates work
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   RELEASE    │ Release Signer executes payout
└──────────────┘

       │ (if dispute at any phase)
       ▼
┌──────────────┐
│   DISPUTE    │ Dispute Resolver arbitrates
│  RESOLUTION  │
└──────────────┘
```

---

## Phase 1: Initiation

**What happens**: Define the escrow structure before any money moves.

### Key Actions
1. ✅ Assign roles to specific addresses
2. ✅ Define milestones and amounts
3. ✅ Set platform fee percentage
4. ✅ Select trustline (asset/token)
5. ✅ Set engagement ID for tracking
6. ✅ Deploy escrow contract on-chain

### Who Acts
- **Platform** or **Issuer**: Creates the escrow

### What's Produced
- ✅ Escrow ID (contract address)
- ✅ Complete escrow schema
- ✅ Empty balance (not funded yet)

### API Endpoint
```http
POST /escrow/single-release
POST /escrow/multi-release
```

### Example Request (Single-Release)
```json
{
  "engagementId": "order-12345",
  "title": "Website Development",
  "description": "Build marketing website with 3 pages",
  "roles": {
    "approver": "GCLIENT123...",
    "serviceProvider": "GFREELANCER456...",
    "releaseSigner": "GPLATFORM789...",
    "platformAddress": "GPLATFORM789...",
    "disputeResolver": "GRESOLVER012...",
    "receiver": "GFREELANCER456..."
  },
  "amount": 1000,
  "platformFee": 0.5,
  "milestones": [
    { "description": "Homepage design", "status": "Not Started", "approved": false },
    { "description": "Full deployment", "status": "Not Started", "approved": false }
  ],
  "trustline": {
    "address": "GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5"
  }
}
```

### Response
```json
{
  "contractId": "CESCROW_ADDRESS_ABC123...",
  "status": "created",
  "balance": 0
}
```

### Critical Requirements
⚠️ **All role addresses must have the trustline enabled**
⚠️ **Cannot modify roles after funding**
⚠️ **Platform Address can update config only before funding**

### Validation Checklist
- [ ] All addresses are valid Stellar public keys (start with G)
- [ ] All addresses have trustline for selected asset
- [ ] Milestone descriptions are clear and measurable
- [ ] Platform fee is reasonable (typically 0.5% - 5%)
- [ ] Engagement ID is unique in your system

---

## Phase 2: Funding

**What happens**: Assets are locked in the escrow contract.

### Key Actions
1. ✅ Deposit funds to Escrow ID (contract address)
2. ✅ Funds are locked and held by smart contract
3. ✅ Deposit event is emitted on-chain
4. ✅ Balance updates to reflect deposit

### Who Acts
- **Anyone** with the asset and trustline
- Typically: Client, Buyer, Funder, or Platform

### Funding Methods

#### Method 1: Direct Deposit (Any Wallet)
Send funds directly to the Escrow ID using any Stellar wallet.
- ✅ Universal compatibility
- ⚠️ May not trigger indexation events
- Use for: Manual deposits, testing

#### Method 2: API Endpoint (Recommended)
```http
POST /escrow/{escrowId}/fund
```

- ✅ Emits deposit event for tracking
- ✅ Better for dashboards and analytics
- ✅ Works with connected wallets (Freighter)
- Use for: Production integrations

### Example: Fund with API
```javascript
// Using Trustless Work API
const response = await fetch(`https://api.trustlesswork.com/escrow/${escrowId}/fund`, {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    amount: 1000,
    depositorAddress: 'GCLIENT_WALLET...'
  })
});
```

### What Gets Locked
- **Single-Release**: Total `amount` defined at top level
- **Multi-Release**: Sum of all milestone `amount` values

### Balance States
- **Fully Funded**: `balance >= target amount`
- **Partially Funded**: `balance < target amount`
- **Overfunded**: `balance > target amount` (extra deposits)

### Wallet Compatibility
✅ **Recommended**: Freighter (non-custodial)
✅ **Supported**: Any Stellar wallet with trustline
❌ **Not Supported**: Some custodial exchanges (e.g., Binance) can't send to contract addresses

### After Funding
- ✅ Escrow is now **active**
- ✅ Roles are **locked** (cannot be changed)
- ✅ Milestone tracking can begin
- ⚠️ Platform Address can no longer modify config

### Verification
Check escrow status:
- **Escrow Viewer**: https://viewer.trustlesswork.com
- **Stellar Expert**: https://stellar.expert
- **API**: `GET /escrow/{escrowId}`

---

## Phase 3: Milestone Updates

**What happens**: Service Provider marks milestones as complete.

### Key Actions
1. ✅ Service Provider completes work
2. ✅ Service Provider marks milestone as "Complete"
3. ✅ (Optional) Add evidence/proof of delivery
4. ✅ Status update is recorded on-chain

### Who Acts
- **Service Provider**: Only address with this role

### API Endpoint
```http
POST /escrow/{escrowId}/milestone/{milestoneId}/update
```

### Example Request
```json
{
  "status": "Complete",
  "evidence": {
    "url": "https://example.com/deliverable.pdf",
    "description": "Final homepage design with all revisions",
    "timestamp": "2026-03-11T10:30:00Z"
  }
}
```

### Status Values
Milestone status is **flexible** - use whatever makes sense for your workflow:
- "Not Started", "In Progress", "Complete", "Pending Review"
- "Submitted", "Ready for Approval", "Done"
- Custom values work too

### Evidence (Optional)
Can include:
- URLs to deliverables
- IPFS hashes
- Document links
- Screenshots
- Descriptions

### Multiple Milestone Updates
For escrows with multiple milestones:
- Service Provider marks each milestone separately
- Can update in any order (unless platform enforces sequential)
- Each update is independent

### Approver Visibility
Once marked complete, the Approver can:
- View the milestone status
- Review evidence provided
- Decide whether to approve or dispute

### Important Notes
⚠️ **Marking complete ≠ Approval**
- Service Provider says "I'm done"
- Approver must validate separately

⚠️ **Cannot update status after release**
- Once funds released, milestone is locked

---

## Phase 4: Approval

**What happens**: Approver validates that work meets requirements.

### Key Actions
1. ✅ Approver reviews milestone completion
2. ✅ Approver verifies evidence
3. ✅ Approver signs approval transaction
4. ✅ Milestone marked as `approved: true`

### Who Acts
- **Approver**: Only address with this role

### API Endpoint
```http
POST /escrow/{escrowId}/approve
```

### Example Request (Single-Release)
```json
{
  "milestones": [0, 1]  // Approve milestones by index
}
```

### Example Request (Multi-Release)
```json
{
  "milestoneId": 0  // Approve specific milestone
}
```

### Approval Logic

#### Single-Release Escrow
- **All milestones** must be approved before release
- Cannot release if any milestone is unapproved
- Approval is "all or nothing"

#### Multi-Release Escrow
- Each milestone approved independently
- Can release funds milestone-by-milestone
- No need to wait for other milestones

### Rejection (Dispute)
If work is unsatisfactory, Approver can:
❌ Refuse to approve
🚨 **Raise a dispute** (see Dispute Resolution phase)

### After Approval
- ✅ Milestone flagged as approved
- ✅ Escrow ready for release (if all conditions met)
- ✅ Release Signer can now act

---

## Phase 5: Release

**What happens**: Release Signer executes the payout.

### Key Actions
1. ✅ Release Signer verifies approvals
2. ✅ Release Signer signs release transaction
3. ✅ Funds transferred to Receiver
4. ✅ Platform fee sent to Platform Address
5. ✅ Trustless Work protocol fee deducted (0.3%)

### Who Acts
- **Release Signer**: Only address with this role

### API Endpoint
```http
POST /escrow/{escrowId}/release
```

### Release Logic

#### Single-Release
```json
{
  "releaseAll": true
}
```
- Requires: All milestones approved
- Sends: Entire amount to Receiver (minus fees)
- One transaction, one payout

#### Multi-Release
```json
{
  "milestoneId": 0
}
```
- Requires: Specific milestone approved
- Sends: That milestone's amount to its Receiver
- Multiple transactions possible

### Fee Distribution

**Example**: $1,000 escrow, 0.5% platform fee

```
Total Locked:     $1,000.00
Platform Fee:       $5.00 (0.5%)
Protocol Fee:       $3.00 (0.3%)
───────────────────────────
To Receiver:      $992.00
```

### Fee Recipients
- **Platform Fee** → `platformAddress`
- **Protocol Fee** → Trustless Work treasury (automatic)

### After Release
- ✅ Funds delivered to Receiver(s)
- ✅ Escrow marked as `released: true`
- ✅ Cannot reverse (immutable)
- ✅ Milestone locked (no further updates)

### Verification
- Check Receiver's wallet balance
- View transaction on Stellar Expert
- Query escrow status via API

---

## Phase 6: Dispute Resolution (Optional)

**What happens**: Dispute Resolver arbitrates conflicts.

### When Disputes Occur
Any of these parties can raise a dispute:
- 🚨 Service Provider (work done but not approved)
- 🚨 Approver (work unsatisfactory)
- 🚨 Release Signer (disagreement on payout)

### Who Acts
- **Dispute Resolver**: Only address with this role

### API Endpoint
```http
POST /escrow/{escrowId}/dispute
```

### Raise Dispute Example
```json
{
  "reason": "Client unresponsive after delivery",
  "evidence": "Multiple emails sent, no response for 14 days",
  "requestedAction": "Release full payment to service provider"
}
```

### Dispute Resolution Actions

#### 1. Full Refund to Client
```json
{
  "action": "refund",
  "percentage": 100,
  "recipient": "GCLIENT_WALLET..."
}
```

#### 2. Full Payment to Service Provider
```json
{
  "action": "release",
  "percentage": 100,
  "recipient": "GFREELANCER_WALLET..."
}
```

#### 3. Split Payment
```json
{
  "action": "split",
  "distributions": [
    { "recipient": "GFREELANCER_WALLET...", "percentage": 60 },
    { "recipient": "GCLIENT_WALLET...", "percentage": 40 }
  ]
}
```

#### 4. Adjust Milestone Amounts
```json
{
  "action": "adjust",
  "milestones": [
    { "id": 0, "newAmount": 600 },
    { "id": 1, "newAmount": 400 }
  ]
}
```

#### 5. Cancel Escrow
```json
{
  "action": "cancel",
  "refundTo": "GCLIENT_WALLET..."
}
```

### After Resolution
- ✅ Escrow marked as `resolved: true`
- ✅ Funds distributed per resolver's decision
- ✅ Dispute cannot be reopened
- ✅ All parties notified

### Best Practices
1. **Clear Terms**: Define dispute process upfront
2. **Independent Resolver**: Use third-party arbitrator when possible
3. **Evidence**: Collect proof of work and communication
4. **Timeliness**: Set response deadlines in escrow description

---

## Lifecycle State Flags

### Top-Level Flags (All Escrows)
```json
{
  "flags": {
    "disputed": false,    // Dispute raised?
    "released": false,    // Funds released?
    "resolved": false     // Dispute resolved?
  }
}
```

### Milestone Flags (Multi-Release Only)
```json
{
  "milestones": [
    {
      "flags": {
        "approved": true,
        "released": true,
        "disputed": false,
        "resolved": false
      }
    }
  ]
}
```

---

## Complete Lifecycle Example

### Freelance Website Project

**Initiation**
- Client creates Single-Release escrow
- 2 milestones: "Design" + "Development"
- Amount: $1,000 USDC
- Platform fee: 0.5%

**Funding**
- Client deposits $1,000 USDC
- Escrow balance: $1,000
- Status: Active

**Milestone Updates**
- Freelancer marks "Design" complete (adds Figma link)
- Freelancer marks "Development" complete (adds live site URL)

**Approval**
- Client reviews both milestones
- Client approves both

**Release**
- Platform (Release Signer) releases funds
- Freelancer receives: $992 ($1,000 - $5 platform fee - $3 protocol fee)
- Status: Released

**Outcome**
- ✅ Project complete
- ✅ Payment delivered
- ✅ Everyone happy

### Alternative: Dispute Scenario

**Milestone Updates**
- Freelancer marks "Design" complete
- Freelancer marks "Development" complete

**Approval (Goes Wrong)**
- Client reviews milestones
- Client unhappy with development quality
- Client raises dispute

**Dispute Resolution**
- Dispute Resolver reviews evidence
- Decides: Design was good (50%), development poor (0%)
- Resolves: 50% to freelancer ($500), 50% refund to client ($500)

**Outcome**
- ✅ Fair split based on evidence
- ✅ Dispute resolved on-chain
- ✅ Funds distributed per resolver decision

---

## Next Steps

- See [roles-reference.md](roles-reference.md) for who does what
- See [examples.md](examples.md) for complete code flows
- See [api-reference.md](api-reference.md) for endpoint details
