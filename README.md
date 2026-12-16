# repo-admin

凌霄（lingxiao）体系的**发布与公告仓库**，默认分支 `admin`。

构建产物（APK 等）在这里以 Release 形式发布，配套自动生成版本议题与归档 PR，作为分发、下载与版本追溯的统一入口。

## 当前发布线

| 项目 | 发布标签 | 源码仓库 |
| --- | --- | --- |
| 凌霄推送（ntfy 安卓客户端粉色版） | `ntfy-pink-v*` | [lyh2005050/ntfy-android](https://github.com/lyh2005050/ntfy-android) |

服务器地址：`https://push.aurour.xyz:39364`

## 自动化

- `.github/workflows/release-announce.yml`：有 Release 发布时，机器人自动开一条 `[Release] <tag>` 议题，并把发布记录归档到 `releases/<tag>.md` 后开 PR 到 `admin`。同 tag 自动查重，议题与 PR 打 `release` + `pinned` 标签；也可 `workflow_dispatch` 传 tag 补发历史版本。
- `.github/workflows/ci.yml`：推送或提交 PR 到 `admin` 时做仓库自检（工作流文件、发布归档结构）。
- `.github/dependabot.yml`：npm / pip / Actions 依赖每周检查新版本，自动开升级 PR。
- `.github/workflows/labeler.yml`：按改动路径自动给 PR 打标签（规则见 `.github/labeler.yml`）。
- `.github/workflows/stale.yml`：**已停用自动清理**（`days-before-stale/-close` 均为 `-1`，且不再定时运行），议题与 PR 永久保留。
- `.github/workflows/auto-issue.yml`：机器人每天定时/手动生成一条运行自检议题，内容是仓库当前真实状态（最近发布、待合并 PR、归档数量）。

## 目录

- `releases/`：每个版本的发布归档，由机器人自动生成，含附件大小、下载链接与发布说明。

## 发布约定

- 标签格式：`<项目前缀>-v<版本号>`，例如 `ntfy-pink-v1.25.2`
- 附件命名用 ASCII，避免部分客户端下载乱码，例如 `lingxiao-push-pink-v1.25.2.apk`
- 说明里固定写清：本次改了什么、包名与渠道、服务器地址
