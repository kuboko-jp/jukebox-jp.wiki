# サンプリング
### Train_ID : finetune_2 (ファインチューニング) の場合
- ./jukebox/hparams.py を編集して、任意の学習済みモデルを選択
```Python
prior_1b_lyrics_finetune_roma_alignedlyrics = Hyperparams(
    level=2,
    n_ctx=6144,
    ...    
    restore_prior="/workspace/logs/prior_1b_lyrics_finetune_roma_alignedLyrics/checkpoint_epoch_010.pth.tar",  # 任意の学習済みモデルファイルを指定（この場合は、finetune_2）
    ...
    jp_lyrics=False,
    v3_ftune=True,
)
prior_1b_lyrics_finetune_roma_alignedlyrics.update(labels_v3)
HPARAMS_REGISTRY["prior_1b_lyrics_finetune_roma_alignedlyrics"] = prior_1b_lyrics_finetune_roma_alignedlyrics
```

- サンプリング用スクリプトを実行
```bash
./run_scripts/run_train_prior_1b_lyrics_finetune_roma_alignedLyrics.sh
```