## Context

- 本番 n8n（`n8n.u-rei.com`）は GCP Compute Engine（e2-small）上で稼働しており、Terraform + GitHub Actions（`production` 環境の承認ゲート + IAP 経由 SSH）+ Dependabot（`semver-major` 除外）で運用している。
- `u-rei.com` の権威 DNS は 2026-12 に Cloudflare へ移行済みであり、DNS レコードと tailnet の ACL は `u-rei-infra` が一元所有している。
- `u-rei-infra` の `terraform/tailscale/acl.tf` には、すでに CI 専用タグ（`tag:ci-blog-daily-post`）の到達先を 1 ポートに隔離し `tests` で検証するパターンが存在する。
- 自宅の Proxmox 実機はリソースが潤沢ではなく、ストレージは `lvm-thin` を使用している。
- 本リポジトリおよび GitHub Actions の実行ログは公開されている。

## Goals / Non-Goals

**Goals:**
- リソース消費を抑えた Proxmox Unprivileged LXC 上に、本番から独立した 2 台目の n8n（`n8n-home.u-rei.com`）を構築し、Cloudflare Tunnel で公開する。
- 公開 n8n が侵害された場合でも、自宅 LAN 機器（Proxmox `:8006`・NAS・ルーター等）および tailnet 内の本番サーバーへ横展開できないよう隔離する。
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
- Proxmox の LXC 作成自体は初回（および稀な再構築）のみのため、`pct create`・`/etc/pve/lxc/<VMID>.conf`・Firewall 設定を手順書としてドキュメント化し、コンテナ内の環境構築のみ冪等スクリプト `n8n-home/setup.sh` として Git 管理する。

### D3: Unprivileged LXC（`lvm-thin`）+ `mp0`（`backup=1`）でデータ分離し、Docker 更新は自動対象外とする
- Proxmox 実機のリソース制約から VM ではなく Unprivileged LXC（Debian）を採用する。Docker 実行のため `nesting=1, keyctl=1` を有効にし、Tailscale 用に `/dev/net/tun` を透過設定する。
- ストレージが `lvm-thin`（ext4）であるため、Docker は標準の `overlay2` ドライバで動作する。
- Proxmox の Mount Point（`mp0`）を `/opt/n8n-home/docker-data` に割り当て、GCP 版の `startup-script.sh.tftpl` と同様に Docker の `data-root` と containerd の `root` をそこへ向ける。
- **`mp0` には必ず `backup=1` を付ける**。`vzdump` は既定値（`backup=0`）の Mount Point をバックアップしないため、明示しないと `n8n_data`（`encryptionKey`・credentials 含む）がバックアップ対象外になってしまう。
- **`pct destroy` は紐づく `mp0` ボリュームも削除する**ため、LXC の OS 領域を作り直してデータを引き継ぐ場合は次の手順を取る:
  1. 新しい CT を作成する
  2. `pct move-volume <旧VMID> mp0 --target-vmid <新VMID> --target-volume mp0` でボリュームを移動する
  3. 移行確認後に旧 CT を破棄する
- **`unattended-upgrades` の対象は Debian 標準セキュリティリポジトリのみ**とし、Docker 公式リポジトリ（`download.docker.com`）は対象外のままにする。LXC 上で Docker や runc が無人更新されて AppArmor と不整合を起こすリスクを避け、Docker/runc の更新は計画的に手動実行する。
- **LXC の tailnet 参加方式**: GCP 版は Terraform 管理の `tailscale_tailnet_key` と Secret Manager で無人参加しているが、自宅 LXC は初回セットアップ時に運用者が `tailscale up --ssh --hostname=n8n-home --advertise-tags=tag:n8n-home-server` を対話ログインで実行する。`autogroup:admin` が `tagOwners` であるため、別途 Auth Key を発行・保管する必要がない。なお、既存 capability `tailscale-connectivity` は GCP VM・Secret Manager・GCP FW を前提にしているため変更せず、自宅 LXC の tailnet 参加要件は `n8n-home-service` に持たせる。

