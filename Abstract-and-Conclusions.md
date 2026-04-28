### Abstract/Conclusions
The purpose of this project is to work towards and show the feasibility of using LLMs to detect signs of depression in student essays. This is accomplished by fine-tuning, via LoRA, the established LLM Llama 3.1 8B on a corpus of available depression-related text data.

The presumed advantage of using LLMs (deep learning) over keyword search and traditional NLP methods, is that we can tap into a potentially more complete understanding of the complexity of human depression and emotion.

Our preliminary conclusion is that this task is feasible and that accuracy can be improved with the incorporation of meaningful data for the use case. The binary detection was greatly improved across the board on all trainings, and emotions that were completely undetected prior to training were able to begin to be learned (see Forgetfulness metric in 8-bit Emo Results).

There is a strong showing, as would be expected, of the success of larger parameter LLMs and the detection of more complex emotions as compared to smaller parameter models. Small models tended to sometimes went around the prompt and returned the suicide helpline number, which caused errors due to the formatting. However, this was only with the very extreme sources of data and was considered a true positive result.

It should be noted, however, that the available data varied in quality with regard to the task of detecting depression signs in essay-length and essay-style text. While our results show that we can greatly improve detection on samples similar to our training set, other synthetic essay data yielded lackluster results. In theory, the proper accrual of relevant, high-quality essay-style data should lead to similar results in that use case, as we have seen in test sets more closely resembling the tuning corpus.

### Suggested Next Steps
* Build a robust labeled dataset of essay-style depressed and non-depressed text.
* Tune larger weighted LLM models than 8B for more improved "out of the box" reasoning.
