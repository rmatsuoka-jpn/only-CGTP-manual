# 更新履歴

重要な変更の要約を記録する。詳細は関連Issue・PRとGitの履歴を参照。誤字などの軽微な変更はGit履歴のみでよい。

## 2026-12-04 軽量なセキュリティ開発ガイド

- [#7](https://github.com/rmatsuoka-jpn/only-CGTP-manual/issues/7): 開発開始時に機能・構成等に応じたセキュリティ対策と検証範囲を決め、以後は差分管理する方針を追加。OWASP・CWE等の公式資料と検査手法を必要時の参考として整理し、通常の開発・レビューに統合。専用CI・固定チェックリスト・定期全面検査は追加しない。

## 2026-12-04 QR転送開発の追加知見

- [#5](https://github.com/rmatsuoka-jpn/only-CGTP-manual/issues/5): 複数コミットの一括反映、ジョブ開始前のCI失敗の切り分け、SET 2・CI運用改善の実測記録を追記。個別設定・未確認事項を区別し、共通CIの推奨値は変更しない。

## 2026-12-04 知見提供窓口の明確化

- [#3](https://github.com/rmatsuoka-jpn/only-CGTP-manual/issues/3): GitHub Discussionsを任意の知見提供窓口として明記。投稿・レポート作成は任意とし、Issue・PR・更新は引き続き管理者が担当する。

## 2026-12-04 初版整備

- [#1](https://github.com/rmatsuoka-jpn/only-CGTP-manual/issues/1): ChatGPT主体の開発環境調査・個別リファレンス生成・開発ガイド・CI効率化・トラブルシューティング・実測記録・知見提供ルールを整備。
- 過剰な環境調査、資料の全件確認、テストを避ける方針を明記。管理者のみが共通マニュアルへのIssue・PR・更新を行う。
