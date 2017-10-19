# Evaluation 结果

|  model(config) | step | BLEU_4 | CIDEr | METEOR | ROUGE_L | note |
|:--------|:-----:|------:|------:|-------:|--------:|:-------|
| ShowAndTell (train) | 193009 | 0.41090 | 1.14212 | 0.34949 | 0.59906 | 原基线程序 |
| ShowAndTell (train) | 387562 | 0.41790 | 1.19820 | 0.35098 | 0.60420 | 原基线程序 |
| ShowAndTell (train) | 658160 | 0.41696 | 1.20028 | 0.35121 | 0.60381 | 原基线程序 |
| ShowAndTell (lr=0.0005 finetune) | 837155 | 0.44258 | 1.29256 | 0.36116 | 0.62056 | 原基线程序，从 420000 开始 finetune |
| ShowAndTell (lr=0.001 finetune) | 840000 | 0.45380  | 1.33453 | 0.36711 | 0.62843 | 从 420000 开始 finetune |
| ShowAndTell (finetune with decay) | 840000 | 0.472 | 1.396 | 0.374 | 0.639 | 从 420000 开始 finetune, 学习率接续训练时学习率继续 decay |
| ShowAndTell (from scratch) | 420000  | 0.528 | 1.589 | 0.394 | 0.667 | 载入 Inception 后就开始按照原定学习率和 decay 训练整个网络 |
| ShowAndTell_DA | 361163 | 0.41372 | 1.19165 | 0.35177 | 0.60324 |  |
