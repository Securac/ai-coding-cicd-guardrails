# Dev.to draft

**Title:** A practical CI/CD guardrails starter kit for teams using AI coding agents

**Tags:** `devops`, `security`, `ai`, `kubernetes`

AI coding agents increase the pace of change. The hard part for an engineering team is making sure those changes use the same review, security and release controls as any other contribution.

We put together a small, open-source starter kit to make that work easier:

- `AGENTS.md` and `CLAUDE.md` workflow templates;
- a GitHub Actions example that deploys into a temporary KinD cluster;
- a concise CI/CD evidence checklist covering NIS2 and ISO/IEC 27001 considerations.

The workflow is a starting point. It uses read-only repository permissions, pinned actions and no production credentials. You still need to adapt its deployment and test steps to your service, and the checklist is not a compliance determination.

**Get the starter kit:** https://github.com/securac/ai-coding-cicd-guardrails

The background and design choices are in our articles: [CI/CD Guardrails for Enterprise AI Coding](https://www.securac.cz/en/news/cicd-guardrails-enterprise-ai-coding) and [CI/CD Security Principles](https://www.securac.cz/en/news/cicd-security-principles).

Disclosure: I work with Securac, which maintains this repository. Feedback and pull requests are welcome.
