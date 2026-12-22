# システムアーキテクチャ

## 1. 概要

本ドキュメントでは、WebSocket Chatのシステム構成、各コンポーネントの責務、およびコンポーネント間の連携を定義する。

本システムは、ブラウザ上で動作するクライアントと、Node.jsで動作するサーバーで構成される。

サーバーはWebSocket接続を管理し、クライアントから受信したメッセージを接続中の全クライアントに配信する。

## 2. アーキテクチャ方針

### 2.1 基本方針

- クライアントとサーバーの責務を分離する。
- サーバー側で参加者情報と接続状態を管理する。
- メッセージの送信者情報はサーバー側で確定する。
- 初期版では単一プロセス・単一チャットルームとする。
- データベースを使用せず、メッセージと参加者情報はメモリ上で管理する。
- アプリケーションの基本機能を実装した後、コンテナ化と監視基盤を追加する。

### 2.2 構成要素

| コンポーネント | 技術 | 主な責務 |
|---|---|---|
| Webブラウザ | HTML / CSS / TypeScript | 画面表示、入力受付、WebSocket通信 |
| フロントエンド開発環境 | Vite | 開発用サーバー、クライアントのビルド |
| Webサーバー | Node.js / Fastify | HTTPリクエスト処理、アプリケーションの起動 |
| WebSocket処理 | @fastify/websocket | WebSocket接続の確立とイベント処理 |
| 接続管理 | TypeScriptで実装 | 接続中の参加者とWebSocketの管理 |
| メッセージ処理 | TypeScriptで実装 | 入力検証、メッセージ生成、配信 |
| コンテナ実行環境 | Podman | アプリケーションのコンテナ実行 |
| サービス管理 | Quadlet / systemd | コンテナの起動・停止・自動起動管理 |
| メトリクス収集 | Prometheus | メトリクスの定期収集 |
| メトリクス可視化 | Grafana | メトリクスの表示・分析 |
| ホスト監視 | Node Exporter | Linux環境のシステムメトリクス公開 |

## 3. 論理構成

### 3.1 アプリケーション構成

```mermaid
flowchart TB
    Browser[Web Browser]
    Vite[Vite Development Server]
    Fastify[Fastify HTTP Server]
    WS[WebSocket Handler]
    Manager[Connection Manager]
    Validator[Input Validator]
    Chat[Chat Message Handler]

    Browser -->|HTTP / WebSocket| Vite
    Browser -->|HTTP / WebSocket| Fastify
    Fastify --> WS
    WS --> Validator
    WS --> Manager
    Validator --> Chat
    Chat --> Manager
    Manager -->|Broadcast| WS
```

開発時はViteの開発サーバーを利用し、クライアントの開発とサーバーの実行を分離する。

WebSocket接続はFastify側で受け付ける。

本番相当のローカル実行環境では、Viteで生成した静的ファイルをFastifyから配信する構成を想定する。静的ファイルの配信方法と必要なプラグインは実装時に確定する。

### 3.2 コンポーネントの責務

#### Webブラウザ

- 表示名の入力。
- チャット画面の表示。
- メッセージの入力・送信。
- WebSocket接続の確立・切断。
- サーバーから受信したメッセージの表示。
- 接続状態の表示。
- サーバーから通知されたエラーの表示。

クライアントは送信者の参加者IDやメッセージの送信時刻を決定しない。

#### Fastify HTTP Server

- HTTPリクエストの受付。
- WebSocket用エンドポイントの登録。
- 必要に応じた静的ファイルの配信。
- アプリケーションの起動・終了管理。

#### WebSocket Handler

- WebSocket接続の受付。
- 接続時・受信時・切断時のイベント処理。
- 受信データの形式確認。
- 接続管理機能とメッセージ処理機能への処理委譲。

#### Connection Manager

- 接続中のWebSocketを管理する。
- 接続ごとに発行された参加者IDと表示名を保持する。
- 接続・切断に応じて管理情報を更新する。
- 接続中のクライアントへのブロードキャストを行う。

参加者IDはサーバー側でUUIDを生成する。接続単位で管理し、切断時に管理対象から除外する。

#### Input Validator

- JSONメッセージの構造を検証する。
- メッセージ種別ごとの必須フィールドを確認する。
- 表示名とメッセージ本文の文字数を検証する。
- 不正な入力をメッセージ処理に渡さない。

#### Chat Message Handler

- チャットメッセージを処理する。
- 送信者情報を接続管理情報から取得する。
- メッセージIDと送信時刻を生成する。
- Connection Managerを通じて接続中の全クライアントに配信する。

## 4. 通信構成

### 4.1 通信方式

クライアントとサーバー間のリアルタイム通信にはWebSocketを使用する。

- HTTPを使用して初期アクセスを行う。
- WebSocketのハンドシェイクによって双方向通信を確立する。
- WebSocket接続確立後は、同一接続を利用してメッセージを送受信する。

WebSocketエンドポイントは以下を想定する。

```text
/ws
```

