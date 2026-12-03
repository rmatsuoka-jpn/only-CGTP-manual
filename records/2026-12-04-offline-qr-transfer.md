# QR転送ツールの実測記録

確認期間: 2026-12-03〜04 JST。元資料の要約であり、このマニュアル初版作成時の再実行ではない。

- [元の開発環境リファレンス](https://github.com/rmatsuoka-jpn/offline-qr-transfer/blob/main/docs/chatgpt-development-environment.md)
- 取得時の文書blob SHA: 26c8f9c8bdaf2ec55ad27737b46cef54f1b5c307856c6841e85ea35596132f52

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
