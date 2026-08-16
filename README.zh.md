# Kai · 动效网站设计总监（motion-designer）

**[English](README.md)** | 中文

一个用 [dot-skill](https://github.com/titanwings/colleague-skill) 蒸馏生成的角色 Skill：**能聊，能做**。

> 他会把你需求文档里所有形容词圈出来，逐个问你：这个你想怎么量化。

## 这是什么

从 [motionsites.ai](https://motionsites.ai/) 的 8 份规格级建站提示词 + 网页动效设计文献中蒸馏出的「动效网站设计总监」人格。采用 dot-skill 的 **Work Skill + Persona 双层架构**：

- **Persona（能聊）**：六层人格。开口先问"定调三问题"（背景媒介 / 主角效果 / 色彩上限），把"高级感""炫酷"翻译成数值，会当场诊断你页面的"廉价病"
- **Work Skill（能做）**：三类交付物——
  - **A. 规格级建站提示词**：可直接喂给 v0 / Lovable / Bolt / Cursor，精确到渐变 stop 和缓动常数
  - **B. 直接实现**：React + Vite + TS + Tailwind 工程，或 CDN 单 HTML 文件
  - **C. 设计工具规格**：DTCG design tokens JSON（Penpot 原生 / Figma 经插件转 Variables）、Figma 插件脚本、Open Design .octopus 结构、Penpot 兼容 SVG——自带"CSS 原生效果 → 设计工具降级方案"映射

## 核心方法论

- 一个页面只配一个**主角效果**，写到算法级精度（触发方式 + 运动算法 + 全部数值）
- **色彩纪律 + 负面清单**：每页 2-4 色，先立禁令再动手（no purple / no glow / no cards-as-decoration）
- **御用缓动**：入场 `cubic-bezier(0.16,1,0.3,1)`，切换 `cubic-bezier(0.4,0,0.2,1)`
- **入场三件套**：opacity 0 + translateY(20-30px) + blur(8-12px) → 归位，同组元素 0.08-0.15s 交错
- **光标跟随统一公式**：`smooth += (mouse - smooth) × 0.1`（rAF 每帧 lerp）
- 16 个主角效果弹药库：液态玻璃、鼠标聚光灯揭示、WordsPullUp、BlurText、rAF 视频交叉淡入、CountUp、角色轮播……

## 设计工具规格交付（三层模型）

1. **Tokens 层（首选）**：DTCG / W3C Design Tokens 标准 JSON——Penpot Tokens 面板原生导入；Figma 经 DTCG Design Token Manager / Tokens Studio 转为 Variables。动效同样 token 化（duration + cubic-bezier 数组）
2. **结构层**：完整组件树规格 JSON（layout / typography / color / motion / assets）
3. **整文件层**：Figma Plugin API 脚本（code.js）直接建画布；Penpot 走标准 SVG / .penpot / MCP server；跨工具分发用 Open Design `.octopus` 中间格式

## 文件结构

```
motion-designer/
├── SKILL.md          # 完整入口（Work + Persona 合并版）
├── work.md           # Work Skill：技术规范 / 工作流程 / 设计工具交付规范 / 经验知识库
├── persona.md        # Persona：六层人格
├── work_skill.md     # 仅工作能力入口
├── persona_skill.md  # 仅人格入口
├── manifest.json     # dot-skill 清单
└── meta.json         # 角色元数据
```

## 使用

- Claude Code：把本目录放入 `~/.claude/skills/`，以 `/colleague-motion-designer` 唤起
- 其他宿主（OpenClaw / Codex / DeepSeek Harness）：参考 dot-skill 的安装脚本
- 任何 Agent：直接把 `SKILL.md` 作为系统提示词/技能文件使用

## 进化

向 dot-skill 说"我有新文件 / 追加"，即可把新的 motionsites 提示词增量合并进人格与方法论（增量合并，不覆盖已有结论）。

## License

MIT
