# repo-admin

占位仓库，默认分支 `admin`，自带 GitHub Actions CI 骨架。

## 说明

- 分支：`admin`
- 可见性：公开
- 自动化：
  - `.github/workflows/ci.yml`：推送或提交 PR 到 `admin` 时自动构建检查
  - `.github/dependabot.yml`：依赖包（npm / pip / Actions）每周检查新版本，自动开升级 PR
  - `.github/workflows/stale.yml`：**已停用自动清理**（`days-before-stale/-close` 均为 `-1`，且不再定时运行），议题与 PR 永久保留
  - `.github/workflows/labeler.yml`：按改动路径自动给 PR 打标签（规则见 `.github/labeler.yml`）
  - `.github/workflows/auto-issue.yml`：机器人每天定时/手动自动创建一条带日期的示例议题
  - `.github/workflows/release-announce.yml`：有 Release 发布时，机器人自动开一条 `[Release] <tag>` 议题，并把发布记录归档到 `releases/<tag>.md` 后开 PR 到 `admin`（同 tag 自动查重，议题与 PR 打 `pinned` 标签豁免 Stale 清理）

后续把正式代码放进本目录后，按需替换 CI 里的构建步骤即可。
