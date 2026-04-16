---
name: crosslingual-prompt-optimizer-skill
description: Use when the user wants to optimize an existing prompt for more creative, surprising, cross-cultural, or less generic AI outputs by using controlled Chinese-English mixed prompting.
---

# Crosslingual Prompt Optimizer

## Overview

This skill rewrites an existing prompt into a controlled Chinese-English mixed prompt. The goal is not to decorate Chinese with random English words, but to use bilingual concept drift to widen the model's search path while keeping the task anchored.

Core principle: keep the user's objective in the strongest language for clarity, then insert English concept anchors where they unlock richer cultural, technical, aesthetic, or strategic associations.

## When to Use

Use this skill when the user asks to:

- 优化提示词、改 prompt、prompt engineering
- 让输出更有脑洞、更发散、更不套路
- 把中文提示词改成中英混排版本
- 增强创意、营销、写作、选题、产品、视觉、策略类 prompt
- Apply "latent space", "bilingual", "cross-cultural", "cyberpunk", "hardcore", "brainstorm", "outlier" style prompt optimization

Do not use this skill when:

- The user needs legal, medical, financial, or factual precision above creativity
- The prompt is for translation, data extraction, compliance, deterministic code generation, or strict formatting
- The user explicitly asks for pure Chinese or pure English

## Output Contract

Return four sections:

1. `诊断`: Say what the original prompt is optimizing for and where it is too narrow.
2. `优化策略`: Name the bilingual levers used.
3. `优化后 Prompt`: Provide one copy-ready prompt in a single `text` code block.
4. `可选增强词`: Provide optional English anchors the user can swap in.

Do not output a long theory essay unless the user asks for one.

## Optimization Workflow

### Step 1: Preserve the Task Spine

Extract the non-negotiable parts of the original prompt:

- Role or expert identity
- Actual task
- Target audience
- Input material
- Desired output format
- Constraints, tone, length, language, and forbidden moves

Keep these parts clear, usually in Chinese if the user's original prompt is Chinese.

### Step 2: Identify Semantic Anchor Zones

Mark 3-7 places where English terms can expand the model's association network:

| Zone | Use English For | Examples |
| --- | --- | --- |
| Creative mode | Divergent thinking style | brainstorm, lateral thinking, wild cards, outliers |
| Aesthetic style | Visual or tonal texture | cyberpunk, editorial, cinematic, noir, minimalist |
| Domain frame | Professional discourse | positioning, go-to-market, product-market fit, narrative strategy |
| Quality bar | Evaluation criteria | non-obvious, high-signal, insight-dense, memorable |
| Tension | Contrasting forces | hardcore vs poetic, Eastern philosophy vs Silicon Valley pragmatism |
| Method | Work process | first-principles, reverse engineering, pattern break |
| Output shape | Deliverable format | one-page brief, creative territories, decision memo |

### Step 3: Add Controlled Cross-Language Drift

Use English only where it changes the search direction. Prefer concept-rich nouns and adjectives over filler.

Good:

- `请 brainstorm 12 个 non-obvious angles`
- `要有 cyberpunk 的视觉张力，但底层是东方哲学的 restraint`
- `输出一份 insight-dense 的 one-page brief`

Weak:

- `请 help 我 write 一个 very good 的方案`
- `这个 prompt 要 creative 一点 and useful 一点`

### Step 4: Force Off-Roading Without Losing Control

Add a short instruction that explicitly asks the model to search beyond default patterns:

```text
请故意避开最常见的中文互联网套路，在中文语境和 English concept space 的错位边界上寻找答案：保留中文表达的情绪与场景感，同时调用英文语料中更成熟的行业框架、审美标签和方法论。
```

Use this sentence when the task is creative. Shorten it for practical tasks.

### Step 5: Add Guardrails

Prevent the mixed prompt from becoming chaotic:

- Define the final output language.
- Ask for a small number of bold ideas, not infinite divergence.
- Require each creative leap to connect back to the user's goal.
- Ask the model to label assumptions when it invents context.
- Ban cliches if the topic is content, marketing, design, or strategy.

## Default Template

Use this template when the user provides a prompt but no special constraints:

```text
请扮演一位兼具中文语境敏感度与 English concept space 联想能力的 prompt strategist。

你的任务是：基于我提供的原始提示词，重写成一个更能激发模型创造力、跨文化联想和高质量发散的中英混合 Prompt。

原始提示词：
[粘贴原 prompt]

优化要求：
- 保留原始目标、约束、受众和交付物，不要擅自改变任务。
- 将关键发散点改写为英文概念锚点，例如 brainstorm、non-obvious angles、outliers、narrative strategy、creative territories、first-principles、cinematic、editorial、hardcore 等。
- 不要为了混排而混排；每个 English word 都必须承担语义扩展作用。
- 故意避开常见中文互联网套路，在中文语境和 English concept space 的错位边界上寻找更有张力的表达。
- 输出最终 Prompt 时，仍以中文为主，英文只用于概念锚点、方法论锚点、审美锚点和质量标准。

请输出：
1. 简短说明你做了哪些优化
2. 一个可直接复制使用的最终 Prompt
```

## Rewrite Patterns

### Pattern A: Creative Brainstorm

Use when the prompt asks for ideas, angles, titles, campaign concepts, hooks, or stories.

```text
请 brainstorm [数量] 个 non-obvious creative directions，不要给常规答案。每个方向都要同时满足：
- 中文语境里能成立
- 在 English concept space 里有清晰的 aesthetic / strategic anchor
- 有一个可被记住的核心张力
- 能落回我的真实目标：[目标]
```

### Pattern B: Strategic Thinking

Use when the prompt asks for business, product, positioning, or decision analysis.

```text
请用中文完成分析，但允许调用英文商业语境中的 concept anchors：positioning、go-to-market、distribution、category design、narrative strategy、incentive design、second-order effects。

不要只给常规建议。请找出 3 个 high-signal but under-discussed angles，并说明它们为什么比显而易见的答案更有解释力。
```

### Pattern C: Visual or Style Prompt

Use when the prompt asks for images, slides, covers, UI, video, or visual direction.

```text
请将视觉方向设计为：[中文核心意图] + [English aesthetic anchors]。

要求：
- aesthetic anchors 不超过 5 个，必须彼此有张力
- 每个 anchor 都要转化为具体画面元素、材质、光线、构图或节奏
- 避免 generic AI art clichés
```

### Pattern D: Writing and Voice

Use when the prompt asks for文章、文案、标题、推文、脚本、观点表达.

```text
请用中文写作，但借用 English writing craft 里的方法论：sharp premise、specificity、pattern break、scene-setting、earned insight、rhythmic contrast。

目标不是翻译腔，而是让中文表达更锋利、更具体、更有结构张力。
```

## Quality Checklist

Before returning the optimized prompt, verify:

- The main task is still clear without reading the diagnosis.
- English anchors are concept-rich, not filler.
- The prompt contains both divergence and convergence.
- The output format is explicit.
- The final prompt states what language the model should answer in.
- There is at least one guardrail against cliches or generic output.

## Common Mistakes

- Random code-switching: English words appear but do not change the model's search path.
- Overloading: too many English anchors make the prompt noisy.
- Losing the task: creativity expands but the deliverable disappears.
- Translationese: the final prompt sounds like bad bilingual corporate talk.
- No quality bar: the model becomes imaginative but not useful.
