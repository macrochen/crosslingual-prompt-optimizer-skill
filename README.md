# Crosslingual Prompt Optimizer Skill

将已有提示词改写成更具创造力的中英混合 Prompt。它基于一个简单假设：中文和英文在训练语料、文化联想、专业术语和审美标签上的边界并不完全重合；有控制地混合两种语言，可以让模型跳出单一语境里的默认套路。

## 用途

适合优化这些类型的提示词：

- 创意 brainstorm
- 内容选题、标题、文案、文章
- 营销方案、产品定位、商业分析
- 视觉风格、封面、海报、视频分镜、UI 方向
- 任何需要“更有脑洞但不能乱飞”的 Prompt

不适合高精度、低发散任务，例如法律条款、医疗建议、财务事实核验、结构化数据抽取、严格翻译或确定性代码生成。

## 安装

默认放置在共享 Skills 主目录：

```bash
/Users/shi/.agents/skills/crosslingual-prompt-optimizer-skill
```

目录中至少包含：

- `SKILL.md`: Skill 主说明
- `README.md`: 本文件
- `references/examples.md`: 示例

## 典型用法

```text
使用 crosslingual-prompt-optimizer-skill，帮我优化下面这个提示词，让输出更有创意但不要跑题：

[你的原始提示词]
```

```text
把这个中文 prompt 改成中英混排版，要求更适合 brainstorm non-obvious ideas：

[你的原始提示词]
```

## 输出格式

Skill 默认输出：

1. `诊断`
2. `优化策略`
3. `优化后 Prompt`
4. `可选增强词`

最终 Prompt 会放在单个 Markdown `text` 代码块里，便于复制。

## 依赖

无脚本依赖，无 Python 依赖。
