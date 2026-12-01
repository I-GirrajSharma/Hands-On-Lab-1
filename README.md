# Hands-On Lab 1: Adult income data

This repository contains `adult.csv`, a tabular dataset suitable for introductory data exploration and classification practice. The file appears to describe census-record attributes and an income band. The repository does not include lab instructions or analysis code, so this README documents the data rather than claiming a specific completed exercise.

## Dataset

`adult.csv` has 15 columns:

- **Target:** `income` (observed values include `<=50K` and `>50K`).
- **Demographic and household attributes:** `age`, `marital.status`, `relationship`, `race`, `sex`, and `native.country`.
- **Education and work attributes:** `education`, `education.num`, `workclass`, and `occupation`.
- **Other numeric fields:** `fnlwgt`, `capital.gain`, `capital.loss`, and `hours.per.week`.

Some categorical cells use `?` as a missing-value marker. Handle these explicitly during cleaning; do not treat them as ordinary categories by accident.

## Provenance and licensing

The columns resemble the [UCI Adult (Census Income) dataset](https://archive.ics.uci.edu/dataset/2/adult), but this repository does not identify the exact upstream copy, any transformations, or when it was obtained. Treat UCI as a possible reference, not verified provenance.

No dataset license or attribution is recorded in this repository, and there is no `LICENSE` file. Check and follow the original source's terms before reuse or redistribution; do not assume this copy is public domain or covered by a particular license.

## Responsible use

The data includes sensitive attributes such as race and sex, alongside income labels. It reflects historical data and may encode social inequities. Use it for learning and critical evaluation, not as a basis for real decisions about people. Associations in the data are not causal explanations or measures of an individual's worth.

## Quick start

With pandas installed, load the CSV and convert `?` markers to missing values:

```python
import pandas as pd

adult = pd.read_csv("adult.csv", na_values="?")
print(adult.shape)
print(adult["income"].value_counts(dropna=False))
```
