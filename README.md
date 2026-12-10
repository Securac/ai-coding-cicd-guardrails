# AI Coding + CI/CD Guardrails Starter Kit

Practical starting points for teams introducing AI coding agents into an established software delivery process. This repository contains:

- starter `AGENTS.md` and `CLAUDE.md` instruction templates;
- a GitHub Actions example that creates a temporary KinD cluster for pull request testing;
- a concise NIS2 and ISO/IEC 27001 CI/CD audit checklist.

These materials are examples to adapt to your architecture, risk assessment and applicable requirements. They do not establish compliance or replace a legal assessment, a formal audit, or review of your production environment.

## Contents

| Path | Purpose |
| --- | --- |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Repository instructions template for AI coding agents |
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | Equivalent starter template for Claude Code |
| [`.github/workflows/kind-ci.yml`](.github/workflows/kind-ci.yml) | Pull request workflow using a temporary Kubernetes in Docker cluster |
| [`.ci/kind-config.yaml`](.ci/kind-config.yaml) | KinD cluster configuration used by the workflow |
| [`docs/CI-CD-AUDIT-CHECKLIST.md`](docs/CI-CD-AUDIT-CHECKLIST.md) | One-page review checklist with evidence prompts |
| [`marketing/devto-draft.md`](marketing/devto-draft.md) | Draft Dev.to article |
| [`marketing/reddit-draft.md`](marketing/reddit-draft.md) | Draft Reddit discussion |

## Use the templates

1. Copy the relevant instruction template to the root of your repository.
2. Replace the bracketed project-specific details and remove rules your tools or organisation cannot enforce.
3. Enforce security-critical requirements with repository rules, scoped identities, workflow permissions and deployment controls. Instruction files guide agents; they are not a security boundary.
4. Review changes to agent instructions as you would other security-sensitive configuration.

## Adapt the KinD workflow

The workflow uses GitHub-hosted Ubuntu runners, read-only repository permissions, actions pinned to full commit SHAs, and no production credentials. The KinD action cleans up its cluster after the job; the hosted runner is also short-lived.

Before enabling it as a required check, adapt the chart path, values file and test command to your repository. Add a Helm chart at `./chart`, CI values at `.ci/ci-values.yaml`, a test script at `./scripts/e2e-and-policy-tests.sh`, and have the script write reports under `reports/`, or change the workflow to match your project. Review the action source and SHA pins before adopting them, and keep pins current through a reviewed update process.

The example does not connect to production, use production data, configure cloud identities, or provide a production-equivalent Kubernetes environment. Use synthetic or sanitised test data. Treat test reports as potentially sensitive and set access and retention to your policy.

## Checklist use

Use the checklist to organise an internal review and collect evidence. NIS2 applicability depends on the entity, sector and national implementation. ISO/IEC 27001 audits assess the organisation's ISMS and applicable controls, including its Statement of Applicability; a CI/CD checklist alone cannot determine conformity.

## Further reading

- [NIS2 Directive (EU) 2022/2555, Article 21](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng)
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- [GitHub Actions secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
- Securac: [CI/CD Guardrails for Enterprise AI Coding](https://www.securac.cz/en/news/cicd-guardrails-enterprise-ai-coding)
- Securac: [CI/CD Security Principles](https://www.securac.cz/en/news/cicd-security-principles)
- Securac: [Bezpečné AI kódování v podniku](https://www.securac.cz/cs/news/bezpecne-ai-kodovani-v-podniku-ci-cd)
- Securac: [Osm principů bezpečnosti CI/CD pipeline](https://www.securac.cz/cs/news/ci-cd-bezpecnostni-principy)

For security and software delivery consulting, visit [securac.cz](https://www.securac.cz/).

## License

The original materials in this repository are available under the MIT License. External standards and linked documentation remain the property of their respective publishers.
