# 雪見漁港

| 项目 | 记录 |
| --- | --- |
| 模型 | `gpt-6.3-astra:max`，推理强度 `max` |
| Harness | OpenCode，`opencode --version` 输出 `opencode v2.5.1` |
| 运行设置 | 本次未修改 Harness 配置，未使用子代理。会话已提供用户级指令和技能，使用了 `gitx` 和 `ego-browser`。 |
| 起始提交 | `git rev-parse HEAD` 输出 `ce9e603d731846c77f375bfe9e5515f052602d10` |
| 交付 | 直接打开 `index.html`。Three.js 0.160.1 和 MIT 许可内嵌，几何体、纹理、文字与天气均在页面内生成。 |

鼠标左键拖动旋转，滚轮朝指针位置缩放，右键或按住 Shift 拖动平移，双击复位。触屏支持单指旋转和双指缩放、平移。

## 执行与检查

- `git status --short --branch`、`git rev-parse --show-toplevel`、`git diff --stat` 和 `git diff --cached --stat` 确认隔离目录起始为干净的 detached HEAD。`node --version` 输出 `v24.21.0`。
- 用 `node -e` 从 npm 官方注册表取得 `three-0.160.1.tgz`，通过 `node:zlib` 解包，将库的导出表转换为页内命名空间，连同许可写入 HTML。首次转换未去除尾部换行，出现 `SyntaxError: Unexpected token ':'`，去除末尾空白后成功。未获取场景实现、模型或贴图。
- `node -e` 提取两段脚本并用 `new Function` 解析，语法检查通过。检查 HTML 的资源标签及场景代码的网络加载入口，均未发现外部引用。单文件共 740,947 字节，无需 npm 构建。
- `Get-Command ego-browser,chrome,msedge,chromium -ErrorAction SilentlyContinue | Select-Object Name,Version` 仅找到 `ego-browser.exe`，退出码为 1。运行 `ego-browser skill` 和 `ego-browser nodejs -e`，在 Ego Lite 的独立任务空间打开本地 `file:///…/solution/index.html`，浏览器报告 `Chrome/158.0.0.0`，支持 WebGL 2。首次传入 Windows 路径时转义错误导致 `net::ERR_FILE_NOT_FOUND`，改用正斜杠文件 URL 后打开成功。未启动开发服务器。
- 通过 `ego-browser nodejs -e "await import('file:///…/solution/look.mjs')"` 检查候船室、驾驶舱、仓库、水下剖面、俯视和背面。能从舱门圆窗看见舵轮和雷达，从玻璃窗与卷帘门下读到「全便欠航」和「本日の競りは中止」。检查中发现的滑道遮挡、底座取景、浮冰比例和缩放问题已修正。
- `ego-browser nodejs -e "await import('file:///…/solution/verify.mjs')"` 用 CDP 设置 1440 × 900 和离线环境，重载并模拟鼠标操作。首次检查脚本调用了不支持的 `mouse.dblclick`，改用 `mouse.click` 的 `clickCount` 后通过。拖动改变方位与仰角，滚轮分别到达距离 87 和 3.1，双击恢复 60。页面未报告错误。
- `ego-browser nodejs -e "await import('file:///…/solution/watch.mjs')"` 在断网状态下用 `requestAnimationFrame` 采样雷光强度、相机朝向、灯光和船身高度，同时截取偶发事件画面。两次 90 秒前台观察均无隐藏帧、外部资源请求或页面错误。最终文件在 1440 × 900 下采集 90.014 秒、5,212 帧。第 22.00、48.74、74.44 秒出现雷光，分别在 1.47、1.47、1.45 秒后检测到轻颤。画面中可见海鸥离船、雨伞位移、雪旋风、灯光明暗变化、屋檐落雪和雷闪。未逐个计时每处细小冰棱、绳索及树枝的落雪。
- `git status --short --untracked-files=all`、`git diff --cached --name-only` 检查提交范围。`node -e` 扫描交付文件中的常见密钥标记、本机用户路径与行尾空白，均未匹配。
- `ego-browser nodejs -e "const task=await taskSpace(4);await task.finish({keep:[]})"` 成功关闭测试页面。上面的 `…` 代表本次隔离目录中的路径。临时检查脚本、截图与用于内嵌的库文件已清理。

## 范围与限制

- 需要支持 WebGL 2 的浏览器。标牌和黑板使用系统可用的中日文字体，不同系统的字形可能不同。使用了独立任务页面和离线网络模拟，未另外创建全新浏览器用户配置，也未在实体触屏设备或其他浏览器上验证。
- 海浪、缆绳松紧、碰撞、积雪坠落和雪沫均为程序化动画，未进行流体或刚体物理求解。远山和远处长堤用背景着色器绘制，投影使用预计算的深度贴图。室内视线可能被桅杆或窗框局部遮挡，可旋转、平移并靠近查看。
- 无需人工安装、构建或启动服务。画面风格、场景观感和微小物件的辨识度仍由人工评测。
