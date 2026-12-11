# online-docs

在线静态资源仓库。`main` 分支收到 push 或 PR 合并后，GitHub Actions 会自动发布到 GitHub Pages。

## 访问地址

站点根（目录页）：

https://MaybeQHL.github.io/online-docs/

示例路径：

| 本地目录 | 线上地址 |
| --- | --- |
| `demo/` | https://MaybeQHL.github.io/online-docs/demo/ |
| `edu-agent/` | https://MaybeQHL.github.io/online-docs/edu-agent/ |

仓库根下新增任意一级目录（并推到 `main`）后，会自动出现在站点根目录页，并可通过 `/online-docs/<目录名>/` 访问。

## 启用 GitHub Pages（首次必做）

工作流推送后，在仓库设置中开启：

**Settings → Pages → Build and deployment → Source = GitHub Actions**

未选择 GitHub Actions 作为 Source 时，工作流可以跑通，但 Pages 不会对外提供站点。

## 本地约定

- 每个一级目录是一套独立静态资源（HTML / CSS / JS / 图片等）
- 访问 `/某目录/` 需要该目录有 `index.html`
- 若目录只有 `首页.html` 而没有 `index.html`，部署工作流会自动复制一份为 `index.html`，无需改本地源文件
