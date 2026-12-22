# ドキュメント一覧

本ディレクトリでは、WebSocketチャットサービスの要件、設計、実装、運用に関するドキュメントを管理する。

## ドキュメント構成

| ファイル | 内容 | 作成状況 |
|---|---|---|
| [requirements.md](./requirements.md) | 機能要件・非機能要件・開発範囲 | 作成 |
| [architecture.md](./architecture.md) | システムアーキテクチャ・コンポーネント構成 | 未作成 |
| [protocol.md](./protocol.md) | WebSocket通信プロトコル | 未作成 |
| [decisions.md](./decisions.md) | 技術選定・設計判断とその理由 | 未作成 |
| [development-workflow.md](./development-workflow.md) | 開発フロー・Git運用規則・AIとの協働方法 | 作成 |
| [implementation.md](./implementation.md) | 実装状況・進捗・既知の課題 | 未作成 |
| [operations.md](./operations.md) | 環境構築・起動・停止・運用手順 | 未作成 |
| [verification.md](./verification.md) | テスト計画・検証手順・検証結果 | 未作成 |

## 文書管理方針

- ドキュメントは原則として日本語で記述する。
- ファイル名は英語の小文字とハイフンを使用する。
- 要件や設計に変更があった場合は、関連するドキュメントも更新する。
- 決定事項、暫定事項、未決定事項を区別する。
- 実装状況と検証状況を区別し、未実施の作業を完了済みとして記載しない。
- 設計判断を変更した場合は、その理由を `decisions.md` に記録する。

## 更新履歴

| 日付 | 変更内容 |
|---|---|
| 2026-12-19 | ドキュメント構成の初版を作成。 |