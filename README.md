# video-factory-output

GCP(Cloud Run Jobs)でレンダリングした動画、または用意した画像を受け取り、
GitHub Actions から Instagram へ自動投稿するためのリポジトリ。
**Reels(動画1本)と画像カルーセル(2〜10枚)の両方に対応。**

## 仕組み

```
GCP Cloud Run Job          このリポジトリ                 レビューUI(人間)              日次バッチ(毎日5:00 JST〜)    GitHub Actions
────────────────────       ──────────────────             ────────────────             ─────────────────────       ─────────────────────
台本取得→生成→レンダリング ─→ Release をdraft作成   ─→  目視確認・承認          ─→  承認済みキューから    ─→  (release: published)
                            output-*.mp4 と            draft=true,                  最古の1件をpublish          bodyのjsonを読む
                            bodyにmeta埋め込み         prerelease=true に            (draft=false)              mp4の公開URLを解決
                                                        (=投稿待ちキュー)                                        Instagram Graph APIで投稿
```

- レンダリングの重い処理は GCP、投稿は Actions に分離
- 動画の受け渡しは **Release アセット**（公開リポジトリなので mp4 の
  ダウンロードURLがそのまま Instagram の `video_url` に使える）
- ⚠️ Releaseアセットには2つのGitHub側の制約があり、レビューUIはこれを前提に作っている:
  1. アセットの実体（Azure Blob Storageへのリダイレクト先）は**CORS非対応**で、
     ブラウザの`fetch()`からは公開済みでも読めない
     → 投稿メタデータ(caption等)はアセットにせず**Release本文(body)にjsonを埋め込む**
     （bodyは `/releases` のAPIレスポンスに直接含まれ、CORSの影響を受けない）
  2. アセットは常に `Content-Type: application/octet-stream` +
     `Content-Disposition: attachment`（強制ダウンロード）で配信される
     → `<video>`タグはこのMIMEでは再生を拒否するため、ブラウザ内プレビューは
     ベストエフォートに留め、確実に機能する「ダウンロードして確認」リンクを併置している
  - **draft中はレビューUIを開くブラウザでgithub.comにログインしている必要がある**
    （このリポジトリへのアクセス権を持つアカウントで。publish後は認証不要）
  - レビューUIで「GitHub API エラー (401) Bad credentials」が出たら、ブラウザに保存した
    Personal Access Token の期限切れ。fine-grained トークン（このリポジトリ、Contents: Read and write）を
    作り直して上部の欄に保存する
