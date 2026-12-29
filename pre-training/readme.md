## Folder Structure

```bash
├── pre-training
│   ├── src 
│      ├── 0.pre-process.py # Get XML files of all Simulink models.
│      ├── 1.parse # Extract the block information inside each XML file.
│      ├── 2.format_train_data # Format the data to get Simulink corpus for pre-training.
│      ├── 3.MLM_training # Pre-train CodeBERT on Simulink corpus to get new model.
│   ├── data 
│      ├── raw_data # 2,611 Simulink models
│      ├── processed_data # XML files extracted from Simulink models
│      ├── output # extract block information from XML files
│      ├── mlm_corpus # collect all data from output to form corpus for pre-training
```



## Run

In Python compiler, cd/pre-training/src, ```bash scripts/pretrain.sh```
