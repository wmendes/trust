# Roles Reference - Complete Permissions Guide

## Overview

Every Trustless Work escrow is **role-based**. Only addresses with assigned roles can perform specific actions. Understanding roles is critical for correct escrow configuration.

---

## The 6 Core Roles

### 1. Service Provider

**Purpose**: Delivers the product, service, or outcome defined in the escrow.

**Can Perform:**
- ✅ Change milestone status
- ✅ Add evidence or proof of delivery
- ✅ Raise a dispute

**Cannot Perform:**
- ❌ Approve milestones
- ❌ Release funds
- ❌ Resolve disputes
- ❌ Modify escrow configuration

**Example Addresses:**
- Freelancer wallet delivering work
- Company updating crowdfunding milestones
- Contractor marking construction phases complete
- Researcher submitting deliverables

**Code Example:**
```json
{
  "roles": {
    "serviceProvider": "GSERVICE_PROVIDER_PUBLIC_KEY_HERE"
  }
}
```

---

### 2. Approver

**Purpose**: Validates that milestones have been completed satisfactorily.

**Can Perform:**
- ✅ Sign approval of milestones
- ✅ Raise a dispute if work is unsatisfactory

**Cannot Perform:**
- ❌ Mark milestones complete
- ❌ Release funds (only approves)
- ❌ Resolve disputes
- ❌ Modify escrow configuration

**Example Addresses:**
- Buyer approving freelancer's deliverable
- DAO voters approving grant milestones
- Host approving checkout in rental deposit
- Platform approving crowdfunding campaign milestones
- Client validating contractor work

**Code Example:**
```json
{
  "roles": {
    "approver": "GAPPROVER_PUBLIC_KEY_HERE"
  }
}
```

**Note**: Approver ≠ Release Signer. Approval is validation; release is execution.

---

### 3. Release Signer

**Purpose**: Triggers the actual release of funds once approvals are in place.

**Can Perform:**
- ✅ Release funds after all milestones approved (Single-Release)
- ✅ Release funds for each approved milestone (Multi-Release)
- ✅ Raise a dispute if there's disagreement at release stage

**Cannot Perform:**
- ❌ Approve milestones (only executes release)
- ❌ Mark milestones complete
- ❌ Resolve disputes
- ❌ Modify escrow after funding

**Example Addresses:**
- Platform address executing automatic releases
- Escrow service triggering payouts
- DAO treasury executing approved payments
- Smart contract executing conditional releases

**Code Example:**
```json
{
  "roles": {
    "releaseSigner": "GRELEASE_SIGNER_PUBLIC_KEY_HERE"
  }
}
```

**Common Pattern**: Often the same as `platformAddress` for marketplace platforms.

---

### 4. Receiver

**Purpose**: The end destination of funds.

**Can Perform:**
- ✅ Receive funds once release is triggered

**Cannot Perform:**
- ❌ Everything else (passive role)

**Example Addresses:**
- Freelancer wallet receiving payment
- Company receiving milestone-based funding
- Tourist receiving deposit back after checkout
- Grant recipient receiving disbursement

**Code Example:**

**Single-Release:**
```json
{
  "roles": {
    "receiver": "GRECEIVER_PUBLIC_KEY_HERE"
  }
}
```

**Multi-Release** (can vary per milestone):
```json
{
  "milestones": [
    {
      "description": "Phase 1",
      "amount": 500,
      "receiver": "GRECEIVER_1_PUBLIC_KEY"
    },
    {
      "description": "Phase 2",
      "amount": 500,
      "receiver": "GRECEIVER_2_PUBLIC_KEY"  // Different receiver!
    }
  ]
}
```

**Note**: In Multi-Release, each milestone can have a different receiver.

---

### 5. Dispute Resolver

**Purpose**: Steps in when parties disagree.

**Can Perform:**
- ✅ Resolve disputes by redirecting funds
- ✅ Adjust milestone pricing
- ✅ Cancel escrow and return funds
- ✅ Split funds between parties
- ✅ Update milestone details during dispute

**Cannot Perform:**
- ❌ Act when no dispute is raised
- ❌ Modify escrow without dispute context

**Example Addresses:**
- Platform arbitration team
- Independent arbitrator
- DAO governance contract
- Mediator service
- Court-appointed escrow agent

**Code Example:**
```json
{
  "roles": {
    "disputeResolver": "GDISPUTE_RESOLVER_PUBLIC_KEY"
  }
}
```

**Dispute Actions:**
- Return 100% to client (work not delivered)
- Return 100% to service provider (client unreasonable)
- Split funds (e.g., 60% provider, 40% client)
- Adjust milestone amounts and continue

---

### 6. Platform Address

**Purpose**: Represents the platform itself.

**Can Perform:**
- ✅ Collect platform fees automatically (on release)
- ✅ Update escrow details **while escrow has not been funded**
- ✅ Adjust milestones, roles, amounts before funding

**Cannot Perform:**
- ❌ Modify escrow after funding
- ❌ Release funds (unless also `releaseSigner`)
- ❌ Approve milestones (unless also `approver`)

**Example Addresses:**
- Marketplace platform wallet
- Crowdfunding platform treasury
- SaaS application receiving service fees

