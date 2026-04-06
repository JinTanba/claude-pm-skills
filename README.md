# claude-pm-skills

AIと人間が協働するプロジェクト管理手法のためのClaude Codeスキルセット。

## 思想

ソフトウェア開発のプロジェクト管理には、2つの難しさがある。

1. **計画の粒度** — 大きな目標を、実際に手を動かせるサイズのタスクに分解すること
2. **状況の把握** — 誰が何をしていて、全体がどこまで進んでいるかを常に見えるようにすること

このスキルセットは、AIがコードベースを理解した上でタスク分解を提案し、GitHubの既存データから進捗を自動集約することで、この2つを解決する。

## 手法: Milestone → Issue → Sub-issue の階層管理

GitHub Projects、Issues、Milestonesの3つの機能を組み合わせて、以下の階層でプロジェクトを管理する。

```
Milestone（期間単位: 月など）
  ├── Issue（テーマ・機能単位）
  │     ├── Sub-issue（実装タスク）
  │     │     └── Sub-issue（さらに細分化可能）
  │     └── Sub-issue
  └── Issue
        └── Sub-issue
```

### Milestone = 「いつまでに」

マイルストーンは**期間**を表す。「4月」「Q2」など。テーマや機能ごとに分けない。1つの期間に1つのマイルストーン。進捗率は、紐づくIssue/Sub-issueの完了割合で自動算出される。

### Issue = 「何を達成するか」

Issueは**テーマや機能の単位**。「課金機能の実装」「Podcast品質向上」など。ユーザーの目標をヒアリングし、AIがコードベースを分析した上で、適切な粒度で提案する。

### Sub-issue = 「具体的に何をするか」

Sub-issueは**実際に手を動かすタスク**。親Issueに対してAIがアーキテクチャを把握し、実装に必要なタスクを分解して提案する。階層の深さは固定しない。複雑なタスクはSub-issueをさらにSub-issueに分割できる。

## 原則

### AIは提案し、人間が決める

AIはコードベースの分析やGitHubデータの集約を自動で行うが、**Milestone・Issue・Sub-issueの作成や変更は必ず人間の承認を経てから実行する**。AIが勝手にIssueを作ることはない。

```
AIが調査・分析 → 提案を提示 → 人間が承認・修正 → AIが実行
```

### コードベースに基づくタスク分解

Issueの分割やSub-issueの作成は、AIが実際にコードを読み、アーキテクチャを理解した上で行う。「何となく分ける」のではなく、既存のモジュール構成・依存関係・技術スタックを踏まえた分解になる。

### 進捗はGitHubのデータそのもの

特別なツールやダッシュボードは使わない。GitHub Projects のステータス（Backlog → Ready → In progress → In review → Done）とMilestoneの完了率が進捗のすべて。追加の管理コストはゼロ。

## 2つのスキル

### project-management — マネージャー向け

プロジェクト全体の計画と進捗管理を行う。

- マイルストーンの作成
- コードベース分析に基づくIssue/Sub-issueの分割提案
- 開発者ごとの活動状況レポート

### dev-daily — 開発者向け

個人の日常ワークフローを支援する。

- 自分にアサインされたタスクの確認
- 今日の活動（commit, PR, Issue変更）から日報を自動生成
- Slackにそのまま貼れるフォーマットで出力

## セットアップ

### 1. インストール

```bash
npx skills add https://github.com/JinTanba/claude-pm-skills
```

### 2. GitHub Projects の権限を追加

```bash
gh auth refresh -h github.com -s project
```

### 3. チーム情報の登録（任意）

メンバーのスキルセットを登録すると、アサイン提案に活用される。Claude Codeのメモリに保存する:

**ファイル:** `~/.claude/projects/{project}/memory/team.md`

```markdown
---
name: team
description: チームメンバーのスキルセットと担当領域
type: project
---

## @JinTanba
- Role: Lead / Full-stack
- Skills: TypeScript, React, Hono, BullMQ, AI/LLM
- Areas: pipeline, API, infrastructure

## @member2
- Role: Frontend
- Skills: React, Tailwind, animation
- Areas: frontend/
```

**ファイル:** `~/.claude/projects/{project}/memory/MEMORY.md` に追記:

```markdown
- [Team](team.md) — メンバーのスキルセットと担当領域
```

## 前提条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [GitHub CLI](https://cli.github.com/) (`gh`)

## ライセンス

MIT