### D4: `n8n-home/docker-compose.yml` は `n8n` + `cloudflared` の 2 コンテナ構成とする
- Cloudflare Tunnel 経由で公開するため、HTTPS 終端と証明書管理は Cloudflare エッジが担う。Traefik および `traefik_data` ボリュームは不要となる。
- `cloudflare/cloudflared` を同じ Docker Compose 内に配置することで、以下の利点を得る:
  - `n8n` のポート 5678 をホスト側へ公開せず、Docker 内部ネットワーク越しに `http://n8n:5678` へ転送できる。
  - `cloudflared` もリテラルタグ固定にして Dependabot + 承認ゲートで継続更新できる。
  - LXC 側へ配る設定は `.env` の `CLOUDFLARE_TUNNEL_TOKEN` 等のみとなり、Tunnel のルーティング設定（ingress）は `u-rei-infra` の Terraform から Remote-managed config として一元管理できる。
- `cloudflared` リバースプロキシ背後で正しく動作させるため、`n8n` コンテナの環境変数には `N8N_PROXY_HOPS=1`・`WEBHOOK_URL=https://n8n-home.u-rei.com/`・`N8N_PROTOCOL=https` を必須で設定する。

### D5: 承認ゲート付きデプロイは `home` Environment + Tailscale SSH（非 root `deploy` ユーザー）で行う
- `.github/workflows/n8n-home-deploy.yml` を `n8n-deploy.yml` と独立して作成し、**`paths: ["n8n-home/docker-compose.yml"]`** に限定して起動する。`n8n-home/setup.sh` のみを変更してもデプロイジョブ（`docker compose` 更新のみ行う）は起動させず、`setup.sh` の変更は運用者が手動で再実行する運用とする。
- デプロイ差分の基準タグは `n8n-home-last-deploy` とし、本番の `n8n-last-deploy` と干渉させない。
- GitHub Environment `home`（Required reviewers 設定）に、CI 用 Tailscale OAuth 認証情報（`TAILSCALE_OAUTH_CLIENT_ID` / `TAILSCALE_OAUTH_CLIENT_SECRET`）を **Environment Secrets** として登録する。これにより、人間の承認が完了するまでワークフローから認証情報自体を参照できない。
- OAuth クライアントは `Auth Keys (write)` スコープのみ、かつ `tag:ci-n8n-home-deploy` に限定する。
- LXC 側ではデプロイ専用の非 root ユーザー `deploy`（`docker` グループ所属、`/opt/n8n-home/app` の所有権を持つ）を作成し、`tailscale ssh deploy@n8n-home` で次を実行する（SSH 秘密鍵の保管・ローテーション不要）:
  `cd /opt/n8n-home/app && git pull --ff-only && cd n8n-home && docker compose --env-file /opt/n8n-home/.env pull && docker compose --env-file /opt/n8n-home/.env up -d && docker image prune -af`

### D6: Cloudflare Tunnel / DNS と Tailscale ACL は `u-rei-infra` で Terraform 一元管理する
- 既存の所有ポリシー（ダッシュボード手編集禁止）に従い、Cloudflare Tunnel 本体・Remote-managed ingress・`n8n-home.u-rei.com` CNAME（`proxied = true`）は **`u-rei-infra` の Terraform で作成する**（撤去予定の旧 Google Cloud DNS には追加しない）。
  - Cloudflare provider v5 では `cloudflare_zero_trust_tunnel_cloudflared`（`config_src = "cloudflare"`）・`cloudflare_zero_trust_tunnel_cloudflared_config`・データソース `cloudflare_zero_trust_tunnel_cloudflared_token`（`sensitive = true` な output 等）で管理する。
  - `u-rei-infra` の Cloudflare API トークンに `Account / Cloudflare Tunnel / Edit` 権限を追加する。追加された権限は `u-rei-infra` の `terraform-plan.yml` にも渡るため、同ワークフローが `on: pull_request`（fork からの PR に Secrets を渡さない設定）であることを前提として確認する。
  - Phase 1 の変更は、`u-rei-infra` のワークフロー構成に合わせて「Tunnel/DNS（`terraform-apply.yml`）」と「Tailscale ACL（`terraform-apply-tailscale.yml`）」の 2 本の PR に分けて進める。
