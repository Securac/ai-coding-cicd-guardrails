# CI/CD Security Audit Checklist

Use this one-page checklist to guide an internal review and collect evidence. Mark an item **N/A** only with a recorded rationale and risk owner.

## Scope, ownership and risk

- [ ] Have we documented whether the organisation, service and relevant systems are in NIS2 scope under applicable national law? **Evidence:** scope decision, legal register, accountable owner.
- [ ] Are CI/CD assets, trust boundaries, threats and risk treatments included in the information security risk process? **Evidence:** risk assessment, treatment plan, approved exceptions.
- [ ] Are responsibilities for pipeline ownership, security review, release approval and incident response assigned? Where NIS2 applies, do management bodies approve and oversee cybersecurity risk measures? **Evidence:** roles, policy, decisions and escalation contacts.

## Source, pipeline and supply chain

- [ ] Are workflow definitions, build scripts, infrastructure and deployment configuration protected by review and access controls?
- [ ] Are branch rules, required checks, code ownership and merge permissions documented and enforced?
- [ ] Do jobs use least-privilege tokens and short-lived credentials where supported? Are secrets withheld from untrusted pull request code?
- [ ] Is strong authentication used for source control, CI administration and production deployment? Are signing keys and sensitive build artifacts protected?
- [ ] Are runners isolated by trust level, cleaned after use and restricted from unnecessary network access?
- [ ] Are third-party actions, dependencies, build images and artifacts pinned or locked, reviewed and updated through a controlled process?
- [ ] Do builds produce and retain relevant test, scan, SBOM and provenance records? Are signatures and provenance checked before deployment where used?
- [ ] Are security findings triaged with owners, severity thresholds, remediation deadlines and an approved exception process?

## Release, operations and evidence

- [ ] Are production environments protected by scoped deployment identities, environment restrictions and human approval where risk or policy requires it?
- [ ] Are separation of duties and emergency changes addressed in the release process?
- [ ] Are deployments monitored, rollback or recovery procedures defined, and significant changes tested?
- [ ] Are access, pipeline changes, approvals, deployments and failures logged? Are retention, access and sensitive data in logs and artifacts controlled?
- [ ] Are incident handling, vulnerability management and relevant continuity/recovery procedures connected to the delivery process?
- [ ] Can a sample release be traced from request and source commit through reviews, checks, artifact, approval and deployment?

## Evidence and follow-up

For each item, record **owner, evidence location, result, gap, risk rating, remediation owner and target date**. Link the evidence to the relevant risk, policy, control and review record.

**Standards context:** NIS2 Article 21 requires appropriate and proportionate cybersecurity risk-management measures from entities in scope; this checklist is not a scope determination or compliance test. For ISO/IEC 27001:2022, relate applicable evidence to the organisation's ISMS scope, risk treatment, operational controls and Statement of Applicability. The organisation and auditor determine applicability and conformity.

References: [NIS2 Directive (EU) 2022/2555, Article 21](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng) · [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) · [GitHub Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use).

*Prepared by Securac as a practical review aid. It is not legal advice and does not replace a formal audit or organisation-specific assessment.*
