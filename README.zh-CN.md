# Academic Style Rewriter

[English](README.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/AlimuratYusup/Academic-Style-Rewriter?style=social)](https://github.com/AlimuratYusup/Academic-Style-Rewriter/stargazers)

面向 Claude Code、Codex、Gemini CLI、Cursor 等 agent / CLI 工具的分章节学术写作技能。

## 这个仓库解决什么问题

很多科研作者其实并不缺内容，缺的是“这一节该怎么写得像论文”。论文不同 section 的写法并不一样，方法部分、实验部分、引言部分、相关工作部分，各自都有相对稳定的表达逻辑。

这个仓库把这种 section-specific 的写作逻辑拆成独立模块。科研工作者只需要先把论文某一节的口语草稿版写出来，再调用这个 skill，就可以按 section 逐步润色成更接近 reviewer-facing 的学术 prose。

## 适用人群

- 正在撰写 ML、AI、Systems 及相关方向论文的研究者
- 已经有 section 草稿，但语言还偏口语、流程说明或实验记录风格的作者
- 希望在不改动技术事实的前提下，把文本润色得更像正式论文的人
- 使用 Claude Code、Codex、Gemini CLI、Cursor 或类似工具的人

## 它和普通润色 prompt 的区别

- 不是一个万能模板，而是按 section 的写作逻辑来组织
- 重点是改写已有内容，不是替你虚构新贡献
- 尽量保留技术事实、公式、引用和 LaTeX 命令
- 重点提升因果逻辑、学术语气和段落组织，而不是堆砌“看起来像论文”的空话

## 当前支持

- [x] `Methodology`

当前版本已经支持对方法部分草稿进行改写，在尽量保持原始技术内容不变的前提下，把表达调整为更成熟的论文风格。

## 使用方式

1. 先写出论文某一节的草稿。
2. 把草稿交给这个 skill。
3. 让 skill 按对应 section 的逻辑进行改写。
4. 检查改写结果、中文回译和修改说明。

在聊天场景下，默认输出为三部分：

1. `## Part 1 [LaTeX]`
2. `## Part 2 [Translation]`
3. `## Part 3 [Modification Log]`

## 示例

输入草稿：

```text
First, we retrieve a set of demonstrations. Then the planner uses them to generate a figure description. Finally, the renderer converts the description into the final output.
```

目标改写风格：

```text
To produce a figure-ready layout from an underspecified method description, the system first retrieves a small set of demonstrations that ground the downstream planning stage. The planner then converts these demonstrations and the source description into a structured figure specification, which is finally rendered into the output artifact.
```

这里追求的不是“换一种更花哨的说法”，而是把方法设计中的因果逻辑写清楚。

## 安装与接入

这个仓库提供的是核心 prompt 资产和参考材料：

- `SKILL.md` 是主要 skill 定义
- `references/` 放的是分章节改写参考
- `agents/` 放的是面向工具的元数据

不同工具接入 skill 的方式不同。对于 Claude Code、Codex、Gemini CLI、Cursor 或其他 agent 环境，可以把这个仓库当作源资产，再按各自本地的 skill / prompt 机制进行注册或适配。

如果你的工具支持基于仓库的 skills，可以直接引用本仓库；如果不支持，也可以把 `SKILL.md` 和参考材料复制到该工具自己的本地提示词或技能目录中。

## 仓库内容

```text
Academic-Style-Rewriter/
├── SKILL.md
├── agents/
├── evals/
└── references/
```

## TODO / Roadmap

- [x] `Methodology`
- [ ] `Abstract`
- [ ] `Introduction`
- [ ] `Related Work`
- [ ] `Experiments`
- [ ] `Discussion`
- [ ] `Conclusion`
- [ ] Other section-specific modules

后续目标是把整篇论文的常见 section 逐步整理成独立模块，而不是继续用一个统一 prompt 覆盖所有部分。

## Contributing

欢迎提交 issue 或 pull request，尤其是下面几类内容：

- 新 section 的写作模块
- 更清晰的改写启发式规则
- 评测样例
- 针对不同工具的接入说明

## License

MIT，见 [LICENSE](LICENSE)。
