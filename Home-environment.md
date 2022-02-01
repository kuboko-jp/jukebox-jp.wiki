# 環境構築
- GitHubよりCloneする
```bash
git clone https://github.com/kuboko-jp/jukebox-jp.git
```
- `jukebox-jp/` に移動
- Docker image build と container 作成
```bash
docker build -t jukebox:latest ./environment
```
