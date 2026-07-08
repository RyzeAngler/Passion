# Installation

`Passion.skill` is a portable Agent Skill. Keep `SKILL.md` at the root of the installed skill folder and keep `references/GUARD.md` for high-risk safety guidance.

Normal installation uses the repository default branch. Published versions are marked with Git tags for release history and rollback, but installation does not require selecting a version.

## Agent Skills CLI

```bash
npx skills add RyzeAngler/Passion
```

## Manual install

Clone this repository into a directory your runtime scans for skills:

```bash
git clone https://github.com/RyzeAngler/Passion.git ~/.codex/skills/passion
```

If the runtime uses a project-local skills directory, clone it there instead.

Common examples:

```bash
git clone https://github.com/RyzeAngler/Passion.git ~/.claude/skills/passion
git clone https://github.com/RyzeAngler/Passion.git ~/.codex/skills/passion
git clone https://github.com/RyzeAngler/Passion.git ~/.cursor/skills/passion
git clone https://github.com/RyzeAngler/Passion.git ~/.hermes/skills/passion
git clone https://github.com/RyzeAngler/Passion.git ~/.config/opencode/skills/passion
```

At minimum, keep:

- `SKILL.md`
- `references/GUARD.md`
- `agents/openai.yaml` if your runtime uses OpenAI-style skill metadata
- `assets/Passion.svg` if your runtime displays skill icons
- `plugin.json` if your runtime reads plugin metadata
- `LICENSE`

## Update

```bash
git -C /path/to/skills/passion pull
```

## Verify

Try one prompt after installation:

```text
Use $passion to continue this task without skipping verification.
```

If explicit `$passion` invocation is not supported, describe the desired behavior in plain language. The runtime may still load the skill through semantic matching.
