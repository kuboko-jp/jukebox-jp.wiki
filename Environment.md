# 環境構築
- GitHubよりCloneする
```bash
git clone https://github.com/kuboko-jp/jukebox-jp.git
```
- `jukebox-jp/` に移動
- Docker image ビルドと コンテナ作成
```bash
docker build -t jukebox:latest ./environment
```
```bash
docker run -it --name jukebox --gpus all -v $(pwd):/workspace jukebox:latest /bin/bash
```
```bash
docker start jukebox
```
```bash
docker attach jukebox
```
- Jukeboxパッケージをコンテナにインストール
```bash
pip install -e .
```