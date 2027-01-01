# 完了タスク履歴

## 2026-10-09 E2E・pnpm対応の昇格

### 実施内容

- 添付の`basebasll-sign-trainer-main-playwright-admin-e2e-20261009.zip`から管理画面Playwright E2Eとpnpm対応を取り込み、PR #41で`develop`へマージした。merge commit: `bb89444251243eade090eacc9591b840524c699d`。
- PR #42で`develop`から`dev`へ昇格した。merge commit: `2dff390af96d59e6779c2c48101d571b4363396f`。
- Cloudflare Dev WorkerのProduction branchを`dev`へ変更し、Preview buildsをOFFにした。
- `dev`から`staging`へのPR #43は競合したため閉じた。昇格用ブランチでstagingの既存履歴を統合し、pnpm lockfileへの移行と依存ポリシーテストの現行版を保持してPR #44から`staging`へマージした。merge commit: `45f8f55dd33fe7cee7a6cec44567bfb69cddbf69`。
- PR #45で`staging`から`main`へ昇格した。merge commit: `baec736b470a7955978b5aaa54b75f8b1791c865`。

### 検証結果

- PR #41、#42、#44、#45でCIとPlaywright E2Eが成功した。
- Devのマージ後CI/E2E run `37942987272`が成功した。
- Stagingのマージ後CI/E2E run `37944641323`が成功した。Cloudflare Build `24dbfd57-30b1-4985-ab51-e63c9b51a2a9`は成功し、Version `ac175240-01a5-42c0-ab1a-9eb34d2996b9`をデプロイした。
- Mainのマージ後CI/E2E run `37945242387`が成功した。Cloudflare Build `5c2d7efe-f7ac-4da4-8342-bbedccb8c8f9`は成功し、Version `5292596c-2069-497d-a2f0-4bd21c4d387c`が本番のアクティブVersionになった。Workerの公開トップページが表示されることも確認した。

### 未完了の停止条件

DevのCloudflare Build `8b19467b-4e32-4f52-b31e-0708cb92a2e0`は、Workerに必要なSecretが不足して失敗した。エラーに表示された名前は`DATA_ENCRYPTION_KEY`、`DATA_LOOKUP_KEY`、`LINE_CHANNEL_ID`、`LINE_CHANNEL_SECRET`、`SESSION_SECRET`、`SYSTEM_ADMIN_SECRET`。値はこの記録へ保存していない。

Dev側のSecret設定と再デプロイ確認が残っているため、停止条件と再開手順を[作業再開リスト](resume-task-list.md)に残す。

### 後続確認

- 2026-10-24以降の昇格作業でDev Workerの必要なSecret設定とデプロイ成功を確認した。Dev Version `e852d857-48f9-412a-a7d6-fe97f723abc5`まで反映済みのため、旧停止条件を作業再開リストから削除した。

## 2026-10-24 セキュリティ監査と対策

### 確認結果

- 依存監査で、`zod`のメモリ枯渇とWrangler配下`undici`のサービス拒否につながるHigh脆弱性を確認した。Moderateを含めて合計4件だった。
- 認証試行回数の更新が読取と書込に分かれており、並列試行でカウントを取りこぼしてレート制限を回避できる問題を確認した。
- Entitlement取得失敗時にサブ管理者上限を5名として扱い、一時障害時に管理者招待を許可し得るフェイルオープンを確認した。
- 認可、テナント境界、CSRF、OAuth、セッション、XSS、秘密情報の主要経路を敵対的に確認し、上記以外のCritical / High / Medium指摘はなかった。

### 対策と検証

- 実装Draft PR #65で、レート制限をD1の原子的なUPSERTへ変更し、Entitlement取得失敗を`503`で拒否するようにした。
- `zod`を`4.6.6`へ更新し、`undici`を`7.30.1`へ固定した。再監査では既知脆弱性0件を確認した。
- `pnpm test`は67ファイル268テスト、`pnpm build`、`npm run check`が成功した。
- 独立した敵対的再レビューで、Critical / High / Mediumの残存指摘がないことを確認した。

### 継続条件

- PR #65はレビュー用Draftとして作成した。CIと人間のレビュー後に`develop`へマージする。
- 実D1での並列レート制限テストは低優先の追加検証候補とする。現行のSQL構文と境界条件はレビュー済み。

## 2026-11-09 週次セキュリティ監査

### 確認結果

