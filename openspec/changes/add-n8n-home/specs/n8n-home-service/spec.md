## ADDED Requirements

### Requirement: Docker Compose による n8n と cloudflared の構成
システムは、`n8n-home/docker-compose.yml` に `n8nio/n8n` と `cloudflare/cloudflared` の 2 サービスを定義し、Proxmox Unprivileged LXC 上で稼働させなければならない(SHALL)。TLS 終端は Cloudflare エッジが担うため、Traefik 等のリバースプロキシを含めてはならない(SHALL NOT)。`n8n` のポート 5678 は LXC ホスト側へ公開せず、同一 Docker ネットワーク内から `cloudflared` 経由でのみ転送されなければならない(SHALL)。また、リバースプロキシ背後での動作に必要な環境変数（`N8N_PROXY_HOPS=1`・`WEBHOOK_URL`・`N8N_PROTOCOL=https`）を設定しなければならない(SHALL)。

#### Scenario: docker compose で n8n と cloudflared が起動する
- **WHEN** LXC 上で `CLOUDFLARE_TUNNEL_TOKEN` 等を含む `.env` を指定して `docker compose up -d` を実行する
- **THEN** `n8n` コンテナと `cloudflared` コンテナがともに起動し、`https://n8n-home.u-rei.com` から n8n および Webhook に到達できる

#### Scenario: n8n のポート 5678 がホストに公開されていない
- **WHEN** `n8n-home/docker-compose.yml` の `n8n` サービス定義を確認する
- **THEN** `ports:` の公開定義は存在せず、`cloudflared` から Docker 内部サービス名 `n8n:5678` へルーティングされる

### Requirement: Mount Point（backup=1）によるデータ永続化と再構築時のデータ引き継ぎ
システムは、Proxmox LXC の専用 Mount Point（`/opt/n8n-home/docker-data`、`backup=1` 指定）を Docker の `data-root` および containerd の `root` として構成し、named volume（`n8n_data`）を LXC の OS 領域から独立させるとともに Proxmox バックアップ（`vzdump`）の対象に含めなければならない(SHALL)。Docker のログローテーション（`json-file`、`max-size` / `max-file` 上限）も同時に設定しなければならない(SHALL)。また、`pct destroy` で `mp0` が消失しないよう、新 CT 作成後に `pct move-volume` でボリュームを移動してから旧 CT を破棄する再構築手順をドキュメント化しなければならない(SHALL)。

#### Scenario: LXC 再構築後も n8n のデータが保持される
- **WHEN** 新しい LXC を作成し、`pct move-volume` で旧 CT の `mp0` を新 CT へ移動したうえで `setup.sh` と `docker compose up -d` を実行する
- **THEN** 既存の `n8n_data` ボリューム（ワークフロー・credentials・`encryptionKey`）がそのまま読み込まれる

#### Scenario: Proxmox バックアップに n8n データが含まれる
- **WHEN** LXC の設定を確認する
- **THEN** `/opt/n8n-home/docker-data` に割り当てた `mp0` に `backup=1` が設定されている

### Requirement: Proxmox Firewall と Tailscale ACL による LAN・tailnet 隔離
システムは、公開 n8n が侵害された場合に自宅 LAN 内の機器（Proxmox `:8006`・NAS・ルーター等）へ到達できないよう、Proxmox の Datacenter / CT Firewall を有効化し、デフォルトゲートウェイと DNS を除く RFC1918（および IPv6 利用時は ULA `fc00::/7`）宛ての Output 通信を遮断しなければならない(SHALL)。あわせて、WireGuard カプセル化により Firewall を通過し得る tailnet 側については、`u-rei-infra` の ACL で `tag:n8n-home-server` を発信元（`src`）に含めず、他サーバーへの到達を拒否しなければならない(SHALL)。

#### Scenario: LXC 内から自宅 LAN 機器へ到達できない
- **WHEN** LXC 内から Proxmox ホストの `:8006`・NAS・ルーター管理画面へ通信を試みる
- **THEN** Proxmox Firewall により通信が遮断される

#### Scenario: 外部 API 呼び出しと Tunnel 経由 Webhook は動作する
- **WHEN** 外部への HTTPS リクエストや `https://n8n-home.u-rei.com` 宛ての Webhook を実行する
- **THEN** 通信は遮断されず正常に応答する

### Requirement: LXC の tailnet 参加と Tailscale SSH 提供
システムは、LXC 内に Tailscale を導入し、運用者による対話ログイン（`tailscale up --ssh --hostname=n8n-home --advertise-tags=tag:n8n-home-server`）によって `tag:n8n-home-server` 付きで tailnet に参加させ、運用者（`action: "check"`）および CI デプロイ（`deploy` ユーザー、`action: "accept"`）向けに Tailscale SSH を提供しなければならない(SHALL)。

#### Scenario: 運用者が tailscale ssh でログインできる
- **WHEN** tailnet に参加済みの管理者端末から `tailscale ssh n8n-home` を実行する
- **THEN** 認証を経て LXC に接続できる

### Requirement: 冪等な LXC 初期セットアップスクリプト
システムは、`n8n-home/setup.sh` として LXC 内の初期構築（Docker / containerd 設定、Debian セキュリティ更新のみを対象とした `unattended-upgrades`、Tailscale 導入、非 root の `deploy` ユーザー作成、リポジトリの clone/pull、初回起動準備）を冪等に実行できるスクリプトを提供しなければならない(SHALL)。`unattended-upgrades` の対象に Docker 公式リポジトリを含めてはならない(SHALL NOT)。スクリプトは秘密情報を標準出力やログに出力してはならず(SHALL NOT)、`shellcheck` を通過しなければならない(SHALL)。

#### Scenario: setup.sh を再実行しても壊れない
- **WHEN** 既にセットアップ済みの LXC 上で `n8n-home/setup.sh` を再実行する
- **THEN** 重複設定や既存データの上書きエラーを起こさず正常終了する

#### Scenario: CI で shellcheck が実行される
- **WHEN** `n8n-home/setup.sh` を含むプルリクエストが作成される
- **THEN** `.github/workflows/lint.yml` の `shellcheck` ジョブが `n8n-home/setup.sh` を検査し、エラーなく通過する

### Requirement: n8n-home イメージの Dependabot 管理とメジャー更新検証
システムは、`n8n-home/docker-compose.yml` 内の `n8nio/n8n` および `cloudflare/cloudflared` のイメージをリテラルタグで固定し、暗黙の Docker Hub 参照で記述しなければならない(SHALL)。`.github/dependabot.yml` に `/n8n-home` を登録し、`n8nio/n8n` のメジャーバージョン更新も検知できる状態にしなければならない(SHALL)。`n8nio/n8n` と `cloudflare/cloudflared` は `groups` でまとめず独立した PR として受け入れなければならない(SHALL)。

#### Scenario: メジャーバージョンを含む更新 PR が作成される
- **WHEN** `n8nio/n8n` の新しいバージョン（メジャー更新を含む）または `cloudflare/cloudflared` の新しいバージョンが公開される
- **THEN** Dependabot が `n8n-home/docker-compose.yml` のタグ更新 PR をそれぞれ独立して作成し、GCP 本番の `n8n/docker-compose.yml` には影響しない
