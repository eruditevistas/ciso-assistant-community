# Erudite fork — house rules

This is `eruditevistas/ciso-assistant-community`, a fork of `intuitem/ciso-assistant-community`. It exists for **one purpose**: authoring contributions that flow upstream as PRs. We do not ship from this fork to customers; we do not run modified images.

## Non-negotiables

1. **Never modify, copy from, or take derivative work from `enterprise/`.** That directory is licensed under the Intuitem Commercial License (see `enterprise/LICENSE.md`). Fork hygiene CI (TODO) will reject PRs that touch this path.
2. **Never carry long-lived private modifications.** AGPL-3 §13 requires that any modification we serve to users over a network be made publicly available. Customer-specific overlays go in our `agentic-stack` runtime (separate repo, Postgres-backed), never on this fork.
3. **All contribution branches are short-lived.** Branch → author → upstream PR → branch deleted on merge. We do not maintain a permanent divergence from upstream `main`.
4. **Sign the CLA when prompted on first PR.** Read the bot-delivered text, record it in `agentic-stack/docs/legal/CISO_ASSISTANT_LEGAL_POSTURE.md`, decide before signing.

## Branch convention

| Branch prefix | Purpose |
|---|---|
| `feature/` | New framework YAML or feature work intended for upstream PR |
| `fix/` | Bug fixes intended for upstream PR |
| `chore/erudite-` | Erudite-internal hygiene (this file, CODEOWNERS, etc.) — NOT upstreamed |

The `chore/erudite-*` prefix is the only acceptable long-lived divergence and only for fork-internal governance files.

## How to start a contribution

```bash
git fetch upstream
git checkout -b feature/<short-name> upstream/main
# work
git push origin feature/<short-name>
gh pr create --repo intuitem/ciso-assistant-community --base main --head eruditevistas:feature/<short-name>
```

## Reference

- Erudite legal posture: `agentic-stack/docs/legal/CISO_ASSISTANT_LEGAL_POSTURE.md`
- Writeback architecture: `agentic-stack/docs/COMPLIANCE_WRITEBACK_ARCHITECTURE.md`
