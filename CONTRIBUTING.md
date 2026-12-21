# Git workflow

How changes are made in this repository.

## Branches

- `main` always holds finished, reviewed work.
- Every change starts on its own branch and comes back through a pull request.

| Branch | Use |
| --- | --- |
| `feat/<topic>-<project>` | A new project, e.g. `feat/docker-nginx-static-site` |
| `docs/<topic>-<subject>` | Notes, write-ups, diagrams |
| `fix/<topic>-<subject>` | A correction to existing work |
| `chore/<subject>` | Repository setup and housekeeping |

## Commit messages

Format based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>(<scope>): <summary>

<body: what changed and why, wrapped at 72 characters>
```

- **type**: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`
- **scope**: the topic or area, e.g. `docker`, `bonus-notes`, `repo`
- **summary**: imperative mood ("add", not "added"), lower case, no full stop, 50 characters or fewer
- **body**: optional; explain why, not how

Examples:

```
feat(docker): add nginx static site with read-only bind mount
docs(docker): record port conflict and fix in project journal
fix(bonus-notes): correct port order on env vars page
chore(repo): add commit message template
```

## Each commit

- One logical change per commit.
- Commands and screenshots come from real runs, committed on the day they were made.
- No secrets, tokens, IP addresses or personal data. `.gitignore` blocks common secret files.
- A local pre-commit check scans staged changes before every commit.

## Pull requests

- Title follows the commit format.
- Description: what changed, why, and how it was checked.
- Merged after review.
