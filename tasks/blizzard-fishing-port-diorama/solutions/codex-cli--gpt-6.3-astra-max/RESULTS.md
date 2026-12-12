# 雪凪漁港

- 模型：`gpt-6.3-astra:max`（推理强度 `max`）
- Harness：Codex CLI 0.174.0；运行环境为 `danger-full-access`、`approval_policy=never`，未另改 Harness 配置，未启动子代理。
- 起始提交：`git rev-parse HEAD` → `ce9e603d731846c77f375bfe9e5515f052602d10`（隔离目录，detached HEAD）。
- 交付：`index.html`，内嵌 Three.js r149 和 MIT 许可。直接在支持 WebGL 的浏览器中打开，不需要服务器、安装或构建。拖动旋转，滚轮或双指缩放，右键或 Shift 拖动平移，双击聚焦，Esc 复位。

## 实际运行与结果

- `git status --short --branch`：起始工作区干净。`node -v` → `v24.21.0`，`npm -v` → `11.19.0`。初次 `rg` 查询中包含不存在的 `tasks/README.md`，返回 1；用 `Get-Content` 读取本题的 `task.md` 与 `README.md`。
- 在 `solution/.check` 临时目录（`$work`）运行 `npm install --prefix $work --no-fund --no-audit --ignore-scripts three@0.149.0 playwright-core@1.56.1`、`node "$work/node_modules/playwright-core/cli.js" install chromium --only-shell`，均成功。npm 缓存、浏览器、测试脚本、截图和临时文件均放在此目录。仅取官方库及验证工具，场景模型、纹理和动效由代码生成。
- `node -e` 静态检查：HTML 共 704887 字节，两段内联脚本均通过 `new Function` 语法解析，包含本次安装的原版 Three.js 压缩脚本，外部资源标签 0 个，应用脚本无请求或导入调用。
- `node .check/look.cjs view` 等分阶段截图检查：初次运行发现 GLSL 保留字 `cast` 导致片元着色器编译失败，重命名后重测通过。`node .check/look.cjs inside:-7.7:2.92:6.83:8.2:1.68:.09 doorway:-7.45:2.77:-.05:8:1.54:.086 bow:.5:2.18:6.48:6.8:-.36:.106 side:0:.42:0:56:1.1:.156 overhead:0:.62:0:56:1.18:1.43 reverse:0:0:0:56:3.85:.47`：检查了候船室、仓库、驾驶舱、水体剖面、俯视及背面。「全便欠航」「本日の競りは中止」、指绘、硬箱、雷达和船舵可辨认。初始构图及俯视裁边问题经取景调整后，在最终交互截图中确认完整底座。
- `node .check/speed.cjs`：软件渲染下检查抗锯齿和渲染分辨率对帧间隔的影响。全分辨率 4× MSAA 约 600 ms，关 MSAA 并降至 58% 线性分辨率约 150–167 ms。低帧率时仅在交互期间使用低分辨率预览。
- `node .check/verify.cjs`：Playwright 启动 Chromium Headless Shell 141.0.7390.37（`--enable-unsafe-swiftshader`），全新离线浏览器上下文，`1440 × 900`，直接打开本地 HTML。前台采样 91.137 秒、191 帧，无隐藏帧、上下文丢失、外部请求、页面或控制台错误。鼠标拖拽至俯视、滚轮缩放、双击聚焦及 Esc 复位均通过，页面仅有两段脚本和一个画布。
- 本次采样中，雷光时刻为 16.183、41.098、65.714、90.646 秒，震动分别延迟 1.883、1.933、1.600、1.500 秒。通过渲染帧中的灯光、物体位置与粒子分布观测到灯闪、翻伞位移、海鸥升空、雪旋风和屋檐大块落雪。前景船垂直位移范围约 −0.218 至 0.385，粒子缓冲峰值 4053 / 8700。

## 限制

- 软件光栅化下全景平均约 2.1 帧/秒，浏览器报告 `GPU stall due to ReadPixels` 性能警告。优先保证静止观察时的画质，建议启用硬件加速。未在独立显卡、触屏设备或其他浏览器验证。
- 海浪、碰撞、积雪和风力用程序动画表现，不是物理模拟；阴影使用初始化时生成的深度图。告示依赖本机日文字形。偶发事件按渲染状态抽样，不代表人工逐帧检查。
- 未启动开发服务器。验证浏览器已关闭；首次组合清理命令被策略拒绝，核对目录路径和链接后用 `Remove-Item -LiteralPath '.check' -Recurse -ErrorAction Stop` 清除临时目录。无需人工介入。
- `git add tasks/blizzard-fishing-port-diorama/solution`、`git diff --cached --stat`：暂存范围仅上述 HTML 与本记录。首次 `git diff --cached --check` 提示本记录末尾多一行空行，已移除。
