<!-- ELANTIO:BOOTSTRAP:BEGIN -->
Elantio commit: 750d46fe6cf2a41de55ebc6b025b1d4386e05540
PowerShell: $r = Get-Content -Raw -Encoding UTF8 .elantio/local/install.json | ConvertFrom-Json; $exe, $rest = $r.cli_invocation; & $exe @rest install --check
Linux/WSL (Bash): mapfile -t vl_argv < <(jq -r '.cli_invocation[]' .elantio/local/install.json); "${vl_argv[@]}" install --check
核对固定提交与 Skills 来源，再读取 skills/elantio/SKILL.md。
没有 elantio_cli_executable 时使用记录的 Python 模块入口。
按任务读取领域 Skill: skills/elantio-engineering/SKILL.md, skills/elantio-software/SKILL.md。
沿用同一 cli_invocation 运行 status。执行和交付遵循仓库策略及会话授权。
<!-- ELANTIO:BOOTSTRAP:END -->
