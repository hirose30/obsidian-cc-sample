# 日次ワークフロー

前日の振り返り（Review）と当日の計画（Planning）を一度に実行します。

## 使用方法

```bash
/daily             # 基本: 前日review + 今日planning
/daily YYYY-MM-DD  # 日付指定: 指定日review + 翌日planning
```

## 処理フロー

### Phase 1: 日付の決定と準備

```
引数なし → REVIEW_DATE=昨日、PLANNING_DATE=今日
引数あり → REVIEW_DATE=指定日、PLANNING_DATE=指定日+1日
```

1. REVIEW_DATEとPLANNING_DATEを確定
2. 日次ファイルパスを確認（なければテンプレートから作成）
3. 週次ファイルのパスを確認

---

### Phase 2: Review（前日の振り返り）

**対象ファイル**: `Journal/Daily/[REVIEW_DATE].md`

#### 2.1 会議記録の確認と補完
- 「会議メモ」セクションの未記入をチェック
- 内容が空の会議があればサマリーを追記
- Action Itemsを確認・追記

#### 2.2 GitHub活動の記録
```bash
# REVIEW_DATEのGitHub活動を取得
gh api '/users/YOUR_GITHUB_USERNAME/events?per_page=100' \
  --jq '.[] | select(.created_at | startswith("REVIEW_DATE"))'
```

活動内容を記載：
- コミット数、リポジトリ、メッセージ
- Issue/PR作成・コメント

#### 2.3 Claude Code利用状況記録
```bash
npx -y ccusage@latest daily -s [YYYYMMDD] -u [YYYYMMDD] -j
```
- トークン数、コスト、主要モデル情報を記載

#### 2.4 タスク実績の整理
- 完了タスク（`- [x]`）の確認
- 未完了タスク（`- [ ]`）→ PLANNING_DATEへ引き継ぎ

#### 2.5 振り返り記入（W/T形式）
- Well: 良かったこと（1-2個）
- Try: 次に試すこと（1-2個）

#### 2.6 日報作成
日次ファイルの日報セクションを埋める：
- **やる**: 前日の「やる」をコピー
- **やった**: 完了タスク・会議成果を要約
- **ひとこと**: 気づき・感謝・共有事項

---

### Phase 3: Kanbanボード整理

**対象ファイル**: `Inbox/Kanban.md`

#### 3.1 タスク移動
- DailyDone → Done（完了タスクをアーカイブ）
- MonthlyLog → WeeklyLog（7日以内の期限）
- WeeklyLog → DailyLog（当日以前の期限）

#### 3.2 期限更新
- DailyLogの期限切れタスク → PLANNING_DATEに更新

#### 3.3 ソート
- WeeklyLog/MonthlyLogを期日順に並べ替え

---

### Phase 4: Planning（当日の計画）

**対象ファイル**: `Journal/Daily/[PLANNING_DATE].md`

#### 4.1 カレンダー確認
```python
# Google Calendar MCPを使用（要設定）
mcp__google-workspace__get_events(
    user_google_email="your-email@example.com",
    time_min="PLANNING_DATE",
    time_max="PLANNING_DATE + 1日"
)
```

- 会議一覧を「会議メモ」セクションに記入
- 会議時間を合計 → 「今日の概要」に記載
- 作業可能時間を計算

#### 4.2 タスクの集約
1. **前日からの引き継ぎ**: Phase 2.4で抽出した未完了タスク
2. **週次目標から導出**: 週次ファイルの目標から当日分を特定
3. **Kanbanから抽出**: DailyLogのPLANNING_DATE期限タスク

#### 4.3 「今日のタスク」セクション作成
```markdown
## ✅ 今日のタスク

### 週次目標から
- [ ] 目標1関連: 具体的なタスク
- [ ] 目標2関連: 具体的なタスク

### 前日からの引き継ぎ
- [ ] タスク名

### Kanban期限
- [ ] タスク名
```

---

### Phase 5: 週次ファイルとの連携

#### 5.1 REVIEW_DATEの活動を週次に記録
- 該当曜日セクションに簡潔な活動記録（1-3行）
- 事実のみ記載（評価は週次振り返りで）

#### 5.2 週次目標との紐付け
- PLANNING_DATEの週次ファイルから目標を確認
- 当日のタスクに反映

---

## チェックリスト

### Review完了
- [ ] 会議記録の確認・補完
- [ ] GitHub活動の記録
- [ ] Claude Code利用状況記録
- [ ] 振り返り（W/T）記入
- [ ] 日報作成

### Kanban整理完了
- [ ] タスク移動
- [ ] 期限更新
- [ ] ソート

### Planning完了
- [ ] 日次ファイル作成/更新
- [ ] カレンダー予定の反映
- [ ] タスクの集約
- [ ] 週次ファイルとの連携

