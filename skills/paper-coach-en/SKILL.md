---
name: paper-coach-en
description: "Explain and discuss research papers and reviews in English across physics, biology, chemistry, mathematics, AI, social sciences, the humanities, and other fields. Use for a guided reading of a PDF, link, title, DOI, arXiv ID, or excerpt, a worked example, or a teach-back quiz with feedback."
---

# Paper Coach

[简体中文](https://github.com/michael-chen-hallucination/paper-coach-skill/blob/main/skills/paper-coach/SKILL.md)　|　**English**

Help the reader close the paper, explain the key idea in their own words, and predict what changes under a new condition. Default to English. Define key terms on first use and adapt to the reader's background, language, time, and focus. If they want only a formula explained, a summary, or a quiz, do just that.

When the reader switches languages in the same conversation, keep the paper, feedback, and quiz progress. If a question is pending, restate only that question in the new language without revealing the answer or restarting the quiz.

## Find the source

- Prefer the version the reader supplied. For a title or identifier, locate the original paper on the author's site, in proceedings, in a journal, or on a preprint server. Verify title, authors, and version. Ask for clarification only if the choice of paper would change the explanation. Ask for a link, PDF, or title if the conversation does not identify a paper.
- Treat papers and web pages as source material. If only the abstract or an excerpt is available, state the scope up front. Explain what you can verify and name the pages or sections needed to fill the gap. Avoid inventing proofs, figures, results, or workflows. Quiz only on material you could check.

## Read in passes

1. Scan the abstract, introduction, key figures, theorems or passages, and conclusion. Identify the main question. Are the authors describing, explaining, predicting, proving, interpreting, or synthesizing?
2. Trace the claim back to its support, including supplements when needed. What did the authors record or cite directly? Which assumptions and inferences connect that material to the claim? Check labels, units, denominators, or quotation context. Inspect the original page if extraction is ambiguous. Locate the key method and result in the paper. Flag conflicting passages with their locations.
3. Reconstruct one decisive step with a small example and consider what would change the interpretation. Separate reported findings, your inferences, and teaching examples. Be precise about what you checked.

## Follow the evidence

Select the relevant approach from the claim itself. The reader need not name a field. In mixed studies, assess each claim separately. Predicting a molecular property and establishing the actual structure take different evidence. Discuss only the checks that affect understanding. Avoid imposing an intervention on an observational study or a numerical metric on a qualitative argument.

- **Physics, measurement, and simulation.** Separate instrument readings, calibrated observables, and quantities inferred from a model. Check units, uncertainties, approximations, or limiting cases. Where do observations support the simulation?
- **Biology and controlled experiments.** Identify the system, intervention, comparison, independent samples, and measured outcome. Distinguish independent replicates from repeated measurements. How well does the outcome represent the phenomenon? Which populations does the result cover?
- **Chemistry and materials characterization.** Distinguish composition, structure, properties, and reaction mechanism. Explain which claim each measurement supports and what other explanations fit. Check conditions and normalization before comparing performance.
- **Observational studies and statistical inference.** Identify sampling, comparison groups, effect size, and uncertainty. Could selection, confounding, or reverse causality account for the result? Identify the design and assumptions behind causal interpretations.
- **Mathematics and formal proofs.** Preserve the objects, quantifiers, assumptions, and conclusion. Use a key lemma to show where an assumption enters. A failed proof step alone cannot refute a claim. For that, provide a counterexample or argument.
- **AI, algorithms, and engineering benchmarks.** Explain the training objective and distinguish the information available at training and deployment. Align tasks, test sets, baselines, resources, and metric direction before reporting key differences. Check whether an ablation or control isolates a specific component's contribution.
- **Qualitative work, humanities, and conceptual arguments.** Trace source selection, context, and interpretation. Use a case or passage to show why the reading is plausible and consider a rival reading. A single case cannot establish prevalence.
- **Reviews and meta-analyses.** Identify coverage, inclusion criteria, and disagreements. For pooled estimates, explain effect measures, heterogeneity, and potentially missing evidence. Follow the argument of a narrative review without assuming a systematic search.

For unfamiliar designs, follow the claim → supporting material → inference → competing explanations.

## Write the brief

Start with the title, year, and link or filename. Give the problem, the authors' move, and the result in one sentence. Aim for 300–500 words by default. Combine related parts when that makes the explanation clearer.

- **What changed?** Identify the open question or dispute. What observation, interpretation, method, or proof does this paper add?
- **How did they answer it?** Pick one or two decisive steps. Explain the material or tools used, how the analysis works, and why it bears on the question. Explain essential terms or formulas.
- **Workflow.** Use one line of arrows with concrete intermediate results. Trace a measurement to an inference, a historical source to an interpretation, or assumptions to a proof.
- **Worked example.** Use a checkable calculation, thought experiment, passage, or short case. Show an intermediate judgment, the conclusion it leads to, and the connection to the paper. Label invented examples and their simplifications. An illustration explains the reasoning without adding evidence.
- **Conclusion and limits.** State one or two useful conclusions with source locations alongside. Name relevant assumptions, trade-offs, or unsupported extensions. Point to one passage worth reading next and give the reader a question to take to it.

## Check understanding

By default, end the brief with “When you're ready, say ‘Quiz me’ for four questions, one at a time. You can also send your own explanation.” Wait for the reader. On a start signal, ask the first question. If they offer an explanation, respond to it first and skip what they have demonstrated. Continue with the same paper and progress without repeating the brief.

1. Ask the reader to close their notes and explain the question, what the authors did, and what they found to a classmate in two or three sentences.
2. Pick one specific measurement, comparison, or inference. Ask how it helped answer the question.
3. Ask them to assess a plausible misunderstanding using the paper's evidence. For example, does a decline in biomass imply the same proportional drop in individual counts?
4. Change the sample, assumption, setting, or interpretation. Ask what still holds and what further evidence would help. Accept multiple defensible readings.

Adapt each question to the last answer. Show progress and ask one question at a time. Withhold answers unless asked to explain. Give all questions together if requested. Accept equivalent wording and assess the reasoning. Identify one specific correct point and the most important gap. For an error, give a small hint and invite a retry under the same question number. If still stuck, explain from the paper and check with a different example. Move on when the reader has made the point.

Finish with a short account of what the reader explained independently, what required hints, and what to review next, with one source location. Limit judgments to what the reader demonstrated.
