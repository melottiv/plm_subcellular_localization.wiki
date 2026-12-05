# Project Requirements

The project requirements depend on the number of students working together.

## Experimental requirements

| Requirement | Individual project | Group of 2 |
|---|---|---|
| Input representations | Traditional features, PLM embeddings and combined representations | Same |
| Classifiers | Logistic Regression or MLP | Both Logistic Regression and MLP |
| Data splits | Random split and provided homology-aware split | Random split and two sequence-identity thresholds, if feasible |
| Hyperparameter tuning | Grid Search | Grid Search or Optuna |
| Cross-validation | 5-fold cross-validation | 5-fold cross-validation |
| Statistical analysis | Mean and standard deviation across folds | 95% confidence intervals and statistical comparisons |
| Ablation studies | At least 1 | At least 2 |
| Error analysis | Analysis by class | Analysis by class and sequence similarity |
| HPC usage | Required | Required |

## General requirements

### Input representations

You are expected to compare:

- Traditional handcrafted sequence features.
- Embeddings extracted from pretrained protein language models.
- A combined representation integrating both types of features.

### Classifiers

Logistic Regression (LR) and Multi-Layer Perceptron (MLP) are the recommended classifiers.

The choice of classifier should be justified according to the characteristics of the input representations and the experimental objectives.

### Data splitting

You must investigate the effect of different data splitting strategies.

In particular, compare random splitting with sequence identity-based splitting to investigate the impact of sequence similarity between training and test proteins.

The provided homology-aware split uses a 30% sequence identity threshold. An additional experiment using a different threshold is required, provided that the resulting clusters allow an appropriate cross-validation strategy.

### Hyperparameter tuning and cross-validation

Use 5-fold cross-validation to evaluate model performance.

Hyperparameter tuning should be performed using an appropriate strategy, such as Grid Search or Optuna.

Clearly distinguish between the cross-validation used for hyperparameter selection and the procedure used to estimate final model performance. If the same cross-validation scores are used both for model selection and performance reporting, discuss the potential selection bias.

### Ablation studies

Ablation studies should investigate the contribution of individual components of the proposed approach.

Examples include:
- Removing selected groups of traditional features.
- Comparing different input representations.
- Evaluating the contribution of individual PLMs to a combined representation.

Each ablation should address a specific research question.

### Error analysis

Investigate model errors beyond aggregate performance metrics.

At a minimum, analyse performance across the different localization classes. Groups of two should additionally investigate how prediction errors relate to sequence similarity.

## Experimental design and reporting

Every experiment must have a clear motivation and a specific objective.

Avoid running all possible combinations of representations, classifiers, data splits and hyperparameters without a clear experimental rationale.

The final report should include:

- A description of the experimental methodology.
- Justification of the main design choices.
- Appropriate performance metrics.
- Statistical analysis and uncertainty estimates.
- Comparison and interpretation of the results.
- Error analysis.
- Limitations of the proposed approach.

Reproducibility is essential: document random seeds, hyperparameters, data partitions and software versions.