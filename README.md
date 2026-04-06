# claude-pm-skills

GitHub Projects をベースにしたプロジェクト管理スキル for Claude Code。

## インストール

```bash
npx skills add https://github.com/JinTanba/claude-pm-skills
```

## スキル一覧

### project-management

GitHub Projects + Issues + Milestones による階層的なタスク管理。

**できること:**
- マイルストーンの作成（期間単位で1つ）
- コードベース分析に基づく親Issueの分割
- Sub-issueへの分解（階層の深さは自由）
- 開発者ごとの活動状況レポート
- GitHub Projectのステータス管理

**管理構造:**

```
Milestone（例: 2026年4月）
  ├── Issue: 機能A
  │     ├── Sub-issue: タスク1
  │     │     └── Sub-issue: サブタスク1-1
  │     └── Sub-issue: タスク2
  └── Issue: 機能B
        └── Sub-issue: タスク3
```

**使い方の例:**

```
> 今月のマイルストーンを作って

> Podcast品質向上のIssueを分割して

> @memberA は今何をしている？
```

AIは必ず**提案→承認→実行**の順で進めます。勝手にIssueを作ることはありません。

---

### dev-daily

開発者の日常ワークフロー支援。タスク確認と日報生成。

**できること:**
- 自分にアサインされたタスクをStatus別に表示
- 今日の活動（commit, PR, Issue）から日報を自動生成
- Slackにそのまま貼れるフォーマットで出力

**日報の例:**

```
【日報】2026/04/06

■ やったこと
- #15 スケジューラー基盤の実装: BullMQのrepeatable jobs設定を実装
  PR: https://github.com/owner/repo/pull/20
- リファクタリング: https://github.com/owner/repo/commit/abc1234

■ 困っていること / 相談
- Redis接続のタイムアウト設定について相談したい

■ 明日やること
- #16 バッチ生成ロジックに着手
```

**使い方の例:**

```
> 自分のタスクを確認したい

> 日報を作って
```

コミットやPRがない日でも、git diff や直近の活動履歴から推定して日報を生成します。

## チーム情報の設定

メンバーのスキルセットや担当領域を登録すると、Issueのアサイン提案に活用されます。

Claude Code のメモリに保存してください:

```
~/.claude/projects/{project}/memory/team.md
```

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

MEMORY.md にインデックスを追加:

```markdown
- [Team](team.md) — メンバーのスキルセットと担当領域
```

## 前提条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) がインストール済み
- `gh` CLI がインストール済みで認証済み
- GitHub Projects の権限: `gh auth refresh -h github.com -s project`

## ライセンス

MIT
