# Ni Cao

**Data science · Machine learning engineering · Computer vision**

I studied applied mathematics for my undergrad. I am currently building software for environmental testing teams and working on computer vision for species identification. My work starts with how people record observations in the field and follows those records through to model evaluation.

## LADA · Environmental workflows and ML data integrity

### [▶ New film · LADA in action (3:16)](https://niccolen.github.io/LADA-Showcase/)

[![Play LADA in action. One survey. Many hands. An illustrated sandpiper stands in a tracking frame.](https://raw.githubusercontent.com/NicColen/LADA-Showcase/main/film/intro.svg)](https://niccolen.github.io/LADA-Showcase/)

I build LADA with **Django and PostgreSQL**. In the film, a coastal survey team turns wildlife photos into a reviewed dataset, schedules a return visit and prepares a client quotation.

[Explore LADA](https://github.com/NicColen/LADA-Showcase) · [Try the split audit](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html) · [Python code](https://github.com/NicColen/LADA-Showcase/blob/main/example/encounters.py) · [LinkedIn](https://www.linkedin.com/in/ni-cao-813b83227/)

### Detailed tours

| Explore a case study | Watch the tour |
| --- | --- |
| **[ML dataset integrity](https://github.com/NicColen/LADA-Showcase/blob/main/docs/routes/ml-data-integrity.md)**<br>Can a new photo of a bird in the test set slip into training? | **[▶ Dataset integrity · 6:41](https://niccolen.github.io/LADA-Showcase/ml/)**<br><br>**[▶ Species workflow · 6:16](https://niccolen.github.io/LADA-Showcase/ml/workflow/)** |
| **[Reliable laboratory workflows](https://github.com/NicColen/LADA-Showcase/blob/main/docs/routes/laboratory-workflows.md)**<br>Can one sampler leave early without delaying the lab work? | **[▶ Scheduling · 6:31](https://niccolen.github.io/LADA-Showcase/scheduling/)** |
| **[Quotation and approval automation](https://github.com/NicColen/LADA-Showcase/blob/main/docs/routes/quotation-approvals.md)**<br>Does the client PDF match the USD 3,080 quote the manager approved? | **[▶ Quotation · 5:00](https://niccolen.github.io/LADA-Showcase/quotation/)** |

The [public showcase](https://github.com/NicColen/LADA-Showcase) uses fictional records. The bird images are AI-generated. The introductory film uses simulated detection suggestions and confidence scores. The application and operational data stay private.

### Try the split audit

A field observer counts three sandpipers. [One photograph shows two birds and another shows all three](https://niccolen.github.io/LADA-Showcase/LADA-Scenes.html#view-a). That gives us **five bounding boxes, three birds and one encounter**. A random split could put the same bird in both training and testing.

[![The interactive split audit links A and B through a shared encounter and B and C through the same bird. A is already reserved for testing.](https://raw.githubusercontent.com/NicColen/LADA-Showcase/main/assets/split-audit.png)](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html)

**Try changing one fact.** In the [five-photo audit](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html), turn on **Only the system has verified C**. The whole group goes on hold. A must stay in the test set, C can only be used for training, and B connects them.

<details>
<summary><strong>Reproduce the decision in Python</strong> · 23 tests, standard library only</summary>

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

### Engineering decisions

- [Dataset releases](https://github.com/NicColen/LADA-Showcase/blob/main/docs/engineering.md#dataset-releases) — How do duplicate images, earlier test assignments and human review affect which crops enter a training set?
- [Versioned approvals](https://github.com/NicColen/LADA-Showcase/blob/main/docs/engineering.md#versioned-approval) — What happens when an analyst revises results after a reviewer has commented?
- [Scheduling](https://github.com/NicColen/LADA-Showcase/blob/main/docs/engineering.md#booking-changes) — How can two individually valid edits create a double booking?

## Species classification · In progress

I’m building a **PyTorch** pipeline for species images. I train a classification head on features from a frozen encoder, then fine-tune the encoder. I plan to compare performance on new encounters at familiar sites with performance at [entirely new survey sites](https://github.com/NicColen/LADA-Showcase/blob/main/docs/engineering.md#evaluation-limits). I want to understand how much the classifier relies on background cues when identifying a bird.

## Research and applied work

- **Neural networks · Shanghai Jiao Tong University** — I explored whether multiplicative interactions could help a network recognise shapes when texture cues were absent.
- **Mathematical imaging · University of Liverpool** — At the Centre for Mathematical Imaging Techniques, I worked on a centre-of-mass update for geometric models of crystal grain growth.
- **Applied statistics · SynLife** — I led four interns on a consumer survey and used ANOVA to compare groups. The analysis informed product and pricing decisions for biodegradable materials.
- **Quantitative research · Huatai Securities** — I compared regularised regression and neural networks on minute-by-minute index futures data.

I’d like to hear from people working on field imagery, evaluation design or tools for expert review. [Connect with me on LinkedIn](https://www.linkedin.com/in/ni-cao-813b83227/).
