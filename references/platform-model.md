# Platform Model

## What Trustless Work Is

Trustless Work is Escrow-as-a-Service for stablecoin escrow on Stellar using Soroban smart contracts.

Key properties:

- Escrows are non-custodial.
- The product drives escrow workflows through the REST API or SDKs.
- Most write flows return an unsigned XDR.
- The XDR must be signed client-side by the wallet that holds the correct role.
- Do not describe Trustless Work as taking custody of funds or signing for users.

Core escrow types:

- `single-release`: one payout after the full approval path completes.
- `multi-release`: milestone-based payouts, approvals, disputes, and releases.

## Product Positioning

Position Trustless Work as escrow infrastructure, not as the whole product.

Use this framing:

- Trustless Work solves trust, payout control, approval, and dispute flows for service transactions.
- It fits products that need programmable escrow with explicit signer roles.
- It is not the product layer for identity, discovery, CRM, messaging, invoicing, or internal operations.

Keep these responsibilities outside Trustless Work:

- user identity and profiles
- organization or contractor management
- project, job, or contract authoring UX
- milestone authoring and editing UX
- messaging and evidence collection
- notifications and escalation flows
- dashboards and analytics
- admin, support, and reconciliation tooling
- tax, accounting, CRM, ERP, or invoicing systems

## Escrow Lifecycle

Use this lifecycle when explaining or implementing flows:

1. Initiation
2. Funding
3. Milestone updates
4. Approval
5. Release
6. Optional dispute and resolution path

Lifecycle rules:

- Initiation defines roles, terms, fees, trustline details, and escrow type.
- Funding makes the escrow live.
- Service providers usually mark milestones complete.
- Approvers validate milestone completion or dispute it.
- Release signers authorize payout when conditions are satisfied.
- Receivers are the destination of released funds.
- Dispute resolvers decide contested outcomes.

## Roles

Model signer roles explicitly.

Primary roles:

- `serviceProvider`: delivers work, can update milestone status, can raise disputes
- `approver`: validates completion, can raise disputes
- `releaseSigner`: authorizes fund release
- `receiver`: final payout destination
- `disputeResolver`: resolves disputes and can redirect funds
- `platformAddress`: may update escrow details before funding and receives platform fees when configured

Rules:

- Do not collapse roles unless the user explicitly wants that design.
- Do not infer signing authority from business labels alone.
- Ask which wallet address holds each role before generating payloads or step-by-step write flows.

## Reference Architecture

Default architecture:

- Product frontend owns onboarding, profile UX, contract/job creation, milestone review, wallet connection, transaction confirmation, status views, and notifications.
- Wallet/signing layer owns wallet connection, XDR review/signing, and signer-role separation.
- Product backend owns business entities, access control, API key management, orchestration, reconciliation, and admin/support tooling.
- Trustless Work owns escrow contract execution, role-gated transaction logic, lifecycle transitions, and helper/query endpoints.

Product responsibilities around the escrow layer:

- map product objects to escrow identifiers
- store contract IDs, signer relationships, and transaction references
- decide when to rely on helper queries versus on-chain validation

## Product Templates

Use these as recommendations, not fixed prescriptions.

### Milestone-Based Freelancer or Agency Escrow

- Recommended escrow type: `multi-release`
- Typical mapping: client as `approver` and often `releaseSigner`; freelancer as `serviceProvider` and `receiver`; platform optionally as `disputeResolver` and `platformAddress`
- On-chain: escrow terms, milestone state, approvals, releases, disputes
- Off-chain: brief, deliverables, chat, revision history, evidence

### B2B Procurement or Vendor Deliverables

- Recommended escrow type: `single-release` for simple jobs, `multi-release` for staged delivery
- Typical mapping: vendor as `serviceProvider` and `receiver`; buyer or procurement lead as `approver`; finance or treasury as `releaseSigner`; optional third party or platform as `disputeResolver`
- On-chain: funding commitment, delivery or milestone status, approval, release
- Off-chain: purchase orders, invoice references, compliance checks, delivery evidence

### Services Marketplace

- Recommended escrow type: `single-release` for simple bookings, `multi-release` for longer engagements
- Typical mapping: seller as `serviceProvider` and often `receiver`; buyer as `approver`; buyer or platform as `releaseSigner`; platform as `disputeResolver` and `platformAddress`
- On-chain: escrow creation, funding, release, dispute state
- Off-chain: matching, reputation, messaging, moderation, support

### Managed Platform Escrow

- Recommended escrow type: usually `multi-release`
- Typical mapping: operator as `serviceProvider`; enterprise customer as `approver`; platform or treasury as `releaseSigner`; platform ops or neutral reviewer as `disputeResolver`; platform as `platformAddress`
- On-chain: escrow state machine, platform fee capture
- Off-chain: enterprise approvals, SLA management, compliance review, support playbooks

## Single vs Multi-Release

Default heuristics:

- Use `single-release` for one-shot jobs, fixed deliverables, and simple payout rules.
- Use `multi-release` for phased work, recurring approvals, partial payout schedules, and milestone disputes.

Recommend `single-release` when:

- there is one acceptance event
- the product wants minimal workflow complexity
- partial releases are not needed

Recommend `multi-release` when:

- work is delivered in stages
- approvals happen more than once
- payout is earned incrementally
- dispute risk exists at milestone level rather than only at final settlement

## Design Decisions To Lock Early

Resolve these before suggesting concrete implementation details:

- escrow type
- approval authority
- release authority
- dispute resolver
- milestone count and structure
- when funds are considered committed
- whether the platform collects fees
- which product records mirror on-chain state
- which actions are self-serve versus operator-assisted
