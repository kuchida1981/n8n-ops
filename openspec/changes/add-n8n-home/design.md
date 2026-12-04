## Context

- 本番 n8n（`n8n.u-rei.com`）は GCP Compute Engine（e2-small）上で稼働しており、Terraform + GitHub Actions（`production` 環境の承認ゲート + IAP 経由 SSH）+ Dependabot（`semver-major` 除外）で運用している。
- `u-rei.com` の権威 DNS は 2026-12 に Cloudflare へ移行済みであり、DNS レコードと tailnet の ACL は `u-rei-infra` が一元所有している。
- `u-rei-infra` の `terraform/tailscale/acl.tf` には、すでに CI 専用タグ（`tag:ci-blog-daily-post`）の到達先を 1 ポートに隔離し `tests` で検証するパターンが存在する。
- 自宅の Proxmox 実機はリソースが潤沢ではなく、ストレージは `lvm-thin` を使用している。
- 本リポジトリおよび GitHub Actions の実行ログは公開されている。

## Goals / Non-Goals

**Goals:**
- リソース消費を抑えた Proxmox Unprivileged LXC 上に、本番から独立した 2 台目の n8n（`n8n-home.u-rei.com`）を構築し、Cloudflare Tunnel で公開する。
- 本番と同じ「Dependabot（または手動 PR）→ マージ → GitHub Environment 承認ゲート → 自動デプロイ」の運用体験を、鍵レスかつ最小権限で実現する。
- n8n のメジャーバージョン更新や実験的ワークフローを、本番に影響させず先に試せる環境を用意する。

**Non-Goals:**
- `proposal.md` の「Non-goals」のとおり。

## Decisions

### D1: 別リポジトリではなく `n8n-ops` に `n8n-home/` を同居させる
- `n8n/docker-compose.yml`（GCP 本番）と `n8n-home/docker-compose.yml`（自宅）を別ファイルで管理することで、意図的に異なる n8n バージョンを運用し、自宅をメジャー更新の先行検証場として使いやすくする。
- 自宅固有の機密（Cloudflare Tunnel Token、Tailscale OAuth 認証情報）は LXC の `.env` や GitHub Environment Secrets に閉じ込め、デプロイ先も Tailscale ホスト名 `n8n-home` で指定するため、公開リポジトリに自宅 LAN の内部構成を露出させずに済む。
- 将来 Proxmox 全体を管理する別リポジトリ（例: `proxmox-infra`）を切る場合でも、`n8n-home/` の責務分離は維持できる。

### D2: Proxmox LXC 作成は手動手順化し、コンテナ内のみコード化する
- GitHub-hosted runner から自宅 Proxmox API（`:8006`）へアクセスさせる構成は、ハイパーバイザ全体への攻撃面を広げるため採用しない。
- Proxmox の LXC 作成自体は初回（および稀な再構築）のみのため、`pct create` / `/etc/pve/lxc/<VMID>.conf` 設定を手順書としてドキュメント化し、コンテナ内の環境構築のみ冪等スクリプト `n8n-home/setup.sh` として Git 管理する。

### D3: Unprivileged LXC（`lvm-thin`）+ `mp0` でデータ領域を分離する
- Proxmox 実機のリソース制約から VM ではなく Unprivileged LXC（Debian）を採用する。Docker 実行のため `nesting=1, keyctl=1` を有効にし、Tailscale 用に `/dev/net/tun` を透過設定する。
- ストレージが `lvm-thin`（ext4）であるため、Docker は標準の `overlay2` ドライバで動作する。
- Proxmox の Mount Point（`mp0`）を `/opt/n8n-home/docker-data` に割り当て、GCP 版の `startup-script.sh.tftpl` と同様に Docker の `data-root` と containerd の `root` をそこへ向ける。これにより、LXC の OS 領域を作り直しても `n8n_data` ボリュームを保持できる。

### D4: `n8n-home/docker-compose.yml` は `n8n` + `cloudflared` の 2 コンテナ構成とする
- Cloudflare Tunnel 経由で公開するため、HTTPS 終端と証明書管理は Cloudflare エッジが担う。Traefik および `traefik_data` ボリュームは不要となる。
- `cloudflare/cloudflared` を同じ Docker Compose 内に配置することで、以下の利点を得る:
  - `n8n` のポート 5678 をホスト側へ公開せず、Docker 内部ネットワーク越しに `http://n8n:5678` へ転送できる。
  - `cloudflared` もリテラルタグ固定にして Dependabot + 承認ゲートで継続更新できる。
  - LXC 側へ配る設定は `.env` の `CLOUDFLARE_TUNNEL_TOKEN` 等のみとなり、Tunnel のルーティング設定（ingress）は `u-rei-infra` の Terraform から Remote-managed config として一元管理できる。

### D5: 承認ゲート付きデプロイは `home` Environment + Tailscale SSH（非 root `deploy` ユーザー）で行う
- `.github/workflows/n8n-home-deploy.yml` を `n8n-deploy.yml` と独立して作成し、`paths: ["n8n-home/**"]` で起動する。
- デプロイ差分の基準タグは `n8n-home-last-deploy` とし、本番の `n8n-last-deploy` と干渉させない。
- GitHub Environment `home`（Required reviewers 設定）に、CI 用 Tailscale OAuth 認証情報（`TAILSCALE_OAUTH_CLIENT_ID` / `TAILSCALE_OAUTH_CLIENT_SECRET`）を **Environment Secrets** として登録する。これにより、人間の承認が完了するまでワークフローから認証情報自体を参照できない。
- OAuth クライアントは `Auth Keys (write)` スコープのみ、かつ `tag:ci-n8n-home-deploy` に限定する。
- LXC 側ではデプロイ専用の非 root ユーザー `deploy`（`docker` グループ所属、`/opt/n8n-home/app` の所有権を持つ）を作成し、`tailscale ssh deploy@n8n-home` で `git pull --ff-only && docker compose --env-file /opt/n8n-home/.env pull && docker compose --env-file /opt/n8n-home/.env up -d && docker image prune -af` を実行する。SSH 秘密鍵の保管・ローテーションを不要にする（方式 A）。

