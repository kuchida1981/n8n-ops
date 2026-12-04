## 1. 前提基盤（`u-rei-infra` リポジトリ・手動操作）

- [ ] 1.1 Cloudflare 管理画面で `u-rei-infra` 用 API トークンに `Account / Cloudflare Tunnel / Edit` 権限を追加する（運用者）
- [ ] 1.2 `u-rei-infra` に Cloudflare Tunnel（`config_src = "cloudflare"`）・Remote-managed ingress（`n8n-home.u-rei.com` → `http://n8n:5678`）・`n8n-home.u-rei.com` の CNAME レコード（`proxied = true`、Cloudflare のみ）を追加する PR を作成し、plan 確認後にマージ・承認 apply する
- [ ] 1.3 `u-rei-infra` の `terraform/tailscale/acl.tf` に `tag:n8n-home-server`・`tag:ci-n8n-home-deploy`、ポート 22 限定の ACL、運用者用/CI 用の `ssh` ルール、および隔離検証用の `tests` を追加する PR を作成し、plan 確認後にマージ・承認 apply する

## 2. `n8n-ops` 側の実装

- [ ] 2.1 `n8n-home/docker-compose.yml` を作成する（`n8nio/n8n` + `cloudflare/cloudflared` のリテラルタグ固定、Traefik なし、`n8n` の 5678 ホスト非公開、`n8n_data` external volume）
- [ ] 2.2 `n8n-home/setup.sh` を作成する（`/opt/n8n-home/docker-data` への Docker/containerd `data-root` 設定、ログローテーション、unattended-upgrades、Tailscale 導入、`deploy` ユーザー作成、リポジトリ clone）
- [ ] 2.3 `.github/workflows/lint.yml` に `n8n-home/setup.sh` の `shellcheck` 検査を追加する
- [ ] 2.4 `.github/workflows/n8n-home-deploy.yml` を作成する（`n8n-home/**` トリガー、`n8n-home-last-deploy` 基準の差分サマリー、`home` Environment 承認ゲート、`tailscale/github-action` + `tailscale ssh deploy@n8n-home`）
- [ ] 2.5 `.github/dependabot.yml` に `/n8n-home`（`docker-compose`、メジャーバージョン除外なし）を追加する

## 3. GitHub 設定と Proxmox LXC 構築（運用者）

- [ ] 3.1 Tailscale 管理画面で `tag:ci-n8n-home-deploy` 限定・`Auth Keys (write)` のみの OAuth クライアントを発行する
- [ ] 3.2 GitHub リポジトリ設定で `home` Environment（Required reviewers 設定）を作成し、`TAILSCALE_OAUTH_CLIENT_ID` / `TAILSCALE_OAUTH_CLIENT_SECRET` を `home` Environment Secrets に登録する
- [ ] 3.3 Proxmox（`lvm-thin`）で Unprivileged Debian LXC を作成し、`nesting=1, keyctl=1`、Mount Point `mp0`（`/opt/n8n-home/docker-data`）、および `/dev/net/tun` 透過設定を適用する
- [ ] 3.4 LXC 内で `n8n-home/setup.sh` を実行し、Tailscale に `tag:n8n-home-server`（`--ssh --hostname=n8n-home`）で参加させる
- [ ] 3.5 LXC 内に `/opt/n8n-home/.env`（権限 600、`CLOUDFLARE_TUNNEL_TOKEN` 等）を配置し、`docker compose up -d` で初回起動する

## 4. 疎通・動作検証

- [ ] 4.1 運用者端末から `tailscale ssh n8n-home` でログインできること、および `deploy` ユーザーで `docker compose ps` が実行できることを確認する
- [ ] 4.2 `https://n8n-home.u-rei.com` にアクセスし、有効な TLS 証明書で n8n の初期セットアップ画面が表示されることを確認する
- [ ] 4.3 `n8n-home/docker-compose.yml` への小さな変更（またはテストコミット）で `n8n-home-deploy.yml` を起動し、`home` Environment の承認待ち → 承認後の Tailscale SSH 経由デプロイ → `n8n-home-last-deploy` タグ更新まで通ることを確認する
- [ ] 4.4 LXC 再起動後に `n8n`・`cloudflared`・`tailscaled` が自動復帰し、データが保持されることを確認する

## 5. ドキュメント

- [ ] 5.1 `README.ja.md` と `README.md` に `n8n-home` の構成、Proxmox LXC 作成手順、セットアップ手順、デプロイ運用（GCP 本番との役割分担含む）を追記する
