# DSH 插件开发笔记

记录在 **DeepSeek Harness** 里开发一个最小 Web UI 插件（`hello-page`：左侧栏一个图标、点开主面板一个页面）时，真实踩过的坑和必须遵守的规则。

## 为什么会有这个仓库

这个插件看起来只需要五个文件，实际要过十几道门禁。第一次照"最小插件"写出来的版本**既构建不出来、也加载不起来**，而报错信息分散在构建、类型检查、lint 和一堆 `verify-*` 脚本里。

这里把「现象 → 原因 → 修法」记下来，避免下次重新踩。

## 目录

| 文档 | 内容 |
|---|---|
| [01 包骨架](docs/01-skeleton.md) | 一个可构建的插件包到底需要哪些文件 |
| [02 客户端入口](docs/02-client-entry.md) | 为什么入口必须叫 `index.ts`、不能是 `index.tsx` |
| [03 座位注册](docs/03-slots.md) | `main` / `sidebar.panellist` 的注册写法与 inject 边界 |
| [04 纯度门禁](docs/04-purity-gate.md) | 为什么 `import type` 可以、值导入会炸 |
| [05 文案与元数据](docs/05-locale.md) | locale 字典、八语言元数据、README 必备章节 |
| [06 实验包隔离](docs/06-experimental-isolation.md) | 实验包不能进正式 bundle，只能靠 overlay 加载 |
| [07 门禁清单](docs/07-gates.md) | 该跑哪些命令、典型报错长什么样 |
| [08 协作流程](docs/08-codex-workflow.md) | 让 Codex 写代码时的任务书写法 |
| [09 真实验收](docs/09-verification.md) | 浏览器验证与外置插件安装包验收 |
| [10 坑位速查](docs/10-pitfalls.md) | 一页纸的踩坑清单 |
| [11 Windows 侧流水线](docs/11-windows-pipeline.md) | 把活派给 Codex 时的沙盒、所有权与成本实测（0001–0004） |
| [12 装进桌面版](docs/12-install-to-desktop.md) | 从源码包到 profile 安装：tarball、宿主 peer、依赖内联与六项验收 |
| [13 link 还是拷贝](docs/13-link-vs-copy.md) | 本地目录安装为什么是链接、依赖为什么找不到、什么时候该用 tarball |
| [14 插件设置](docs/14-plugin-settings.md) | `.volatile()` + settings 服务把 Config 字段做成 Plugins 页表单；命名空间、行 key 与卸载残留的坑 |

## 一句话结论

> 插件能不能跑，不取决于你写了多少代码，而取决于**三处登记面 + 包骨架 + 门禁元数据**是否齐全。
> 缺任何一处，表现都是"构建不出来"或"界面里没有它"，而不是某个明确的语法错误。

## 协作方式

资料调查、文档修改与分支交付遵循 [文档仓库工作流](docs/workflow.md)。其中安装命令、权限和 API 等指导按实际影响验证；第 08 篇描述的是插件实现任务的派发经验。

## 环境与两种开发形态

本笔记最初基于 **DSH 源码树内开发**（in-tree monorepo，01–08 篇）：

- Ubuntu 22.04 / WSL2
- Node.js 26
- pnpm workspace（`packages/*/*`）
- DSH 源码检出，插件放在 `packages/experimental/`

当前独立的外部插件仓库（如 `dsh-media-library`、`dsh-downloader`）已统一采用 **独立仓库 + 只读 `deepseek-harness` 参考检出**（已验证至 `dsh-v0.3.0-rc.1`，Cordis `4.2.0` + React `19.3` + 动态 `/client` 模块规范）：

- 不向 `deepseek-harness` 写入源码，也不修改其 `tsconfig.*.json` 或 `pnpm-lock.yaml`（前提：只读 `deepseek-harness` 已执行过 `pnpm install --frozen-lockfile && pnpm run build:artifacts`，并通过 `DSH_HARNESS_DIR` 指定路径）；
- 通过插件仓内 `./scripts/build-bundle.sh` 软链只读构建产物、运行本仓 `scripts/generate-typert.ts` 并产出 `bundle/`；
- 通过 `./scripts/pack.sh` 打出 `.tgz` 并在隔离 `DSH_HOME` profile 中冷安装验收（见 [12](docs/12-install-to-desktop.md)、[13](docs/13-link-vs-copy.md)）。

> 11 篇另记 Windows 侧的环境（DSH 桌面版 + Codex CLI），两边边界不同，别混用结论。
> 12 篇是最后一步：把打包后的 `.tgz` 装进 Windows 桌面版的 `desktop` profile，两种形态最终都落在这里。
