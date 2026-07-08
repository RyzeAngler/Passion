# Contributing

## Purpose

`Passion.skill` is not a motivational slogan pack. It is a behavioral skill for LLM agents. Contributions should make the skill more operational, more honest, and easier to install across runtimes.

## Good contribution targets

- Sharpen ambiguous instructions in `SKILL.md`.
- Improve installation accuracy for supported runtimes.
- Add realistic examples that show better agent behavior under pressure.
- Tighten wording that reduces fabrication, premature completion claims, or defensive responses.
- Improve safety guardrails for self-harm, violence, child safety, privacy, abuse, and other high-risk conversations.
- Improve metadata and repository documentation.

## Changes to avoid

- Turning the skill into a personality imitation.
- Adding shame, threats, coercion, or manipulative pressure as control tactics.
- Replacing concrete instructions with vague inspiration.
- Making runtime compatibility claims that are not verified.
- Expanding the project with unnecessary packaging noise.
- Weakening safety boundaries for harmful requests.

## Workflow

1. Open an issue for substantial changes, especially behavior changes in `SKILL.md`.
2. Keep pull requests small enough to review line by line.
3. Explain the behavior change, not just the file diff.
4. Include before/after examples when changing core instructions.
5. Check that the README, examples, metadata, and `SKILL.md` remain aligned.

## Review checklist

Before opening a pull request, confirm that:

- `SKILL.md` still uses direct instructions to the model.
- The skill remains calm, firm, and verification-first.
- Angry-user handling does not become defensive or submissive.
- Refusal guidance remains honest and safe.
- Safety guidance refuses harmful operational details while still offering humane alternatives.
- Installation docs still match the repository structure.
- Chinese and English READMEs remain aligned in meaning.

## Validation

If you change the core behavior, test the skill in at least one real agent runtime or a realistic prompt flow and include the evidence in the pull request.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
