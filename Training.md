# トレーニング
### Train_ID : finetune_2 (ファインチューニング) の場合
- トレーニング用スクリプト`./run_scripts/run_train_*.sh`のパラメーターを編集
```bash
#!/bin/bash
mpiexec -n 1 python jukebox/train.py \
--hps=vqvae,prior_1b_lyrics_finetune_roma_alignedlyrics,all_fp16,cpu_ema \  -->  ./jukebox/make_models.pyよりmodelを指定
--name=prior_1b_lyrics_finetune_roma_alignedLyrics \  -->  ログ出力時のディレクトリ名
--sample_length=786432 \
--bs=1 \
--aug_shift \
--aug_blend \
--audio_files_dir=/workspace/dataset/wav_dataset_006/wav_data \  -->  音楽データセットディレクトリを指定
--labels=True \
--train \
--test \
--prior \
--levels=3 \
--level=2 \
--weight_decay=0.01 \
--save_iters=1000 \
--epochs=100 \
--curr_epoch=0 \  -->  学習を再開する場合は、再開するエポックを指定
--jp_lyrics=False \  -->  ひらがな歌詞を含む場合は
--v3_ftune=True  -->  ファインチューニングをする場合はTrue
```
- トレーニング用スクリプトを実行
```bash
./run_scripts/run_train_prior_1b_lyrics_finetune_roma_alignedLyrics.sh
```