- JSON入力を全文バッファへ読み込んだ後に上限判定しており、chunked bodyでメモリ枯渇を誘発できる問題を確認した。
- チーム、グループ、サイン、動画の作成上限が読取と作成に分かれ、同時実行時に上限を超え得る問題を確認した。
- 初期チーム作成のmembership追加が今回のteam INSERT成功と結び付いておらず、同一ID競合時に既存チームへownerを追加し得る問題を確認した。

### 対策と検証

- 実装Draft PR #77で、JSONをストリーム読取中に64KiBで打ち切り、停止・失敗するキャンセルを待たずreaderを解放するようにした。
- 作成上限をD1の原子的な条件付きINSERTへ変更し、初期owner追加を直前のteam INSERT成功時だけに限定した。削除済みチームは所有上限から除外した。
- unit test 281件、TypeScript 4構成、Vite build、security/toolingチェックが成功した。PR #77のCIとE2Eも成功した。
- 独立した敵対的再レビューで、Critical / High / Mediumの残存指摘がないことを確認した。

### 継続条件

- PR #77はレビュー用Draftであり、マージ、環境昇格、デプロイは実施していない。人間レビュー後に通常手順で判断する。

## 2026-11-16 週次セキュリティ監査

### 確認結果

- SYSTEMによる利用停止・論理削除後も、既存OAuth管理者セッションからチーム管理APIを操作できる状態遷移バイパスを確認した。
- OAuthによる旧管理者からownerへの移行や所有権移譲で、処理中の利用停止をD1更新時に再確認しない競合を確認した。
- Hono `4.13.13`に、特定のencoded pathでwildcard middlewareが欠落する`GHSA-h7mg-cq63-vhpq`を確認した。環境Access gateとAPI guardがwildcard middlewareを使うため対策対象とした。

### 対策と検証

- 実装Draft PR #79で、account・legacy・owner認可、招待承認、owner claim・transferをactiveかつ非削除のチームに限定し、D1更新時にも状態を再確認するようにした。
- 実装Draft PR #80でHonoを`4.13.18`へ更新し、encoded line terminatorでも環境Access gateとAPI guardが実行される回帰テストを追加した。
- PR #79はunit 69ファイル277件、PR #80はfresh install後のCIで新規回帰を含むtest・build・checkが成功した。両PRのCIとE2Eはすべて成功した。
- 各実装を独立して敵対的再レビューし、Critical / High / Mediumの残存指摘がないことを確認した。

### 継続条件

- PR #77、#79、#80はレビュー用Draftであり、マージ、環境昇格、デプロイは実施していない。記録はDraft PR #78へ追記した。

## 2026-12-14 週次セキュリティ監査

### 確認結果

- Undici `7.30.2`にサービス拒否につながるHigh脆弱性`GHSA-v75p-g438-v7rr`を確認し、修正版`7.30.4`以降を対策対象とした。
- ws `8.23.0`にサービス拒否につながる脆弱性があり、公式リリースで修正された`8.23.2`を対策対象とした。
- 旧Draft PR #82はUndiciの修正版として不足し、現行のws固定も後退させるため、そのまま使用しないことを確認した。
- 防御的ソースレビューでは、停止済みチームの表示名更新と、チーム管理APIの認可確認後から更新までの状態変更競合を追加確認候補とした。PR #79との依存を精査するため、依存更新には混在させていない。

### 対策と検証

- 実装Draft PR #89でUndiciを`7.30.5`、wsを`8.23.2`へ更新し、manifest、workspace override、lockfile、依存ポリシー、回帰テストを同期した。
- security preflight、dependency policy、依存ガバナンステスト7件、TypeScript全構成、Vite build、Workers各環境preflightが成功した。
- PR #89の通常CI 2本とPlaywright E2E 2本が成功した。CIのfresh installと依存監査で、ローカルpnpm環境の制約を補完した。
- 独立した敵対的再レビューで、依存更新差分にCritical / High / Moderateの残存指摘がなく、Hono `4.13.23`を保持し、旧版が実依存へ残っていないことを確認した。

### 継続条件

- PR #89はレビュー用Draftであり、マージ、環境昇格、デプロイは実施していない。人間レビュー後に通常手順で判断する。
- チーム管理APIの追加確認候補はPR #79の影響を確定した後、必要な場合だけ別ブランチ・別PRで対策する。

## 2026-12-28 週次セキュリティ監査

### 確認結果

