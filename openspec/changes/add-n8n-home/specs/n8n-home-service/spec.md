## ADDED Requirements

### Requirement: Docker Compose による n8n と cloudflared の構成
システムは、`n8n-home/docker-compose.yml` に `n8nio/n8n` と `cloudflare/cloudflared` の 2 サービスを定義し、Proxmox Unprivileged LXC 上で稼働させなければならない(SHALL)。TLS 終端は Cloudflare エッジが担うため、Traefik 等のリバースプロキシを含めてはならない(SHALL NOT)。`n8n` のポート 5678 は LXC ホスト側へ公開せず、同一 Docker ネットワーク内から `cloudflared` 経由でのみ転送されなければならない(SHALL)。

#### Scenario: docker compose で n8n と cloudflared が起動する
- **WHEN** LXC 上で `CLOUDFLARE_TUNNEL_TOKEN` 等を含む `.env` を指定して `docker compose up -d` を実行する
- **THEN** `n8n` コンテナと `cloudflared` コンテナがともに起動し、`https://n8n-home.u-rei.com` から n8n に到達できる

#### Scenario: n8n のポート 5678 がホストに公開されていない
- **WHEN** `n8n-home/docker-compose.yml` の `n8n` サービス定義を確認する
- **THEN** `ports:` の公開定義は存在せず、`cloudflared` から Docker 内部サービス名 `n8n:5678` へルーティングされる

### Requirement: Mount Point によるデータ永続化の分離
システムは、Proxmox LXC の専用 Mount Point（`/opt/n8n-home/docker-data`）を Docker の `data-root` および containerd の `root` として構成し、named volume（`n8n_data`）を LXC の OS 領域から独立させなければならない(SHALL)。Docker のログローテーション（`json-file`、`max-size` / `max-file` 上限）も同時に設定しなければならない(SHALL)。

#### Scenario: LXC 再構築後も n8n のデータが保持される
- **WHEN** LXC の OS 領域を作り直し、同じ Mount Point を `/opt/n8n-home/docker-data` に再アタッチして `setup.sh` と `docker compose up -d` を実行する
- **THEN** 既存の `n8n_data` ボリューム（ワークフロー・credentials・encryptionKey）がそのまま読み込まれる

### Requirement: 冪等な LXC 初期セットアップスクリプト
システムは、`n8n-home/setup.sh` として LXC 内の初期構築（Docker / containerd 設定、unattended-upgrades、Tailscale 導入、非 root の `deploy` ユーザー作成、リポジトリの clone/pull、初回起動準備）を冪等に実行できるスクリプトを提供しなければならない(SHALL)。スクリプトは秘密情報を標準出力やログに出力してはならず(SHALL NOT)、`shellcheck` を通過しなければならない(SHALL)。

#### Scenario: setup.sh を再実行しても壊れない
- **WHEN** 既にセットアップ済みの LXC 上で `n8n-home/setup.sh` を再実行する
- **THEN** 重複設定や既存データの上書きエラーを起こさず正常終了する

#### Scenario: CI で shellcheck が実行される
- **WHEN** `n8n-home/setup.sh` を含むプルリクエストが作成される
- **THEN** `.github/workflows/lint.yml` の `shellcheck` ジョブが `n8n-home/setup.sh` を検査し、エラーなく通過する

### Requirement: n8n-home イメージの Dependabot 管理とメジャー更新検証
システムは、`n8n-home/docker-compose.yml` 内の `n8nio/n8n` および `cloudflare/cloudflared` のイメージをリテラルタグで固定し、暗黙の Docker Hub 参照で記述しなければならない(SHALL)。`.github/dependabot.yml` に `/n8n-home` を登録し、`n8nio/n8n` のメジャーバージョン更新も検知できる状態にしなければならない(SHALL)。

#### Scenario: メジャーバージョンを含む更新 PR が作成される
- **WHEN** `n8nio/n8n` の新しいバージョン（メジャー更新を含む）または `cloudflare/cloudflared` の新しいバージョンが公開される
- **THEN** Dependabot が `n8n-home/docker-compose.yml` のタグ更新 PR を作成し、GCP 本番の `n8n/docker-compose.yml` には影響しない
