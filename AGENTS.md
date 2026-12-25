# AGENTS.md

## lint

workflow を変えたら、CI と同じ 3 つのツールをローカルで実行する。
CI は設定ファイルを `.github/workflows/gh_action_lint.yml` の「Generate ... config」step で作っている。同じ内容を一時ファイルに書いて渡す。
arbitre のバージョンは同じファイルの「Install arbitre」step の `TAG` に合わせる。

```sh
GITHUB_TOKEN=$(gh auth token) mise exec github:jdx/arbitre@<TAG> -- arbitre --online --config-file <arbitre.yml>
GHALINT_CONFIG=<ghalint.yml> ghalint run
GHALINT_CONFIG=<ghalint.yml> ghalint run-action
zizmor --config <zizmor.yml> .
```
