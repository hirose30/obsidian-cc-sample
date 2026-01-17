# obsidian-cc-sample

Claude Code を活用した Obsidian ジャーナリングシステムのサンプル Vault です。

## 概要

月次→週次→日次の計画サイクルと Kanban タスク管理を組み合わせた、Claude Code による自動化ジャーナリングワークフローを提供します。

## 特徴

- **計画と振り返りの一貫したサイクル**: 月次→週次→日次で計画し、逆順で振り返り
- **Kanban タスク管理**: 時間軸に沿ったタスクの流れを可視化
- **Claude Code コマンド**: 面倒な転記・集約作業を自動化

## クイックスタート

### 1. Vault のセットアップ

```bash
git clone https://github.com/yourname/obsidian-cc-sample.git
```

Obsidian で上記フォルダを Vault として開きます。

### 2. 必要なプラグインのインストール

Community Plugins から以下をインストール:
- **Kanban** - タスク管理ボード
- **Periodic Notes** - 定期ノート機能
- **Calendar** - カレンダーUI（任意）

### 3. Claude Code のセットアップ

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) をインストールし、Vault ディレクトリで実行します。

```bash
cd /path/to/obsidian-cc-sample
claude
```

## フォルダ構造

```
.
├── .claude/commands/    # Claude Code カスタムコマンド
├── .obsidian/           # Obsidian 設定
├── docs/                # ドキュメント
├── Inbox/
│   └── Kanban.md        # タスク管理ボード
├── Journal/
│   ├── Daily/           # 日次ジャーナル
│   ├── Weekly/          # 週次ジャーナル
│   └── Monthly/         # 月次ジャーナル
├── templates/           # テンプレート
├── Attachments/         # 添付ファイル
├── CLAUDE.md            # Claude Code 設定
└── README.md
```

## コマンド一覧

| コマンド | 説明 | タイミング |
|---------|------|-----------|
| `/daily` | 日次の振り返りと翌日計画 | 毎日夕方 |
| `/weekly-planning` | 週次計画の作成 | 月曜朝 |
| `/weekly-review` | 週次振り返り | 土曜朝 |
| `/monthly-planning` | 月次計画の作成 | 月初 |
| `/monthly-review` | 月次振り返り | 月末 |
| `/kanban-sort` | タスクを期日順ソート | 毎朝 |
| `/kanban-archive` | 完了タスクを削除 | 週次振り返り後 |

## ジャーナリングサイクル

```
月次計画 → 週次計画 → 日次実行 → 日次振り返り → 週次振り返り → 月次振り返り
    ↑                                                              │
    └──────────────────────────────────────────────────────────────┘
```

詳細は [docs/journaling.md](docs/journaling.md) を参照してください。

## Kanban の構造

タスクは時間軸に沿って流れます:

```
backlogs → MonthlyLog → WeeklyLog → DailyLog → WIP → DailyDone → Done
```

## カスタマイズ

コマンドやテンプレートのカスタマイズ方法は [docs/customization.md](docs/customization.md) を参照してください。

## ドキュメント

- [ジャーナリング運用ガイド](docs/journaling.md)
- [カスタマイズガイド](docs/customization.md)

## ライセンス

MIT License