**Code Example:**
```json
{
  "roles": {
    "platformAddress": "GPLATFORM_PUBLIC_KEY"
  },
  "platformFee": 0.5  // 0.5% goes to platformAddress
}
```

**Fee Distribution:**
- **Trustless Work Protocol**: 0.3% (automatic)
- **Platform Fee**: Configurable % (goes to this address)
- **Service Provider**: Remaining amount

**Example**: $1,000 escrow, 0.5% platform fee
- Platform: $5
- Protocol: $3
- Service Provider: $992

---

## Roles That Play No Role

### Issuer
- The address that created/deployed the escrow contract
- **Has no powers** over the contract after creation
- Just the deployer

### Depositor
- Anyone who sends funds to the escrow
- Every transaction is indexed, but depositors have no special permissions
- Anyone can fund an escrow (if not restricted)

### Observer (Coming Soon)
- Addresses that want to track an escrow
- No permissions, just indexed as observers
- Useful for auditing and monitoring

---

## Role Interaction Flow

```
┌─────────────────┐
│ Service Provider│──── Marks milestone complete
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Approver     │──── Validates & approves
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Release Signer  │──── Executes payout
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Receiver     │──── Receives funds
└─────────────────┘

          │ (if dispute)
          ▼
┌─────────────────┐
│Dispute Resolver │──── Re-routes funds
└─────────────────┘

Platform Address ──── Takes fee on release
```

---

## Role Assignment Patterns

### Pattern 1: Marketplace Escrow
```json
{
  "roles": {
    "approver": "GBUYER_WALLET",           // Buyer validates
    "serviceProvider": "GSELLER_WALLET",    // Seller delivers
    "releaseSigner": "GPLATFORM_WALLET",    // Platform releases
    "platformAddress": "GPLATFORM_WALLET",  // Same as release signer
    "disputeResolver": "GPLATFORM_WALLET",  // Platform arbitrates
    "receiver": "GSELLER_WALLET"            // Seller receives
  }
}
```

### Pattern 2: Freelance Platform
```json
{
  "roles": {
    "approver": "GCLIENT_WALLET",
    "serviceProvider": "GFREELANCER_WALLET",
    "releaseSigner": "GPLATFORM_WALLET",
    "platformAddress": "GPLATFORM_WALLET",
    "disputeResolver": "GARBITRATOR_WALLET",  // Third-party arbitrator
    "receiver": "GFREELANCER_WALLET"
  }
}
```

### Pattern 3: DAO Grant
```json
{
  "roles": {
    "approver": "GDAO_MULTISIG",           // DAO votes approve
    "serviceProvider": "GCONTRIBUTOR_WALLET",
    "releaseSigner": "GDAO_TREASURY",       // Treasury executes
    "platformAddress": "GGRANT_PLATFORM",   // Grant platform
    "disputeResolver": "GDAO_MULTISIG",     // DAO resolves disputes
    "receiver": "GCONTRIBUTOR_WALLET"
  }
}
```

### Pattern 4: Security Deposit (Rental)
```json
{
  "roles": {
    "approver": "GHOST_WALLET",            // Host approves checkout
    "serviceProvider": "GGUEST_WALLET",    // Guest is "provider" of clean checkout
    "releaseSigner": "GPLATFORM_WALLET",
    "platformAddress": "GPLATFORM_WALLET",
    "disputeResolver": "GPLATFORM_WALLET",
    "receiver": "GGUEST_WALLET"            // Deposit returned to guest
  }
}
```

---

## Multi-Role Addresses

**Can one address have multiple roles?**
✅ **Yes!** The same wallet can hold multiple roles.

**Example**: Platform as Release Signer + Dispute Resolver
```json
{
  "roles": {
    "approver": "GCLIENT",
    "serviceProvider": "GFREELANCER",
    "releaseSigner": "GPLATFORM",
    "platformAddress": "GPLATFORM",      // Same
    "disputeResolver": "GPLATFORM",      // Same
    "receiver": "GFREELANCER"
  }
}
```

**Common Combinations:**
- `platformAddress` + `releaseSigner` + `disputeResolver` (centralized platform)
- `approver` + `receiver` (buyer approves, buyer receives refund)
- `serviceProvider` + `receiver` (typical seller setup)

---

## Security Considerations

### Role Separation
**Best Practice**: Separate critical roles when possible
- ✅ Different addresses for Approver vs Release Signer
- ✅ Independent Dispute Resolver (not platform)
- ⚠️ Platform controlling all roles = centralization risk

### Trustline Requirements
**CRITICAL**: All role addresses must have the trustline enabled
- Without trustline for USDC → transaction fails
- Check all addresses before escrow creation
- Test on testnet first

### Key Management
- Secure private keys for all role addresses
- Use hardware wallets for high-value escrows
- Consider multisig for Platform Address and Dispute Resolver

---

## Next Steps

- See [lifecycle-guide.md](lifecycle-guide.md) to understand when each role acts
- See [examples.md](examples.md) for complete role configuration examples
- Review [escrow-types.md](escrow-types.md) for type-specific role behaviors
