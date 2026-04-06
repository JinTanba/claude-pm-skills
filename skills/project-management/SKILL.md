---
name: project-management
description: >
  GitHub Projectsを使ったプロジェクト進捗管理。Milestone→Issue→Sub-issueの階層構造でタスクを整理する。
  階層の深さは固定せず、タスクの複雑さに応じてSub-issueをさらにSub-issueに分割できる。
  開発者ごとの活動状況の把握も行う。
  使用タイミング: (1) マイルストーンの作成・管理 (2) 親Issueの作成（コードベース分析に基づく分割）
  (3) Sub-issueの作成（具体的な開発タスクへの分解） (4) プロジェクトの進捗確認・ステータス更新
  (5) 開発者の活動状況確認（「○○は何をしている？」「誰が何をやっている？」）
  (6) 「Issue切って」「タスク分割して」「進捗管理」「マイルストーン」などのキーワード
---

# Project Management Skill

GitHub Projects + Issues + Milestones で **Milestone → Issue → Sub-issue** の階層管理を行う。

## プロジェクトの発見

1. `gh repo view` で owner/repo を取得する
2. `gh project list --owner {owner}` でプロジェクト一覧を取得する
3. 対象プロジェクトが不明な場合はユーザーに確認する

## 管理構造

```
Milestone（期間単位: 月など）
  ├── Issue（テーマ・機能単位）
  │     ├── Sub-issue
  │     │     ├── Sub-issue（さらに分割可）
  │     │     └── Sub-issue
  │     └── Sub-issue
  └── Issue
        └── Sub-issue
```

階層の深さは固定しない。タスクの複雑さに応じて適切な深さまで分割する。

## 最重要ルール: 提案→承認→実行

**Milestone、Issue、Sub-issueの作成・変更は、必ずユーザーに提案して承認を得てから実行する。**
勝手に作成してはいけない。調査・分析は自由に行ってよいが、GitHubへの書き込みは承認後のみ。

手順:
1. 調査・分析する（コードベース探索、既存Issue確認など）
2. 提案をテーブルや箇条書きでユーザーに提示する
3. ユーザーの承認・修正指示を待つ
4. 承認を得てから実行する

## ワークフロー

### 1. マイルストーン作成

- 期間単位で**1つ**作成する（例: 「2026年4月」）
- テーマごとに分けない。テーマはIssueで表現する
- `due_on` に期間の終了日を設定する
- **作成前にユーザーに名前・期間を提案して承認を得る**

### 2. 親Issue作成

- ユーザーが達成したい目標をヒアリングする
- **コードベースを分析してから提案する**: 粒度や内容は、現在のアーキテクチャ・既存コードを踏まえて決める
- 提案内容（タイトル・概要の一覧）をユーザーに提示する
- **承認を得てから**Issueを作成し、マイルストーンに紐付け、Projectに追加する

### 3. Sub-issue作成

- コードベースを探索して具体的な実装タスクに分解する
- Explore agentを使ってアーキテクチャを把握し、適切な粒度で分割する
- 提案内容（タイトル・概要の一覧）をユーザーに提示する
- **承認を得てから**Sub-issueを作成する
- 必要に応じてSub-issueをさらにSub-issueに分割する
- 各Sub-issueにはマイルストーンを紐付ける
- GraphQL APIの `addSubIssue` mutationで親子関係を設定する
- GitHub Projectに追加する

### 4. 運用ルール

- マイルストーン進捗 = `closed / (open + closed)` で自動計算される
- Sub-issueをクローズすると進捗に反映される
- 親Issueは全Sub-issue完了後にクローズする

## 開発者の活動状況確認

特定の開発者や、チーム全体の状況を把握するためのワークフロー。

### 確認手順

1. **予定（何をすることになっているか）**
   - Project itemsをAssigneeでフィルタし、Status別に集計する
   - `gh project item-list` → assigneesとstatusで分類

2. **進行中（今何をしているか）**
   - StatusがIn progressのIssueを確認
   - `gh pr list --author {user}` でオープンPRを確認
   - `git log --author={user} --since="1 week ago" --oneline` で直近のcommitを確認

3. **完了（何を終わらせたか）**
   - StatusがDoneのIssueを確認
   - `gh pr list --author {user} --state merged` でマージ済みPRを確認

### レポート形式

```
## {ユーザー名} の状況

### In Progress
- #XX Issue名（PR: #YY）

### Ready / Backlog
- #XX Issue名

### 直近の活動
- マージ済みPR: #YY, #ZZ
- 直近コミット: N件（過去1週間）

### Done（今期）
- #XX Issue名
```

## gh CLIコマンド詳細

コマンドの具体的な構文は [references/gh-commands.md](references/gh-commands.md) を参照。

## 重要な注意点

- 非インタラクティブ環境では `--owner`, `--repo` フラグが必須
- Sub-issueの紐付けは `gh issue edit --add-sub-issue` ではなく **GraphQL API** を使う
- マイルストーンは期間単位で1つ。複数作らない
- Issueの分割はコードベースの理解に基づいて行う（闇雲に分けない）
