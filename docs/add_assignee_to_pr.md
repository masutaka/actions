# add_assignee_to_pr

`add_assignee_to_pr` reusable workflow [`.github/workflows/add_assignee_to_pr.yml`](../.github/workflows/add_assignee_to_pr.yml) は、PR 作成時に assignee を PR 作成者に設定する。

以下のケースでは assignee を設定しない：
- PR 作成者のユーザータイプが Bot である
- すでに PR 作成時に assignee が設定されている
- fork からの PR である（`GITHUB_TOKEN` が read-only になるため）

## Inputs

なし

## 使用例

```yml
name: Add assignee to PR

on:
  pull_request:
    types: [opened]

jobs:
  add-assignee-to-pr:
    uses: masutaka/actions/.github/workflows/add_assignee_to_pr.yml@main
    permissions:
      pull-requests: write
```

## 関連

- https://cli.github.com/manual/gh_pr_edit
