# Kanbanタスク期日順ソート

KanbanボードのDailyLog、WeeklyLog、MonthlyLogセクションのタスクを期日順に並べ替えます。

## 使用方法

```bash
/kanban-sort           # 全セクション（Daily/Weekly/Monthly）をソート
/kanban-sort daily     # DailyLogのみソート
/kanban-sort weekly    # WeeklyLogのみソート
/kanban-sort monthly   # MonthlyLogのみソート
```

## 処理内容

### Step 1: Kanbanファイル読み込み

**対象ファイル**: `Inbox/Kanban.md`

### Step 2: タスク抽出と解析

各セクションから以下の形式のタスクを抽出：
- `- [ ] #タグ タスク内容 📅 YYYY-MM-DD`
- `- [ ] タスク内容 YYYY-MM-DD`
- 期日なしのタスクは最後に配置

### Step 3: 期日によるソート

1. **期日ありタスク**
   - 古い日付（期限切れ）→ 新しい日付の順
   - 本日のタスクを識別

2. **期日なしタスク**
   - 元の順序を維持
   - セクション末尾に配置

### Step 4: ファイル更新

- ソート済みタスクでセクション更新

---

## ソート対象セクション

| セクション | 対象 |
|-----------|------|
| DailyLog | ✅ |
| WeeklyLog | ✅ |
| MonthlyLog | ✅ |
| DailyDone | ❌ |
| Done | ❌ |
| WIP | ❌ |
| backlogs | ❌ |

---

## 期日形式

以下の形式を自動認識：
- `📅 2025-09-04`（推奨）
- `2025-09-04`

---

## 推奨タイミング

- **毎朝**: 日次計画前に実行
- **月曜朝**: 週次計画時に実行
- **月初**: 月次計画時に実行

