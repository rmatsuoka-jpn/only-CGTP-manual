# 組織遷移図メーカーの実測記録

確認日: 2026-12-04 JST。元資料の要約であり、初版作成時の再実行ではない。

- [元の開発環境リファレンス](https://github.com/rmatsuoka-jpn/org-transition-maker/blob/main/docs/chatgpt-development-environment.md)
- 取得時の文書blob SHA: 7f0cbeb521746b9ddfe17bba1e63b1b892e3c86a

本体は単一HTML、外部依存なし、ビルド不要。CIのみPlaywright CoreとOS日本語フォントを利用。

| 項目 | 元資料に記録された結果 |
| --- | --- |
| GitHub | 一括コミット・ドラフトPR・run/job/log/artifact取得成功 |
| checkout | actions/checkout@v6、SHA-1、期待HEAD一致 |
| Node/npm | Node.js 24.22.3、npm ci成功 |
| 関数試験 | 4本成功 |
| ブラウザ | Chrome 158.0.8127.88、file:// offline、7項目成功、例外・外部通信・CSP違反各0 |
| 画面 | PNG6枚、出力PNG/SVG、ZIP展開・目視確認 |
| CI時間 | checkoutからartifact uploadまで約53秒（待ち行列除外） |

CI方針: main向けPR・main更新・手動実行、対象変更のみ、同一PRの旧runキャンセル、15分timeout、標準ubuntu-latest、contents: read、artifact保存14日。キャッシュ・並列化・slim/ARMは必要になるまで保留。文書のみはアプリ試験を省略し、pathsと必須チェックの関係に注意。

証跡:
- [PR #69](https://github.com/rmatsuoka-jpn/org-transition-maker/pull/69)
- [run 47221354879](https://github.com/rmatsuoka-jpn/org-transition-maker/actions/runs/47221354879)
- [artifact 15782990541](https://github.com/rmatsuoka-jpn/org-transition-maker/actions/runs/47221354879/artifacts/15782990541)
- 検証HEAD: 623380c20f7a4c66432a7f603ff8a6b7a63edf82

限界: 実機LGWAN、Windows固有挙動、Office貼付・物理印刷、全組合せの図内部の重なり等は当該記録時点では保証しない。初回runの実測であり最終PRのHEADの検証結果とは区別する。run/artifactには保存期限がある。
