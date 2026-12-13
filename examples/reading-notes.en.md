# Paper Coach · Five worked examples across disciplines

[简体中文](reading-notes.md)　|　**English** · [Back to the project](../README.en.md)

Pick a paper, read the brief, then close your notes and answer the last question. To keep practicing, select `@paper-coach-en`, paste the paper link, and say “I've read it. Quiz me one question at a time.” You can also send your own explanation.

[AI](#ai) · [Mathematics](#math) · [Physics](#physics) · [Biology](#biology) · [Chemistry](#chemistry)

<a name="ai"></a>

## 01 · Can a translation model predict every position at once?

[简体中文](reading-notes.md#ai)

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

<a name="math"></a>

## 02 · How many neighbors does one extra vertex guarantee?

[简体中文](reading-notes.md#math)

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

---

<a name="physics"></a>

## 03 · How can a gravitational-wave detector weigh black holes?

[简体中文](reading-notes.md#physics)

**[Observation of Gravitational Waves from a Binary Black Hole Merger](https://doi.org/10.1103/PhysRevLett.116.061102)** · Abbott et al., 2016

Two LIGO observatories recorded a signal that rose rapidly in frequency. By comparing the data with waveforms predicted by general relativity, the researchers identified a black hole merger and estimated the masses of the two black holes.

### From measurement to inference

Look at [Figure 1](https://dcc.ligo.org/public/0122/P150914/014/LIGO-P150914_Detection_of_GW150914.pdf#page=2). The quantity plotted over time is strain, a fractional change in length. The wave frequency rose from about 35 to 250 Hz. The team checked whether the signals at the two sites agreed, estimated how often noise could produce a comparable event, and compared the data with waveforms for different mass combinations.

**Strain at two sites → check signal consistency and noise → compare theoretical waveforms → infer a range of masses consistent with the data.**

### Teaching example · Where did the missing mass go?

The source-frame estimates in [Table I and section VI](https://dcc.ligo.org/public/0122/P150914/014/LIGO-P150914_Detection_of_GW150914.pdf#page=7) give about 36 and 29 solar masses. Together that makes 65. The remnant weighs about 62 solar masses. The difference, **65 − 62 = 3**, corresponds to the rest energy of roughly three solar masses radiated as gravitational waves.

This subtraction checks the scale of the result. The paper uses fits to numerical simulations to estimate the radiated energy. Its 90% credible interval spans roughly 2.5 to 3.5 solar masses times the speed of light squared. Three rounded numbers alone cannot give you that interval.

**Close your notes.** A friend says the instruments directly displayed 36 and 29. How would you use Figure 1 and Table I to explain where those numbers came from?

---

<a name="biology"></a>

## 04 · If biomass fell by three quarters, did insect counts fall just as far?

[简体中文](reading-notes.md#biology)

**[More than 75 percent decline over 27 years in total flying insect biomass in protected areas](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0185809)** · Hallmann et al., 2017

The researchers estimated a seasonally weighted decline of about 76.7% in flying insect biomass at the protected sites they studied in Germany between 1989 and 2016. To interpret that number, first ask what they weighed and what they compared.

### From samples to a long-term trend

The study covered 63 locations and 96 combinations of site and year. Only 26 sites had observations in multiple years. The sites sampled varied by year, and catches varied by season. The authors modeled seasonal patterns, habitat type, and differences between sites before comparing the estimated totals for the same seasonal window in two years. [Figure 2](https://doi.org/10.1371/journal.pone.0185809.g002)

**Record mass and sampling duration → estimate daily biomass → sum estimates from April 1 to October 30 in each comparison year → calculate the decline.**

### Teaching example · Two ways to get the same drop

Suppose the initial catch consists of 100 insects averaging 4 milligrams each, or 400 milligrams in total. The next catch over an equal period weighs 100 milligrams. Both scenarios below produce the same 75% drop.

| Scenario | Insects | Mean mass per insect | Total mass |
| --- | ---: | ---: | ---: |
| Fewer insects | 25 | 4 mg | 100 mg |
| Smaller insects | 100 | 1 mg | 100 mg |

Total mass alone leaves the number of individuals undetermined. These numbers are illustrative. The researchers found a similar trend when they restricted their analysis to the 26 sites sampled in multiple years. That check addresses changes in site selection while leaving the cause of the decline unresolved. [Figure 4](https://doi.org/10.1371/journal.pone.0185809.g004)

**Close your notes.** If you wanted to find out which species declined in number, what data would you want alongside total mass?

---

<a name="chemistry"></a>

## 05 · Can a peak in a mass spectrum reveal a soccer ball?

[简体中文](reading-notes.md#chemistry)

**[C₆₀: Buckminsterfullerene](https://www.nature.com/articles/318162a0)** · Kroto et al., 1985

Under certain conditions, a cluster containing 60 carbon atoms produced a striking peak in the mass spectrum. Why 60? The authors proposed a closed carbon cage shaped like a soccer ball to account for the cluster's apparent stability.

### From composition to structure

Compare the [three spectra in Figure 3](https://crai.ub.edu/sites/default/files/exposicions/crai.fq/fullerenes/article_nature.pdf#page=2). The horizontal axis gives the number of carbon atoms per cluster. Across the three conditions, the peak at 60 ranges from slightly above its neighbors to dominant. Now look at the [soccer ball in Figure 1](https://crai.ub.edu/sites/default/files/exposicions/crai.fq/fullerenes/article_nature.pdf#page=1). A closed cage gives each carbon three neighbors, avoiding the exposed edges of a flat fragment.

**Compare peaks → identify the unusual atom count → propose a structure with plausible bonding → check whether its geometry accommodates 60 atoms.**

### Teaching example · Count the vertices

A traditional soccer ball has 12 pentagons and 20 hexagons. Counting the corners on each panel gives **12 × 5 + 20 × 6 = 180**. Three panels share each vertex, so there are **180 ÷ 3 = 60** vertices. Placing one carbon atom at each vertex gives the observed count.

That establishes compatibility. Two structures with the same 60 carbon atoms and identical isotopic composition could still connect those atoms differently. Keep the structural hypothesis in this 1985 letter separate from the evidence obtained later.

**Close your notes.** If a rival structure had 60 vertices too, which evidence in the paper would leave the two candidates tied? What new information about the molecule would help?
