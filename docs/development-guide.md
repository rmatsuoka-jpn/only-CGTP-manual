# ChatGPT主体の開発ガイド

## 基本の流れ
要件・完了条件 → 既存コードと環境の確認 → Issue・ブランチ → 実装 → 必要な試験 → PR・結果確認 → 管理者承認 → マージ・配布。小規模変更に過剰なテストや文書を追加しない。対象リポジトリの方針を優先する。

ChatGPT内のコード実行は可能な範囲の試験・ファイル生成に、GitHubアプリはソース・履歴管理に、Actionsは依存取得・ビルド・ブラウザ試験に活用する。直接Git/npm通信ができなくても直ちに開発を諦めない。代替経路も利用できない場合だけCodex等に理由、作業範囲、完了条件を添えて切り分ける。物理端末・閉域・印刷・Office固有動作は必要に応じ実機で確認する。

開発開始時（既存案件への初回適用時を含む）に、予定機能・構成・公開範囲・取り扱う情報に応じたセキュリティ対策と検証範囲を決める。対象プロジェクトの個別環境リファレンスに簡潔に記録し、通常の設計・実装・試験・PRレビューに反映する。新たなリスクが生じる場合は差分を見直す。判断例・公式資料・検査手法は[セキュリティガイド](security-guide.md)を参照。重大な問題・重要な未検証事項はPR等に記録し、許容できないリスクを残したままマージ・リリースしない。

## GitHubアプリによる変更
操作名・権限はセッションごとに異なる。利用可能な機能を確認する。複数ファイルの変更を一括コミットできる場合の実例:
1. 現在のブランチHEADとcommitのtree SHAを取得。
2. create_tree相当の操作でbase_tree_shaと変更ファイル（path、mode 100644、type blob、UTF-8 content）を指定。
3. create_commit相当で新tree、親HEADを指定。
4. update_ref相当で新commitに進める。可能ならexpected_shaを指定し、forceしない。
5. HEADと変更結果を再取得。通信切断や競合では再送前に成否・HEAD・差分を確認する。

### 複数コミットをまとめてブランチに反映

CIがブランチ更新ごとに起動する構成では、履歴単位と検証単位を分けられる。上記のtree/commit操作で機能単位のコミットを連結し、最後に一度だけrefを更新する方法が実測済み（[QR転送の追加記録](../records/2026-12-04-offline-qr-transfer.md)）。

1. 現在のHEAD（H0）とtree（T0）を取得する。
2. T0をbase_tree_sha、H0をparent_shaの基準として、最初の新tree T1とcommit C1を作成する。
3. 次の変更はT1をbase_tree_sha、C1をparent_shaとして新tree T2とcommit C2を作成する。必要なコミットまで繰り返す。
4. 最終commitを指定してupdate_refを1回行う。expected_shaには最初のH0を指定し、forceは使わない。
5. 実際のHEAD・コミット列・差分を確認し、最終HEADで必要なCIを実施する。

途中のコミットをrefに反映する必要はない。ただし初回の依存取得や中間結果に依存する作業は個別反映が適切。競合・通信断時は再送前に現在のHEADと未反映コミットを確認する。古いrunのキャンセルは合格ではない。CIの起動回数はworkflowの設定に依存し、削減額は実測なしに断定しない。

PRでは変更理由、対象Issue、テスト結果、実際に検証したSHA、未確認事項を記録。レビュー・承認前に勝手にマージや公開をしない。

参考: [Git trees](https://docs.github.com/en/rest/git/trees)、[Git commits](https://docs.github.com/en/rest/git/commits)、[Git refs](https://docs.github.com/en/rest/git/refs)。

## 依存・配布・安全管理
- 依存バージョンとlockfileを管理する。npmが直接利用できなければCIでlockfileを生成し、正確な内容を取得してコミット。以後はnpm ciを優先。integrity等を推測しない。install scriptsの抑制は依存に応じて判断する。
- 外部ライブラリを再配布する場合、対応版のライセンス原文、著作権、NOTICE等の条件を確認する。package.jsonのlicense欄だけで判断しない。開発用依存を配布物に混ぜない。
- 閉域向けには単一HTML・外部通信不要・ビルド済み配布等を候補とするが、全案件の必須条件ではない。インターネット上のCIが成功しても実際の閉域環境の動作を保証しない。
- 認証情報・実データ・非公開業務情報をソース・ログ・artifact・公開PRに含めない。合成データを利用。権限は最小限にする。
- 配布候補の内容・ライセンス・動作を確認し、正式配布と開発用artifactを区別する。必要に応じZIP・チェックサムを作る。
- 別セッションへの引継ぎは対象リポジトリ、Issue/PR、既存環境リファレンス、現在のHEAD、残課題を提示する。

参考: [npm ci](https://docs.npmjs.com/cli/commands/npm-ci/)、[GitHub Actions安全な利用](https://docs.github.com/en/actions/reference/security/secure-use)。
