# 06 实验包隔离：不能进正式 bundle

> **适用范围**：本篇的 `tsconfig.base.json` 别名与 `--patch` overlay 适用于 **DSH 源码树内**实验包。
> 独立外部插件仓库（`dsh-media-library`、`dsh-downloader`）保持 `deepseek-harness` 只读，不改其 `tsconfig.base.json`，而是通过 `./scripts/pack.sh` 打出 `.tgz` 并在隔离 `DSH_HOME` 的 profile 中冷安装验证（见 [12](12-install-to-desktop.md)）。

## 规则

`packages/experimental/*` 下的包**不能被任何正式组合挂载**。

默认产品隔离门禁会检查：正式 bundle 的 `package.json` 依赖、运行时导入、组合配置里都不能出现实验包。

```
verify-default-product-isolation: 302 packages, 2276 runtime sources, 10 configurations,
306 composed Web plugins exclude experimental packages.
```

## 那它怎么加载？

靠 **测试用 overlay 覆盖层**。仓库里的先例：

```
apps/web/tests/client-ui-stats-panel.overlay.yml
```

内容极简：

```yaml
# Test-only composition; shipped compositions do not mount experimental packages.
- insert:
    - id: hello-page
      name: '@deepseek-ai/dsh-experimental-hello-page'
```

## 按包名插入前，先确认有 tsconfig 别名

overlay 里写的是**包名**，而加载器是经 tsx 解析包名的 —— tsx 用的是 `tsconfig.base.json` 的 `paths`。所以包必须在这份映射里有一席之地，否则启动时报：

```
downloader (...): failed to import: ERR_MODULE_NOT_FOUND: Cannot find package
'@deepseek-ai/dsh-experimental-xxx' imported from <DSH_HOME>/profiles/web/
```

`gen-tsconfig-paths` 只给「包名与目录同名」的包自动生成；**不同名时它明确拒绝**，必须手写：

```json
"@deepseek-ai/dsh-experimental-xxx": ["./packages/experimental/xxx/src"],
"@deepseek-ai/dsh-experimental-xxx/types": ["./packages/experimental/xxx/src/types.ts"],
"@deepseek-ai/dsh-experimental-xxx/client": ["./packages/experimental/xxx/src/client/index.ts"],
```

补完跑 `pnpm exec tsx scripts/gen-tsconfig-paths.ts --check`，要靠「package aliases are current」。

> 临时绕过：把 overlay 的 `name` 写成构建产物绝对路径（`.../lib/index.js`）也能加载，但这样就绕过了别名机制，一旦包被移动或改名就会静默失效 —— 只适合应急。

## 启动

```sh
pnpm dsh web --patch apps/web/tests/hello-page.overlay.yml
```

`--patch` 是**启动器参数**（`dsh` 的），不在 `dsh web --help` 里，容易找不到。

## 常见错误

| 错误做法 | 后果 |
|---|---|
| 往 `packages/bundle/web-app/cordis.patch.yml` 里加行 | 隔离门禁红 |
| 往 `packages/bundle/web-app/package.json` 加依赖 | 隔离门禁红 |
| 以为 `cordis.source.patch.yml` 能让页面出现 | 它只插 Host 半边，页面是客户端 bundle 的事 |

## 记住

- `cordis.source.patch.yml` = 源码模式下的 Host 插件行，插的是 `./src/index.ts`
- overlay = 正式组合之上叠加的测试行，插的是包名，会加载 `dsh.client` 声明的浏览器半边

两者不是一回事，一个插件通常两个都要（前者给源码调试，后者给界面加载）。
