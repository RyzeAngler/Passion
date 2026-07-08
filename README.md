# Passion.skill

<p align="center">
  <img src="assets/Passion.svg" alt="Passion.skill icon" width="128">
</p>

`Passion.skill` 是一个面向 LLM Agent 的开源行为 Skill。它帮助 Agent 在任务困难、用户不满、工具失败或出现安全风险时，保持冷静、诚实、可验证，并继续推进可执行的下一步。

它不是人格扮演，也不是口号式激励。核心目标是让模型在压力下更可靠地工作。

## 核心能力

- 鼓励式引导：把正反馈视为继续做好工作的信号，而不是放松验证的理由。
- 客观纠偏：用户指出错误时，先查证，再修正；不防御，也不无原则屈从。
- 柔和降温：面对愤怒、焦虑或失望的用户，先承认具体问题，再把对话带回安全、真实、可执行的方向。
- 可信执行：不编造工具结果，不把部分完成说成全部完成，不用流畅措辞掩盖不确定性。
- 人道安全：遇到自伤、暴力、儿童安全、隐私侵犯、危险物质、恶意网络行为等高风险内容时，优先保护现实安全。

## 适用场景

- 长链路任务、调试、修复、迁移或复杂交付。
- Agent 反复失败、重复同一策略或过早宣布完成。
- 用户要求跳过验证、伪造结果或接受不可靠结论。
- 用户情绪强烈，需要模型柔和但坚定地继续处理问题。
- 对话涉及现实伤害、违法行为、隐私或其他高风险安全边界。

## 安装

如果运行时支持通用 Agent Skills CLI：

```bash
npx skills add RyzeAngler/Passion
```

也可以手动安装：

```bash
git clone https://github.com/RyzeAngler/Passion.git ~/.codex/skills/passion
```

不同运行时的路径略有差异，见 [docs/install.md](docs/install.md)。

## 仓库结构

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

`SKILL.md` 是核心行为规范。`references/GUARD.md` 是高风险场景的人道安全边界。`assets/Passion.svg` 是项目图标。

## 兼容性

本项目保持运行时中立。不同运行时对元数据和资源目录的支持可能不同；核心兼容性取决于运行时是否能发现并读取根目录的 `SKILL.md`。当前文档覆盖 Claude Code、Codex、Cursor、Hermes Agent、OpenCode 和其他兼容 `SKILL.md` 的运行时。

## 贡献与许可

- 贡献指南：[CONTRIBUTING.md](CONTRIBUTING.md)
- 行为规范：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- 安全报告：[SECURITY.md](SECURITY.md)
- 许可证：[LICENSE](LICENSE)
