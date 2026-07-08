# Security Policy

## Reporting a vulnerability

If you find a security issue in this repository, please report it privately before opening a public issue.

Include:

- a clear description of the problem
- affected files or installation paths
- reproduction steps
- expected impact
- any suggested mitigation

If the issue is about unsafe agent behavior, prompt injection handling, or a risky instruction pattern in `SKILL.md`, include the exact prompt or scenario if you can share it safely.

## Scope

Relevant reports include:

- installation guidance that could cause unsafe filesystem behavior
- metadata or packaging mistakes that mislead runtimes
- prompt or skill wording that meaningfully increases unsafe, dishonest, or fabricated behavior

## Response expectations

The maintainer will try to:

- acknowledge the report promptly
- reproduce the issue
- decide whether a private patch is needed before public disclosure
- publish a fix or mitigation note when appropriate
