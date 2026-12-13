# Paper Coach · Read across disciplines and test your understanding

[简体中文](README.md)　|　**English**

Give Paper Coach a paper. Follow one example from evidence to conclusion, close your notes, then explain the idea in your own words. The English edition answers in English by default.

**[Download the English ZIP](https://github.com/michael-chen-hallucination/paper-coach-skill/releases/latest/download/paper-coach-en.zip)** · [Five worked examples](examples/reading-notes.en.md) · [Skill instructions](skills/paper-coach-en/SKILL.md)

## Read your first paper

After installation, type `@` in a ChatGPT conversation that supports skills and select **Paper Coach · English**. In Codex CLI, type `$paper-coach-en`. Attach a PDF or give the skill a link, arXiv ID, DOI, or title.

```text
@paper-coach-en https://doi.org/10.1103/PhysRevLett.116.061102
What did the detectors measure? How did the authors infer the masses of the two black holes?
```

```text
$paper-coach-en 10.1371/journal.pone.0185809 Show me how biomass can change even when the insect count stays the same.
```

A typical brief takes 300–500 words. It covers the problem, contribution, method, workflow, a worked example, and the limits of the conclusion. It points you to the part of the paper worth reading next. If only the abstract is available, the brief flags what still needs checking.

## Start with the claim

You can skip choosing a discipline. Paper Coach follows the evidence for each claim. A study that predicts molecular properties with machine learning can raise two separate questions. Does the model generalize to new molecules? Did anyone check its predictions against independent measurements?

| Field and example | What to look for | Follow-up question |
| --- | --- | --- |
| [Physics · Gravitational waves](examples/reading-notes.en.md#physics) | Observables, models, units, and uncertainty | Which quantity was inferred from the waveform? |
| [Biology · Flying insects](examples/reading-notes.en.md#biology) | Sampling, outcomes, replication, and scope | Can the trend tell us what caused it? |
| [Chemistry · C₆₀](examples/reading-notes.en.md#chemistry) | Composition, structure, properties, and measurements | Can the mass spectrum distinguish all candidate structures? |
| [AI · Transformer](examples/reading-notes.en.md#ai) | Training, inference, baselines, and ablations | Which comparison isolates this component's effect? |
| [Mathematics · Sensitivity Conjecture](examples/reading-notes.en.md#math) | Assumptions, lemmas, and boundary cases | Which proof step would fail without this assumption? |
| Social science and observational studies | Sampling, comparisons, and confounding | What could affect both variables? |
| Qualitative work and humanities | Sources, context, and interpretation | Could the same passage support another reading? |
| Reviews and meta-analyses | Scope, study selection, and heterogeneity | Is pooling these results justified? |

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
