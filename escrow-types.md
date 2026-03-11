# Escrow Types - Single-Release vs Multi-Release

## Overview

Trustless Work supports two escrow types, each optimized for different workflows.

## Single-Release Escrow

### Description
Holds funds until **all milestones** are completed and approved. Entire amount released in **one payout**.

### Structure
```json
{
  "amount": 1000,  // Total amount, paid once
  "milestones": [
    { "description": "...", "approved": false },
    { "description": "...", "approved": false }
  ],
  "flags": {
    "disputed": false,
    "released": false,
    "resolved": false
  }
}
```

### How It Works
1. **Deposit**: Funds locked upfront
2. **Milestone Completion**: Service Provider marks each milestone done
3. **Approval**: Approver validates all milestones
4. **Release**: Once ALL milestones approved → full amount released to Receiver

### Use Cases
✅ **Best for:**
- Freelance projects with staged checkpoints
- Simple deliverables (design, content, development)
- Security deposits (rentals, bookings)
- One-off jobs with verification steps
- E-commerce escrow with inspection periods

❌ **Not ideal for:**
- Long-term projects needing interim payments
- Grant programs with staged funding
- Projects where service provider needs cash flow

### Example Scenario
**Freelance Website Development**
- Client deposits $1,000 USDC
- Milestones: "Wireframe", "Design", "Development", "Launch"
- Freelancer marks each milestone as complete
- Client approves all milestones
- Platform releases full $1,000 to freelancer (minus fees)

### Advantages
- Simple structure
- Clear "all or nothing" logic
- Lower transaction costs (one release)
- Easy to understand for users

### Considerations
- Service provider must wait until all work is done to get paid
- No partial payments if project is partially complete
- Higher risk for service provider on long projects

---

## Multi-Release Escrow

### Description
Releases funds **incrementally** as each milestone is completed and approved. Each milestone has its own payout.

### Structure
```json
{
  "platformFee": 0.5,
  "milestones": [
    {
      "description": "...",
      "amount": 500,  // Milestone-specific amount
      "flags": {
        "approved": false,
        "released": false,
        "disputed": false,
        "resolved": false
      },
      "receiver": "G...ADDRESS"
    },
    {
      "description": "...",
      "amount": 500,
      "flags": { /* ... */ },
      "receiver": "G...ADDRESS"
    }
  ]
}
```

### How It Works
1. **Deposit**: Total amount locked upfront (sum of all milestone amounts)
2. **Milestone Completion**: Service Provider marks milestone #1 done
3. **Approval**: Approver validates milestone #1
4. **Partial Release**: Milestone #1 amount released to Receiver
5. **Repeat**: Continue for each milestone independently

### Use Cases
✅ **Best for:**
- Grant programs with staged funding
- Long-term projects with interim payments
- Multi-phase development (MVP → Beta → Production)
- Research projects with periodic deliverables
- Construction/renovation with milestone payments
- Crowdfunding with conditional unlocks

❌ **Not ideal for:**
- Simple one-off transactions
- Projects where work quality can only be assessed at the end
- High-frequency microtransactions

### Example Scenario
**DAO Research Grant**
- DAO deposits $2,000 USDC total
- Milestone 1: "Literature Review" ($500)
- Milestone 2: "Prototype" ($750)
- Milestone 3: "Final Report" ($750)
- Researcher completes Milestone 1
- DAO approves → $500 released immediately
- Work continues on Milestone 2...

### Advantages
- Staged payments reduce risk for both parties
- Service provider gets paid as work progresses
- Funder can evaluate quality before next payment
- Flexibility to adjust later milestones
- Better cash flow for service providers

### Considerations
- More complex structure
- Higher gas costs (multiple releases)
- Each milestone needs individual tracking
- Can have different receivers per milestone

---

## Comparison Matrix

| Aspect | Single-Release | Multi-Release |
|--------|---------------|---------------|
| **Payouts** | One, after all milestones | One per milestone |
| **Amount Structure** | Top-level `amount` field | `amount` per milestone |
| **Flags** | Top-level (escrow-wide) | Per milestone + top-level |
| **Complexity** | Lower | Higher |
| **Gas Costs** | Lower (one release) | Higher (multiple releases) |
| **Service Provider Risk** | Higher (wait for all work) | Lower (get paid as you go) |
| **Funder Control** | All-or-nothing | Stage-by-stage |
| **Ideal Project Length** | Short-term | Long-term |
| **Receiver** | Single receiver | Can vary per milestone |

---

## Decision Guide

### Choose **Single-Release** if:
- ✅ Project is straightforward and short-term
- ✅ Work quality can only be judged at completion
- ✅ All parties comfortable with one final payment
- ✅ Minimizing transaction costs is important
- ✅ Simple escrow logic is preferred

### Choose **Multi-Release** if:
- ✅ Project has clear, separable phases
- ✅ Service provider needs interim payments
- ✅ Funder wants to evaluate quality progressively
- ✅ Project duration is long (weeks/months)
- ✅ Risk mitigation through staged payments is valuable
- ✅ Different receivers for different milestones

---

## API Endpoints

### Create Single-Release
```
POST /escrow/single-release
```

### Create Multi-Release
```
POST /escrow/multi-release
```

Both types share the same endpoints for:
- Funding: `POST /escrow/{escrowId}/fund`
- Milestone updates: `POST /escrow/{escrowId}/milestone/{milestoneId}/update`
- Approval: `POST /escrow/{escrowId}/approve`
- Release: `POST /escrow/{escrowId}/release`
- Disputes: `POST /escrow/{escrowId}/dispute`

---

## Next Steps

1. Identify your use case
2. Choose the appropriate escrow type
3. Design your milestone structure
4. See [examples.md](examples.md) for code samples
5. Review [lifecycle-guide.md](lifecycle-guide.md) for the full flow
