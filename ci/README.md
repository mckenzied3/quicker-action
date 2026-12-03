# CI 工作流（暂存在这里）

GitHub 只认 `.github/workflows/*.yml`，但**用带 `workflow` 作用域的凭据才能创建它**。
本仓库当前的推送凭据只有 `repo` 作用域，所以先把它放在 `ci/` 下，内容与正式工作流完全一致。

启用方式（二选一）：

1. 网页端：仓库 → Add file → Create new file → 文件名填 `.github/workflows/ci.yml`，
   把 `ci/github-ci.yml` 的内容粘进去 → Commit。
2. 命令行（需要 `workflow` 作用域的 token）：

   ```bash
   mkdir -p .github/workflows
   git mv ci/github-ci.yml .github/workflows/ci.yml
   git commit -m "ci: 启用 GitHub Actions"
   git push
   ```

工作流内容：ubuntu/macos/windows × py3.8/3.11/3.13 共 9 个任务，
编译 → 数据完整性 → 1.x/2.x 示例校验 → 106 个真实动作回归 → CLI 冒烟 → 安装器自检。
