# Integration Workflows

## Choose the Integration Path

Use REST API when the product needs:

- backend-driven orchestration
- explicit payload control
- multi-platform clients
- custom dispute, release, or indexing flows

Use `@trustless-work/escrow` when the product needs:

- React-based integration
- typed hooks for escrow operations
- frontend-driven unsigned transaction coordination with wallet signing

Use `@trustless-work/blocks` when the product needs:

- faster integration with prebuilt UI blocks
- less custom frontend work

Default choices unless the user says otherwise:

- prefer development or testnet over mainnet
- prefer REST API for backend-heavy or multi-platform systems
- prefer `@trustless-work/escrow` for React apps that need typed hooks
- start with `single-release` unless milestone payouts are required

## API and Auth Facts

- Mainnet base URL: `https://api.trustlesswork.com`
- Programmatic API use requires an API key.
- Use the auth header `x-api-key`.
- API keys are requested through the BackOffice dApp.
- The user connects a Stellar wallet and signs a message to create a profile.
- The `Use Case` field is required before requesting an API key.
- The user chooses a network when requesting the key.
- The key is shown once and should be copied immediately.

Do not invent or placeholder a supposedly valid key.

## Write Flows

Treat every write flow as a two-stage process:

1. Build or request an unsigned transaction.
2. Sign and submit it with the correct role wallet.

Common write operations:

- deploy escrow
- fund escrow
- change milestone status
- approve milestone
- release funds
- dispute escrow or milestone
- resolve dispute
- update escrow

Rules for write guidance:

- Assume write endpoints return unsigned XDR unless the docs for that endpoint clearly state otherwise.
- Never fabricate an XDR, transaction hash, wallet address, contract ID, or API key.
- Never imply the agent can sign for a wallet.
- Do not recommend mainnet execution by default.
- Require explicit confirmation before any live transaction sequence, especially release, dispute, or resolution.
- Preserve role correctness; the signing wallet depends on the action.

Preferred explanation pattern:

1. Call the deploy or action endpoint and receive unsigned XDR.
2. Sign with the wallet for the required role.
3. Submit the signed XDR through the documented send-transaction flow.
4. Persist or query resulting escrow state as needed.

Keep these layers separate in implementations:

- API client or SDK hook layer
- wallet-signing layer
- transaction submission layer
- post-submit indexing or query layer

## Read and Query Workflows

Safe defaults:

- Prefer helper and query endpoints for inspection, status, balances, and escrow discovery.
- Prefer SDK read hooks when the app already uses the React SDK.
- Use contract ID, signer address, and role-based queries to locate escrows.

Useful patterns:

- `get-escrow-by-contract-ids`
- get escrows by signer
- get escrows by role
- get multiple escrow balance

Important query behavior:

- Some helper endpoints support `validateOnChain=true`, which increases integrity and may increase latency.
- If indexing is disabled or incomplete, track contract IDs and transaction hashes explicitly.

## Delivery Sequence

Recommended build sequence:

1. Choose network and escrow type.
2. Request and store `x-api-key` securely.
3. Define role-to-wallet mapping.
4. Choose REST API, React SDK, or Blocks SDK.
5. Implement escrow initialization flow.
6. Implement funding flow.
7. If using `multi-release`, implement milestone update and approval.
8. Implement release flow.
9. Implement dispute and resolution paths.
10. Add query helpers, indexing, and reconciliation.
11. Test on development or testnet before considering mainnet.

## Ask These Questions Early

Ask these before producing concrete product or integration code when the answer is missing:

- Which network: development/testnet or mainnet?
- Which escrow type: `single-release` or `multi-release`?
- Which asset is being used?
- Which wallet address holds each role?
- Who are the counterparties in the product?
- What event should unlock payout?
- Will the app use REST API, React SDK, or Blocks SDK?
- Does the app need read-only inspection, full write flows, or both?
- Does the product need marketplace UX, procurement UX, or internal workflow UX?
- Does the platform act only as facilitator, or also as signer, fee recipient, or dispute resolver?
- What evidence exists off-chain for approvals or disputes?
- Does the user already have an API key?
- Should escrow state be validated on-chain where supported?

## Safety Guardrails

These rules are mandatory:

- Do not claim custodial control over user funds.
- Do not generate instructions that hide who signs a transaction.
- Do not recommend irreversible actions without an explicit confirmation step.
- Flag dispute resolution, fund release, and mainnet funding as high-risk operations.
- Do not assume a role can sign an action unless the docs support it.
- If an action could change funds movement, restate the required signer and network before proceeding.
- If identifiers are missing, stop and request them instead of guessing.
- Mark product advice as recommendation when it is inferred from platform capabilities rather than directly stated in docs.
