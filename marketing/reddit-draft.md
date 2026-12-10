# Reddit discussion draft

**Suggested title:** How are you testing AI-generated changes in an isolated CI environment?

AI coding agents are increasing the number of small changes teams need to review. We have been working on ways to keep those changes inside the same CI/CD security controls as everyone else's code.

We published a small starter kit with two agent instruction templates, a GitHub Actions example using a temporary KinD cluster, and a short evidence checklist for CI/CD reviews:

https://github.com/securac/ai-coding-cicd-guardrails

It is only a starting point: the workflow needs adapting to each repository, and the checklist does not determine NIS2 or ISO/IEC 27001 compliance. We are especially interested in feedback on safely handling untrusted pull request code, evidence retention, and which checks teams find useful in a disposable Kubernetes cluster.

Disclosure: I work with Securac, which maintains the repository. Please adapt the title and wording to the target community's rules; do not cross-post without checking them.
