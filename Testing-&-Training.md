# Depression Testing & Training:
## Data
* [DepressionEmo](https://github.com/abuBakarSiddiqurRahman/DepressionEmo): All depressed values for evaluation. (6,037)
* [Kaggle RMHD](https://www.kaggle.com/datasets/entenam/reddit-mental-health-dataset): More severe, part of depressed set. (600)
* [Kaggle Sentiment Analysis](https://www.kaggle.com/datasets/guelmaniloubna/sentiments-analysis): 0 = sad and 4 = anxiety removed then filtered for high confidence. (~7,000)

Change training/testing ratio: Change line with (seed=##) to **30** for 30% testing, 70% training or to **42** for 10% testing, 90% training.

## EmoDepressed 8-bit
To view results click [here](https://github.com/ahmadi-ux/Depression-detector/wiki/Testing-&-Training#results).

* DepressionEmo and Kaggle Sentiment Analysis datasets.
* Creating a dataset using an 8-bit string to represent 8 different emotions associated with depression.
* Example: 01011011 (More info in [DepressionEmo](https://github.com/abuBakarSiddiqurRahman/DepressionEmo))
* Tends to preform lower than the Binary Analysis.
* Testing: [emoDep_test_runner_csv.py](https://github.com/ahmadi-ux/Depression-detector/blob/main/model_tuning/testing_scripts/emodep_tests/emoDep_test_runner_csv.py)
* Training: [tune_driver_emoDepres.py](https://github.com/ahmadi-ux/Depression-detector/blob/main/model_tuning/tune_driver_emoDepres.py)

## Binary Analysis
To view results click [here](https://github.com/ahmadi-ux/Depression-detector/wiki/Testing-&-Training#results).

* All datasets used from above [binary_testset_1](https://drive.google.com/drive/folders/14WLNcH8QXe88YXwzlBgfwGxp3vRAWtC7?usp=sharing).
* Creating a dataset to represent a depressed or not depressed set of text.
* Represented as 0 = depressed and 1 = not depressed.
* Trained LLama-8B model tends out preform most other models.
* Testing: [emoDep_test_runner_csv.py](https://github.com/ahmadi-ux/Depression-detector/blob/main/model_tuning/testing_scripts/emodep_tests/emoDep_test_runner_csv.py)
* Training: [tune_driver.py](https://github.com/ahmadi-ux/Depression-detector/blob/main/model_tuning/tune_driver.py)

## Training Process
Code found in model_tuning.
Methodology: QLoRA-style supervised fine-tuning on Llama 3.1 8B.

* Model is loaded in 8-bit, then trained with LoRA adapters (parameter-efficient, not full-weight tuning).
* Training uses prompt-response causal LM with prompt tokens masked from loss.
* Two seperate tuned models:
One for Binary output: depressed vs not-depressed.
One for Multi-label output: 8-bit emotion code.
* Data is cleaned, unified, merged, and split programically using the split % and seed values to ensure reproducibility.
* Optimization uses gradient accumulation + checkpointing, AdamW fused, and hardware-aware mixed precision.
Evaluation is done before and after training.
* Final artifact is a LoRA adapter, optionally merged into the base model for deployment.
* Trained with GVSU HPC(High Performance Computer) using Quandro RTX8000 or Nvidia H100 NVL
* Trained Weights: [Tuned_Model_Folders](https://drive.google.com/drive/folders/1DEEPA-WUnra1EaXnI5cxHnKPN4C1HCk3?usp=drive_link).



## Loading Trained Model
Code found in model_tuning/model_tuning_results
* convert_to_gguf.py - merges and converts the model with model weights into the .gguf format.
* ollama_model_files/ - files to load the created .gguf files into Ollama as a new model for use.
* see README in this file for more details.

## Testing Process
Code found in model_tuning/testing_scripts.

* Combines DepressionEmo (emotions associated with depression) and Kaggle Sentiment Analysis (not associated with depression).
* The commented out section in the training files are for longer essay testing.
* Returns F1 score, Accuracy, Precision, Recall.
* For EmoDepressed 8-bit training, it will return for all F1 scores for each emotion. 


## Results
Contains testing metrics for tuned and un-tuned models in a google spreadsheet and output files.

### Spreadsheet
Including:
* F1 Score and Accuracy for overall.
* F1 Score for the 8 bit EmoDepressed string.
* Notes and Errors. 

[Spreadsheet](https://docs.google.com/spreadsheets/d/1UqZrBC0-Wj0mtpoKXVjeDcimLgZj5xPUncJn80uITZc/edit?usp=sharing)
### Files
Contains all the files retrieved from testing.

[Output Files](https://drive.google.com/drive/folders/1O1kBpa14YUXcAdk-TybvsBwMYz3ChV4N?usp=sharing)
