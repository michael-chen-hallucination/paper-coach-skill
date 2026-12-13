# Paper Coach · Two worked examples

[简体中文](reading-notes.md)　|　**English** · [Back to the project](../README.en.md)

Pick a paper, read the brief, then close your notes and answer the last question. To keep practicing, select `@paper-coach-en`, paste the paper link, and say “I've read it. Quiz me one question at a time.” You can also send your own explanation.

## 01 · Can a translation model predict every position at once?

**[Attention Is All You Need](https://papers.nips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf)** · Vaswani et al., 2017, conference version

The Transformer lets words exchange information directly. During training it computes predictions at many positions in parallel. When translating a new sentence, it still needs the words generated so far to predict the next one.

### What changed?

In a recurrent neural network (RNN), a signal from the first word travels through a sequence of states to reach the last word. How can we shorten that path? Earlier models already used attention. The Transformer removes recurrence and convolution from sequence processing, uses attention to connect positions, and adds positional information to represent order. [Sections 1–3](https://papers.nips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf#page=2)

### How it works

Each position compares a **query** with the **keys** of other positions. The resulting scores determine how much of each **value** to use. Multiple attention heads can do this in parallel using different projections. [Figure 2 and equation 1](https://papers.nips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf#page=4)

**Source sentence → add position information → encode context with self-attention → combine the source with the translation so far → predict the next token → repeat until done.**

During training the reference translation is available. Shifting it right by one position and masking future positions lets the model practice predicting many tokens at once. At inference time, it must generate its own prefix. [Figure 1 and section 3.1](https://papers.nips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf#page=3)

### Teaching example · Translating “I run”

Imagine the model has generated “我” and is predicting what comes next. Look at just one head reading the source sentence. To make the arithmetic easy, replace vectors with single numbers.

| Source word | Scaled score | Exponential | Weight | Value | Contribution |
| --- | ---: | ---: | ---: | ---: | ---: |
| I | 0 | 1 | 1/4 | 2 | 0.5 |
| run | ln 3 | 3 | 3/4 | 6 | 4.5 |

The head returns **0.5 + 4.5 = 5**. The weights control how much each source contributes. The values supply the content. Later layers must still compute a probability distribution over the vocabulary. The number 5 alone cannot tell us whether the next token will be “跑.”

### What the evidence supports

On the WMT 2014 English-to-German test set, Transformer (big) scored 28.40 BLEU versus 26.36 for the best previous system listed, the ConvS2S ensemble. That is a gain of **2.04 points**. Higher BLEU generally indicates closer agreement with reference translations. The systems differ in several ways, so this table alone cannot credit multi-head attention with the entire gain. [Table 2 and section 6.1](https://papers.nips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf#page=8)

**Reread** the right half of Figure 1. Follow the arrows from the target tokens to the layer that prevents the decoder from seeing future answers.

**Close your notes.** Suppose the reference translation is “I love you.” Where do the first two words come from when predicting the third word during training and during translation? How does that difference affect parallelism?

---

## 02 · How many neighbors does one extra vertex guarantee?

**[Induced subgraphs of hypercubes and a proof of the Sensitivity Conjecture](https://arxiv.org/pdf/1907.00847)** · Hao Huang, 2019, arXiv v2

Treat all binary strings of length $n$ as vertices. Connect two vertices if they differ in exactly one bit. Choose half of the vertices plus one and retain every edge between them. Some chosen vertex must have at least $\sqrt n$ chosen neighbors. This graph result resolves the Sensitivity Conjecture for Boolean functions. [Theorem 1.1](https://arxiv.org/pdf/1907.00847#page=1)

### What changed?

At exactly half, we can choose all strings with an even number of ones. Flipping any one bit changes parity, so the chosen vertices share no edges. If we choose one more vertex, even allowing ourselves to pick the entire set again, how many neighbors can we guarantee for some vertex? Huang improved a logarithmic lower bound to a square-root bound.

### How it works

Huang labels the edges $+1$ or $-1$ to construct a symmetric matrix $A$. The signs make terms cancel when the matrix is squared, giving $A^2=nI$. Every eigenvalue must therefore be $+\sqrt n$ or $-\sqrt n$. The diagonal is zero, so the sum of eigenvalues is zero and the two signs occur equally often. [Lemma 2.2](https://arxiv.org/pdf/1907.00847#page=4)

**Sign the edges → find the full spectrum → keep the chosen rows and columns → use interlacing to retain a lower bound → translate it into a bound on the number of neighbors.**

Here is where the extra vertex matters. Order the eigenvalues from largest to smallest. After deleting the rows and columns for $k$ vertices, the largest remaining eigenvalue is at least the original matrix's $(k+1)$-st largest eigenvalue. We deleted fewer than half, so that index is still in the positive half. Lemma 2.3 bounds the number of neighbors of the most connected vertex from below by this submatrix's largest eigenvalue. [Lemmas 2.1, 2.3 and proof of Theorem 1.1](https://arxiv.org/pdf/1907.00847#page=3)

### Teaching example · A square

For $n=2$, walk around the square in the order `00 → 01 → 11 → 10 → 00`. The opposite vertices `00` and `11` share no edge. Add `01`. We have now removed just one vertex from the full square. With $k=1$, the second-largest original eigenvalue is $\sqrt 2$. Neighbor counts are integers, so some vertex must have at least two neighbors. Count them for `00`, `11`, and `01` to get **1, 1, 2**.

### What the proof establishes

Sensitivity $s$ is the maximum, over inputs, of the number of individual bits whose separate flips change the output. Block sensitivity $bs$ counts disjoint groups of bits, each of which changes the output when flipped as a group, again maximizing over inputs. Using earlier results connecting graphs and Boolean functions, Huang derives $bs\le s^4$ for every Boolean function. The proof leaves open whether the exponent four is optimal. [Theorems 1.3–1.5](https://arxiv.org/pdf/1907.00847#page=3)

**Reread** the interlacing index on page 5. Which half of the spectrum would it fall in if we kept exactly half of the vertices?

**Close your notes.** A friend claims that if you choose more than half of the vertices, *every* chosen vertex has at least $\sqrt n$ chosen neighbors. Use the square to evaluate that claim, then restate the theorem in your own words.
