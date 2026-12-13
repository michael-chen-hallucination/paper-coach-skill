# Paper Coach · Read a paper and test your understanding

[简体中文](README.md)　|　**English**

Give Paper Coach a paper. Work through one example by hand, close your notes, and explain the idea in your own words. The English edition answers in English by default.

**[Download the English ZIP](https://github.com/michael-chen-hallucination/paper-coach-skill/releases/latest/download/paper-coach-en.zip)** · [Read two worked examples](examples/reading-notes.en.md) · [View the skill instructions](skills/paper-coach-en/SKILL.md)

## Read your first paper

After installation, type `@` in a ChatGPT conversation that supports skills and select **Paper Coach · English**. In Codex CLI, type `$paper-coach-en`. Attach a PDF or give the skill a link, arXiv ID, DOI, or title.

```text
@paper-coach-en https://arxiv.org/abs/1706.03762
```

```text
$paper-coach-en arXiv:1907.00847 I know linear algebra. Show me on a square why one extra vertex matters.
```

A typical brief takes 300–500 words. It covers the problem, contribution, method, workflow, a worked example, and the limits of the conclusion. It points you to the part of the paper worth reading next. If only the abstract is available, the brief flags what still needs checking.

| Paper type | What to look for | Follow-up question |
| --- | --- | --- |
| AI and machine learning | Training, inference, baselines, metrics, and ablations | Which comparison isolates the effect of this component? |
| Mathematics and theory | Hypotheses, key lemmas, proof steps, and boundary cases | Which step would fail if we dropped this assumption? |

## When you finish, say “Quiz me”

You get four questions, one at a time. Explain the problem, reconstruct a key step, judge what the evidence supports, and apply the idea to a new example. If you get stuck, you get a hint and a chance to try again. The final feedback identifies what you explained independently and where to reread.

You can also start with your own explanation. After reading the Transformer paper, you might say this.

> Self-attention lets every position compute in parallel, so the model can generate the entire translation at once.

Paper Coach might ask a follow-up.

> Suppose the reference translation is “I love you.” When the model predicts the third word, where do the first two words come from during training? Where do they come from during translation?

## Install in Codex

Send this request in a Codex conversation with access to GitHub.

```text
$skill-installer Install paper-coach-en from https://github.com/michael-chen-hallucination/paper-coach-skill/tree/main/skills/paper-coach-en
```

Alternatively, extract the ZIP and place the entire `paper-coach-en` folder in `~/.agents/skills/`. Check that the file is at `~/.agents/skills/paper-coach-en/SKILL.md`. If you have an existing copy, check for local edits before replacing it and avoid installing duplicates. Restart Codex if the skill does not appear.

## Switch languages

The language links at the top of each page open its counterpart. Both editions offer the same features. Install the one you usually read in.

| Default language | Skill name | Package |
| --- | --- | --- |
| 简体中文 | `paper-coach` | [下载中文版](https://github.com/michael-chen-hallucination/paper-coach-skill/releases/latest/download/paper-coach.zip) |
| English | `paper-coach-en` | [Download English](https://github.com/michael-chen-hallucination/paper-coach-skill/releases/latest/download/paper-coach-en.zip) |

Say “Continue in Chinese” or “Switch back to English” in the same conversation to keep your place in the quiz. One installed edition is enough to use both languages.
