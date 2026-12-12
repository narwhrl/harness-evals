# 雪凪漁港 · 验收记录

| 项目 | 记录 |
| --- | --- |
| 模型 | `gpt-6.3-astra:max` |
| Harness | ZCode 4.0.0 |
| 起始提交 | `ce9e603d731846c77f375bfe9e5515f052602d10` |
| 运行设置 | 在分离的 HEAD 上独立实现，未使用子代理或其他模型。按要求使用 `ego-browser` 验收，未修改 Harness 配置。 |
| 交付 | `index.html`，764,952 字节，含 Three.js 0.160.1 及 MIT 许可。直接用浏览器打开，无需安装、构建或启动服务器。 |

## 命令和结果

以下路径以仓库根目录为基准，`S=tasks/blizzard-fishing-port-diorama/solution`。`.work` 为本次装配和验收用的临时目录。

- `git rev-parse HEAD` 得到表中起始提交。`git status --short --branch`、`git diff --stat`、`git diff --cached --stat` 显示初始工作区干净。`git ls-files` 与 `ls -la` 检查了题目目录及本地依赖。`node --version` 和 `npm --version` 分别返回 `v24.21.0` 和 `11.19.0`。
- `curl -q -fsSL --max-time 45 https://registry.npmjs.org/three/-/three-0.160.1.tgz -o "$S/.work/package/three.tgz"` 和 `tar -xzf "$S/.work/package/three.tgz" -C "$S/.work/three" package/build/three.module.min.js package/LICENSE` 成功取得官方库与许可。场景几何、文字贴图、海面、天空与粒子均在本地代码中生成。
- `node tasks/blizzard-fishing-port-diorama/solution/.work/assemble.mjs` 成功装配单文件。以 `node -` 运行内联检查，两个脚本语法通过，只有一个画布，没有外部引用标签，场景脚本无资源加载调用，五处指定告示文字均存在。单文件交付未运行 `npm install` 或 `npm run build`。
- `ego-browser skill`、`ego-browser nodejs` 与 `ego-browser nodejs < tasks/blizzard-fishing-port-diorama/solution/.work/observe.mjs` 完成浏览器检查。使用 Ego Lite 的 Chrome/158.0.0.0、WebGL 2、Intel Arc 140T。在新任务空间中通过 `file:///` 直接打开 `index.html`，设置 1440 × 900、DPR 1、离线、禁用缓存和绕过 Service Worker。导航及刷新各读取一次本地 HTML，外部请求为零。最终 `navigator.onLine` 为 `false`，资源条目为空，页面及控制台错误为零，`gl.getError()` 返回 `0`。
- 实际拖拽环绕、滚轮放大缩小、双击聚焦及 `Escape` 复位。检查了全景、俯视、背面、岸壁和水下剖面。近景能看见驾驶舱的船舵、显示器和雨刮器，仓库的鱼箱、秤、雨靴与「本日の競りは中止」，以及候船室的双箱、围巾、脚印、雾窗图案和「全便欠航」。无人物和操作面板。
- `ego-browser nodejs` 调用 `task.finish({keep:[]})` 成功关闭验收页面。未启动调试服务器。
- 用 `node -e` 清理 `.work` 后运行 `git add tasks/blizzard-fishing-port-diorama/solution`，Git 提示后续检出时会将 LF 转成 CRLF。`git diff --cached --check` 通过，`git diff --cached --name-only` 仅列出 `index.html` 和 `RESULTS.md`。

## 动效实测

页面持续前台显示 93.70 秒。验收脚本采集关键帧，在浏览器侧记录送往 WebGL 的时间、闪光强度、灯光供电状态和视图矩阵变化。未修改动画时钟。共记录 5,506 个不同的动画时刻，无隐藏帧或可见性切换。

| 事件 | 首次触发时间及后续重复时间（秒） |
| --- | --- |
| 雷光 | 16.305、41.001、65.709、90.407 |
| 视角轻颤 | 17.765、42.460、67.167、91.852 |
| 码头灯与贩卖机间歇变暗 | 18.564、42.409、66.251、90.102 |

雷光间隔约 24.7 秒，轻颤滞后 1.445 至 1.460 秒。关键帧中可见起伏的泊船和碎冰、移动光束、海鸥离开舱顶后落回、屋顶大团落雪、翻伞移位、雪旋风和灯光明暗变化。细小冰棱摆动和每一处绳上落雪未逐个计时。

## 问题与限制

- 初次封装多保留了导出列表的右括号，报 `Unexpected token ':'`。飞雪着色器曾报 `'uv' : redefinition`。两处均已修正并通过离线复测。`Browser.getVersion` 返回 `'Browser.getVersion' wasn't found`，浏览器版本取自 `navigator.userAgent`。
- 使用了隔离的浏览器任务空间，未单独创建或核验全新用户配置。未验证其他浏览器、触屏真机或无硬件加速的设备。需要支持 WebGL 的浏览器，告示字形依赖系统可用的中日文字体。
- 远方防波堤为程序化天空中的远景剪影。海水反射、风雪与船体运动使用实时着色和参数化动画，近距离自由移动时可能穿过几何体。无需人工介入。
