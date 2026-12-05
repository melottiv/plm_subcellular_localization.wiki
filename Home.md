# Protein Subcellular Localization Prediction

Welcome to the project documentation!

The goal of this project is to investigate how different protein sequence representations and machine learning approaches can be used to predict protein subcellular localization.

This Wiki collects the main guidelines, technical instructions and methodological recommendations needed to carry out the project.

## Project objectives

The project aims to investigate the predictive value of different protein representations:

1. **Traditional sequence features**, such as amino acid composition and other handcrafted descriptors.
2. **Protein Language Model embeddings**, extracted using ESM-2 and ProtT5.
3. **Combined representations**, integrating traditional features and PLM embeddings.

The representations will be evaluated using machine learning classifiers and different data splitting strategies.

## Getting started

The recommended starting point is:

1. Read the [[Project Requirements](https://github.com/melottiv/plm_subcellular_localization/wiki/Project-Requirements)](Project-Requirements).
2. Download and inspect the dataset following [[Dataset and Data Splits](https://github.com/melottiv/plm_subcellular_localization/wiki/Dataset-and-Data-Splits)](Dataset-and-Data-Splits).
3. Configure your environment and access the HPC cluster using the [[HPC Guide](https://github.com/melottiv/plm_subcellular_localization/wiki/HPC-Guide)](HPC-Guide).
4. Read the instructions for [[Protein Language Models](https://github.com/melottiv/plm_subcellular_localization/wiki/Protein-Language-Models)](Protein-Language-Models).
5. Plan your experiments according to the [[Experimental Design](https://github.com/melottiv/plm_subcellular_localization/wiki/Experimental-Design)](Experimental-Design) guidelines.

## Experimental methodology

The project is not intended to be a simple collection of model runs and performance scores.

Every experiment should address a specific research question. Choices concerning feature extraction, data splitting, model selection and evaluation must be properly motivated.

A limited number of well-designed experiments, supported by appropriate statistical analyses, is preferable to a large number of poorly justified configurations.

## Important resources

- [[DeepLoc 2.0](https://services.healthtech.dtu.dk/services/DeepLoc-2.0/)](https://services.healthtech.dtu.dk/services/DeepLoc-2.0/)
- [[ESM-2 – Hugging Face](https://huggingface.co/facebook/esm2_t33_650M_UR50D)](https://huggingface.co/facebook/esm2_t33_650M_UR50D)
- [[ProtT5 – Hugging Face](https://huggingface.co/Rostlab/prot_t5_xl_uniref50)](https://huggingface.co/Rostlab/prot_t5_xl_uniref50)
- [[University HPC documentation](https://ailb-hpc.ing.unimore.it/coldfront/documentation)](https://ailb-hpc.ing.unimore.it/coldfront/documentation)

Please refer to the individual Wiki pages for detailed instructions.