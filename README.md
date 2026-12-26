# test

<!-- github-actions-workflows -->
## GitHub Actions Workflows

本仓库 `.github/workflows/` 下共有 **1** 个 workflow：

| Workflow | 名称 | 触发 | Runner | 主要步骤 | 用到的 secrets / vars |
|---|---|---|---|---|---|
| `blank.yml` | CI | push(branches=main; paths=version); workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → Run a one-line script → Run a multi-line script → Don't kill instace | — |
