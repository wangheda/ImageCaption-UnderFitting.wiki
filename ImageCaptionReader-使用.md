### FLAGS

    --reader=ImageCaptionReader

### 数据位置：

    data/Loc_TFRecord_data # 不带框的数据
    data/Newloc_TFRecord_data # 带框的数据

### RL 训练：

开启 multiple references 使用多个 ref 评价 cider

    --multiple_references=True  
    --rl_training=True   
    --rl_training_loss="SelfCriticalLoss"   
    --document_frequency_file=data/document_frequency.json  

### Bottom-Up Attention

开启带 Localization 的 Attention

    --localization_attention=True  
    --cropping_images=False

