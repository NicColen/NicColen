# Ni Cao

**Data science · Machine learning engineering · Computer vision**

I studied applied mathematics for my undergrad. I am currently building software for environmental testing teams and working on computer vision for species identification. My work starts with how people record observations in the field and follows those records through to model evaluation.

[Explore LADA](https://github.com/NicColen/LADA-Showcase) · [Watch the 2:24 tour](https://niccolen.github.io/LADA-Showcase/) · [Try the split audit](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html) · [Python code](https://github.com/NicColen/LADA-Showcase/blob/main/example/encounters.py) · [LinkedIn](https://www.linkedin.com/in/ni-cao-813b83227/)

## LADA · Environmental data and ML evaluation

A field observer counts three sandpipers. [One photograph shows two birds and another shows all three](https://niccolen.github.io/LADA-Showcase/#view-a). That gives us **five bounding boxes, three birds and one encounter**. A random split could put the same bird in both training and testing.

LADA connects field collection, laboratory review and image annotation in **Django and PostgreSQL**. The [public showcase](https://github.com/NicColen/LADA-Showcase) uses synthetic records. The application and operational data stay private.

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
