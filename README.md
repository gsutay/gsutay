# Hi, I'm Gene Sutay 👋

**GitHub Enterprise platform & security engineering · Technical Program Manager · Founder/CTO**

I help engineering organizations run GitHub Enterprise Cloud securely at scale: replacing personal
access tokens with short-lived, least-privilege credentials, rolling out guardrails without
breaking developer flow, and turning security policy into tooling that teams adopt on their own.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-gene--sutay-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gene-sutay/)

## Featured projects

| Project | What it does | What it shows |
|---|---|---|
| **[github-app-ci-auth](https://github.com/gsutay/github-app-ci-auth)** | Replaces PATs in GitHub Actions CI with per-team, read-only GitHub Apps: a composite action plus a one-command onboarding script | Least privilege enforced in code, fail-closed token scope checks, keys that never touch disk, self-service rollout across an enterprise's CI teams |
| **[gh-cli-oauth-setup](https://github.com/gsutay/gh-cli-oauth-setup)** | Moves developers from PATs to expiring GitHub CLI OAuth in the OS keyring on Linux, macOS and Windows, and proves private-repo access | Cross-platform engineering, credential-safe logging, honest validation, reproducible and attested releases |
| **[detect-secrets-enterprise](https://github.com/gsutay/detect-secrets-enterprise)** | Rolls out secret scanning with detect-secrets across a GitHub Enterprise: a hash-locked, one-command developer setup for Linux, macOS and Windows, plus the phased rollout playbook | Measured noise reduction that also closes a detection gap, supply-chain locked installs, enforcement designed around rulesets with a pause switch |
| **[repo-stats](https://github.com/gsutay/repo-stats)** | Archives GitHub traffic beyond the 14-day window and renders usage stats and badges | Dogfooding the GitHub App pattern on my own account |

Each repository is documented for people *and* AI coding agents (`AGENTS.md`, decision logs,
architecture notes), so you can clone it and adapt it to your organization with an assistant.

## Focus areas

- GitHub Enterprise Cloud / Server administration: organizations, rulesets, Actions policy, GitHub Apps
- Identity and secrets: PAT elimination, OAuth, GitHub App tokens, secret scanning rollouts
- Software supply chain: SHA-pinned actions, build provenance attestations, Dependabot
- Program delivery: phased rollouts with dry runs, undo paths and clear engineer communications
- AI-assisted engineering with Claude Code and other coding agents

## Usage of my public tools

Live stats, including clone and view history: **[gsutay/repo-stats](https://github.com/gsutay/repo-stats)**
