# AGENTS.md

## lint

workflow を変えたら、CI と同じ 3 つのツールをローカルで実行する。
CI は設定ファイルを `.github/workflows/gh_action_lint.yml` の「Generate ... config」step で作っている。同じ内容を一時ファイルに書いて渡す。

```sh
GHALINT_CONFIG=<ghalint.yml> ghalint run
GHALINT_CONFIG=<ghalint.yml> ghalint run-action
GITHUB_TOKEN=$(gh auth token) jactionlint --online --config-file <jactionlint.yml>
zizmor --config <zizmor.yml> .
```
