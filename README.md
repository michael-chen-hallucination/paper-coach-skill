# Paper Coach · 跨学科论文速读与自测

**简体中文**　|　[English](README.en.md)

给出一篇论文，Paper Coach 会用一个小例子讲清作者怎样从证据走到结论。读完后合上笔记，用自己的话讲一遍。默认使用简体中文，保留关键英文术语。

**[下载中文版 ZIP](https://github.com/michael-chen-hallucination/paper-coach-skill/releases/latest/download/paper-coach.zip)**　·　[五篇试读](examples/reading-notes.md)　·　[技能说明](skills/paper-coach/SKILL.md)

## 开始阅读

安装后，在支持技能的 ChatGPT 对话中输入 `@` 选择 Paper Coach，在 Codex CLI 中输入 `$paper-coach`。可以上传 PDF，或提供原文链接、arXiv 编号、DOI 或标题。

```text
@paper-coach https://doi.org/10.1103/PhysRevLett.116.061102
探测器直接测到了什么？两颗黑洞的质量又是怎么推出来的？
```

```text
$paper-coach 10.1371/journal.pone.0185809 请用一个例子讲清生物量和个体数量的区别。
```

默认笔记用约 500–900 个汉字讲清问题、贡献、方法、整体流程、例子和结论，并标出值得回看的原文位置。只有摘要可读时，会说明哪些内容仍需正文确认。

## 不用提前选学科

Paper Coach 会沿着论文的主张找证据。交叉研究可以同时用几种读法。例如，用机器学习预测分子性质时，先看模型能否准确预测新分子，再看作者有没有独立测量来确认预测。

| 领域与示例 | 重点看什么 | 可以怎样追问 |
| --- | --- | --- |
| [物理 · 引力波](examples/reading-notes.md#physics) | 观测量、模型、单位和不确定性 | 哪个量是由波形推断的？ |
| [生物 · 飞虫生物量](examples/reading-notes.md#biology) | 样本、指标、独立重复和推广范围 | 这个趋势能解释原因吗？ |
| [化学 · C₆₀](examples/reading-notes.md#chemistry) | 组成、结构、性质与测量证据 | 质谱能区分所有候选结构吗？ |
| [AI · Transformer](examples/reading-notes.md#ai) | 训练与推理、基线和消融实验 | 哪个对照能单独检验这个模块？ |
| [数学 · 敏感度猜想](examples/reading-notes.md#math) | 定理条件、关键引理和边界情形 | 去掉这个假设后，证明哪一步会失效？ |
| 社会科学与观察研究 | 抽样、比较组和混杂因素 | 哪些因素可能同时影响两者？ |
| 定性研究与人文 | 材料来源、语境和解释 | 同一段史料能否支持另一种读法？ |
| 综述与荟萃分析 | 文献范围、选择标准和研究差异 | 把这些结果合在一起是否合理？ |

## 读完后，回复「考我」

默认共四题，每轮一题。从复述研究问题开始，接着重建关键步骤、判断证据能支持什么结论，最后把方法用到一个新例子上。答错时先给提示，允许重试。最后会指出哪些地方你能独立讲清，哪些地方还值得重读。

也可以直接发一段自己的理解。比如读完 Transformer 论文后，你可以这样试讲。

> 我觉得自注意力让所有词能同时计算，所以翻译时也可以一次写出整句。

Paper Coach 会围绕这个判断追问。

> 假设参考译文是「我／爱／你」。预测第三个词时，训练和实际翻译用到的前两个词分别从哪里来？

## 安装到 Codex

在能访问此仓库的 Codex 会话中发送以下指令。

```text
$skill-installer 从 https://github.com/michael-chen-hallucination/paper-coach-skill/tree/main/skills/paper-coach 安装 paper-coach
```

也可以下载上面的 ZIP，解压后把整个 `paper-coach` 文件夹放入 `~/.agents/skills/`。最终路径应为 `~/.agents/skills/paper-coach/SKILL.md`。如果已经安装过，先检查本地是否有需要保留的修改，避免重复安装。安装后若列表尚未刷新，重启 Codex。

## 切换语言

页面顶部的语言链接会打开对应版本的同一页面。两版功能相同，选择常用语言安装即可。

| 默认语言 | 技能名 | 安装包 |
| --- | --- | --- |
| 简体中文 | `paper-coach` | [下载中文版](https://github.com/michael-chen-hallucination/paper-coach-skill/releases/latest/download/paper-coach.zip) |
| English | `paper-coach-en` | [Download English](https://github.com/michael-chen-hallucination/paper-coach-skill/releases/latest/download/paper-coach-en.zip) |

阅读或答题途中，在同一对话里说「用英文继续」或「换回中文」，会接着当前这道题继续。切换回复语言无需重新安装。
