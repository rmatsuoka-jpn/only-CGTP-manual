# QR転送ツールの実測記録

確認期間: 2026-12-03〜04 JST。元資料の要約であり、このマニュアル初版作成時の再実行ではない。

- [元の開発環境リファレンス](https://github.com/rmatsuoka-jpn/offline-qr-transfer/blob/main/docs/chatgpt-development-environment.md)
- 取得時の文書blob SHA: 26c8f9c8bdaf2ec55ad27737b46cef54f1b5c307856c6841e85ea35596132f52

## SET 1までの記録

| 項目 | 元資料に記録された結果 |
| --- | --- |
| ChatGPT内 | Git 2.47.3、Node.js 22.16.0、npm 10.9.2、Python 3.13.5、Chromium 144.0.7559.96 |
| ネットワーク | GitHub、npmへの直接通信はDNS失敗。ローカルHTMLは管理ポリシーによる拒否 |
| GitHubアプリ | tree/commit/ref、一括コミット、PR、Actionsログ・artifact取得に成功 |
| Actions | SHA-256 Git形式に合わせたcheckout、npm依存取得、型検査・単体試験・単一HTMLビルド |
| ブラウザ | Chrome 158.0.8127.88、file:// offline、合成Y4Mから動的QR認識 |
| 成果物 | ZIP展開、HTML・PNG・ライセンス確認。日本語フォント追加でグリフ欠落を解消 |

再利用できる知見: SHA形式不一致の切り分け、CIでlockfileを生成して回収、単体試験対象の明示、日本語フォント導入と目視、上流ライセンスの対応版確認、通信断時のHEAD確認。具体的なスクリプト・条件は元資料の第3・4・9節にある。

証跡:
- [checkout・npm成功](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47127583854)
- [仮想カメラ映像取得](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47127724855)
- [動的QR・画面試験・artifact](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47133404559)
- [PR #17](https://github.com/rmatsuoka-jpn/offline-qr-transfer/pull/17)

限界: 物理カメラによる長時間転送、実効性能、Windows実機、最終製品等は当該記録時点で未確認。SHA-256 checkoutは公開pushで検証されたもので、別のイベント・非公開リポジトリでは再確認が必要。元資料は更新され得る。run/artifactには保存期限がある。

## 追加記録：SET 2・CI運用改善（2026-12-04 JST、共通Issue #5）

以下は[個別環境リファレンス第10節](https://github.com/rmatsuoka-jpn/offline-qr-transfer/blob/1ca1b2e3a35d5a8e72eb9fe85e592ed5dd5db105c285635b2fbc776f2462d7b8/docs/chatgpt-development-environment.md)と[PR #21](https://github.com/rmatsuoka-jpn/offline-qr-transfer/pull/21)の記録に基づく追記であり、共通マニュアル側で再試験したものではない。上のSET 1時点の記録は保持する。

### SET 2で確認された範囲

- [PR #18](https://github.com/rmatsuoka-jpn/offline-qr-transfer/pull/18) は承認後マージ済み。[最終CI 47219695627](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47219695627)、[main CI 47221241608](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47221241608) が成功。
- ChatGPT主体でGitHubアプリとActionsを利用し、単一HTML、100MBの論理復元とSHA-256照合、仮想カメラ経由の小容量QR復元・保存・切断再接続、UI確認、第三者レビュー対応、マージまで実施。Codex委譲なし。[SET 2成果物](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47219695627/artifacts/15781081585) のHTML・PNGも確認済み。
- Windows物理カメラ、明滅、100MBの光学転送、実機クリップボード等は未検証。論理復元と光学転送を区別する。SET 3はPR #21の記録時点では未着手。

### 複数コミットとCI運用改善

| 項目 | 実測・設定・限界 |
| --- | --- |
| 一括反映 | 3コミットを機能単位で連結し、後続2コミットは1回のref更新で反映できた。具体的な手順は[開発ガイド](../docs/development-guide.md) |
| ジョブ開始前の失敗 | [47222280613](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47222280613)、[47222444596](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47222444596)、[47222671340](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47222671340) はfailure、job一覧が空で詳細エラー取得不可。根本原因は未特定 |
| 設定修正 | 従来のalways()を維持し、concurrencyとretention-daysを簡潔化した構成で[47222882045](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47222882045) が全工程成功 |
| 旧runのキャンセル | 同一開発ブランチの[47222592124](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47222592124)、[47222720077](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47222720077) のcancelledを確認。キャンセルは合格ではない |
| artifact | 開発ブランチ自動実行の[15781454325](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47222882045/artifacts/15781454325) はAPI上の作成・期限時刻から約7日保持を確認 |
| main・手動 | 独立実行・90日保持は設定上の判断であり今回の設定検証では未実測。日数は個別設定であり共通推奨値ではない |
| 最終確認 | [PR #21](https://github.com/rmatsuoka-jpn/offline-qr-transfer/pull/21) 最終HEADの[CI 47234777510](https://github.com/rmatsuoka-jpn/offline-qr-transfer/actions/runs/47234777510) は全工程成功、PRは承認後マージ済み |

公開標準runnerを利用しており、改善の目的は重複起動・待ち時間・証跡管理。実際の費用削減額や改善前後の所要時間は未測定。共通CIガイドの既存推奨（artifactは14日を候補に調整等）は変更しない。失敗の切り分けは[トラブルシューティング](../docs/troubleshooting.md)を参照。
