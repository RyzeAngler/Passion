# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and this project follows Semantic Versioning.

## [0.1.0] - 2026-07-08

### Added

- Initial public release of `Passion.skill` as an open-source behavioral Agent Skill for LLM agents.
- Defines calm, verification-first agent behavior for difficult, long-running, error-prone, unsafe, or emotionally tense tasks.
- Adds disciplined persistence patterns for mistake recovery, tool failures, missing information, complex workflows, and pressure to skip verification.
- Adds an encouragement model where positive feedback reinforces careful execution without weakening verification or completion boundaries.
- Adds objective correction behavior for user feedback: verify the claim, fix valid errors, and avoid both defensiveness and unreasonable compliance.
- Adds soft de-escalation behavior for angry, distressed, or disappointed users while preserving honest task direction and safety boundaries.
- Adds humanitarian safety guardrails for self-harm, violence, child safety, privacy invasion, dangerous substances, cyber abuse, and high-stakes domains.
- Supports installation through generic Agent Skills CLI and manual `SKILL.md`-compatible runtime paths, including Claude Code, Codex, Cursor, Hermes Agent, and OpenCode.
- Adds runtime metadata and project icon support for environments that display skill metadata.
