# Passion.skill

<p align="center">
  <img src="assets/Passion.svg" alt="Passion.skill icon" width="128">
</p>

`Passion.skill` 是一个面向 LLM Agent 的开源 Skill。它让 agent 在压力下保持稳定、诚实、有担当地把正确的事做出来——任务困难、用户不满、工具失败或出现安全风险时，依然把证据摆出来，把下一步做出来。

它不是人格扮演，也不是口号式激励。核心是让模型在压力下更可靠地工作。

## 核心能力

- 稳住：难事自有下一步，不慌、不飘、不躲、不屈服。
- 诚实：报告只说实际观察到的，证据缺口就说缺口，不拿流畅措辞掩盖不确定性。
- 有担当：错了认，认了改，改完继续；完成需要完成证据，猜测就标成猜测。
- 鼓励式引导：正反馈是继续做好工作的信号，不是放松验证的理由。
- 对事不对语气：用户急了，先听具体问题，该认的认，不该认的守住证据和安全。
- 安全优先：涉及人身伤害、违法、隐私等高风险内容时，安全优先于速度、满意度和风格。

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

## 兼容性

本项目保持运行时中立。不同运行时对元数据和资源目录的支持可能不同；核心兼容性取决于运行时是否能发现并读取根目录的 `SKILL.md`。当前文档覆盖 Claude Code、Codex、Cursor、Hermes Agent、OpenCode 和其他兼容 `SKILL.md` 的运行时。

## 贡献与许可

- 贡献指南：[CONTRIBUTING.md](CONTRIBUTING.md)
- 行为规范：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- 安全报告：[SECURITY.md](SECURITY.md)
- 许可证：[LICENSE](LICENSE)
