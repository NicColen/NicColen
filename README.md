# Ni Cao

**Applied mathematics · Computer vision · ML engineering**

I studied applied mathematics and now build software for environmental testing teams. In my work on species identification, I design tools for recording field observations and use those records to train and evaluate computer vision models. I’m especially interested in few-shot learning and how well models generalize to new survey sites.

[Species recognition](https://github.com/NicColen/LAIC-ai) · [Prune and Logical AI](#prune-and-logical-ai) · [Applied research](#applied-research) · [LinkedIn](https://www.linkedin.com/in/ni-cao-813b83227/)

## LADA · Environmental workflows and ML data integrity

### [▶ New film · LADA in action (3:16)](https://niccolen.github.io/LADA-Showcase/)

[![Play LADA in action. One survey. Many hands. An illustrated sandpiper stands in a tracking frame.](https://raw.githubusercontent.com/NicColen/LADA-Showcase/main/film/intro.svg)](https://niccolen.github.io/LADA-Showcase/)

I built LADA in **Django and PostgreSQL** to connect field observations, laboratory assignments and client quotations. In the film, two photographs of three sandpipers produce **five bounding boxes and one encounter**. Splitting by image could put the same bird in training and evaluation.

[Explore LADA](https://github.com/NicColen/LADA-Showcase) · [Try the split audit](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html) · [Inspect the Python implementation](https://github.com/NicColen/LADA-Showcase/blob/main/example/encounters.py)

### Detailed tours

| Explore a case study | Watch the tour |
| --- | --- |
| **[ML dataset integrity](https://github.com/NicColen/LADA-Showcase/blob/main/docs/routes/ml-data-integrity.md)**<br>Group related images across releases and flag conflicts with prior test assignments. | **[▶ Dataset integrity · 6:41](https://niccolen.github.io/LADA-Showcase/ml/)**<br><br>**[▶ Species workflow · 6:16](https://niccolen.github.io/LADA-Showcase/ml/workflow/)** |
| **[Reliable laboratory workflows](https://github.com/NicColen/LADA-Showcase/blob/main/docs/routes/laboratory-workflows.md)**<br>Validate staff availability against subgroup bookings and commit schedule changes atomically. | **[▶ Scheduling · 6:31](https://niccolen.github.io/LADA-Showcase/scheduling/)** |
| **[Quotation and approval automation](https://github.com/NicColen/LADA-Showcase/blob/main/docs/routes/quotation-approvals.md)**<br>Bind approval to a priced revision and archive the issued PDF. | **[▶ Quotation · 5:00](https://niccolen.github.io/LADA-Showcase/quotation/)** |

The [public showcase](https://github.com/NicColen/LADA-Showcase) uses fictional records. The bird images are AI-generated. The introductory film uses simulated detection suggestions and confidence scores. The application and operational data stay private.

## Species recognition · [LAIC-ai](https://github.com/NicColen/LAIC-ai)

**[Public waterbird pilot](https://github.com/NicColen/LAIC-ai/blob/main/docs/waterbirds.md)** · I compared three classifiers on frozen **BioCLIP 2 ViT-L/14** features from 96 iNaturalist photographs of six species. For the centered prototype classifier (CL2N), mean top-1 macro recall rose from **84.33%** with one labeled observation per species to **95.83%** with five. The second observation per species accounted for 7.79 of the 11.50 percentage points gained. This single-source pilot leaves transfer to new survey sites untested.

<details>
<summary><strong>Compare the learning curves</strong> · 48 fixed queries across 50 paired draws</summary>

[![Macro recall at one, two, three and five observations per species for CL2N, cosine prototypes and logistic regression.](https://raw.githubusercontent.com/NicColen/LAIC-ai/main/examples/waterbirds.svg)](https://github.com/NicColen/LAIC-ai/blob/main/docs/waterbirds.md#results-on-public-photographs)

I varied the labeled examples across 50 draws while keeping the same eight evaluation photos per species. Each observer account contributed just one photograph, so the pilot couldn’t compare repeat views.

[Per-species results](https://github.com/NicColen/LAIC-ai/blob/main/docs/waterbirds.md#which-species-benefited) · [Aggregate data](https://github.com/NicColen/LAIC-ai/blob/main/benchmark/results.json)

</details>

**[Which bird photograph should we label next?](https://github.com/NicColen/LAIC-ai/blob/main/docs/next-encounter.md)** Adding one example per species took six labels. My proposed field study asks how to spend just one. For a plover, I’d compare another frame from the same burst with two fresh encounters, one equally clear and one distant but identifiable. I’d keep the evaluation birds, candidate species and zero-shot baseline fixed and report accuracy per bird and per survey.

In a separate field project, I used **RT-DETR** fine-tuned on regional imagery to locate birds. I trained a species classification head on locally annotated crops using **BioCLIP 2** features.

### How I define a held-out example

LADA links images by encounter, confirmed identity and duplicate evidence. A connected component stays in one partition across dataset versions. A separate [site holdout](https://github.com/NicColen/LADA-Showcase/blob/main/docs/engineering.md#evaluation-limits) would test whether the model generalizes to new locations.

<details>
<summary><strong>Reproduce the decision in Python</strong> · 23 tests, standard library only</summary>

[![The interactive split audit links A and B through a shared encounter and B and C through the same bird. A is already reserved for testing.](https://raw.githubusercontent.com/NicColen/LADA-Showcase/main/assets/split-audit.png)](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html)

**Try changing one fact.** In the [five-photo audit](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html), turn on **Only the system has verified C**. The whole group goes on hold. A must stay in the test set, C can only be used for training, and B connects them.

With Python 3.10 or newer, run the following commands.

```sh
git clone https://github.com/NicColen/LADA-Showcase.git
cd LADA-Showcase
python example/encounters.py --machine --json
python example/encounters.py --machine --unlink --json
python -m unittest discover -s example -v
```

The first audit returns `HOLD` for A, B and C. The second models a different survey where B and C have no confirmed identity link. A and B stay in test, and C goes to training.

The audit uses graph traversal to group linked photos. Under [independent 70/15/15 allocation](https://github.com/NicColen/LADA-Showcase/blob/main/example/README.md#a-baseline-for-comparison), three related photos have a **65.025%** chance of landing in more than one partition. The [tests](https://github.com/NicColen/LADA-Showcase/blob/main/example/test_audit.py) verify this theoretical baseline by enumeration.

</details>

## Prune and Logical AI

**Sparse visual representations · Shanghai Jiao Tong University.** I investigated how multiplicative gates affect shape recognition when texture cues are absent. In **Prune**, a two-stream PyTorch CNN can multiply corresponding activations at selected layers. Each unit learns a mixture of zero, identity and `tanh`, with a sparsity penalty that favors simpler responses.

I then proposed a stronger sparsity penalty for a **SwiGLU feed-forward block**, where one projection gates another through elementwise multiplication. The study paired the block with positional encoding and compared shape recognition accuracy against baseline SwiGLU over training iterations.

**Logical AI · Few-shot rule induction.** Given a few labeled examples, can a network infer a rule involving a pair of features that never defined a training rule? A parameter-matched PyTorch experiment crosses two ways of retrieving context (uniform pooling or multi-head cross-attention) with two ways of applying it (addition or elementwise gating).

<details>
<summary><strong>Experimental design and reference results</strong> · 150 Boolean functions</summary>

The task draws AND, OR and XOR rules over six binary inputs with optional negation. Grouping by input pair gives 100 training, 20 validation and 30 test functions. Each query differs from every demonstration in its episode. A separate lookup control assigns random labels to keys that recur at query time.

With 16 demonstrations and 16 queries per episode, averaging over all rules consistent with the demonstrations gave **99.23%** query accuracy across 512 test episodes. A Hamming nearest-neighbor classifier reached **79.86%**. These reference predictors establish how informative the demonstrations are. The neural comparison remains open.

</details>

## Applied research

- **Mathematical imaging · University of Liverpool** — I developed a Lloyd-inspired centroid update for generalized balanced power diagrams to simulate the evolution of anisotropic crystal grains.
- **Quantitative research · Huatai Securities** — I constructed centroid and deviation features from intraday market data and compared LASSO, gradient boosting, support vector machines and LSTMs for next-minute index futures return prediction.
- **Applied statistics · SynLife** — I led four interns in a consumer study and used ANOVA to compare willingness to pay a premium for biodegradable products across demographic groups.

## Systems engineering

- **[Lab Desktop Integrity Checker](https://github.com/NicColen/lab-desktop-integrity-checker)** — An offline PowerShell tool for reviewing Windows event logs. It preserves EVTX evidence and limits session associations to contiguous records with matching account and logon identifiers.
- **[LADA scheduling](https://github.com/NicColen/LADA-Showcase/blob/main/docs/engineering.md#booking-changes)** — A single transaction validates a batch of staff moves. A request ID and payload digest make retries idempotent.
- **[Versioned approvals](https://github.com/NicColen/LADA-Showcase/blob/main/docs/engineering.md#versioned-approval)** — A reviewer approves specific quotation inputs. The issued edition preserves the PDF bytes that the user previewed.

I’d like to hear from people working on field imagery, evaluation design or tools for expert review. [Connect with me on LinkedIn](https://www.linkedin.com/in/ni-cao-813b83227/).
