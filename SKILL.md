---
name: trustless-work
description: Trustless Work escrow integration guidance for products built on Stellar/Soroban. Use when designing, explaining, or implementing Trustless Work flows, including escrow type selection, role mapping, unsigned XDR generation, wallet signing boundaries, funding, approval, release, dispute handling, and safe testnet-first integration patterns.
---

# Trustless Work

Use this skill to design or implement products that integrate with Trustless Work as escrow infrastructure.

## Follow These Rules

- Treat Trustless Work as escrow infrastructure, not a full product stack.
- Prefer testnet or development environments by default.
- Treat release, dispute, resolution, and mainnet funding as high-risk actions.
- Keep transaction construction separate from wallet signing and broadcast.
- Never imply Trustless Work takes custody of funds or signs on behalf of users.
- Never guess wallet addresses, contract IDs, assets, network, API keys, or signer authority.

## Use This Workflow

1. Identify the transaction pattern and trust problem.
2. Choose `single-release` or `multi-release`.
3. Map every signer role explicitly.
4. Decide which product data stays off-chain.
5. Choose REST API, `@trustless-work/escrow`, or `@trustless-work/blocks`.
6. For any write flow, separate:
   1. request/build unsigned XDR
   2. sign with the required wallet
   3. submit the signed transaction
7. Add query and reconciliation support after write flows are defined.

## Ask For Missing Inputs Before Concrete Write Guidance

Ask for these when they are required and not already provided:

- network
- escrow type
- asset
- wallet address for each role
- payout trigger
- platform fee behavior
- dispute resolver
- integration path
- whether on-chain validation should be used where supported

## Load References As Needed

- Read [references/platform-model.md](references/platform-model.md) for product framing, lifecycle, roles, architecture, and escrow-type selection.
- Read [references/integration-workflows.md](references/integration-workflows.md) for API and SDK choices, write/read workflows, auth facts, build sequence, and safety guardrails.

## Response Pattern

- Keep signer-role ownership explicit in all flows.
- When funds could move, restate the required signer and network before giving steps.
- Mark recommendations as recommendations when they are inferred from platform capabilities rather than directly guaranteed by docs.