### 4.2 通信フロー

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Fastify Server
    participant M as Connection Manager
    participant H as Message Handler

    C->>S: WebSocket Handshake
    S-->>C: Connection Established
    C->>S: join
    S->>M: Register Participant
    M-->>S: Participant ID
    S-->>C: joined

    C->>S: message
    S->>H: Validate and Process
    H->>M: Broadcast Message
    M-->>C: message
    M-->>S: Other Connected Clients
    S-->>C: message
```

上図は概念的な処理フローを示す。実際の送受信形式は `protocol.md` で定義する。

## 5. データ管理

### 5.1 管理対象

初期版ではデータベースを使用しない。

以下の情報をサーバーのメモリ上で管理する。

| データ | 管理内容 | 保存期間 |
|---|---|---|
| 参加者ID | サーバーが発行したUUID | WebSocket接続中 |
| 表示名 | 参加時に指定された表示名 | WebSocket接続中 |
| WebSocket接続 | クライアントとの接続情報 | 接続中 |
| メッセージ | 配信処理に使用するメッセージ情報 | 配信処理中 |

切断された参加者の情報は管理対象から除外する。

メッセージ履歴の保存・復元は行わない。

### 5.2 複数接続時の制約

初期版は単一のNode.jsプロセスで動作することを前提とする。

そのため、接続情報はプロセス内のメモリで管理する。

複数プロセスや複数サーバーへの水平スケーリングは初期版の対象外とする。

## 6. インフラ構成

### 6.1 開発段階

開発初期は、Node.jsサーバーとVite開発サーバーをローカル環境で直接起動する。

これにより、アプリケーションの動作確認とデバッグを容易にする。

### 6.2 コンテナ化後

アプリケーションと監視基盤をPodmanコンテナとして実行する構成を想定する。

```mermaid
flowchart TB
    Browser[Web Browser]

    subgraph Host[Linux Host / WSL2]
        subgraph App[Application]
            Server[Node.js / Fastify]
        end

        subgraph Monitoring[Monitoring]
            Prometheus[Prometheus]
            Grafana[Grafana]
            NodeExporter[Node Exporter]
        end

        Systemd[systemd]
        Quadlet[Quadlet]
        Podman[Podman]
    end

    Browser -->|HTTP / WebSocket| Server
    Server -->|Application Metrics| Prometheus
    NodeExporter -->|Host Metrics| Prometheus
    Prometheus --> Grafana
    Systemd --> Quadlet
    Quadlet --> Podman
    Podman --> Server
    Podman --> Prometheus
    Podman --> Grafana
```

上図は構想段階の構成であり、コンテナ間ネットワーク、ポート公開、メトリクスの公開方法はインフラ設計時に確定する。

QuadletはsystemdからPodmanコンテナを管理するために使用する。

### 6.3 監視対象

以下のメトリクスを監視対象とする方針である。

| 対象 | 監視項目 |
|---|---|
| Linuxホスト | CPU使用率、メモリ使用量、ディスク使用量 |
| アプリケーション | WebSocket接続数 |
| アプリケーション | メッセージ送信数 |
| アプリケーション | 通信エラー数 |
| アプリケーション | 稼働状態 |

Node Exporterによるホスト監視と、アプリケーション自身が公開するメトリクスは区別する。

## 7. エラー処理とログ

### 7.1 エラー処理

- 不正なJSONや不正なメッセージ形式を検出する。
- 入力検証に失敗した場合はエラーを返す。
- 接続切断時は参加者情報を削除する。
- 予期しない例外によってサーバープロセス全体が停止しないようにする。

具体的なエラーコードと通信上の扱いは `protocol.md` で定義する。

### 7.2 ログ

以下のイベントを記録する。

- WebSocket接続・切断。
- 参加処理の成功・失敗。
- メッセージ処理時のエラー。
- サーバー内部の予期しないエラー。

ログに不要なメッセージ本文や機密情報を記録しない。

## 8. 設計上の制約

初期版では以下の制約を持つ。

- 単一チャットルーム。
- 単一Node.jsプロセス。
- インメモリでの接続管理。
- メッセージの永続化なし。
- 認証・ユーザー登録なし。
- 一般公開を前提としない。

## 9. 未決定事項

| ID | 項目 | 内容 |
|---|---|---|
| TBD-A01 | Node.jsバージョン | 採用するLTSバージョン |
| TBD-A02 | 静的ファイル配信 | Fastifyから配信する方法とプラグイン |
| TBD-A03 | メトリクス公開 | Prometheus向けエンドポイントと実装方法 |
| TBD-A04 | コンテナ構成 | アプリケーションと監視基盤の具体的な分割 |
| TBD-A05 | ヘルスチェック | HTTPヘルスチェックの仕様 |
| TBD-A06 | Heartbeat | WebSocketの異常切断検出方法 |

## 10. 変更履歴

| 日付 | 変更内容 |
|---|---|
| 2026-12-22 | システムアーキテクチャの初版を作成。 |