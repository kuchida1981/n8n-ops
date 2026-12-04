## Why

現在 GCP Compute Engine 上で稼働している本番 n8n（`n8n.u-rei.com`）は Vaultwarden の死活監視など継続性が求められるワークフローを担っており、実験的なワークフローや n8n のメジャーバージョン更新を直接試すのはリスクが高い。自宅の Proxmox 上に 2 台目の n8n（`n8n-home.u-rei.com`）を軽量な LXC コンテナで構築し、検証環境・自宅用ワークフロー実行環境として運用するとともに、Cloudflare Tunnel を用いた自宅サービス公開の実績を作る。

## What Changes

- 本リポジトリに `n8n-home/` を追加し、Proxmox Unprivileged LXC（`lvm-thin`）向けの Docker Compose 構成（`n8nio/n8n` + `cloudflare/cloudflared`）と、コンテナ内を冪等に初期化するセットアップスクリプト `n8n-home/setup.sh` を管理する。
- Cloudflare Tunnel 経由で `https://n8n-home.u-rei.com` を公開する（TLS 終端は Cloudflare エッジが担うため Traefik は置かない）。
- 公開 n8n から自宅 LAN 内の他機器（Proxmox `:8006`・NAS・ルーター等）への到達を防ぐため、Proxmox Firewall（CT 単位の Output ルールで RFC1918 を遮断）と Tailscale ACL（`tag:n8n-home-server` を `acls` の `src` に含めない）で多層的に隔離する。
- Proxmox の Mount Point（`mp0`, `backup=1`）を `/opt/n8n-home/docker-data` に割り当て、GCP 版と同様に Docker/containerd のデータ領域を LXC の OS 領域から分離する。
- `.github/workflows/n8n-home-deploy.yml` を追加し、`n8n-home/docker-compose.yml` の変更に対して `home` GitHub Environment の手動承認を経てから Tailscale SSH（CI 専用隔離タグ `tag:ci-n8n-home-deploy` → 非 root の `deploy` ユーザー）で LXC にデプロイするパイプラインを構築する。
- `.github/dependabot.yml` に `/n8n-home` を追加し、`n8nio/n8n`（メジャーバージョン含む）と `cloudflare/cloudflared` の更新を検知できるようにする。
- Cloudflare Tunnel 本体・Remote-managed ingress・`n8n-home.u-rei.com` の CNAME（`proxied = true`）および Tailscale ACL（タグ・SSH ルール・隔離テスト）は、所有ポリシーに従い前提作業として `u-rei-infra` 側で Terraform 管理する。

## Non-goals

- Proxmox LXC 自体のプロビジョニングを Terraform や CI から自動化すること（Proxmox API を外部 CI に晒さない）。
- Cloudflare Access や IP 制限等による `n8n-home.u-rei.com` の公開範囲制限（代わりに Proxmox Firewall と Tailscale ACL で LAN・tailnet 内への横展開を遮断する）。
- 自宅 n8n 向けの Cloud Logging / Cloud Monitoring 相当のログ退避・アラート整備、および NAS への自動バックアップ（必要になれば別 change で扱う）。
- GCP 本番 n8n（`n8n/`・`terraform/`・`n8n-deploy.yml`）の稼働構成や既存ワークフローの移行。
- `u-rei-infra` に残っている旧 Google Cloud DNS へのレコード追加（Cloudflare 専用レコードのため不要）。

## Capabilities

### New Capabilities
- `n8n-home-service`: Proxmox LXC 上で稼働する `n8n` + `cloudflared` の Docker Compose 構成、Mount Point（`backup=1`）によるデータ永続化、Proxmox Firewall と Tailscale ACL による隔離、tailnet 参加、冪等セットアップスクリプト、Cloudflare Tunnel 経由の公開、および先行検証向けバージョン管理。

### Modified Capabilities
- `deployment-pipeline`: `n8n-home/docker-compose.yml` 向けの承認ゲート付きデプロイパイプライン（`home` Environment、Tailscale SSH 経由、独立デプロイタグ `n8n-home-last-deploy`、Dependabot 連携）を追加する。

## Impact

- 本リポジトリの新規・変更ファイル: `n8n-home/docker-compose.yml`、`n8n-home/setup.sh`、`.github/workflows/n8n-home-deploy.yml`、`.github/workflows/lint.yml`（`n8n-home/setup.sh` の shellcheck 追加）、`.github/dependabot.yml`、`README.md` / `README.ja.md`。
- 他リポジトリ（`u-rei-infra`）への前提変更: Cloudflare Tunnel / Config / `n8n-home.u-rei.com` CNAME の追加（`terraform-apply.yml`）、Cloudflare API トークンへの Tunnel 権限追加、`terraform/tailscale/acl.tf` へのタグ・ACL・SSH ルール・テスト追加（`terraform-apply-tailscale.yml`）。
- GitHub リポジトリ設定: `home` Environment の作成（Required reviewers 設定）、`home` Environment Secrets への CI 用 Tailscale OAuth 認証情報登録。
- Proxmox ホスト設定: Datacenter / CT レベルの Firewall 有効化とルール設定。
- 既存の GCP 本番 n8n（`n8n/**`・`production` Environment）には影響しない。
