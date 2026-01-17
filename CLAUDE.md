# CLAUDE.md

このファイルはClaude Codeがこのリポジトリを理解するための指示書です。

## プロジェクト概要

Obsidian Vaultのジャーナリングシステム。月次→週次→日次の計画サイクルと、Kanbanによるタスク管理を組み合わせて運用する。

## フォルダ構造

```
Journal/
  Daily/    - 日次ジャーナル（YYYY-MM-DD.md）
  Weekly/   - 週次ジャーナル（YYYY-Www.md）
  Monthly/  - 月次ジャーナル（YYYY-MM.md）
Inbox/
  Kanban.md - タスク管理ボード
templates/  - テンプレートファイル
```

## Kanbanボードの構造

`Inbox/Kanban.md` のレーン構成:
- **MonthlyLog**: 月単位で取り組むタスク
- **WeeklyLog**: 週単位で取り組むタスク
- **DailyLog**: 今日取り組むタスク
- **WIP**: 作業中
- **DailyDone**: 今日完了したタスク
- **Done**: 完了済み（週次でアーカイブ）
- **backlogs**: いつかやるタスク

## 日付形式

- 日次ファイル: `YYYY-MM-DD.md`（例: 2025-01-06.md）
- 週次ファイル: `YYYY-Www.md`（例: 2025-W02.md）
- 月次ファイル: `YYYY-MM.md`（例: 2025-01.md）
- タスクの期日: `📅 YYYY-MM-DD`

## コマンド一覧

| コマンド | 用途 | 推奨タイミング |
|---------|------|---------------|
| `/daily` | 日次の振り返りと翌日計画 | 毎日夕方 |
| `/weekly-planning` | 週次計画の作成 | 月曜朝 |
| `/weekly-review` | 週次振り返り | 土曜朝 |
| `/monthly-planning` | 月次計画の作成 | 月初 |
| `/monthly-review` | 月次振り返り | 月末 |
| `/kanban-sort` | タスクを期日順にソート | 毎朝 |
| `/kanban-archive` | 完了タスクを削除 | 週次振り返り後 |

## 作業時の注意事項

- ジャーナルファイルを編集する際は、既存の内容を尊重する
- Kanbanのタスク移動は、ファイル内のセクション間でテキストを移動する
- 日付の計算は正確に行う（ISO週番号を使用）