- Vite `8.3.3`に、ネットワークへ公開した開発サーバーで任意コード実行につながるCritical脆弱性`GHSA-p4f5-76q4-ffq7`を確認した。標準開発経路ではViteを直接公開していないが、依存自体を修正版へ更新した。
- Wrangler配下の推移依存semver `7.8.5`に、未信頼の長大なrange入力でCPUを消費するModerate脆弱性`GHSA-rfgr-cjwv-66j6`を確認した。
- 防御的ソースレビューでは、12月14日に記録した停止済みチームの表示名更新と一般mutationの状態変更競合が未対応であることを再確認した。依存更新とは別タスクとして維持する。

### 対策と検証

- 実装Draft PR #90でViteを`8.3.7`、semver overrideを`7.8.6`へ更新し、lockfile、依存ポリシー、security preflight、回帰テスト、依存・セキュリティ文書を同期した。
- ローカルのpnpm 12 native実行はWindowsアプリケーション制御で拒否されたため、回避せず、GitHub ActionsのNode 24 / pnpm 12環境でlockfileを生成した。生成run `52267620872`が成功し、artifactのSHA-256は`762BE8A7C0ABF57B63293394D64290042E23B60C84D439E831F7A85EC8D99357`だった。
- PR #90の通常CI 2本とPlaywright E2E 2本が成功した。security preflight、dependency policy、依存ガバナンステスト7件も成功した。
- 独立した敵対的再レビューで、監査文書の不足を修正後、Critical / High / Moderateの残存指摘がないことを確認した。

### 継続条件

- PR #90はレビュー用Draftであり、マージ、環境昇格、デプロイは実施していない。人間レビュー後に通常手順で判断する。
- lock生成用の一時リモートbranchは正式PR差分に含まれない。不要になったが、削除は明示的承認後に行う。

## 2027-01-01 週次セキュリティ監査・実装PR統合

### 統合結果

- ユーザー承認済みの実装Draft PR #90（Vite `8.3.7` / semver `7.8.6`）を`develop`へマージした。merge commitは`1cb0dc758bf8981492626e6481c0c4e71c354bc0`。
- 実装Draft PR #89を`develop`へマージした。merge commitは`2f11ca184ed35b65e6509a80e19a9ad249f783c4`。Undici `7.30.5`を保持し、wsは追加のHigh脆弱性対策として`8.23.4`へ更新した。
- 認可修正Draft PR #79を`develop`へマージした。merge commitは`c9fadb2b470d61e9c0b5ecb0f2d795d08c171a3f`。停止・論理削除チームの認可制限と更新時再確認、migration `0026_notice_team-status-authorization.sql`を反映した。
- 2027-01-01時点の`develop`は、Vite `8.3.7`、semver `7.8.6`、Undici `7.30.5`、ws `8.23.4`、Hono `4.13.23`を保持する。

### wsの追加監査結果

- 最新のCI/依存監査で、ws `8.23.2`にHigh脆弱性`GHSA-8862-65x6-997w`と`GHSA-25qv-j4h4-x525`の2件を確認した。いずれもws `8.23.4`以上が修正版のため、PR #89へ最小差分で反映してからマージした。

### 検証結果

- PR #79は通常CI 2本とPlaywright E2E 2本（runs `53066444632` / `53066449528`）がすべて成功した。
- PR #89は通常CI 2本とPlaywright E2E 2本（runs `53065920759` / `53065927708`）がすべて成功した。
- PR #90は通常CI 2本とPlaywright E2E 2本（runs `52268866649` / `52268872612`）がすべて成功した。
- ローカルのpnpm 12 native実行はWindowsアプリケーション制御で拒否されたため回避せず、Node 24 / pnpm 12のCI fresh installでlockfileと検証を補完した。

### 別扱いで未対応の確認候補

- 停止済みチームの表示名更新可否と、一般のチーム管理mutationで認可確認後から更新までに状態が変わる競合の2件は、PR #79の統合完了とは別の未対応候補として残す。依存更新や今回の認可修正へ混在させず、作業再開リストの別タスクで仕様・再検証経路を確定する。

### 運用記録

- 旧依存更新Draft PR #82は、Undiciの修正版として不足し現行依存を後退させるため使用しない。
- lock生成用の一時リモートbranchは正式PR差分へ含めていない。不要だが、削除は明示的承認を得るまで実施しない。
- 今回のPR #78は台帳・仕様・運用記録だけを含むdocs専用変更であり、実装コードを混在させない。
