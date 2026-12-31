# github-logger

Composite GitHub Actions that collect GitHub installation metadata into a flat store: repositories, insights, events, traffic, stats, workflow runs, and indexes.

These actions request a GitHub App installation token through OIDC. The workflow needs `id-token: write`. Tokens stay in the job environment and are not written to outputs.

## Use

```yaml
- uses: gh-x-ops/github-logger/window@main
- id: repositories
  uses: gh-x-ops/github-logger/repositories@main
  with:
    app-id: ${{ env.APP_ID }}
    installation-id: ${{ matrix.installation_id }}
- uses: gh-x-ops/github-logger/insights@main
  with:
    app-id: ${{ env.APP_ID }}
    installation-id: ${{ matrix.installation_id }}
    repositories: ${{ steps.repositories.outputs.repositories }}
```

Pin a commit SHA in production workflows.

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

People are stored by id. Bot actor names stay readable. Folder and path inputs must stay inside the workspace.
