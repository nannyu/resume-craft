# resume-craft 🎯

AI 驱动的中文简历制作与优化 Skill，可用于 Claude Code、Codex、OpenClaw 等 AI 编程助手。

融合了三大 GitHub 开源简历知识库的方法论：

- [liyupi/coder-resume-guide](https://github.com/liyupi/coder-resume-guide) — 程序员简历内容写作方法论
- [ManiMozaffar/awesome-resumes](https://github.com/ManiMozaffar/awesome-resumes) — 结构化框架与 ATS 最佳实践
- [dyweb/awesome-resume-for-chinese](https://github.com/dyweb/awesome-resume-for-chinese) — 中文排版规范

## ✨ 特性

- 🚀 **三条工作流**：从零创建 / 优化现有简历 / 针对 JD 定制
- 📋 **STAR 法则改写**：自动将平铺直叙的经历改写为结构化 STAR 格式
- 🔍 **14 维优化角度**：从性能、成本、可用性等 14 个维度挖掘项目亮点
- 📝 **对比示例库**：16 组 ❌ vs ✅ 配对示例，覆盖技能/项目/工作/自评
- 🎨 **中文排版规范**：中英混排、技术名词大小写、强力动词库
- 📄 **预设模板**：校招 + 社招两套 Markdown 简历骨架
- 🌍 **可扩展**：架构预留英文简历扩展点

## 📦 安装

### 方式一：直接复制

```bash
# 克隆仓库
git clone https://github.com/nannyu/resume-craft.git

# 复制到你的 skills 目录
cp -r resume-craft ~/.agents/skills/
# 或者
cp -r resume-craft ~/.openclaw/skills/
```

### 方式二：使用 .skill 包

下载 [resume-craft.skill](https://github.com/nannyu/resume-craft/releases) 文件，解压到 `.agents/skills/` 目录即可。

## 🚀 使用方式

安装后在 AI 助手中直接对话即可触发：

```
"帮我写一份 Java 后端工程师的简历"
"优化我的简历"
"用 STAR 法则改写这段项目经历"
"帮我针对这个 JD 定制简历"
"检查我简历的 ATS 兼容性"
```

## 📁 目录结构

```
resume-craft/
├── SKILL.md                          # 核心指令（触发条件 + 工作流）
├── references/
│   ├── content-guide.md              # 内容写作指南
│   ├── structure-and-ats.md          # 结构框架 + ATS 规则
│   ├── chinese-formatting.md         # 中文排版规范
│   ├── optimization-checklist.md     # STAR法则 + 14维优化 + 自查表
│   └── examples.md                   # 对比示例库
└── assets/
    ├── template-campus.md            # 校招简历模板
    └── template-experienced.md       # 社招简历模板
```

## 🔧 兼容平台

| 平台 | 支持 |
|------|------|
| Claude Code | ✅ 放入 `.agents/skills/` |
| OpenClaw | ✅ 放入 `.openclaw/skills/` |
| Codex | ✅ 放入 `.agents/skills/` |
| 其他支持 SKILL.md 的 Agent | ✅ |

## 📖 知识来源

| 模块 | 来源 |
|------|------|
| 内容写作方法论（万能公式/深一度/适当包装） | coder-resume-guide 第1~2章 |
| 常见问题与避坑（6大常见错误） | coder-resume-guide 第3章 |
| 项目真实性增强（7种方法+灵魂三问） | coder-resume-guide 第5章 |
| 14维项目优化角度 | coder-resume-guide 第6章 |
| 结构化框架与 ATS 规则 | awesome-resumes |
| 中文排版规范 | awesome-resume-for-chinese |

## 🤝 贡献

欢迎提交 PR 来完善简历方法论、添加更多示例、或增加英文简历支持。

## 📄 License

MIT