- `u-rei-infra` の `terraform/tailscale/acl.tf` には以下を追加する:
  - `tagOwners`: `tag:n8n-home-server`、`tag:ci-n8n-home-deploy`
  - `acls`:
    - **`tag:n8n-home-server` は既存第 1 ルール（`dst = ["*:*"]`）の `src` に含めない**。tailnet 経由の通信は WireGuard UDP にカプセル化されて Proxmox Firewall を通過するため、ACL 側で `tag:n8n-home-server` からの発信を遮断しないと公開 n8n から Vaultwarden や本番 n8n 等へ到達できてしまう。
    - `tag:ci-n8n-home-deploy` → `tag:n8n-home-server:22` のみ許可。
  - `ssh`: 運用者（`autogroup:admin`, `action: "check"`, `users: ["autogroup:nonroot", "root"]`）と CI（`tag:ci-n8n-home-deploy`, `action: "accept"`, `users: ["deploy"]`）を分離。
  - `tests`:
    - `tag:ci-n8n-home-deploy` が `tag:n8n-home-server:22` のみ到達でき、他のサーバー・ポートには到達できないこと。
    - `tag:n8n-home-server` が `tag:vaultwarden-server`・`tag:n8n-server`・`tag:claude-wrapper-server` に到達できない（deny）こと。

### D7: Dependabot で `/n8n-home` はメジャーバージョン更新も検知し、`cloudflared` は別 PR のまま受け入れる
- `.github/dependabot.yml` に `directory: "/n8n-home"`（`docker-compose` エコシステム、週次）を追加する。
- `/n8n` に設定している `n8nio/n8n` の `semver-major` 除外を `/n8n-home` には付けないことで、メジャーバージョン更新の PR を自動で受け取り、自宅で先行検証してから本番（`n8n/docker-compose.yml`）を手動で上げる運用とする。
- `cloudflare/cloudflared`（月次リリース）と `n8nio/n8n` を `groups` でまとめると、`n8n` のメジャー検証待ちに `cloudflared` 更新が巻き込まれて滞留するため、`groups` は使わず独立 PR のまま受け入れる。

### D8: 公開 n8n から自宅 LAN への通信を Proxmox Firewall で遮断する
- Non-goals の通り Cloudflare Access による公開範囲制限は行わない代わりに、n8n（Code ノード・HTTP Request ノード等）が乗っ取られた際に自宅 LAN の Proxmox UI（`:8006`）・NAS・ルーター等へ到達できないよう、**LXC の Proxmox Firewall（CT 単位の Output ルール）で LAN 宛て通信を遮断する**。
- 構成方針:
  - `net0` に `firewall=1` を付与し、CT レベルの Firewall を有効化する。
  - 許可する LAN 内宛先: デフォルトゲートウェイと DNS のみ。
  - 拒否する宛先: RFC1918（`10.0.0.0/8`・`172.16.0.0/12`・`192.168.0.0/16`）。IPv6 を有効にする場合は ULA（`fc00::/7`）も拒否する。
  - 外向きインターネット（HTTPS / Cloudflare Tunnel、および Tailscale 用の外向き UDP 41641 / STUN・HTTPS DERP）は通す。
- **前提条件**: Proxmox の CT 単位 Firewall は **Datacenter レベルの Firewall を有効化しないと効かない**。Datacenter レベルを有効化すると Proxmox ホスト自身の Input ポリシーにも影響するため、有効化前に運用端末からホストの `:8006` / `:22` へ接続できるルールを確認し、ロックアウトを防ぐ。

## Risks / Trade-offs

