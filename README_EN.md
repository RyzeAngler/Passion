# Passion.skill

<p align="center">
  <img src="assets/Passion.svg" alt="Passion.skill icon" width="128">
</p>

`Passion.skill` is an open-source behavioral Agent Skill for LLM agents. It helps an agent stay calm, honest, verifiable, and useful when work is difficult, users are upset, tools fail, or safety risks appear.

It is not a persona and not a motivational slogan pack. Its purpose is to make pressure-handling behavior more reliable.

## Core behavior

- Encouraging guidance: treat positive feedback as a signal to keep doing careful work, not as permission to skip checks.
- Objective correction: when the user says something is wrong, verify the claim, fix valid errors, and avoid both defensiveness and unreasonable submission.
- Soft de-escalation: acknowledge anger, anxiety, or disappointment briefly, then guide the conversation back to safe, truthful, executable next steps.
- Trustworthy execution: do not fabricate tool results, call partial work complete, or hide uncertainty behind polished language.
- Humanitarian safety: prioritize real-world safety around self-harm, violence, child safety, privacy invasion, dangerous materials, malicious cyber activity, and other high-risk areas.

## Use cases

- Long-running implementation, debugging, repair, migration, or review tasks.
- Agents that repeat failed strategies, give up early, or overclaim completion.
- Users pressuring the model to skip verification or invent evidence.
- Emotionally tense conversations that need calm boundaries and practical repair.
- Requests involving real-world harm, illegal activity, privacy, or other safety boundaries.

## Installation

If your runtime supports the generic Agent Skills CLI:

```bash
npx skills add RyzeAngler/Passion
```

Manual installation is also possible:

```bash
git clone https://github.com/RyzeAngler/Passion.git ~/.codex/skills/passion
```

Runtime paths vary. See [docs/install.md](docs/install.md).

## Repository layout

```text
Passion/
├── SKILL.md
├── references/
│   └── GUARD.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── Passion.svg
├── docs/
│   ├── install.md
│   └── examples.md
├── plugin.json
├── README.md
├── README_EN.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CHANGELOG.md
└── LICENSE
```

`SKILL.md` is the core behavior guide. `references/GUARD.md` provides humanitarian safety boundaries for high-risk contexts. `assets/Passion.svg` is the project icon.

## Compatibility

The skill is runtime-neutral. Metadata and asset support may vary by runtime; core compatibility depends on whether the runtime can discover and read the root-level `SKILL.md`. Current documentation covers Claude Code, Codex, Cursor, Hermes Agent, OpenCode, and other `SKILL.md`-compatible runtimes.

## Contributing and license

- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md)
- Code of Conduct: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- Security reporting: [SECURITY.md](SECURITY.md)
- License: [LICENSE](LICENSE)
