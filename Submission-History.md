# 提交历史

| NO       |  model  | step | score | BLEU_4 | CIDEr | METEOR | ROUGE_L | 
| -------- |:--------|:-----:|------:|-------:|------:|-------:|--------:| 
| 1 | show_and_tell_model          | 230000 | 6.54236 | 0.73105 | 1.23151 | 0.35082 | 0.60045 |
| 2 | show_and_tell_model          | 529346 | 6.57050 | 0.73298 | 1.24599 | 0.35132 | 0.60499 |
| 3 | show_and_tell_model_finetune | 615359 | 6.49749 | 0.73934 | 1.28029 | 0.35515 | 0.61231 |
| 4 | show_and_tell_model_finetune\* | 840000 | 6.57731 | 0.59671 | 1.37921 | 0.36678 | 0.62941 |

\* 这是 ShowAndTellInGraphModel 的结果，finetune 时学习率调大到 0.001
