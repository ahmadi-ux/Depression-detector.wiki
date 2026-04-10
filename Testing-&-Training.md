# Depression Analysis for Testing & Training:
## Data (seed 30 for 30% and seed 42 for 10%)
* [DepressionEmo](https://github.com/abuBakarSiddiqurRahman/DepressionEmo): All depressed values for evaluation. (6,037)
* [Kaggle RMHD](https://www.kaggle.com/datasets/entenam/reddit-mental-health-dataset): More severe, part of depressed set. (600)
* [Kaggle Sentiment Analysis](https://www.kaggle.com/datasets/guelmaniloubna/sentiments-analysis): 0 = sad and 4 = anxiety removed then filtered for high confidence. (~7,000)

## EmoDepressed 8-bit
To view results click [here](https://github.com/ahmadi-ux/Depression-detector/wiki/Testing-&-Training#results).

* DepressionEmo and Kaggle Sentiment Analysis datasets.
* Creating a dataset using an 8-bit string to represent 8 different emotions associated with depression.
* Example: 01011011 (More info in [DepressionEmo](https://github.com/abuBakarSiddiqurRahman/DepressionEmo))
* Tends to preform lower than the Binary Analysis.

## Binary Analysis
To view results click [here](https://github.com/ahmadi-ux/Depression-detector/wiki/Testing-&-Training#results).

* All datasets used from above.
* Creating a dataset to represent a depressed or not depressed set of text.
* Represented as 0 = depressed and 1 = not depressed.
* Trained LLama-8B model tends out preform most other models.

### Training Process
Code found at [tune_driver_emoDepres.py](https://github.com/ahmadi-ux/Depression-detector/blob/main/model_tuning/tune_driver_emoDepres.py) in model_tuning.

* Combines DepressionEmo (emotions associated with depression) and Kaggle Sentiment Analysis (not associated with depression).
* Change line 295 (seed=##) to **30** for 30% testing, 70% training or to **42** for 10% testing, 90% training.
* Requires spesific hardware for training. (tf32, bf16)
* Runs the training and saves it in 'llama3_depress_{timestamp}/final_model' format.
* Then provides inference before and after training to visualized the difference via function run_inference.

### Testing Process
Code found at [emoDep_test_runner_csv.py](https://github.com/ahmadi-ux/Depression-detector/blob/main/model_tuning/testing_scripts/emodep_tests/emoDep_test_runner_csv.py) in model_tuning/testing_scripts.

* Combines DepressionEmo (emotions associated with depression) and Kaggle Sentiment Analysis (not associated with depression).
* Change line 67 (seed=##) to **30** for 30% testing, 70% training or to **42** for 10% testing, 90% training.
* Commeneted out at line 82, this is for longer essay testing.


## Results
Contains testing metrics for tuned and un-tuned models. 

### Spreadsheet
Including:
* F1 Score and Accuracy for overall.
* F1 Score for the 8 bit EmoDepressed string.
* Notes and Errors. 

[Spreadsheet](https://docs.google.com/spreadsheets/d/1UqZrBC0-Wj0mtpoKXVjeDcimLgZj5xPUncJn80uITZc/edit?usp=sharing)
### Files
Contains all the files retrieved from testing.

[Output Files](https://drive.google.com/drive/folders/1O1kBpa14YUXcAdk-TybvsBwMYz3ChV4N?usp=sharing)