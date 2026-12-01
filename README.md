# MM-CTR-Multimodal-Click-Through-Rate-Prediction
Predict user will click on an item (video ,post,,,,etc) using both the user's behavior and the item's mutlmodal content

-> Load four Parquet files.like train.parquet,valid.parquet,test_unlabeled.parquet,item_info.parquet

-> Reuse item_emb_d128 from Task 1 .

-> Convert hist_seq into historical item embeddings.

-> using GRU to Understand user interaction history.

-> Concatenate user and candidate item embeddings.

-> Train an MLP for CTR prediction produces score called logit , sigmoid function converts logit into a probabiblity 

-> Evaluate using AUC.

-> Generate predictions for test_unlabeled.parquet
