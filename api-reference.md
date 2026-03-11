# API Reference

## Base URLs

| Environment | URL |
|-------------|-----|
| **Testnet** | https://dev.api.trustlesswork.com |
| **Mainnet** | https://api.trustlesswork.com |

## Authentication

All API requests require an API key in the `Authorization` header:

```http
Authorization: Bearer YOUR_API_KEY
```

**Get an API Key**: Contact Trustless Work or use the Backoffice dApp

---

## Core Endpoints

### 1. Create Single-Release Escrow

Creates an escrow with one payout after all milestones approved.

```http
POST /escrow/single-release
```

**Headers:**
```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

**Request Body:**
```json
{
  "engagementId": "order-12345",
  "title": "Website Development",
  "description": "Build marketing website with 3 pages",
  "roles": {
    "approver": "GCLIENT_WALLET...",
    "serviceProvider": "GFREELANCER_WALLET...",
    "releaseSigner": "GPLATFORM_WALLET...",
    "platformAddress": "GPLATFORM_WALLET...",
    "disputeResolver": "GRESOLVER_WALLET...",
    "receiver": "GFREELANCER_WALLET..."
  },
  "amount": 1000,
  "platformFee": 0.5,
  "milestones": [
    {
      "description": "Homepage design",
      "status": "Not Started",
      "approved": false
    },
    {
      "description": "Full deployment",
      "status": "Not Started",
      "approved": false
    }
  ],
  "trustline": {
    "address": "GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5",
    "code": "USDC"
  }
}
```

**Response:**
```json
{
  "success": true,
  "contractId": "CESCROW_ADDRESS...",
  "escrow": {
    "contractId": "CESCROW_ADDRESS...",
    "engagementId": "order-12345",
    "title": "Website Development",
    "balance": 0,
    "status": "created",
    "flags": {
      "disputed": false,
      "released": false,
      "resolved": false
    }
  }
}
```

---

### 2. Create Multi-Release Escrow

Creates an escrow with multiple payouts, one per milestone.

```http
POST /escrow/multi-release
```

**Request Body:**
```json
{
  "engagementId": "grant-456",
  "title": "Research Grant",
  "description": "Funding project in phases",
  "roles": {
    "approver": "GDAO_WALLET...",
    "serviceProvider": "GRESEARCHER_WALLET...",
    "releaseSigner": "GDAO_TREASURY...",
    "platformAddress": "GPLATFORM_WALLET...",
    "disputeResolver": "GDAO_WALLET..."
  },
  "platformFee": 0.5,
  "milestones": [
    {
      "description": "Interim report",
      "amount": 500,
      "status": "Not Started",
      "flags": {
        "approved": false,
        "released": false,
        "disputed": false,
        "resolved": false
      },
      "receiver": "GRESEARCHER_WALLET..."
    },
    {
      "description": "Final report",
      "amount": 500,
      "status": "Not Started",
      "flags": {
        "approved": false,
        "released": false,
        "disputed": false,
        "resolved": false
      },
      "receiver": "GRESEARCHER_WALLET..."
    }
  ],
  "trustline": {
    "address": "GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5",
    "code": "USDC"
  }
}
```

**Response:**
```json
{
  "success": true,
  "contractId": "CESCROW_ADDRESS...",
  "escrow": { /* ... */ },
  "totalAmount": 1000
}
```

---

### 3. Get Escrow Details

Retrieve complete escrow information.

```http
GET /escrow/{escrowId}
```

**Parameters:**
- `escrowId` (path): Contract ID / Escrow address

**Response:**
```json
{
  "contractId": "CESCROW_ADDRESS...",
  "engagementId": "order-12345",
  "title": "Website Development",
  "description": "Build marketing website",
  "balance": 1000,
  "roles": { /* ... */ },
  "milestones": [ /* ... */ ],
  "flags": {
    "disputed": false,
    "released": false,
    "resolved": false
  },
  "createdAt": "2026-03-11T10:00:00Z",
  "updatedAt": "2026-03-11T11:30:00Z"
}
```

---

### 4. Fund Escrow

Deposit funds into the escrow contract.

```http
POST /escrow/{escrowId}/fund
```

**Request Body:**
```json
{
  "amount": 1000,
  "depositorAddress": "GCLIENT_WALLET..."
}
```

**Response:**
```json
{
  "success": true,
  "transactionHash": "TX_HASH...",
  "newBalance": 1000,
  "status": "funded"
}
```

**Note**: This generates a transaction that must be signed by the depositor's wallet (e.g., via Freighter).

---

### 5. Update Milestone Status

Service Provider marks milestone progress.

```http
POST /escrow/{escrowId}/milestone/{milestoneId}/update
```

**Parameters:**
- `escrowId` (path): Contract ID
- `milestoneId` (path): Milestone index (0-based)

**Request Body:**
```json
{
  "status": "Complete",
  "evidence": {
    "url": "https://example.com/deliverable.pdf",
    "description": "Final design with all revisions",
    "timestamp": "2026-03-11T12:00:00Z"
  }
}
```

**Response:**
```json
{
  "success": true,
  "milestone": {
    "id": 0,
    "description": "Homepage design",
    "status": "Complete",
    "approved": false,
    "evidence": { /* ... */ }
  }
}
```

---

### 6. Approve Milestones

Approver validates milestone completion.

```http
POST /escrow/{escrowId}/approve
```

**Request Body (Single-Release):**
```json
{
  "milestones": [0, 1]  // Approve multiple milestones
}
```

**Request Body (Multi-Release):**
```json
{
  "milestoneId": 0  // Approve specific milestone
}
```

**Response:**
```json
{
  "success": true,
  "approvedMilestones": [0, 1],
  "readyForRelease": true
}
```

---

### 7. Release Funds

Release Signer executes payout.

```http
POST /escrow/{escrowId}/release
```

**Request Body (Single-Release):**
```json
{
  "releaseAll": true
}
```

**Request Body (Multi-Release):**
```json
{
  "milestoneId": 0
}
```

**Response:**
```json
{
  "success": true,
  "transactionHash": "TX_HASH...",
  "amountReleased": 992,
  "platformFee": 5,
  "protocolFee": 3,
  "receiver": "GFREELANCER_WALLET..."
}
```

---

### 8. Raise Dispute

Any authorized party can raise a dispute.

```http
POST /escrow/{escrowId}/dispute
```

**Request Body:**
```json
{
  "reason": "Work not completed as agreed",
  "evidence": "Screenshots, communication logs",
  "requestedAction": "Full refund to client"
}
```

**Response:**
```json
{
  "success": true,
  "disputeId": "DISPUTE_123",
  "status": "disputed",
  "flags": {
    "disputed": true,
    "released": false,
    "resolved": false
  }
}
```

---

### 9. Resolve Dispute

Dispute Resolver arbitrates and executes decision.

```http
POST /escrow/{escrowId}/dispute/{disputeId}/resolve
```

**Request Body (Full Refund):**
```json
{
  "action": "refund",
  "percentage": 100,
  "recipient": "GCLIENT_WALLET..."
}
```

**Request Body (Split):**
```json
{
  "action": "split",
  "distributions": [
    { "recipient": "GFREELANCER_WALLET...", "percentage": 60 },
    { "recipient": "GCLIENT_WALLET...", "percentage": 40 }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "transactionHash": "TX_HASH...",
  "resolution": "split",
  "distributions": [ /* ... */ ],
  "flags": {
    "disputed": true,
    "released": true,
    "resolved": true
  }
}
```

---

### 10. List Escrows

Query escrows by various filters.

```http
GET /escrows
```

**Query Parameters:**
- `engagementId` (optional): Filter by engagement ID
- `status` (optional): Filter by status (`created`, `funded`, `released`, `disputed`)
- `role` (optional): Filter by role address
- `limit` (optional): Results per page (default: 20)
- `offset` (optional): Pagination offset

**Example:**
```http
GET /escrows?status=funded&limit=10
```

**Response:**
```json
{
  "success": true,
  "total": 42,
  "escrows": [
    {
      "contractId": "CESCROW1...",
      "engagementId": "order-123",
      "title": "Website Dev",
      "balance": 1000,
      "status": "funded"
    },
    // ...
  ]
}
```

---

## Error Responses

All errors follow this format:

```json
{
  "success": false,
  "error": {
    "code": "INVALID_ROLE",
    "message": "Approver address does not have required trustline",
    "details": {
      "address": "GINVALID...",
      "requiredTrustline": "GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5"
    }
  }
}
```

**Common Error Codes:**
- `INVALID_ROLE`: Role address invalid or missing trustline
- `INSUFFICIENT_BALANCE`: Escrow balance too low for release
- `UNAUTHORIZED`: API key invalid or missing permissions
- `MILESTONE_NOT_APPROVED`: Cannot release unapproved milestone
- `ESCROW_ALREADY_RELEASED`: Cannot modify released escrow
- `DISPUTE_ACTIVE`: Cannot release while dispute is active

---

## Rate Limits

| Tier | Requests/Minute | Requests/Day |
|------|-----------------|--------------|
| Free | 60 | 5,000 |
| Pro | 300 | 50,000 |
| Enterprise | Custom | Custom |

**Rate limit headers:**
```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1678550400
```

---

## Webhooks (Coming Soon)

Subscribe to escrow events:
- `escrow.created`
- `escrow.funded`
- `milestone.updated`
- `milestone.approved`
- `escrow.released`
- `dispute.raised`
- `dispute.resolved`

---

## SDK Usage

### JavaScript/TypeScript
```bash
npm install @trustless-work/sdk
```

```typescript
import { TrustlessWorkSDK } from '@trustless-work/sdk';

const sdk = new TrustlessWorkSDK({
  apiKey: 'YOUR_API_KEY',
  network: 'testnet' // or 'mainnet'
});

// Create escrow
const escrow = await sdk.escrow.createSingleRelease({
  engagementId: 'order-123',
  title: 'Website Development',
  // ...
});

// Fund escrow
await sdk.escrow.fund(escrow.contractId, {
  amount: 1000,
  depositorAddress: 'GCLIENT...'
});
```

### React Hooks
```bash
npm install @trustless-work/react-sdk
```

```tsx
import { useCreateEscrow, useFundEscrow } from '@trustless-work/react-sdk';

function CreateEscrowForm() {
  const { createEscrow, loading } = useCreateEscrow();

  const handleSubmit = async () => {
    const escrow = await createEscrow({
      type: 'single-release',
      // ...
    });
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

---

## Swagger Documentation

Interactive API documentation with try-it-now functionality:

- **Testnet**: https://dev.api.trustlesswork.com/docs
- **Mainnet**: https://api.trustlesswork.com/docs

---

## Next Steps

- See [examples.md](examples.md) for complete integration examples
- See [lifecycle-guide.md](lifecycle-guide.md) for when to call each endpoint
- Test on Testnet before going to Mainnet
