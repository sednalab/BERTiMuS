

## Folder Structure

```bash
├── experiments
│   ├── src 
│      ├── 1.mask-mutate # using CodeBERT to mask the tokens of Simulink text and generate predictions as mutations
│      ├── 2.inject faluts # inject faults into Simulink to get mutants
│      ├── 3.mutation testing # mutation testing on BERTiMuS and FIM mutants
│      ├── 4.visualization # visualization code to draw pie charts
│   ├── data 
│      ├── mask-mutate 
│          ├── mutating_simu_models # XML format file of Simulink models to be mutated
│          ├── processed_mutation_data  # textual format of Simulink models to be mutated
│          ├── mutation_output # predicted mutation results
│      ├── saved_model # Checkpoint of CodeBERT pre-trained on Simulink corpus 
│   ├── results 
│      ├──subject models # original five Simulink models used for mutation
│      ├── mutant models # Mutants of the five models of both BERTiMuS mutants and FIM mutants
│      ├── mutation predictions # information of each mutant: block ID, original property value, mutated value
│      ├──mutation testing results # mutation testing results of FIM and BERTiMuS mutants

```

## Run

To reproduce the results in the paper, follow these steps:

1. cd/experiments/src
2. Get mutation predictions: In Python compiler, ```bash scripts/mask-mutate.sh``` .
3. cd 2.inject faults, put all Simulink models in data/subject models and mutation_output in this folder.  In Matlab compiler, for each model, ```run m_update_block.m``` to get mutants.
4. cd 3.mutation_testing, put all mutants of the Simulink models and fimtool-main (in supplementary_materials) under this folder, cd each model, ```run run_all.m```.
5. cd 4.visualization, put all mutation testing results under this folder, ```bash scripts/visualization.sh``` .

