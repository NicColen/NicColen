# Ni Cao

I studied applied mathematics at the University of Liverpool. Today I build software for environmental testing teams and work on computer vision for species identification.

**When a model identifies a bird correctly, did it recognise the species, a familiar individual or the shoreline in the background?**

## [LADA](https://github.com/NicColen/LADA-Showcase) · From field observations to ML datasets

[Watch the tour · 2:24](https://niccolen.github.io/LADA-Showcase/) · [Try the split audit](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html) · [Read the Python code](https://github.com/NicColen/LADA-Showcase/blob/main/example/encounters.py)

LADA connects field collection, laboratory review and wildlife image annotation in Django and PostgreSQL. In the [annotation replay](https://niccolen.github.io/LADA-Showcase/#view-a), two views of a flock produce **five boxes around three birds**. Counting the boxes would overstate the number of birds. Splitting the photos at random could put the same bird in both training and testing.

[![In the split audit, photos A and B share an encounter, and B and C show the same bird. A is already in the test set.](https://raw.githubusercontent.com/NicColen/LADA-Showcase/main/assets/split-audit.png)](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html)

In the [interactive audit](https://niccolen.github.io/LADA-Showcase/LADA-Demo.html), switch on **Only the system has verified C**. The audit puts the group on hold. Photo A is already reserved for testing, and C still needs human review. The [Python example](https://github.com/NicColen/LADA-Showcase/tree/main/example) uses a graph traversal to find connected photos. Its [tests](https://github.com/NicColen/LADA-Showcase/blob/main/example/test_audit.py) check the decisions and verify a probability calculation by enumeration. The public examples use synthetic data.

## Species classification · In progress

I’m working on a PyTorch pipeline for species images, starting with a frozen image encoder and then fine-tuning it. I want to compare performance on new encounters at familiar locations with performance at [entirely new survey sites](https://github.com/NicColen/LADA-Showcase/blob/main/docs/engineering.md#evaluation-limits).

## Earlier work

- **Mathematical imaging** · At Liverpool’s Centre for Mathematical Imaging Techniques, I worked on a centre-of-mass update for modelling how crystal grains change shape.
- **Quantitative research** · At Huatai Securities, I compared regularised regression and neural networks on minute-by-minute index futures data.
- **Applied statistics** · At SynLife, I used ANOVA to compare consumer groups and analysed survey responses to inform product and pricing decisions.

[Connect on LinkedIn](https://www.linkedin.com/in/ni-cao-813b83227/)