- **公開前に人間のレビュー + 投稿頻度の平準化を挟む**（3段階のライフサイクル）:
  1. GCP側は Release を **draft**（`draft=true, prerelease=false`）のまま作成する
     （`GITHUB_RELEASE_AUTO_PUBLISH=true` を指定しない限り自動publishしない）
  2. [レビューUI](https://shiro0507.github.io/video-factory-output/) で動画とキャプションを確認し、
     問題なければ「承認」→ `prerelease=true` になり**投稿待ちキュー**に入る
     （draftのままなのでこの時点ではまだ何も投稿されない）
  3. 毎日5:00(JST)ごろ(GitHub側の遅延で数時間ずれることあり)に `daily-batch-publish.yml` が実行され、キューの中から
     **投稿先アカウントごとに、作成日時が最も古い1件ずつ**を publish（`draft=false, prerelease=false`）。
     publishが `release:published` イベントを発火し、既存の `publish.yml` が
     Instagram投稿を実行する
  - 却下する場合はレビューUIの「却下して削除」（どの段階でも可）
  - キューから戻したい場合は「キューから戻す」（`prerelease=false` に戻すだけ）
- **日時指定の投稿**: meta に `publish_at` があるリリースは、承認後に日次バッチではなく
  `scheduled-publish.yml`（毎時05分に起動）が担当し、その時刻を過ぎた最初の起動で publish する
  （19:00指定なら19:05ごろ、19:30指定なら20:05ごろ。GitHubのscheduleの遅延でさらに遅れることがある）。
  日次バッチの対象からは外れるので、
  「1アカウント1日1件」の制限もかからない。
  - レビューUIの承認時に「投稿日時(JST)」を入力すると `publish_at` が本文metaに書き込まれる
    （空欄なら従来どおり日次バッチ）。アップロード時に meta に入れておいてもよい
  - 日時を変えたいときは「キューから戻す」→ 日時を入れ直して再承認

## Release に添付するもの（GCP 側 / アップロードスクリプトが生成）

| 場所 | 内容 |
|---|---|
| アセット: `output-<timestamp>.mp4` | Reels用動画（9:16推奨、最長15分/1GB以内） |
| アセット: `slide-01.jpg` 〜 `slide-10.jpg` | カルーセル用画像（2〜10枚、ファイル名の連番＝表示順） |
| **本文(body)**: `` ```json ... ``` `` ブロック | 投稿メタデータ（下記スキーマ）。アセットではなくbodyに埋め込む(理由は上記CORSの注意点を参照) |

1つの Release には mp4 か 画像群 のどちらか一方のみを添付する（混在不可）。

### メタデータ(Release本文に埋め込むjson)のスキーマ

```json
{
  "caption": "投稿本文をここに。改行可。",
  "hashtags": ["旅行", "vlog", "#already_hashed_ok"],
  "media_type": "REELS",
  "thumb_offset": 408,
  "account": "main",
  "publish_at": "2026-11-25T10:00:00Z"
}
```

- `publish_at`（任意）: 投稿日時。**UTC** の ISO8601（`Z` 付き。例は 2026-11-25 19:00 JST）。
  省略時は日次バッチで順番に投稿

- `account` は投稿先Instagramアカウントのキー（[`accounts.json`](accounts.json) に登録されたもの。
  現在は `"main"`（task_bunkai。既定・省略可）/ `"neco"`（nemu_neco99）/ `"ken"`（ai.cooking.ken））。
  アップロード時に `IG_ACCOUNT=neco` などを指定すると入る。未登録のキーは `publish.yml` がエラーにする

- `media_type` は `"REELS"`（既定・省略可）または `"CAROUSEL"`
- `hashtags` の各要素は `#` 有無どちらでも可（ワークフローが付与）
- 最終キャプション = `caption` + 空行 + ハッシュタグを space 連結
- カルーセルの場合、レビューUI・`publish.yml` ともに画像アセットを**ファイル名の昇順**でソートして表示順・投稿順とする
- `thumb_offset`（任意、REELSのみ）: サムネイルに使うフレームのミリ秒位置。省略時はInstagramが自動選択

## 必要な Secrets

| Secret | 用途 |
|---|---|
| `INSTAGRAM_ACCESS_TOKEN` | Meta システムユーザーの無期限アクセストークン |
| `INSTAGRAM_ACCOUNT_ID` | `main`（task_bunkai）アカウントのIGユーザーID |
| `INSTAGRAM_ACCOUNT_ID_NECO` | `neco`（nemu_neco99）アカウントのIGユーザーID |
| `INSTAGRAM_ACCOUNT_ID_KEN` | `ken`（ai.cooking.ken）アカウントのIGユーザーID |
| `INSTAGRAM_ACCOUNT_ID_MARIKO` | `mariko`（mariko.aicooking）アカウントのIGユーザーID |

トークンは全アカウント共通。Meta アプリ **akiya.app** のシステムユーザー（makotoshirose、
ビジネスポートフォリオ Glittering Treasures）に各IGアカウントをアセットとして割り当てている。
トークンのスコープは `instagram_basic` / `instagram_content_publish` / `instagram_manage_contents` /
`instagram_manage_insights` のみ（`pages_show_list` / `business_management` は無い）。

## アカウントの追加手順

投稿先アカウントの一覧は [`accounts.json`](accounts.json) に集約している
（`publish.yml` の投稿先チェックとSecret解決・`insight.yml` の取得対象・レビューUIの表示がすべてここを読む）。

```json
"ken": {
  "label": "ai.cooking.ken",                 // 表示名
  "secret": "INSTAGRAM_ACCOUNT_ID_KEN",      // IGユーザーIDを入れた Secret 名
  "stats": "data/insta_stats_ken.json",      // インサイトの出力先(data/ 直下に置くこと)
  "color": "#ffb44c"                         // レビューUIのバッジ色(任意)
}
```

1. **Meta側**: IGをプロアカウントにする → Facebookページを作成（ビジネス設定から作るとポートフォリオ所有になる）
   → ページとIGを連携 → ビジネス設定の Instagramプロフィール に追加
   → システムユーザー makotoshirose に IG（コンテンツ＋インサイト）とページを割り当て
2. **IGユーザーIDの確認**: `gh workflow run lookup-ig-account.yml -f username=<IGユーザー名>`
   （main アカウントの business_discovery でIDを引き、トークンで直接アクセス・投稿上限取得できるかも確認する）
3. **Secret追加**: `gh secret set INSTAGRAM_ACCOUNT_ID_<KEY> --body <17841...>`
4. **`accounts.json` に1行追加**してコミット

GCP側のアップロードスクリプト（`03_EDIT/docker/scripts/upload-to-github.mjs`）は起動時にこの
`accounts.json` を GitHub API で読んで `IG_ACCOUNT` を検証するので、アカウント追加時の修正は不要
（`IG_ACCOUNT=ken node scripts/upload-to-github.mjs out/xxx.mp4` のように指定するだけ）。

## 手動実行

```
gh workflow run publish.yml -f tag=<リリースタグ>
```

## ローカルでの投稿テスト

Reels:
```
INSTAGRAM_ACCESS_TOKEN=xxx \
INSTAGRAM_ACCOUNT_ID=xxx \
VIDEO_URL='https://example.com/sample.mp4' \
CAPTION='テスト投稿' \
node scripts/publish-instagram.mjs
```

カルーセル:
```
INSTAGRAM_ACCESS_TOKEN=xxx \
INSTAGRAM_ACCOUNT_ID=xxx \
MEDIA_TYPE=CAROUSEL \
IMAGE_URLS='https://example.com/1.jpg,https://example.com/2.jpg' \
CAPTION='テスト投稿' \
node scripts/publish-instagram.mjs
```

## インサイト収集

`insight.yml` が毎日06:00 JSTごろ、各アカウントの投稿済みReelsのインサイト（lifetimeの
views / reach / saved / total_interactions / likes / comments / shares）とフォロワー数を取得し、
日次スナップショットとして追記・コミットする（形式は `shiro0507/ig_post` の `data/insta_stats.json` と同じ）。

対象アカウントと出力先は `accounts.json` の `stats`（現在は `data/insta_stats.json` /
`data/insta_stats_neco.json` / `data/insta_stats_ken.json`）。アカウントごとに matrix で並列取得し、
最後にまとめて1コミットする（一部アカウントが失敗しても取れた分はコミットされる）。

手動実行: `gh workflow run insight.yml`（同じ日付のスナップショットがあれば追記しない）
