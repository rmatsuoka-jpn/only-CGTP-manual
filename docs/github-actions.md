# GitHub Actions：検証と効率化

ChatGPT内で実行できない依存取得、ビルド、ブラウザ試験等を補う。初期は必要最小限のCIを使い、品質と開発速度を優先する。以下は推奨初期値であり絶対条件ではない。

## CIの構成
- 標準Ubuntu、小規模なら1ジョブ内の複数ステップを優先。異なる権限・OS・環境や独立性が必要なら分割する。
- PR更新（ドラフトを含む）を基本候補とし、main更新・手動実行は公開や統合検証の必要性で選ぶ。同じ変更でpushとPRのCIを重複させない。
- 同一PRの古いrunはconcurrencyでキャンセルする。mainの配布・手動実行などは誤って中止しない設計にする。タイムアウトは15分を初期候補に調整。
- 文書のみの変更はアプリ試験を省ける。ただしpathsでスキップされた必須チェックがPendingのままになる場合に注意。最終変更に必要なチェックを欠落させない。
- PRのhead、マージ候補、mainのpushは異なる検証対象。目的に応じcheckoutし、期待するSHAと実行HEADを照合する。
- 原則contents: read、checkoutの認証情報を不要に残さない。信頼できるActionを選び、完全なコミットSHAで固定することを推奨。外部PRのコードを権限付きで実行しない。
- lockfileのある依存はnpm ci等で導入。型検査、単体試験、ビルド、ブラウザ試験を目的に応じて順番に実施。node --testは対象を明示すると誤探索を防げる。
- 成果物の保存期間は14日を候補に必要な期間・容量で調整。失敗時の証跡も必要に応じif: always()等で回収する。テスト失敗は隠さない。

## ブラウザ・画面試験
Playwright CoreとrunnerのChrome/Chromiumを使う場合、実行ファイルを明示し、ブラウザ版を記録する。配布形式に応じfile://やlocalhost等で試験し、閉域対応なら外部通信・例外・CSP違反等を確認する。offline:trueだけを実環境の完全な証明とはしない。

日本語UIではCIにNoto Sans CJK JP等を用意（標準Ubuntuの例: sudo apt-get install -y --no-install-recommends fonts-noto-cjk）、document.fonts.readyを待ち撮影。スクリーンショットを目視し、文字切れ・重なり・欠落を確認する。全画面・全状態を網羅する必要はなく、リスクに応じ代表ケースを選ぶ。

仮想カメラが必要な場合はChromiumのテスト用入力と合成Y4Mを利用できた事例がある。詳細は[QR転送の記録](../records/2026-12-04-offline-qr-transfer.md)。物理カメラ、権限ダイアログ、反射・速度等は別検証。テスト専用フラグを製品に持ち込まない。

## ログ・成果物の確認
対象SHAのrun、job、ログ、conclusionを取得し、checkout結果と照合。artifactをダウンロードし、実際の配置・ZIP展開・必要なPNGやHTML等の内容を確認する。ログやartifactは期限切れになるため、重要な結果とrun URLをPRまたは個別リファレンスに残す。ダウンロード不能や未実施を成功扱いしない。

## 費用と実行効率
公開リポジトリの標準ホストランナーと非公開の利用枠・課金は区別する。ランナー、料金、無料枠、ストレージ、予算設定は変化するため、費用判断が必要な時点で公式情報を確認する。料金だけを理由に機密リポジトリを公開しない。

優先順:
1. 利用量が問題になったら実行回数、ジョブ数、実働・待ち時間、課金相当時間、runner種別、artifact容量等を調査。初期環境調査で詳細分析は不要。
2. 重複runや不要な判定ジョブを削減。短時間の処理を必要なく別ジョブに分けない。課金の分単位切り上げは現行の公式仕様を確認する。
3. セットアップの重複、依存取得等を見直し、キャッシュは効果を測って判断。
4. slim/ARM/並列化は必要が出た場合に比較する。単価だけで選ばず、実行時間、互換性、権限、テスト分離性を評価。
5. 必須チェック・統合検証・安全性が損なわれていないかを確認。

GitHubアプリでrun/job情報が取得できればChatGPTで集計できる。gh/jqのローカル利用は必須ではない。実行時間の推計と実際の請求額を混同しない。通知が多い場合は起動条件と利用者の個人通知設定を確認する。CI自体を無効化して解決しない。

## 参考資料（必要時に参照）
- [GitHub Actions料金・利用](https://docs.github.com/en/actions/concepts/billing-and-usage)
- [ワークフロー構文](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [安全な利用](https://docs.github.com/en/actions/reference/security/secure-use)
- [成果物REST API](https://docs.github.com/en/rest/actions/artifacts)
- [handatのdatファイル：CIコスト改善の実践事例](https://handat.hatenablog.com/entry/github-actions-cost-reduction)
- [playpark：無料枠消費削減の比較事例](https://www.playpark.co.jp/blog/github-actions-free-minutes-three-cuts-compared)

後二者は実践事例であり、現在のランナー仕様・料金の根拠には公式情報を使う。比較試験の数値を全案件に適用しない。
