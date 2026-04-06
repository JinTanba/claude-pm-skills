# gh CLI - GitHub Projects & Issues コマンドリファレンス

## 前提

```bash
# owner取得
gh api graphql -f query='{ viewer { login } }' -q '.data.viewer.login'

# リポジトリ取得
gh repo view --json owner,name -q '.owner.login + "/" + .name'
```

## プロジェクト

```bash
# 一覧
gh project list --owner {owner}

# 詳細
gh project view {number} --owner {owner} --format json

# アイテム一覧
gh project item-list {number} --owner {owner} --format json

# フィールド一覧
gh project field-list {number} --owner {owner} --format json

# アイテム追加
gh project item-add {number} --owner {owner} --url {issue_url}
```

## マイルストーン

```bash
# 一覧
gh api repos/{owner}/{repo}/milestones

# 作成
gh api repos/{owner}/{repo}/milestones \
  -f title="2026年4月" \
  -f description="説明" \
  -f due_on="2026-04-30T23:59:59Z"

# 削除
gh api repos/{owner}/{repo}/milestones/{number} -X DELETE
```

## Issue

```bash
# 作成（マイルストーン付き）
gh issue create --repo {owner}/{repo} \
  --title "タイトル" \
  --body "本文" \
  --milestone "マイルストーン名"

# 一覧
gh issue list --repo {owner}/{repo} --milestone "マイルストーン名"

# Assigneeでフィルタ
gh issue list --repo {owner}/{repo} --assignee {user}
```

## Sub-issue（GraphQL API）

```bash
# Issue の node ID を取得
gh api graphql -f query='
  query {
    repository(owner:"{owner}", name:"{repo}") {
      issue(number:{num}) { id }
    }
  }' -q '.data.repository.issue.id'

# Sub-issue を紐付け
gh api graphql -f query='
  mutation {
    addSubIssue(input: {
      issueId: "{parent_node_id}",
      subIssueId: "{child_node_id}"
    }) {
      issue { id }
    }
  }'
```

## 開発者の活動状況

```bash
# オープンPR（特定ユーザー）
gh pr list --repo {owner}/{repo} --author {user}

# マージ済みPR（特定ユーザー）
gh pr list --repo {owner}/{repo} --author {user} --state merged

# 直近のコミット（特定ユーザー）
git log --author="{user}" --since="1 week ago" --oneline

# Assigneeで絞ったIssue一覧
gh issue list --repo {owner}/{repo} --assignee {user} --state open
```

## 注意事項

- 非インタラクティブ環境では `--owner`, `--repo`, `-h github.com` などのフラグが必須
- `--add-sub-issue` は gh CLI に存在しない。GraphQL API の `addSubIssue` mutation を使う
- マイルストーンは期間単位で1つ（月単位など）。テーマ単位で分けない