### D6: Cloudflare Tunnel / DNS と Tailscale ACL は `u-rei-infra` に一元配置する
- 既存の所有ポリシーに従い、`u-rei.com` の DNS レコード・Cloudflare Tunnel リソース・tailnet ACL は `u-rei-infra` が所有する。
- `n8n-home.u-rei.com` は Cloudflare Tunnel 用の `proxied = true` な CNAME であり、撤去予定の旧 Google Cloud DNS には追加しない。
- `u-rei-infra` の `terraform/tailscale/acl.tf` には以下を追加する:
  - `tagOwners`: `tag:n8n-home-server`、`tag:ci-n8n-home-deploy`
  - `acls`: `tag:ci-n8n-home-deploy` → `tag:n8n-home-server:22` のみ許可
  - `ssh`: 運用者（`autogroup:admin`, `action: "check"`, `users: ["autogroup:nonroot", "root"]`）と CI（`tag:ci-n8n-home-deploy`, `action: "accept"`, `users: ["deploy"]`）を分離
  - `tests`: `tag:ci-n8n-home-deploy` が `tag:n8n-home-server:22` のみ到達でき、他のサーバー・ポートには到達できないことを検証

### D7: Dependabot で `/n8n-home` はメジャーバージョン更新も検知する
- `.github/dependabot.yml` に `directory: "/n8n-home"`（`docker-compose` エコシステム、週次）を追加する。
- `/n8n` に設定している `n8nio/n8n` の `semver-major` 除外を `/n8n-home` には付けないことで、メジャーバージョン更新が出た際に自宅環境向けの更新 PR が自動生成され、先行検証に着手しやすくなる。

## Risks / Trade-offs

- **[Unprivileged LXC 内 Docker と Proxmox カーネル更新の相性]** → Proxmox 公式は Docker 用途に VM を推奨しており、ホスト側カーネル更新時に LXC 内 Docker が影響を受ける可能性がある。`lvm-thin` のスナップショット・Proxmox バックアップおよび `mp0` データ分離により迅速に復旧できる運用とする。
- **[Tailscale SSH はこの tailnet で過去未検証]** → GCP VM 側では `tailscale ssh` の稼働実績がなく（README のロードマップ記載）、設定の癖で初回につまずく可能性がある。LXC 構築直後に、運用者の `tailscale ssh` と `deploy` ユーザーへの非対話 `tailscale ssh` を優先して疎通確認する。
- **[`deploy` ユーザーの `docker` グループ権限]** → `docker` グループはコンテナ実行を通じて実質的にコンテナホスト内で強い権限を持つ。`home` Environment の必須承認・Environment Secret 隔離・Tailscale ACL 隔離（`tag:ci-n8n-home-deploy` → `:22` のみ + `tests`）・OAuth スコープ限定の組み合わせでリスクを抑える。
- **[自宅回線・電源停止によるダウンタイム]** → 検証・自宅用途であるため許容する。Vaultwarden の `/alive` 監視など可用性が必要なワークフローは引き続き GCP 版に置く。
- **[公開リポジトリ・公開 CI ログへの機密露出]** → `n8n-home/setup.sh` に `set -x` を入れない。Tunnel Token や Tailscale Auth Key は LXC 内 `.env`（権限 600）または GitHub Environment Secrets のみで保持する。
- **[Tunnel Token の初回取得経路]** → `u-rei-infra` の Terraform で Tunnel を作成した場合、CI ログへトークンを出さないよう `sensitive = true` とし、LXC への初回配置時は手元からの `terraform output` または Cloudflare Zero Trust ダッシュボードからコピーする。

## Rollout Plan

1. **Phase 1（`u-rei-infra`）**: Cloudflare API トークンに Tunnel 権限を追加し、Cloudflare Tunnel / Config / `n8n-home.u-rei.com` CNAME と Tailscale ACL を PR → plan → apply する。
2. **Phase 2（`n8n-ops`）**: `n8n-home/`、`n8n-home-deploy.yml`、`lint.yml`、`dependabot.yml`、ドキュメントを PR でマージする。
3. **Phase 3（GitHub / Proxmox / 疎通）**: `home` Environment と OAuth Client を設定し、Proxmox LXC を作成して `setup.sh` と `.env` で初回起動する。`https://n8n-home.u-rei.com` への到達、および `n8n-home-deploy.yml` の承認デプロイ疎通を確認する。
4. ロールバックが必要になった場合は、Proxmox LXC を停止・削除し、`u-rei-infra` の Tunnel / CNAME / ACL 追加分をリバートするだけで本番 n8n へ影響なく元に戻せる。

## Open Questions

- `tag:n8n-home-server` から tailnet 内の他ノード（自宅 NAS や `claude-wrapper-server` 等）へ発信するワークフローを動かす予定があるか。初期段階では `tag:n8n-home-server` を既存 `acls` の `src` に含めない最小構成とするか、既存 `tag:n8n-server` と同じく含めるかを `u-rei-infra` の PR 時に確定する。
- Proxmox LXC の OS テンプレートは Debian 13（GCP 版と同一）が利用可能か、Debian 12 を使うか（いずれも Docker 公式 apt リポジトリ・Tailscale インストールスクリプトは `VERSION_CODENAME` 動追従で対応可能）。