- **[公開 n8n が自宅 LAN 内に置かれるリスク]** → n8n は Code ノードや HTTP Request で任意のリクエストを実行できる。Proxmox Firewall（CT の Output ルールで RFC1918 / ULA を遮断）で LAN 機器への直接到達を防ぎ、WireGuard カプセル化で Firewall を通過し得る tailnet 側は Tailscale ACL（`tag:n8n-home-server` を `src` に含めない＋`tests` で deny 保証）で遮断する。
- **[Datacenter Firewall 有効化時の Proxmox ホスト・ロックアウト]** → Datacenter Firewall を有効にするとホストの Input ポリシーも効く。事前に管理端末からの `:8006` / `:22` 許可ルールを確認・投入してから有効化する。
- **[Unprivileged LXC 内 Docker/runc 更新と AppArmor / Proxmox カーネルの不整合]** → Proxmox 公式は Docker 用途に VM を推奨しており、Docker/runc や Proxmox ホストカーネルの更新時に AppArmor と噛み合わずコンテナ起動不能になる事例がある。`unattended-upgrades` から Docker リポジトリを除外して無人更新を防ぎ、`mp0`（`backup=1`）と Proxmox スナップショット/バックアップで迅速に復旧できる運用とする。
- **[Tailscale SSH はこの tailnet で過去未検証]** → GCP VM 側では `tailscale ssh` の稼働実績がなく（README のロードマップ記載）、設定の癖で初回につまずく可能性がある。LXC 構築直後に、運用者の `tailscale ssh` と `deploy` ユーザーへの非対話 `tailscale ssh` を優先して疎通確認する。
- **[`deploy` ユーザーの `docker` グループ権限]** → `docker` グループはコンテナ実行を通じて実質的にコンテナ内で強い権限を持つ。`home` Environment の必須承認・Environment Secret 隔離・Tailscale ACL 隔離（`tag:ci-n8n-home-deploy` → `:22` のみ + `tests`）・OAuth スコープ限定の組み合わせでリスクを抑える。
- **[`tunnel_secret` が GCS state に残る]** → `u-rei-infra` の Terraform で Tunnel を作成するため、`tunnel_secret` は `u-rei-infra` 専用の非公開 GCS state バケットに保存される。IAM でプロジェクトオーナーと専用 CI SA のみに制限されているため許容する。CI ログへトークンを出さないよう `sensitive = true` とし、初回配置時は手元からの `terraform output` または Cloudflare Zero Trust ダッシュボードからコピーする。
- **[自宅回線・電源停止によるダウンタイム]** → 検証・自宅用途であるため許容する。Vaultwarden の `/alive` 監視など可用性が必要なワークフローは引き続き GCP 版に置く。
- **[公開リポジトリ・公開 CI ログへの機密露出]** → `n8n-home/setup.sh` に `set -x` を入れない。Tunnel Token は LXC 内 `.env`（権限 600）、CI 用 Tailscale OAuth は `home` Environment Secrets のみで保持する。

## Rollout Plan

1. **Phase 1（`u-rei-infra`・PR 2 本）**:
   - API トークンへ `Account / Cloudflare Tunnel / Edit` を追加し、`terraform-plan.yml` のトリガー条件を確認する。
   - PR 1: Cloudflare Tunnel / Config / `n8n-home.u-rei.com` CNAME を追加し、plan 確認後にマージ・承認 apply（`terraform-apply.yml`）。
   - PR 2: `terraform/tailscale/acl.tf` にタグ・ACL・SSH ルール・隔離テストを追加し、plan 確認後にマージ・承認 apply（`terraform-apply-tailscale.yml`）。
2. **Phase 2（`n8n-ops`）**: `n8n-home/`、`n8n-home-deploy.yml`、`lint.yml`、`dependabot.yml`、ドキュメントを PR でマージする。
3. **Phase 3（GitHub / Proxmox / 疎通）**: `home` Environment と OAuth Client を設定し、Proxmox の Datacenter/CT Firewall と LXC（`mp0` `backup=1` 含む）を作成して `setup.sh`・対話 Tailscale 参加・`.env` 配置で初回起動する。LAN 遮断、`https://n8n-home.u-rei.com` への到達、および `n8n-home-deploy.yml` の承認デプロイ疎通を確認する。
4. ロールバックが必要になった場合は、Proxmox LXC を停止・削除し、`u-rei-infra` の Tunnel / CNAME / ACL 追加分をリバートするだけで本番 n8n へ影響なく元に戻せる。

## Open Questions

- Proxmox LXC の OS テンプレートは Debian 13（GCP 版と同一）が利用可能か、Debian 12 を使うか（いずれも Docker 公式 apt リポジトリ・Tailscale インストールスクリプトは `VERSION_CODENAME` 追従で対応可能）。
