# 北浜港 · 隆冬暴雪

| 项目 | 记录 |
| --- | --- |
| 模型 | `gpt-6.3-astra:max`，推理强度 `max` |
| Harness | `oh-my-pi 19.5.1` |
| 运行设置 | 按用户要求独立完成，未启动子代理或切换模型。使用会话已有的 Ponytail full 和用户指定的 ego-browser，未更改 Harness 配置。 |
| 起始提交 | `ce9e603d731846c77f375bfe9e5515f052602d10` |
| 交付 | `index.html`，766,695 字节。直接打开即可，不需要安装或构建。 |

## 执行记录

- `git rev-parse HEAD` 返回表中 SHA。`git rev-parse --show-toplevel`、`git status --short --branch`、`git diff --stat` 和 `git diff --cached --stat` 确认本轮从独立的 detached HEAD 开始，初始工作区和索引无改动。
- `node -e` 用 `fetch` 和 `node:zlib` 从 npm 官方 `three-0.166.1.tgz` 读取 Three.js 的 `build/three.module.min.js` 与 `LICENSE`。`node tasks/blizzard-fishing-port-diorama/solution/assemble.cjs` 将引擎、MIT 许可、场景代码和着色器内联到 HTML。所有模型和贴图由程序生成。组装脚本、源片段和测试截图仅用于本轮制作，交付页内保留完整代码。
- `ego-browser skill` 输出 v2.2.1 指南。用 `ego-browser nodejs` 在新任务空间打开 `file:///…/tasks/blizzard-fishing-port-diorama/solution/index.html`，浏览器 UA 为 Chrome 158.0.0.0，Windows。首次跨进程设置的视口及离线状态没有保持，随后在同一次调用中执行 `Emulation.setDeviceMetricsOverride`、`Network.emulateNetworkConditions` 和 `page.reload()`。最终检测到 `1440 × 900`、DPR 1、`navigator.onLine === false`。CDP 只记录了本地 HTML 请求，无外部请求、脚本异常、控制台错误或加载失败。
- 用 `page.mouse` 实际拖动旋转、滚轮放大缩小、双击聚焦及恢复全景、右键拖动平移。检查了首屏、俯视、背面、岸壁和半透明水体剖面，以及 `390 × 844` 竖屏。可见完整方形底座、L 形码头、三艘船和灯塔，画面没有人物和操作面板。低角度能看到水下轮胎、锚链、鱼和水草。放大检查了驾驶舱仪表、候船室长椅与硬箱、玻璃指画、航班告示、仓库鱼箱和拍卖黑板。
- `ego-browser nodejs` 用 `requestAnimationFrame` 和 `WebGL2RenderingContext.readPixels` 对实际渲染画面做了 91.8 秒前台观测。2,186 个样本均为可见、离线状态，期间没有运行时错误。`node -e` 统计了灯光明暗样本。另以近景连续截图比对海鸥、飞雪、雨伞和檐口。
- `ego-browser nodejs` 执行 `task.finish({keep:[]})` 成功。全程未启动开发服务器。`rm` 清理本轮生成的中间文件和观测数据。

## 动效实测

- 以采样开始为零点，远处天空在 11.179、35.696、60.179、84.692 秒闪亮，相邻间隔约 24.5 秒。底座下缘在闪光后约 1.5 秒出现轻微位移。位移量小，雪片会干扰单帧边界估计，动画设定延迟 1.47 秒。
- 灯柱和贩卖机同步闪烁。暗帧与普通帧的红通道中位数分别为灯柱 70 和 169，贩卖机 113 和 216。近景序列可见一只海鸥离开仓库雨檐、堤上出现聚集旋动的雪粒，以及雨伞在系船柱旁短距离挪动。画面中持续有浪花、漂冰、变化的倒影、船体起伏、斜雪和扫过雪幕的灯塔光束。
- 檐口可见落雪，但全景采样没有单独辨认出每个灯檐或屋顶的大雪团。仓库雨檐每 21 秒生成一批较大雪团，灯檐每 27 秒触发。未逐一测量各根冰柱、雨衣、海草和绳索的运动幅度。

## 已知限制

- 场景需要支持 WebGL 2 的浏览器。使用新任务空间，未另建或清空浏览器用户配置。测试覆盖桌面鼠标和模拟竖屏，未验证真机多点触控、其他浏览器或低端 GPU。日文字形依赖系统字体。
- 初始全景强调模型轮廓。读室内告示需要降低俯角、放大并略微左右旋转，部分方向会有灯柱、桅杆或秤盘遮挡。水面倒影、远山云海、碰撞和积雪滑落采用程序化视觉近似，无流体或刚体求解。雪旋风在远景中较小。
- 无需人工介入即可离线运行。