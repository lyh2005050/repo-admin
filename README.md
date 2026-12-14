# repo-admin

占位仓库，默认分支 `admin`，自带 GitHub Actions CI 骨架。

## 说明

- 分支：`admin`
- 可见性：公开
- 自动化：
  - `.github/workflows/ci.yml`：推送或提交 PR 到 `admin` 时自动构建检查
  - `.github/dependabot.yml`：依赖包（npm / pip / Actions）每周检查新版本，自动开升级 PR
  - `.github/workflows/stale.yml`：长期无活动的 Issue / PR 自动标记 `stale`，再无人响应则关闭
  - `.github/workflows/labeler.yml`：按改动路径自动给 PR 打标签（规则见 `.github/labeler.yml`）
  - `.github/workflows/auto-issue.yml`：机器人定时/手动自动创建示例议题，按标题查重不重复建

后续把正式代码放进本目录后，按需替换 CI 里的构建步骤即可。
