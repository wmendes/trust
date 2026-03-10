# Trustless Work Skill

`trustless-work` is a skill package for AI coding agents that need to design, explain, or implement Trustless Work escrow integrations on Stellar/Soroban.

## What This Skill Covers

- escrow type selection: `single-release` vs `multi-release`
- signer role mapping
- separation of unsigned XDR construction from wallet signing
- funding, approval, release, dispute, and resolution workflows
- safe testnet-first integration guidance

## Repository Layout

```text
.
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── integration-workflows.md
│   └── platform-model.md
└── README.md
```

## Install

Once this repository is on GitHub, users can install it with one of these commands:

```bash
# single-skill repository shorthand
npx skills add <owner>/trust

# explicit GitHub URL
npx skills add https://github.com/<owner>/trust
```

If the repository name differs from the skill name, installation can still target the skill explicitly:

```bash
npx skills add <owner>/<repo> --skill trustless-work
```

## Skill Entry Point

The root [SKILL.md](./SKILL.md) is the installable skill definition. Detailed guidance lives in:

- [references/platform-model.md](./references/platform-model.md)
- [references/integration-workflows.md](./references/integration-workflows.md)

## Publish Notes

To be discoverable through the open skills ecosystem:

1. Push this repository to a public GitHub repository.
2. Ensure `SKILL.md` remains at the repository root.
3. Submit the GitHub repository URL to a skill directory importer such as `https://agentskill.sh/submit` if automatic indexing is not yet visible.

## License

No license file is included yet. Add one if you want explicit reuse terms for public distribution.
