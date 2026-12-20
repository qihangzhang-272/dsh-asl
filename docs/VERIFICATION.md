# 验证记录

## v0.3.18 同步验证（上游 `9868bc3`）

- 将 `upstream` 子模块从 `621db8b` 更新至 `9868bc3850c5dc6415b2e56ab6af0caa3f58d046`，对齐共享轻画板 `packages/asl-canvas`、0.3.18 预览与缩放 UI、`verify-pack.mjs` 与 `prepack` 打包门禁。
- 独立分发构建（`npm run build`）通过，产出非空 `dist/client.js`（约 5.51 MB），核验 `MermaidView` 与全部 5 份 CSS（`mermaid.css`、`workspace.css`、`stitch-theme.css`、`preview.css`、`stitch-nodes.css`）均已打进产物。
- 单元检查（`npm run test:unit`）63 项全部通过（含 `verify-pack.test.cjs`）；另单独核验上游共享画板 `graph-model.test.cjs`（17 项，含多 Workflow 保存保留回归）通过。
- `npm pack --dry-run --json` 自动触发 `prepack`（`verify-pack.mjs`）通过，核验包内包含 `dist/client.js` 与全部声明文件，无敏感或多余文件。
- 本轮未在 Windows DSH 桌面宿主内重跑 UI/真实模型对话验收，也未创建新的 GitHub Release 标签；既有 Release 下载链接保持指向已发布的 `v0.3.17`。

## v0.3.17 桌面回执修复

在 Windows 官方 DSH 桌面版，Product Lab 使用 deepseek-flash 写入一份测试周报，随后更新同一文件。0.3.16 会将成功回执误报为中断。修复后，两轮记录能正确配对，浮窗只列出一份周报，点击可预览最终落盘的正文和表格。

## v0.3.16：节点预览、轻量编辑与实际产物

- 独立分发构建通过；61 项单元检查与真实核心集成检查共 62 项通过。覆盖真实保存、指纹冲突、草稿保护、目录树、路径边界、执行事件投影和 Sidebar 挂载顺序。
- 在官方 Windows DSH 0.2.1-rc.5 的独立 Web profile 中，使用技能库副本验证单击节点预览、Markdown 原文编辑与真实保存、收起和放大，以及选中节点在侧栏展开后的可见性；画板保持 100% 阅读比例。未修改用户的真实技能正文。
- Better Sidebar 0.28.2 已在同一隔离会话中打开实际技能文件；修复会话挂载顺序后，浏览器控制台无新增错误或警告。
- 进度来自宿主事件，产物来自成功写入或已存在文件的明确登记；单元与宿主集成检查覆盖失败写入、跨会话路径、敏感文件和技能定义排除。隔离 profile 未配置模型，因此本轮未完成新的真实模型产物闭环验收。
- 本轮界面证据来自官方 DSH Web，不等同于原生桌面窗口逐项验收。插件视觉沿用现有浅色稿；新增预览组件与轻量编辑样式由 Stitch 生成。

## v0.3.15：商店首次安装修复

- 新增 3 项宿主挂载回归测试：无路径配置、非递归安装缺失桥接、已有配置的 API／提示上下文／Agent 共用领域服务。修复前前两项可复现启动异常，修复后三项均通过。测试以最小宿主服务替身挂载真实 `host.js`，不把它当作原生桌面界面验收。
- 独立分发构建通过，50 项单元检查通过；指定 ASL App 0.5.19 正式核心后，51 项检查全部通过，包含真实读写、非法 Mermaid 拒写和旧指纹拒写。
- 安装包保留预构建客户端，未加入 ASL 核心或第二份技能内容。中英文说明补充商店直装和配置后的使用边界。

### 官方 DSH 的 GitHub 直装演练

Windows 官方 DSH 0.2.1-rc.5，独立 `DSH_HOME`、从官方 web 模板创建的 `market-check` 测试 profile；未修改用户桌面 profile。执行：

```powershell
dsh plugin --profile market-check add https://github.com/qihangzhang-272/dsh-asl --config.auto-install-peers=false --ignore-scripts
dsh --profile market-check --host 127.0.0.1 --port 0 --no-open
```

