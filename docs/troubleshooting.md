# トラブルシューティング

以下は主に2026-12-03〜04の既存開発事例を基にした対処候補。今の環境でも同じ原因とは限らない。

| 症状 | 確認・対処候補 |
| --- | --- |
| Could not resolve host: github.com | GitHubアプリで読み書きできるか確認。直接通信の制限を回避しない |
| EAI_AGAIN registry.npmjs.org | Actionsのネットワークでnpm取得できるか確認 |
| ERR_BLOCKED_BY_ADMINISTRATOR | 許可されたCIでブラウザ試験。管理ポリシーを無効化しない |
| mismatched algorithms: client sha1; server sha256 | Gitオブジェクト形式を確認。通常のcheckoutが成功するなら変更しない |
| RemoteProtocolError等の通信断 | 再送前にHEAD・ファイル・PRの有無を確認 |
| Actions未起動・Pending | 起動条件、承認、必須チェック、pathsの関係を確認 |
| Actions runがfailureだがjob一覧が空 | 対象SHA、workflowの構文・式・起動条件、runの注釈や取得権限を確認。直前の成功構成との差分を小さく切り分ける |
| Playwrightが専用Chromiumを探す | 実行ファイル、インストール、環境変数、試験対象の誤探索を確認 |
| 日本語が四角形 | CIのフォントを追加しPNGを目視 |
| npm配布物にLICENSEがない | 対応する上流版の原文を確認。特定できなければ採用保留 |
| CI成功だが画面不良 | PNG・実際の出力を取得して確認 |
| artifact取得不能 | 権限、保存期限、取得操作、展開可能性を確認 |
| CI通知が多い | 重複起動を減らし、通知設定の影響範囲を確認 |

## SHA-256形式の例
QR転送の公開リポジトリでは、標準checkoutが失敗し、git init --object-format=sha256、remote設定、対象refのfetch、detach checkout、HEAD照合の手順で成功した。公開pushでの実測であり、非公開・PR・forkへの適用は未確認。別環境で形式不一致が実際に出た場合のみ参照する。[元資料](https://github.com/rmatsuoka-jpn/offline-qr-transfer/blob/main/docs/chatgpt-development-environment.md) / [Git init](https://git-scm.com/docs/git-init)。

## CIがジョブ開始前に失敗した場合
runがfailureでもjobが生成されず、詳細ログが取得できない事例があった。まずrunの対象SHA・イベント・結論、job一覧、取得可能な注釈やworkflowの変更差分を確認する。権限や情報取得の制約も区別し、ログがないことだけで原因を断定しない。

直前に成功した構成を基準に、変更した条件式・concurrency・artifact設定などを必要最小限に切り分ける。QR転送の事例では既存のif: always()を維持し、concurrencyとretention-daysの設定を簡潔にした構成で成功したが、失敗の根本原因は特定できていない。式の複雑さが原因という一般化はしない。必要なテストや失敗時の証跡を無効化せず、最終HEADを確認する。[実測記録](../records/2026-12-04-offline-qr-transfer.md)。

## npm lockfileの回収
CIで npm install --package-lock-only --ignore-scripts 等を実行し、生成されたlockfileを取得。実例ではログから完全なJSONを回収できた。認証情報を含む設定等をログに出さない。大きいファイルはartifactによる回収を検討。以後npm ciで整合性を確認する。値の手書きや推測は不可。

新たなエラーは原因、対処、確認条件を必要な範囲で対象プロジェクトの個別リファレンスに記録する。共通マニュアルへの提供は任意。
