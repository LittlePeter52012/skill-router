# Security Policy

## Scope

`skill-router` (`skrt`) is a local-first CLI tool that indexes local `SKILL.md` directories and optionally calls user-configured embedding APIs (such as Gemini or OpenAI) for semantic reranking.

- API keys are configured locally by the user and must never be committed to this repository.
- By default, local keyword matching works without sending queries to external services when no API key is configured.

## Reporting a Vulnerability

If you discover a security vulnerability (such as path traversal during skill indexing, command injection, or credential leakage), please report it privately via GitHub Security Advisories on `LittlePeter52012/skill-router` rather than opening a public issue.