| 场景 | 实测结果 |
| --- | --- |
| 按仓库地址安装 | 安装 0.3.15 成功；安装目录没有 `upstream/desktop/bridge.cjs`，预构建客户端存在 |
| 不配置任何 ASL 路径 | 官方宿主正常监听；认证后 `catalog` 返回 HTTP 400、`ASL_SETUP_REQUIRED` 和配置步骤 |
| `sourceRoot` 误填插件安装目录 | 官方宿主仍正常监听；`catalog` 返回 `ASL_SETUP_INVALID` 和缺失桥接文件的原因 |
| 配置完整 ASL 仓库、正式核心和独立样例 | 通过真实插件 HTTP 接口读取 1 个 Mode、2 个技能；读取、保存 Mermaid、旧指纹拒写、恢复原文全部通过 |

测试实例已退出，演练修改已恢复。这轮新增证据是官方宿主加载和实际接口读写；未重新操作原生桌面 UI，也未重复发送真实模型消息。GitHub CI 对修复代码的安装、构建、50 项单元检查和打包均通过。

## v0.3.14 发布验证

- Windows 官方 DSH 中的画板视觉、字体和缩放清晰度已由用户确认；原生对话及共享工具写回在前序验收中通过。
- ASL 上游运行 39 项 Mermaid／主题检查与 10 项插件检查。
- 独立分发检出运行 47 项单元检查；指定正式核心后，48 项检查通过。独立分发不运行 Electron 桌面宿主的断连检查，该项已在上游验证。
- GitHub CI 完成安装、构建、单元检查和打包。公开 tgz 下载后与 Release 的 SHA256SUMS 一致。

## 2026-11-13：按公开安装说明重新演练

这轮从 GitHub 重新 clone 公开仓库及固定子模块，重新下载 ASL App Windows ZIP 和公开插件 tgz，没有使用开发源码替代发布包。

| 步骤 | 结果 |
| --- | --- |
| 完整 clone 及子模块 | 固定 ASL 提交可检出，桥接文件存在 |
| 下载 ASL App 0.5.19 | Windows ZIP 的 SHA256 与公开 `.sha256` 一致 |
| 官方 CLI 下载并安装插件 | 独立 DSH_HOME、测试 profile 中安装 0.3.14 成功，无安装脚本 |
| 从固定上游复制示例 | 读取到 Creator Studio 和 2 个技能 |
| 已安装插件的领域服务调用公开核心 | catalog、Mode 读取、Skill 文件读取通过 |
| 保存 Mermaid、再读取 | 在独立可运行目录中的公开便携核心下通过 |
| 用旧原文指纹再次写入 | 拒绝覆盖新内容 |
| 恢复演练原文 | 成功，改动只在独立样例中 |

首次在开发工作区目录运行新解压的便携 App 时，核心可读取环境，Mermaid 校验子进程却退出 `0x80000003`；同一包完整复制至独立临时目录后通过保存。没有改动系统权限或关闭渲染门控。根因尚未确认，安装指南保留排错说明。

桌面 CLI 要求应用先初始化 profile。本次隔离安装为测试显式准备了最小 profile 元数据，仅用于验证包安装，不把它写进用户安装步骤。官方桌面 CLI 拒绝以普通 profile 命令启动 `desktop`，安装指南已明确从桌面应用重新打开。

本次没有重置用户 DSH 配置，也没有重新向真实模型发送验收消息；这轮新增证据是公开依赖下载、隔离安装、真实核心读取与写入。现有 Windows 原生界面沿用前序用户验收，macOS／Linux 原生宿主仍未实测。

文档检查：6 份说明中的 27 个本地文件／锚点引用通过；3 段 Mermaid 经正式核心实际渲染通过，并恢复演练原文。`npm pack --dry-run` 确认中英文 README、安装指南、架构、验证记录与截图均进入后续源码打包。既有 Release tgz 不覆写，安装指南作为独立附件补充。

## 怎么复查

仓库根目录执行 `npm ci --ignore-scripts --legacy-peer-deps`、`npm run build`、`npm run test:unit`。设置 `ASL_CORE_EXECUTABLE` 为完整 ASL App 的核心路径后执行 `npm test`。首次操作步骤见 [安装指南](INSTALLATION.md)。

发布包内的 README 保持发布当时版本；当前仓库文档会继续修正。下载旧版本时，以对应 Release 和当前安装指南核对适用范围，不把文档修订当成运行时代码升级。
