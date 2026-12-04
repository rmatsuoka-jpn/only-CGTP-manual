# ChatGPT主体のアプリ開発マニュアル

ChatGPTを主体にアプリを開発するための、環境調査手順・実践知・ひな型を集めた公開リファレンスです。ローカルIDEやCodex等を必須とせず、必要に応じてGitHubプラグイン（アプリ）やGitHub Actionsを活用します。外部サービスを一切使わないという意味ではありません。

**過去の環境を再現することより、今の環境で何ができるかを効率よく確認することを重視します。** 最新仕様の網羅・定期的な全件確認は目的としません。

## 使い方

新規開発または既存プロジェクトの環境見直し時に、対象リポジトリとともに次の指示をChatGPTに渡してください。

> 以下の共通開発環境マニュアルを参照してください。
> https://github.com/rmatsuoka-jpn/only-CGTP-manual
>
> 現在のChatGPTセッションと対象リポジトリで利用可能な開発環境を、開発に必要な範囲で調査してください。調査結果と推奨する開発方法を対象リポジトリの docs/chatgpt-development-environment.md にまとめ、AGENTS.md等の既存の作業指針から参照できるようにしてください。
> 開発開始時（既存案件への初回適用時を含む）に、予定する機能・構成・公開範囲・取り扱う情報から必要なセキュリティ対策と検証範囲を決め、個別リファレンスに簡潔に記録してください。詳細はセキュリティガイドを参照し、以後は新たなリスクが生じる場合のみ見直してください。
> 既存のリファレンスがあれば差分調査を優先し、実際の開発で確認できる項目は事前検証を省略してください。ChatGPTを主体とし、必要に応じてGitHub Actions等を使用し、実施できない部分だけ別環境へ切り分けてください。
> 書き込み・CI実行は許可された対象リポジトリでのみ実施し、共通マニュアルは参照専用としてください。過剰な調査・文書確認・テストは避けてください。

対象リポジトリが未指定なら利用者に確認してください。書き込み権限がなければMarkdown案を返し、保存できたとは報告しません。

## 資料

| 資料 | 用途 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | AI向け基本ルール |
| [環境調査](docs/environment-discovery.md) | 初期・差分調査の手順 |
| [開発ガイド](docs/development-guide.md) | GitHub操作、実装、安全管理、配布 |
| [セキュリティガイド](docs/security-guide.md) | 機能に応じた検証範囲、参照基準、検査手法 |
| [GitHub Actions](docs/github-actions.md) | CI、ブラウザ試験、効率・費用 |
| [トラブルシューティング](docs/troubleshooting.md) | 実測した制約と対処 |
| [個別リファレンスのひな型](templates/chatgpt-development-environment.md) | 対象リポジトリに保存する文書 |
| [検証サンプル案内](probes/README.md) | 必要時だけ利用 |
| [QR転送の実測記録](records/2026-12-04-offline-qr-transfer.md) / [組織遷移図の実測記録](records/2026-12-04-org-transition-maker.md) | 過去の実践事例 |

すべての資料を読む必要はありません。README・AGENTSと対象プロジェクトの既存リファレンスから始め、不明点がある場合だけ関連資料に進みます。

## 知見の提供と更新

利用者は自身の開発リポジトリに結果を残してください。知見の提供は任意です。共有したい発見がある場合は、[知見提供のひな型](templates/knowledge-feedback.md)を参考に、[GitHub Discussions](https://github.com/rmatsuoka-jpn/only-CGTP-manual/discussions) へ投稿できます。提供しなくてもマニュアルの利用や開発に支障はありません。共通マニュアルへのIssue・PR・更新は管理者が行います。詳細は[CONTRIBUTING](CONTRIBUTING.md)。

重要な更新は[CHANGELOG](CHANGELOG.md)、詳細は[Issues](https://github.com/rmatsuoka-jpn/only-CGTP-manual/issues)・[PR](https://github.com/rmatsuoka-jpn/only-CGTP-manual/pulls)・Git履歴で追跡できます。
