# AICT 插件工坊（com.aict.forge）

[AICT](https://github.com/Zhengruize/AICT) 的独立插件：**让 AI 自己给自己开发插件**。在应用内初始化项目、读写源码、校验清单与脚本、纯 JS 打包 zip，并通过宿主 `plugins.install` 唤起安装确认对话框，完成「提需求 → 生成插件 → 安装生效」的自举闭环。

- 插件 id：`com.aict.forge` · 运行时：JS（Rhino 沙箱，无原生代码）
- 当前版本：**1.0.1**
- 适配宿主：AICT **V5.1.0 及以上**（使用常驻 JS 作用域、有序事件、`minHostVersion` / `dependencies` 清单校验）

## 安装

1. 从本仓库下载 [`com.aict.forge-1.0.1.zip`](com.aict.forge-1.0.1.zip)，或在 [Releases](https://github.com/Zhengruize/AICT-Forge-Plugin/releases) 下载附件。
2. 打开 AICT →「设置 → 插件管理」→ 导入 zip → 核对 SHA-256 指纹与权限后确认安装。
3. 在对话里直接说「帮我做一个 XXX 插件」，工坊会按流程生成、校验、打包并弹出安装确认。

声明权限：`tools`、`filesystem`、`hooks`、`ui`、`plugins`（不联网）。

## 提供的能力

- **工具**（对外名 `plugin_com_aict_forge_<id>`）：
  - `forge_reference`：清单 / JS API / 宿主 API / 限制速查（分章节或 `all`）
  - `forge_init`：初始化项目（`tool` / `panel` / `minimal` / `blank` 模板），默认写入 `plugin.json` 与 `main.js`
  - `forge_write` / `forge_read` / `forge_list`：项目内文件读写与列目录
  - `forge_validate`：校验清单字段、入口脚本、权限声明、`minHostVersion`（与当前宿主版本比较）、`dependencies`（格式 / 数量 / 自依赖），返回 `errors` / `warnings` 与注册摘要
  - `forge_pack`：纯 JS 打 zip 到 `~/dist/`
  - `forge_install`：打包并调用 `plugins.install` 弹出安装确认
  - `forge_delete`：删除项目
- **钩子**：`beforeRequest` 在用户提到开发/修改插件时自动追加使用流程（插件设置 `autoHint` 可关闭）
- **动作**：`guide`（插件详情页查看使用说明与当前已安装插件）

设置项：`autoHint`（自动注入开发指引，默认开）、`defaultAuthor`（写入清单的默认作者）。

## 文件

| 文件 | 说明 |
|---|---|
| `plugin.json` | 插件清单（权限、配置项） |
| `main.js` | 插件脚本（纯 ES5，无原生代码） |
| `com.aict.forge-1.0.1.zip` | 可直接导入 AICT 的安装包 |
| `LICENSE` | Apache License 2.0 |

## 开发与宿主文档

- 宿主与开发文档：[AICT](https://github.com/Zhengruize/AICT) · [docs/PLUGINS.md](https://github.com/Zhengruize/AICT/blob/main/docs/PLUGINS.md)
- 修改 `main.js` 后重新打包：

```bash
zip -X com.aict.forge-$(node -p "require('./plugin.json').version").zip plugin.json main.js
```

## 版本记录

- **1.0.1**：速查与引导同步 AICT V5.1 运行时（常驻作用域、各入口超时、`onContextBuild` / `onError` 观察钩子、`minHostVersion` / `dependencies`、`java` 权限高风险提示）；`forge_validate` 增加 `minHostVersion` / `dependencies` 校验。
- **1.0.0**：首个版本（工具链、打包安装、`beforeRequest` 引导、参考速查）。

## 已知问题

- 若旧插件包脚本里调用了不存在的宿主方法（如 `ui.prompt`），请按宿主开发文档使用 `ctx.ui.dialog` / `ctx.ui.ask` 重新生成并打包。
- 插件工具超时 25 秒，打包与大量文件写入请控制规模；项目文件位于插件私有目录的 `~/projects/<插件id>/` 下。
