# 雪待港 · 运行记录

- 模型为 `gpt-6.3-astra:max`，推理强度为 `max`。
- Harness 为 Kimi Code CLI 2.9.0。会话使用自动权限模式，浏览器按用户指定使用 `ego-browser`，未调用子代理。
- 起始提交为 `ce9e603d731846c77f375bfe9e5515f052602d10`。
- 交付物为 `index.html`，749,862 字节。直接在支持 WebGL 2 的浏览器中打开即可，无需安装、构建或启动服务。左键拖动旋转，滚轮以指针所指位置为目标缩放，右键或 Shift 拖动平移，双击复位。触屏支持单指旋转和双指缩放、平移。

## 实际运行的命令和结果

以下将多次执行的内联 `-e` 脚本按用途合并记录。

| 命令 | 结果 |
| --- | --- |
| `git rev-parse HEAD`、`git status --short --branch` | 得到上述起点，初始为干净的 detached HEAD。 |
| `node --version`、`which` 工具探测 | Node.js v24.21.0。在 PATH 中未找到 Chromium、Chrome、Edge、Playwright 和 esbuild 命令。 |
| `node -e` 获取并内联 Three.js | 从官方 npm 注册表取得 `three@0.160.1`，通过发布元数据的 SHA-512 校验。将模块导出映射到内联 `THREE` 命名空间并保留 MIT 许可。模型、字牌、纹理、着色器和动作由页面代码生成。未运行 `npm install` 或 `npm run build`。 |
| `node -e` 配合 `cmd.exe`、`node .preview/cdp.cjs`、`powershell.exe -NoProfile -Command` | 在用户指定浏览器技能前，仅用临时无头 Edge 探测 WebGL 2 支持。关闭该进程并确认端口 9457 已停止监听，移除临时配置和探测脚本。 |
| `node -e` 静态检查 | 提取并编译 10 个内联脚本，读取到 `THREE.REVISION` 为 `160`。未发现带外部地址的资源标签。 |
| `ego-browser skill`、`ego-browser nodejs -e` | 使用 v2.2.1 的任务空间 3、页面 p1，直接用 `file:///` 打开本目录的 HTML。浏览器报告 Chrome 158，WebGL 2 由 ANGLE 和 Intel Arc 140T 提供。用鼠标拖拽至顶视和侧视，滚轮放大、缩小，双击复位。另用 `page.evaluate()` 对准室内和水下细节截屏。 |
| `ego-browser nodejs -e` 长时观察 | 用 `Emulation.setDeviceMetricsOverride` 设定 1440 × 900、DPR 1，`Network.setCacheDisabled` 禁用缓存，`Network.emulateNetworkConditions` 设为离线，`Page.bringToFront` 后重新加载。开启 Network、Runtime、Log 并使用 `requestAnimationFrame` 采样，结果见下文。 |
| `ego-browser nodejs -e 'const task=await taskSpace(3);await task.finish({keep:[]})'`、`git status --short --untracked-files=all`、`node -e` 清理 | 关闭本次浏览器任务和页面，核对并删除 34 张临时截图和临时目录。全程未启动 dev server。 |
| `git add tasks/blizzard-fishing-port-diorama/solution`、`git diff --cached --stat`、`git diff --cached --check` | 暂存范围只有 `index.html` 和 `RESULTS.md`。空白检查通过，Git 提示 Windows 下后续检出时会将 LF 转为 CRLF。 |

## 观察结果

前台连续采样 92.004 秒，共 5,411 次动画帧回调。未出现页面转入后台或恢复联网的采样。CDP 只记录了本地 `index.html` 文档请求，资源性能条目为空，没有加载失败、脚本异常、控制台错误或 WebGL 上下文丢失。

在全景和顶视图中可见完整方形底座、L 形堤岸、三艘船、短防波堤和灯塔。低视角可见潮位线、铁梯、被淹平台和带气泡、鱼、轮胎及锚链的海水剖面。近景能辨认驾驶舱舵轮、雷达回波、鱼探仪和保温壶，仓库黑板的「本日の競りは中止」，候船室的「全便欠航」、两只硬箱、围巾、手套、脚印及玻璃上的笑脸和雪花。页面无人物或界面控件。

- 雷光首次越过观测阈值的场景时间为 21.711、48.189、72.473 秒，间隔为 26.478 和 24.284 秒。模型位移分别在 23.089、49.567、73.851 秒越过阈值，三次均晚约 1.38 秒。
- 记录到 5 次海鸥起飞、6 次大团积雪滑落、5 次雨伞移动、4 组灯光闪烁和 4 次雪旋风。计数来自逐帧读取实际动画状态，截图抽查了起飞与收翅、灯光明暗、雪旋风和雷光。首船的垂直位移在约 −0.197 到 0.272 个场景单位间变化。

## 限制与人工介入

- 一次竖屏自动检查误设相机距离必须大于 180，等待 10 秒后超时。改按视口尺寸检查，390 × 844 模拟视口截图显示完整底座。未在实体触屏设备或其他图形驱动上验证。
- 使用 `ego-browser` 独立任务空间并禁用缓存，未另外创建或核实全新的浏览器用户配置。日文字牌由 Canvas 用系统字体绘制，缺少中日文字体时可能出现缺字。
- 浮冰、灯光倒影、积雪脱落和船体运动采用程序化近似。极近视角可能有局部穿插，近岸的桅杆和电线会遮挡部分窗户，旋转或平移可避开。未遇到需要人工介入才能运行的阻塞。
