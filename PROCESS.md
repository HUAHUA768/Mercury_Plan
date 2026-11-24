# 开发流程

本文档描述开发流程和代码接入清单。文档分工：[README.md](./README.md) 面向用户（安装、功能、发布说明），[AGENTS.md](./AGENTS.md) 是 AI 编码约定，本文件是开发时的操作步骤。

## 日常命令

| 命令 | 用途 |
| --- | --- |
| `npm install` | 安装依赖 |
| `npm run dev` | 开发窗口（改 `ui/` 自动热更新） |
| `npm run build` | 构建发布版（产物在 `src-tauri/target/release/`） |
| `node --check ui/app.js` | 提交前语法检查 |

每次修改代码后 git commit，只提交本次改动相关文件，不加 `--no-verify`（见 AGENTS.md）。

## 新增记录类模块接入清单

以「琐事记录 / 工作日志」为模板，全部改动都在 `ui/app.js`：

1. **演示数据**：`seed()` 里定义数组，并加入函数末尾的返回对象
2. **空数据**：`emptyState()` 里加空数组
3. **旧数据迁移**：状态加载代码后补一行 `if (!Array.isArray(S.xxx)) S.xxx = [];`，老用户打开不丢东西
4. **同步与备份**：集合名同时加进 `SYNC_COLLECTIONS` 和 `BACKUP_ARRAYS`，否则不同步、不进备份
5. **回收站**：`KIND_LABEL`、`TRASH_KIND`、`undoMap` 各加一项，并写 `delXxx(id)`（进回收站 → 可撤销）
6. **导航**：`NAV` 对应组加一项；Ctrl+K 命令面板自动继承 NAV，不用单独改
7. **视图**：写 `viewXxx()`，并在渲染分发处加 `case 'xxx'`
8. **事件**：写 `addXxx()`；输入框回车处理（keydown 里按 `id` 分发）；删除按钮的 `data-act` 加 case；`cal-day` / `changeMonth` / `shiftCursor` / `goto-today` 按路由适配选中日期
9. **改名**：`RENAME_LABEL` 加条目名（`renameBtn` / `renameTarget` 是通用的）
10. **检查提交**：`node --check ui/app.js` 通过后 commit

注意：安卓端如果有独立拷贝的前端文件，改动不会自动带过去，需要手动同步。

## 双端联调（Windows / Android）

1. 设置 → 「切换数据源（测试用）」→ 载入演示数据（自动关掉自动同步）
2. 造测试数据，双端验证同步表现
3. 测完点「从云端重建」恢复真实数据
4. 限制与细节见 README「切换数据源（测试用）」一节

## 构建与发布

1. 更新 `src-tauri/tauri.conf.json` 的 `version`
2. `npm run build`
3. GitHub Releases 创建同名 Tag（如 `v0.2.2`），上传安装包和绿色版 exe
4. 产物路径、图标生成、注意事项见 README「构建发布版」「发布到 GitHub Releases」
