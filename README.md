# github-logger

Composite GitHub Actions that collect GitHub installation metadata into a flat store: repositories, insights, events, traffic, stats, workflow runs, and indexes.

These actions request a GitHub App installation token through OIDC. The workflow needs `id-token: write`. Tokens are masked. The token endpoint and audience must be allowlisted https origins, and redirects are refused.

## Use

Pin each action to a full commit SHA.

```yaml
- uses: gh-x-ops/github-logger/window@8ee3a6f3230eda6fc050b963af8a41e645a0d652
- id: repositories
  uses: gh-x-ops/github-logger/repositories@8ee3a6f3230eda6fc050b963af8a41e645a0d652
  with:
    app-id: ${{ env.APP_ID }}
    installation-id: ${{ matrix.installation_id }}
- uses: gh-x-ops/github-logger/insights@8ee3a6f3230eda6fc050b963af8a41e645a0d652
  with:
    app-id: ${{ env.APP_ID }}
    installation-id: ${{ matrix.installation_id }}
    repositories: ${{ steps.repositories.outputs.repositories }}
```

## Actions

| Action | What it writes |
| --- | --- |
| `window` | Reads `window.min` / `window.max` from `.git-store.yaml` |
| `repositories` | Installation repository list |
| `insights` | `github-orgs/{orgId}/insights/` |
| `events` | `github-repos/{repoId}/events.jsonl` |
| `traffic` | `github-repos/{repoId}/traffic.jsonl` |
| `commit-activity` | `github-repos/{repoId}/commit-activity.jsonl` |
| `code-frequency` | `github-repos/{repoId}/code-frequency.jsonl` |
| `contributors` | `github-repos/{repoId}/contributors.jsonl` |
| `participation` | `github-repos/{repoId}/participation.jsonl` |
| `punch-card` | `github-repos/{repoId}/punch-card.jsonl` |
| `forks` | `github-repos/{repoId}/forks.jsonl` |
| `runs` | `github-workflows/` with secrets masked in logs |
| `index-repos` | org and repo `index.json` files |
| `index-ids` | repo and org ids on `index.json` |
| `index-audit` | `github-repos/{repoId}/audit.jsonl` |
| `migrate-layout` | Moves a flat insights/events checkout into the id layout |
| `flat` | Local commit only; does not push |

`token` and `nodejs` are internal helpers used by the collectors.

People are stored by id. Bot actor names stay readable. Folder, source, and secret-file inputs must stay inside the workspace. Repository and organization ids used in paths must be numeric.
