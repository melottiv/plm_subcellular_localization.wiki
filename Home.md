# Protein Subcellular Localization Prediction

This project focuses on predicting protein subcellular localization using traditional sequence features and protein language model (PLM) embeddings (ESM-2 and ProtT5).

## Getting started

Before starting:

1. **HPC access:** Complete the [[HPC onboarding](https://ailb-hpc.ing.unimore.it/coldfront/onboard)](https://ailb-hpc.ing.unimore.it/coldfront/onboard). Use the SLURM account `ai4bio2026` when submitting jobs.
2. **PLM cache:** Set the following environment variables in your SLURM scripts to use the shared model cache:

   ```bash
   export HF_HUB_CACHE=/work/h2020deciderficarra_shared/cache_plm
   export HF_HUB_OFFLINE=1
   ```

3. **Project guidelines:** Read the [[Project Requirements](https://github.com/melottiv/plm_subcellular_localization/wiki/Home/Project-Requirements)](Project-Requirements) and follow the instructions in the other Wiki pages.

## Project resources

- [[DeepLoc 2.0 dataset](https://services.healthtech.dtu.dk/services/DeepLoc-2.0/)](https://services.healthtech.dtu.dk/services/DeepLoc-2.0/)
- [[ESM-2](https://huggingface.co/facebook/esm2_t33_650M_UR50D)](https://huggingface.co/facebook/esm2_t33_650M_UR50D)
- [[ProtT5](https://huggingface.co/Rostlab/prot_t5_xl_uniref50)](https://huggingface.co/Rostlab/prot_t5_xl_uniref50)
- [[HPC documentation](https://ailb-hpc.ing.unimore.it/coldfront/documentation)](https://ailb-hpc.ing.unimore.it/coldfront/documentation)

All project instructions and technical details are provided in this Wiki.