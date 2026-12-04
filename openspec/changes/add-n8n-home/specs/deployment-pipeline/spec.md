## ADDED Requirements

### Requirement: 承認ゲート付き n8n-home デプロイパイプライン
システムは、`n8n-home/docker-compose.yml` が `main` ブランチにマージされた際、`.github/workflows/n8n-home-deploy.yml` を起動しなければならない(SHALL)。`n8n-home/setup.sh` のみを変更するマージではこのワークフローを起動してはならず(SHALL NOT)、`setup.sh` の変更は運用者が手動で再実行する運用とする。このワークフローは、本番用とは独立した `home` GitHub Environment の人間による承認を経てからのみ、自宅 LXC への反映処理を実行しなければならない(SHALL)。承認なしに反映処理が自動実行されてはならない(SHALL NOT)。また、既存の `n8n/**`・`production` Environment 向けパイプラインとは独立して動作しなければならない(SHALL)。

#### Scenario: n8n-home/docker-compose.yml の変更でワークフローが起動し承認待ちで停止する
- **WHEN** `n8n-home/docker-compose.yml` を含むコミットが `main` にマージされる
- **THEN** `n8n-home-deploy.yml` が起動して `home` Environment の承認待ち状態で停止し、`n8n-deploy.yml`（GCP 本番）は起動しない

#### Scenario: n8n-home/setup.sh のみの変更ではデプロイワークフローが起動しない
- **WHEN** `n8n-home/setup.sh` のみを変更するコミットが `main` にマージされる
- **THEN** `n8n-home-deploy.yml` は起動しない

#### Scenario: 承認後に自宅 LXC へ反映される
- **WHEN** 承認者が待機中の `n8n-home-deploy.yml` のデプロイジョブを承認する
- **THEN** CI ランナーが一時ノードとして tailnet に参加し、自宅 LXC 上で `cd /opt/n8n-home/app && git pull --ff-only && cd n8n-home && docker compose --env-file /opt/n8n-home/.env pull && docker compose --env-file /opt/n8n-home/.env up -d && docker image prune -af` を実行する

### Requirement: Tailscale SSH と最小権限による自宅 LXC へのデプロイアクセス
システムは、`n8n-home-deploy.yml` から自宅 LXC へ接続する際、長期 SSH 秘密鍵を保管せず、`tag:ci-n8n-home-deploy` に限定された Tailscale OAuth クライアントを用いた一時ノードから、非 root の `deploy` ユーザーとして Tailscale SSH で接続しなければならない(SHALL)。OAuth 認証情報は Repository Secrets ではなく `home` Environment の Secrets に格納し、承認前のジョブから参照できてはならない(SHALL NOT)。

#### Scenario: 承認前は CI 用 Tailscale OAuth 認証情報が渡されない
- **WHEN** `n8n-home-deploy.yml` の `summary` ジョブが実行される、または `deploy` ジョブが承認待ちで停止している
- **THEN** `home` Environment の Secrets（Tailscale OAuth 認証情報）はまだランナーへ渡されていない

#### Scenario: 承認後に一時ノードから deploy ユーザーで接続し終了時に離脱する
- **WHEN** `deploy` ジョブが承認されて実行される
- **THEN** `tag:ci-n8n-home-deploy` の一時ノードが起動して `deploy@n8n-home` へ Tailscale SSH 接続し、デプロイ完了後に一時ノードは終了する

### Requirement: n8n-home 承認前のイメージバージョン差分可視化
システムは、`n8n-home-deploy.yml` のワークフロー実行タイトルにトリガーとなったコミットメッセージを表示し、`n8n-home/docker-compose.yml` 内で変更された `image:` 行の差分をジョブサマリーに出力しなければならない(SHALL)。差分の基準には本番と独立した `n8n-home-last-deploy` タグを用いなければならない(SHALL)。

#### Scenario: 却下された実行をまたいでも未反映のイメージ差分がすべて表示される
- **WHEN** あるイメージ更新の実行が却下された後に、別のイメージ更新が `main` にマージされる
- **THEN** ジョブサマリーには `n8n-home-last-deploy` タグから `HEAD` までの `n8n-home/docker-compose.yml` の `image:` 差分がすべて表示される
