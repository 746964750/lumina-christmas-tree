# 手势识别接入方案 · Hand Gesture Control

> 目标版本：`d31e6bb`（仓库 [`746964750/lumina-christmas-tree`](https://github.com/746964750/lumina-christmas-tree)）
> 文档状态：设计稿，**尚未实施**
> 最后更新：2026-12-03

---

## 1. 摘要

当前页面 100% 由鼠标 / 触摸 / 键盘驱动，没有任何摄像头或手势识别代码。本方案在不改动现有 WebGL2 渲染管线的前提下，接入 MediaPipe `HandLandmarker`，把手部姿态映射到已有的相机控制与交互接口上。

| 项 | 结论 |
|---|---|
| 识别方案 | MediaPipe Tasks Vision · HandLandmarker（21 关键点） |
| 运行位置 | 浏览器端，GPU delegate，WASM 推理 |
| 输入分辨率 | 640 × 360 |
| 检测频率 | 15 Hz（渲染 60 Hz，解耦） |
| 新增体积 | 约 6 MB（WASM + 模型），首屏懒加载 |
| 改动范围 | `index.html` 新增 1 个 `<script type="module">` + HUD 加 1 个按钮 |
| 调试预览 | 左下角 200×112 摄像头实时画面 + 21 点骨架 + 掩码/帧率读数，可收起，随 `H` 键显隐 |
| 破坏性 | 零。默认关闭，不启用时行为和现在完全一致 |
| 依赖改动 | 渲染循环、着色器、粒子系统、音频模块均不改 |

**核心设计原则**：手势不是新的控制通道，而是**现有相机目标变量的另一个写入者**。`camTargetYaw` / `camTargetPitch` / `camTargetDist` 已有弹簧阻尼（`_updateCamera` 中的 `damp = 1 - exp(-dt * 5.2)`），手势只要按帧写入目标值，自然获得平滑，不需要额外滤波。

---

## 2. 现状取证

对 `index.html`（4,748 行，单文件全部内联，无外链 JS）定向检索的结果：

| 检索项 | 命中数 | 说明 |
|---|---|---|
| `getUserMedia` / `navigator.mediaDevices` / `MediaStream` | 0 | 未请求摄像头 |
| `<video>` / `captureStream` / `ImageCapture` | 0 | 无视频流元素 |
| `MediaPipe` / `HandLandmarker` / `handpose` | 0 | 无人手关键点模型 |
| `tensorflow` / `tfjs` / `onnx` / `opencv` / `landmark` / `pose` | 0 | 无推理库 |
| `摄像头` / `手势` / `gesture` / `palm` / `swipe` / `pinch` | 0 | 无相关逻辑 |
| `camera` / `Camera` | 6 | **全部是 3D 相机**：`// Camera orbit + parallax state`（:2343）、`_updateCamera(dt)`（:3635） |

外部依赖只有 `fonts.googleapis.com` / `fonts.gstatic.com`；`<script>` 从 `:965` 内联到底。

现有输入通道（共 23 处 `addEventListener`）：

| 通道 | 位置 |
|---|---|
| `pointerdown` / `pointermove` / `pointerup`（拖拽轨道） | `:3371`–`:3376` |
| `wheel`（缩放） | `:3378` |
| `resize` | `:3383` |
| 19 个按钮 `click` | `:4480`–`:4635` |
| `keydown`（空格 / R / H / M） | `:4686` |

---

## 3. 设计目标与非目标

### 目标

1. 用户明确开启后才申请摄像头权限，默认关闭。
2. 挥手可以绕树旋转、手掌推拉可以缩放，手感与鼠标拖拽一致。
3. 握拳 / 张开手掌可以触发现有动作（点亮、星爆、烟花、切主题）。
4. 检测失败、模型加载失败、无摄像头时静默降级，绝不阻断主体验。
5. 关闭开关后所有摄像头轨道立刻释放。

### 非目标

- 不做双手协同（`numHands: 1`）。
- 不做精细手指追踪用于粒子操纵（延迟太大，60 FPS 下体验会很差）。
- 不做人脸 / 人体姿态识别。
- 不引入打包工具、不拆分文件，仍然保持「单文件 HTML」这一项目特性。

---

## 4. 技术选型

| 方案 | 精度 | 体积 | 延迟 | 维护状态 | 结论 |
|---|---|---|---|---|---|
| **MediaPipe Tasks Vision `HandLandmarker`** | 高（21 点，含 z） | ~6 MB | 3–8 ms/帧 (GPU) | 官方主推 | **采用** |
| TensorFlow.js `hand-pose-detection` | 中 | ~5 MB | 10–20 ms | 依赖层多，官方已转 MediaPipe | 备选 |
| 旧版 MediaPipe `Hands` (legacy solution) | 高 | ~4 MB | 5 ms | 已停止演进 | 不采用 |
| 自研肤色 / 轮廓分割 | 低 | 0 | 视实现 | — | 不采用，光照一变就崩 |
| 云端推理 API | 高 | 0 | 100 ms+ | 需后端 | 不采用，违背"纯前端" |

---

## 5. 架构

```
┌──────────────────────────────────────────────────────────┐
│  getUserMedia (640×360)  →  <video> (muted, playsinline)  │
└───────────────────────────┬──────────────────────────────┘
                            │  每 66 ms 采样一帧
                            ▼
┌──────────────────────────────────────────────────────────┐
│  HandLandmarker.detectForVideo(video, ts)                │
│  → landmarks[0]: 21 × {x, y, z}  (归一化 0–1)             │
└──────────────┬────────────────────────────┬──────────────┘
               │  同一份关键点，两条支路      │
               ▼                            ▼
┌──────────────────────────────┐  ┌────────────────────────────────┐
│  Preview（§8，左下角）         │  │  GestureClassifier             │
│  ├─ <video> 镜像实时画面       │  │  ├─ 尺度归一 palmScale          │
│  ├─ <canvas> 21 点骨架         │  │  ├─ 手指伸展位 5 bit 掩码        │
│  │   x 翻转对齐镜像坐标         │  │  └─ 时序窗口 + 冷却 → 离散事件   │
│  ├─ 手势名 / 掩码 / fps 读数   │  └───────────────┬────────────────┘
│  └─ 右上角按钮：收起 / 展开     │                  │
└──────────────────────────────┘                  ▼
                            ┌───────────────────────────────────────┐
                            │  GestureBinder (唯一写 engine 的地方)   │
                            │  ├─ camTargetYaw  ±= dx * 0.0052       │
                            │  ├─ camTargetDist ±= scaleRate         │
                            │  │   clamp(9.8, 21.0)                  │
                            │  ├─ ignite / launchGrandSalvo          │
                            │  └─ toggleScatter / cycleTheme         │
                            └───────────────┬───────────────────────┘
                                            ▼
                            现有 render loop  engine.tick(dt)  (60 Hz，不改)
```

预览窗和手势判定**吃的是同一份关键点**：`detectForVideo` 每帧只调一次，结果先画到预览窗，再送进判定器。因此调试画面看到的骨架，与真正驱动相机的数据完全一致——不存在"预览一套、实际一套"的偏差。

关键点：**检测循环和渲染循环是两个独立的 `requestAnimationFrame`**。渲染循环一行不改，手势循环自己在 `rAF` 里做时间闸门（`if (now - last < 66) return`）。

---

## 6. 集成点（源码核实）

| 符号 | 位置 | 用途 |
|---|---|---|
| `window.LuminaEngine.Engine` | `:4428` | 引擎类，`engine = new window.LuminaEngine.Engine(canvas, {...})` |
| `window.__lumina` | `:4736` | `{ engine, cfg, syncThemeUI }`，已有的调试钩子，**手势模块从这里取 engine，无需改 bootApp** |
| `engine.ignite()` | `:3145` | 点亮整棵树（含音乐盒启动） |
| `engine.toggleScatter()` | `:3243` | 星爆 / 聚合切换，返回当前状态 |
| `engine.cycleTheme()` | `:3257` | 顺序切主题，内部调 `setTheme(THEME_ORDER[idx])` |
| `engine.setTheme(id)` | `:3250` | 指定主题，id ∈ `['aurora','rose','gold','violet']`（`:2197`） |
| `engine.launchGrandSalvo()` | 定义 `:3096`，按钮 `:4509` 调用 | 齐射烟花 |
| `engine.togglePause()` | `:3238` | 暂停 / 继续 |
| `engine.replay(true)` | 按钮 `:4527` 调用 | 重播 |
| `engine.camTargetYaw` / `camTargetPitch` | 构造 `:2345`–`:2351` | 相机轨道目标值，`pitch` 夹在 `-0.18 ~ 0.34` |
| `engine.camTargetDist` | 构造 `:2348` | 相机距离，夹在 `9.8 ~ 21.0`（`:3380`） |
| `engine.mouseNdcX` / `mouseNdcY` | 构造 `:2350` | 指针视差，手势可复用做"跟随感" |
| 拖拽系数 | `:3325`–`:3326` | `yaw -= dx * 0.0052`；`pitch += dy * 0.0032` |
| 缩放系数 | `:3380` | `dist += deltaY * 0.0065` |

**注意** `engine` 是 `bootApp()` 内的局部 `let`（`:4426`），模块脚本拿不到闭包变量，必须走 `window.__lumina.engine`。若该钩子在将来被移除，需在 `:4736` 处补 `window.__lumina` 或直接在 `bootApp` 内 `import` 手势模块。

---

## 7. 手势定义与判定算法

### 7.1 关键点索引

| 索引 | 部位 | 索引 | 部位 |
|---|---|---|---|
| 0 | wrist 腕 | 10 / 11 / 12 | 中指 MCP / PIP / TIP |
| 1 / 2 / 3 / 4 | 拇指 CMC / MCP / IP / TIP | 13 / 14 / 15 / 16 | 无名指 MCP / PIP / TIP |
| 5 / 6 / 7 / 8 | 食指 MCP / PIP / DIP / TIP | 17 / 18 / 19 / 20 | 小指 MCP / PIP / TIP |
| 9 | 中指 MCP（掌心基准） | | |

坐标为归一化图像坐标，`x`、`y` ∈ [0,1]，原点左上；`z` 为相对深度（腕为原点，越接近相机越负）。

### 7.2 归一化

```
palmScale = |landmark[0] − landmark[9]|        // 手掌尺度，抗距离变化
palmCenter = (landmark[0] + landmark[5] + landmark[9] + landmark[13] + landmark[17]) / 5
```

所有距离阈值都以 `palmScale` 为单位，避免"离摄像头近就误判"。

### 7.3 手指伸展位

对 index / middle / ring / pinky 四指：

```
extended = dot(tip − mcp, pip − mcp) > 0  &&  |tip − mcp| > |pip − mcp| * 1.05
```

拇指特殊处理（其 MCP 与掌心几乎共面）：

```
extended = |landmark[4] − landmark[17]| > palmScale * 1.1
```

输出 5 bit 掩码 `[拇指, 食指, 中指, 无名指, 小指]`。

### 7.4 手势集

| 手势 | 掩码 / 几何条件 | 触发动作 | 冷却 |
|---|---|---|---|
| `OPEN_PALM` 张开 | `11111` | 首次 → `ignite()`；已点亮 → `launchGrandSalvo()` | 1200 ms |
| `FIST` 握拳 | `00000` 且保持 ≥ 300 ms | `toggleScatter()` | 1200 ms |
| `PINCH` 捏合 | `dist(4, 8) < palmScale * 0.45` | 进入精细模式，`palmCenter` 位移映射为 yaw / pitch（系数 ×0.4） | — |
| `SWIPE` 挥手 | `palmCenter.x` 速度 > 0.55 /s 且方向反转 | 累加 `camTargetYaw` | 连续 |
| `PUSH` / `PULL` 推拉 | `palmScale` 变化率 > 0.25 /s | 累加 `camTargetDist`（推近 = 拉近镜头） | 连续 |
| `PEACE` 剪刀手 | `01100` 且保持 ≥ 400 ms | `cycleTheme()` | 2000 ms |

方向约定：**镜像**输入（`facingMode: 'user'`）时把 `x` 取反，用户右手向右挥 = 树向右转，符合直觉。

### 7.5 去抖

三件套，缺一不可：

1. **时间窗口**：手势需连续 N 帧成立（`FIST` 18 帧 ≈ 1.2 s @15 Hz，`PEACE` 6 帧）。
2. **冷却**：触发后该手势冷却期内不再触发，避免一次动作连续执行十几次。
3. **迟滞**：`palmScale` 变化率用 EMA 平滑（`α = 0.3`），否则单帧抖动会变成"抽搐式缩放"。

---

## 8. 调试预览窗与参考实现

调手势最痛的是"不知道自己比划成了什么"。所以模块在**左下角**带一块摄像头实时画面，叠加 21 点骨架、5 bit 手指掩码和检测帧率，让判定过程肉眼可验；这块画面可随时收起，收起后手势照常工作。

### 8.1 布局：左下角，避让快捷键图例

左下角已被快捷键图例 `.hud-bottom-left` 占用（`index.html:296`：`position:fixed; left:20px; bottom:18px; z-index:20`，单行胶囊，字号 11px、`padding:6px 13px`，实测高 29px）。预览窗压在它**正上方**且左边缘对齐，间隙由 `syncHudOffset()` 按实测高度算出（1908×944 下为 10px）。

| 属性 | 取值 | 依据 |
|---|---|---|
| 定位 | `position:fixed; left:20px; bottom:var(--gp-bottom, 52px)` | 左边缘对齐图例；`--gp-bottom` 由 `syncHudOffset()` 按 HUD 实测高度算出，52px 仅是兜底 |
| 尺寸 | `width:200px; aspect-ratio:16/9` → 200×112.5 | 640×360 流等比，不裁切 |
| 层级 | `z-index:21` | 高于图例 20、低于控制栏 25，不遮任何按钮 |
| 容器 class | `gesture-preview hud-layer` | **加 `hud-layer` 即自动继承 `body.hud-hidden` 淡出规则**（`index.html:59`），H 键纯净模式零 JS 联动 |
| 材质 | `rgba(4,10,24,.55)` + `backdrop-filter:blur(8px)` + `1px rgba(180,215,255,.18)` 描边 | 与 `.hud-bottom-left` 同一套玻璃拟态，视觉上属于 HUD 而非外挂 |
| 圆角 / 阴影 | `10px` / `0 8px 28px rgba(0,0,0,.42)` | 与控制栏胶囊同族 |

**为什么 bottom 必须动态算**：`bottom:52px` 这种硬编码在本项目会撞两次。实测（ego lite · Chromium，`gesture-test.html` mock 注入后读取 `getBoundingClientRect`）：

| 视口 | `.hud-bottom-left` | `.hud-controls` | 预览窗固定 `bottom:52px` 的结果 |
|---|---|---|---|
| 1908 × 944 | 419.6 × 29 @ y=897 | 696 × 33 @ y=895 | 间隙只剩 **5px / 3px**，勉强不撞 |
| 600 × 900 | `0 × 0`（媒体查询已 `display:none`） | 568 × 66 @ y=818 | **压住控制栏 36px** |
| 420 × 800 | `0 × 0` | 388 × 66 @ y=718 | **压住控制栏 36px** |

第二、三行是硬编码最容易漏掉的地方：窄屏下 `.hud-controls` 从右下角胶囊变成**横跨整屏的两行大条**（宽 568、高 66），而图例反而被隐藏。只盯图例算偏移，一定会压住按钮。

所以启动时把两个 HUD 元素的**顶边到视口底的距离**取最大值，再留 8px：

```js
function syncHudOffset() {
  const vh = window.innerHeight;
  let clear = 46;                                  // 两个元素都取不到时的兜底
  for (const sel of [".hud-bottom-left", ".hud-controls"]) {
    const el = document.querySelector(sel);
    if (!el) continue;
    const r = el.getBoundingClientRect();
    if (!r.height) continue;                       // 窄屏下图例是 display:none，跳过
    clear = Math.max(clear, vh - r.top);           // 元素顶边到视口底 = 其 bottom + 高度
  }
  clear = Math.min(clear, vh * 0.55);              // 极矮屏保护：不许把预览窗推到画面中部
  document.documentElement.style.setProperty("--gp-bottom", Math.round(clear + 8) + "px");
}
```

`start()` 时调一次，同时挂 `resize` 与 `document.fonts.ready`（字体加载完成后图例高度可能变），`stop()` 时解绑。移动端只需调宽度，`bottom` 自动跟随。

### 8.2 骨架叠加与状态读数

画面内三层，自下而上：`<video>` → `<canvas>` 骨架 → 状态条。

- **镜像**：`<video>` 用 `transform:scaleX(-1)` 呈自拍视角（人往右、画面往右）。canvas 本身不镜像，绘制时把 x 翻转成 `(1 - lm.x) * W`，于是骨架与画面严丝合缝，而状态条文字保持正读。
- **骨架**：MediaPipe 官方 `HAND_CONNECTIONS`，21 点 22 边；线宽 `4px`（内部 400px 宽，即显示 2px）、`rgba(150,220,255,.9)`；关节点实心白 r=4，指尖 5 点（4/8/12/16/20）青绿 r=6.5 —— 指尖颜色和 §7.3 的伸展判定直接对应，一眼能看出哪根手指被判成伸出。
- **状态条**：底部一行 `ui-monospace` 小字，三段：手势中文名 → 5 bit 掩码 → 检测帧率。离散事件命中后手势名转青绿高亮，时长取其冷却窗口（`open_palm` / `fist` 1200ms，`peace` 2000ms），避免出现「已经能再次触发、画面却还在亮」的错位。
- **无手时**：canvas 清空、状态条显示「未检测到手」，不留残影。
- **内部分辨率**：canvas 固定 `400×225`（容器 2×），Retina 下不发虚。

### 8.3 显隐控制：两级开关 + 纯净模式

| 层级 | 控件 | 作用范围 | 生命周期 |
|---|---|---|---|
| 一级 | 控制栏「手势」胶囊按钮 | 启停整个模块：申请 / 释放摄像头、创建 / 销毁预览窗、加载模型 | 不持久化，刷新即关 |
| 二级 | 预览窗右上角 `−` 按钮 | 只切画面显隐，**摄像头与检测继续运行** | 内存级，随会话 |
| 三级 | `H` 键纯净模式 | 预览窗带 `hud-layer`，随其余 HUD 一起淡出，手势继续工作 | 复用现有实现 |
| 四级 | 权限拒绝、`getUserMedia` 抛错 | 退回一级关闭态，按钮回到未激活并 `console.warn` 一条 | — |

收起态只切 class，**不销毁 DOM**——否则 `video.srcObject` 要重建，摄像头会重新闪一次灯：

```css
.gesture-preview.collapsed { width: 44px; height: 44px; aspect-ratio: auto; }
.gesture-preview.collapsed .gp-video,
.gesture-preview.collapsed .gp-canvas,
.gesture-preview.collapsed .gp-meta { opacity: 0; pointer-events: none; }
.gesture-preview.collapsed .gp-toggle { top: 50%; right: 50%; transform: translate(50%, -50%) rotate(180deg); }
```

44px 与 `.pill-btn` 的触控尺寸一致，收起后仍是一个能点回去的圆钮。

预览窗内的 `pointerdown / pointermove / pointerup / wheel / click` 全部 `stopPropagation()`，否则在预览窗上拖拽会穿透到 3D 场景触发相机旋转（真实交互模式下这会互相打架）。

### 8.4 完整参考实现

整块代码可直接粘贴到 `index.html` 的 `</body>` 前，与现有 IIFE 并列。**未点「手势」按钮时不会执行任何摄像头相关代码**：`start()` 是唯一入口，预览窗样式与 DOM 都在 `start()` 内创建、在 `stop()` 内销毁。

```html
<!-- ==== Hand Gesture Control (optional) ==== -->
<script type="module">
const CDN   = "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14";
const MODEL = "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task";

const CONFIG = {
  video: { width: 640, height: 360 },
  detectIntervalMs: 66,          // 15 Hz
  smoothing: 0.3,                // EMA
  yawGain: 0.0052,               // 与 pointermove 同系数
  pitchGain: 0.0032,
  distGain: 9.0,
  pitchClamp: [-0.18, 0.34],
  distClamp: [9.8, 21.0],
  pushSpeed: 0.25,               // palmScale / s
};

/* ---------------- 预览窗样式（仅在启用时注入） ---------------- */
const PREVIEW_CSS = `
.gesture-preview {
  position: fixed; left: 20px; bottom: var(--gp-bottom, 52px); z-index: 21;
  width: 200px; aspect-ratio: 16 / 9;
  border-radius: 10px; overflow: hidden;
  background: rgba(4, 10, 24, 0.55);
  border: 1px solid rgba(180, 215, 255, 0.18);
  box-shadow: 0 8px 28px rgba(0, 0, 0, 0.42);
  -webkit-backdrop-filter: blur(8px); backdrop-filter: blur(8px);
  transition: width .28s cubic-bezier(.22,1,.36,1), height .28s cubic-bezier(.22,1,.36,1),
              opacity .55s cubic-bezier(.22,1,.36,1), transform .55s cubic-bezier(.22,1,.36,1);
}
.gesture-preview .gp-video,
.gesture-preview .gp-canvas { position: absolute; inset: 0; width: 100%; height: 100%; }
.gesture-preview .gp-video { object-fit: cover; transform: scaleX(-1); opacity: .72; }
.gesture-preview .gp-meta {
  position: absolute; left: 0; right: 0; bottom: 0;
  display: flex; align-items: center; gap: 6px; padding: 3px 7px;
  font: 10px/1.4 ui-monospace, "SF Mono", Consolas, monospace; letter-spacing: .04em;
  color: rgba(218,232,252,.8);
  background: linear-gradient(to top, rgba(2,6,16,.82), rgba(2,6,16,0));
}
.gp-meta .gp-name { font-weight: 600; color: rgba(236,246,255,.9); }
.gp-meta .gp-name.hit { color: #7cffd8; }
.gp-meta .gp-mask { color: rgba(124,255,216,.85); }
.gp-meta .gp-fps { margin-left: auto; color: rgba(218,232,252,.45); }
.gesture-preview .gp-toggle {
  position: absolute; top: 4px; right: 4px; width: 18px; height: 18px; padding: 0;
  display: grid; place-items: center; border-radius: 50%; cursor: pointer;
  font-size: 12px; line-height: 1;
  border: 1px solid rgba(200,224,255,.22); background: rgba(4,10,24,.66); color: rgba(218,232,252,.75);
  transition: transform .28s, background .2s, color .2s;
}
.gesture-preview .gp-toggle:hover { background: rgba(24,44,80,.8); color: #fff; }
.gesture-preview.collapsed { width: 44px; height: 44px; aspect-ratio: auto; }
.gesture-preview.collapsed .gp-video,
.gesture-preview.collapsed .gp-canvas,
.gesture-preview.collapsed .gp-meta { opacity: 0; pointer-events: none; }
.gesture-preview.collapsed .gp-toggle { top: 50%; right: 50%; transform: translate(50%,-50%) rotate(180deg); }
@media (max-width: 640px) { .gesture-preview { width: 132px; } }
`;

/* ---------------- 21 点骨架连接表 ---------------- */
const HAND_CONNECTIONS = [
  [0,1],[1,2],[2,3],[3,4],
  [0,5],[5,6],[6,7],[7,8],
  [5,9],[9,10],[10,11],[11,12],
  [9,13],[13,14],[14,15],[15,16],
  [13,17],[17,18],[18,19],[19,20],
  [0,17],
];
const TIPS = [4, 8, 12, 16, 20];
const HIT_MS = { open_palm: 1200, fist: 1200, peace: 2000 };   // 高亮时长 = 对应冷却窗口
const GESTURE_LABEL = {
  open_palm: "张开手掌 · 点亮/齐射",
  fist:      "握拳 · 星爆",
  peace:     "剪刀手 · 换主题",
};

/* ---------------- 左下角预览窗 ---------------- */
/* 预览窗底距：取图例与控制栏里「顶边到视口底」更大的那个，再留 8px 呼吸。
   窄屏下控制栏会横成两行（实测 568×66），只看图例会直接压住按钮。 */
function syncHudOffset() {
  const vh = window.innerHeight;
  let clear = 46;
  for (const sel of [".hud-bottom-left", ".hud-controls"]) {
    const el = document.querySelector(sel);
    if (!el) continue;
    const r = el.getBoundingClientRect();
    if (!r.height) continue;                       // 窄屏下图例是 display:none
    clear = Math.max(clear, vh - r.top);
  }
  clear = Math.min(clear, vh * 0.55);              // 极矮屏保护
  document.documentElement.style.setProperty("--gp-bottom", Math.round(clear + 8) + "px");
}

class Preview {
  constructor() {
    this.styleEl = document.createElement("style");
    this.styleEl.textContent = PREVIEW_CSS;
    document.head.appendChild(this.styleEl);

    const root = document.createElement("div");
    root.className = "gesture-preview hud-layer";   // hud-layer → 自动跟随 H 键纯净模式
    root.innerHTML = [
      '<video class="gp-video" muted playsinline></video>',
      '<canvas class="gp-canvas" width="400" height="225"></canvas>',
      '<button class="gp-toggle" type="button" title="收起 / 展开预览">−</button>',
      '<div class="gp-meta"><b class="gp-name">未检测到手</b>' +
        '<span class="gp-mask"></span><span class="gp-fps"></span></div>',
    ].join("");
    document.body.appendChild(root);

    this.root   = root;
    this.video  = root.querySelector(".gp-video");
    this.canvas = root.querySelector(".gp-canvas");
    this.ctx    = this.canvas.getContext("2d");
    this.nameEl = root.querySelector(".gp-name");
    this.maskEl = root.querySelector(".gp-mask");
    this.fpsEl  = root.querySelector(".gp-fps");
    this.hitUntil = 0;

    // 二级开关：只收起画面，检测继续
    root.querySelector(".gp-toggle").addEventListener("click", (e) => {
      e.stopPropagation();
      root.classList.toggle("collapsed");
    });

    // 预览窗内的指针事件不冒泡，避免穿透到 3D 场景触发相机拖拽
    for (const type of ["pointerdown", "pointermove", "pointerup", "wheel", "click"]) {
      root.addEventListener(type, (e) => e.stopPropagation());
    }
  }

  reset() {
    this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
    this.nameEl.textContent = "未检测到手";
    this.nameEl.classList.remove("hit");
    this.maskEl.textContent = "";
  }

  draw(lm, mask, gesture, fps, now) {
    const { ctx, canvas } = this;
    const W = canvas.width, H = canvas.height;
    ctx.clearRect(0, 0, W, H);

    // video 用 CSS scaleX(-1) 镜像显示，骨架在同一坐标系里翻转 x，二者严丝合缝
    const mx = (p) => (1 - p.x) * W;
    const my = (p) => p.y * H;

    ctx.lineCap = "round";
    ctx.lineWidth = 4;
    ctx.strokeStyle = "rgba(150, 220, 255, 0.9)";
    ctx.beginPath();
    for (const [a, b] of HAND_CONNECTIONS) {
      ctx.moveTo(mx(lm[a]), my(lm[a]));
      ctx.lineTo(mx(lm[b]), my(lm[b]));
    }
    ctx.stroke();

    for (let i = 0; i < lm.length; i++) {
      ctx.beginPath();
      ctx.arc(mx(lm[i]), my(lm[i]), TIPS.includes(i) ? 6.5 : 4, 0, Math.PI * 2);
      ctx.fillStyle = TIPS.includes(i) ? "rgba(120,255,216,1)" : "#fff";
      ctx.fill();
    }

    if (gesture) this.hitUntil = now + (HIT_MS[gesture] ?? 1200);
    const name = gesture ? GESTURE_LABEL[gesture] : "追踪中 · 拖手旋转";
    if (this.nameEl.textContent !== name) this.nameEl.textContent = name;
    this.nameEl.classList.toggle("hit", now < this.hitUntil);
    this.maskEl.textContent = mask || "";
    this.fpsEl.textContent  = fps ? `${fps} fps` : "";
  }

  destroy() {
    this.root.remove();
    this.styleEl.remove();
  }
}

/* ---------------- 手势判定 ---------------- */
class GestureClassifier {
  constructor() {
    this.prev = null;               // {t, cx, scale}
    this.smoothScale = 0;
    this.hold = { fist: 0, peace: 0 };
    this.cooldown = { palm: 0, fist: 0, peace: 0 };
    this.emaCx = null;
  }

  static dist(a, b) {
    return Math.hypot(a.x - b.x, a.y - b.y);
  }

  static fingersUp(lm, palmScale) {
    const bits = [];
    bits.push(GestureClassifier.dist(lm[4], lm[17]) > palmScale * 1.1 ? 1 : 0);   // 拇指
    for (const [mcp, pip, tip] of [[5,6,8],[9,10,12],[13,14,16],[17,18,20]]) {    // 四指
      const a = { x: lm[tip].x - lm[mcp].x, y: lm[tip].y - lm[mcp].y };
      const b = { x: lm[pip].x - lm[mcp].x, y: lm[pip].y - lm[mcp].y };
      const dot = a.x * b.x + a.y * b.y;
      const lTip = Math.hypot(a.x, a.y), lPip = Math.hypot(b.x, b.y);
      bits.push(dot > 0 && lTip > lPip * 1.05 ? 1 : 0);
    }
    return bits.join("");           // "11111"
  }

  classify(lm, now) {
    const palmScale = GestureClassifier.dist(lm[0], lm[9]) || 1e-6;
    const cx = (lm[0].x + lm[5].x + lm[9].x + lm[13].x + lm[17].x) / 5;
    const mask = GestureClassifier.fingersUp(lm, palmScale);
    const out = { yaw: 0, pitch: 0, dist: 0, event: null, mask };

    this.emaCx = this.emaCx === null ? cx : this.emaCx + (cx - this.emaCx) * CONFIG.smoothing;
    this.smoothScale = this.smoothScale
      ? this.smoothScale + (palmScale - this.smoothScale) * CONFIG.smoothing
      : palmScale;

    if (this.prev) {
      const dt = Math.max(1e-3, (now - this.prev.t) / 1000);
      const vx = (this.emaCx - this.prev.cx) / dt;
      const vs = (this.smoothScale - this.prev.scale) / (dt * this.prev.scale || 1);
      out.yaw = -vx * CONFIG.yawGain * dt * 60;    // 镜像：手向右 = 树向右转
      if (Math.abs(vs) > CONFIG.pushSpeed) out.dist = vs * CONFIG.distGain * dt;
    }
    this.prev = { t: now, cx: this.emaCx, scale: this.smoothScale };

    const cd = this.cooldown;
    for (const k in cd) if (cd[k] > now) cd[k] = 0;

    this.hold.fist  = mask === "00000" ? this.hold.fist + 1 : 0;
    this.hold.peace = mask === "01100" ? this.hold.peace + 1 : 0;

    if (mask === "11111" && now > cd.palm) {
      out.event = "open_palm"; cd.palm = now + 1200;
    } else if (this.hold.fist >= 5 && now > cd.fist) {
      out.event = "fist"; cd.fist = now + 1200; this.hold.fist = 0;
    } else if (this.hold.peace >= 6 && now > cd.peace) {
      out.event = "peace"; cd.peace = now + 2000; this.hold.peace = 0;
    }
    return out;
  }
}

/* ---------------- 写入 engine ---------------- */
const clamp = (v, a, b) => Math.min(b, Math.max(a, v));

function bind(engine, g) {
  if (!engine) return;
  if (g.yaw)  engine.camTargetYaw -= g.yaw;
  if (g.dist) engine.camTargetDist = clamp(
    engine.camTargetDist + g.dist, CONFIG.distClamp[0], CONFIG.distClamp[1]);

  switch (g.event) {
    case "open_palm": engine.ignited ? engine.launchGrandSalvo() : engine.ignite(); break;
    case "fist":      engine.toggleScatter();  break;
    case "peace":     engine.cycleTheme();     break;
  }
}

/* ---------------- 生命周期 ---------------- */
let stream = null, landmarker = null, preview = null;
let rafId = 0, lastDetect = 0, busy = false;
let frames = 0, fpsAt = 0, fps = 0;
const clf = new GestureClassifier();

async function start() {
  if (stream) return;

  const { FilesetResolver, HandLandmarker } = await import(`${CDN}/vision_bundle.mjs`);
  const vision = await FilesetResolver.forVisionTasks(`${CDN}/wasm`);
  landmarker = await HandLandmarker.createFromOptions(vision, {
    baseOptions: { modelAssetPath: MODEL, delegate: "GPU" },
    runningMode: "VIDEO",
    numHands: 1,
    minHandDetectionConfidence: 0.6,
    minTrackingConfidence: 0.6,
  });

  syncHudOffset();
  window.addEventListener("resize", syncHudOffset);
  document.fonts?.ready.then(syncHudOffset);
  preview = new Preview();                       // 先在左下角挂好空窗
  stream = await navigator.mediaDevices.getUserMedia({ video: CONFIG.video, audio: false });
  preview.video.srcObject = stream;
  await preview.video.play();

  const loop = () => {
    rafId = requestAnimationFrame(loop);
    if (!landmarker || !preview || preview.video.readyState < 2 || busy) return;

    const now = performance.now();
    if (now - lastDetect < CONFIG.detectIntervalMs) return;
    lastDetect = now;

    let res;
    busy = true;
    try { res = landmarker.detectForVideo(preview.video, now); }
    finally { busy = false; }

    frames++;
    if (now - fpsAt > 1000) { fps = Math.round(frames * 1000 / (now - fpsAt)); frames = 0; fpsAt = now; }

    if (!res?.landmarks?.length) { clf.prev = null; clf.emaCx = null; preview.reset(); return; }

    const lm = res.landmarks[0];
    const g = clf.classify(lm, now);
    preview.draw(lm, g.mask, g.event, fps, now);   // 调试画面永远先更新
    bind(window.__lumina?.engine, g);
  };
  loop();
}

async function stop() {
  cancelAnimationFrame(rafId); rafId = 0;
  if (stream) { stream.getTracks().forEach((t) => t.stop()); stream = null; }
  window.removeEventListener("resize", syncHudOffset);
  preview?.destroy(); preview = null;
  landmarker?.close?.(); landmarker = null;
  clf.prev = null; clf.emaCx = null; fps = 0;
}

/* ---------------- HUD 按钮 ---------------- */
const btn = document.createElement("button");
btn.id = "btn-gesture";
btn.className = "pill-btn";
btn.title = "手势控制：张开手掌点亮 · 握拳星爆 · 剪刀手换主题";
btn.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" ' +
  'stroke-linecap="round" stroke-linejoin="round"><path d="M8 13V5.5a1.5 1.5 0 0 1 3 0V12"/>' +
  '<path d="M11 11.5V4.5a1.5 1.5 0 0 1 3 0V12"/><path d="M14 11.5V6.5a1.5 1.5 0 0 1 3 0V14"/>' +
  '<path d="M17 12.5a1.5 1.5 0 0 1 3 0V15a7 7 0 0 1-7 7h-1.5a6.5 6.5 0 0 1-6-4L3 13.5a1.6 1.6 0 0 1 2.8-1.5L8 15"/></svg>' +
  '<span>手势</span>';

btn.addEventListener("click", async () => {
  if (stream) { await stop(); btn.classList.remove("active"); return; }
  btn.disabled = true;
  try { await start(); btn.classList.add("active"); }
  catch (err) { console.warn("[gesture] 无法启动：", err); }
  finally { btn.disabled = false; }
});

function mount() {
  if (document.getElementById("btn-gesture")) return;
  const bar = document.getElementById("btn-code")?.parentElement;   // .hud-controls
  if (!bar) return setTimeout(mount, 300);
  bar.appendChild(btn);
}
mount();
</script>
```

接入说明：

1. 挂载点用 `document.getElementById('btn-code').parentElement` 拿到 `.hud-controls`（`index.html:849`），不用猜 class 名，也不用改 HTML。
2. `btn.classList.add('active')` 复用现有胶囊按钮的激活态样式，无需新增 CSS。
3. 预览窗 `z-index:21` 在 `.restore-hud-hint` 之上，纯净模式下它随 `hud-layer` 一起淡出，不会和后者的「显示控制栏」按钮抢点击。
4. `busy` 标志防止 `detectForVideo` 重入——WASM 侧不是可重入的，在低端机上丢帧比抛错好。
5. `landmarker.close()` 在 `stop()` 里调用，释放 WASM 内存；不做这步重复开关 5 次后内存会持续上涨。

---

### 8.5 布局实测记录

验证环境：ego lite（Chromium 内核）。把预览窗 DOM 以 mock 方式注入真实 `index.html`（骨架用固定 21 点绘制，不启动摄像头），读 `getBoundingClientRect()` 与计算样式。

| 视口 | `--gp-bottom` | 预览窗 rect | 图例间隙 | 控制栏间隙 | 是否重叠 |
|---|---|---|---|---|---|
| 1908 × 944 | 57px | 200 × 112.5 @ (20, 774.5) | 10px | 8px | 无 |
| 600 × 900 | 90px | 132 × 74.3 @ (20, 735.8) | —（图例 `display:none`） | 8px | 无 |
| 420 × 800 | 90px | 132 × 74.3 @ (20, 635.8) | —（同上） | 8px | 无 |

另外两项：

- **收起态**：200 × 112.5 → 44 × 44，`collapsed` 只切 class，DOM 与 `srcObject` 都不动，检测不中断。
- **纯净模式**：`body.classList.add('hud-hidden')` 后 700ms，`opacity` 归 0、`pointer-events` 变 `none`，与其余 HUD 完全同步——这条是 `hud-layer` 白送的，无一行 JS。

复现方式：`python -m http.server 8899` 起静态服务，打开注入 mock 的页面，控制台执行 `window.__geom()` 直接打印上表数据。

对比结论：固定 `bottom:52px` 在 1908 宽下只有 5px 间隙，在 600 / 420 宽下**压住控制栏 36px**；改成 `syncHudOffset()` 后三档全部 ≥ 8px。这就是"不能硬编码"的实证，不是防御性设计。

---

## 9. 性能预算

| 阶段 | 预算 | 说明 |
|---|---|---|
| 模型加载 | < 2 s（4G） | 6 MB，**懒加载**，不阻塞首屏 |
| 单帧检测 | 3–8 ms | GPU delegate，640×360 |
| 检测频率 | 15 Hz | 平均占 CPU 4.5–12% |
| 渲染影响 | < 3 FPS | 与主循环共用 GPU，需实测 |
| 预览窗开销 | < 0.5 ms / 帧 | 2D canvas 描 22 条边 + 21 个点，400×225 内部尺寸，与检测同频 15 Hz |
| 内存 | +80 MB | WASM 堆 + 模型权重 |

**降级策略**（按顺序触发）：

1. 检测耗时 > 12 ms 连续 2 s → 降到 640×360 @ 10 Hz。
2. 页面 FPS < 45 持续 3 s → 自动关闭手势并弹 toast「已自动关闭手势（设备性能不足）」。
3. `delegate: "GPU"` 创建失败 → 回落 `"CPU"`，频率降到 8 Hz。
4. CDN 不可达 → 按钮置灰，`title` 提示「手势模块加载失败」。

---

## 10. 隐私与合规

| 项 | 措施 |
|---|---|
| 授权时机 | 仅用户点击「手势」按钮时 `getUserMedia`，进入页面不弹窗 |
| 数据留存 | 视频帧只在内存中经过检测器，**不录制、不上传**，无 `canvas.toDataURL` 外部发送 |
| 释放 | 关闭开关立即 `track.stop()` 并移除 `<video>` |
| 本地提示 | 预览窗画面半透明常驻（视频层 `opacity: .72`），用户随时可见摄像头是否在采集 |
| 无痕环境 | `file://` 下 `getUserMedia` 被浏览器拒绝，属预期，需走 `https` 或 `localhost` |
| 页面声明 | 建议在 README 增加「手势功能可选，默认关闭，视频不出本机」一句 |

HTTPS 要求：`getUserMedia` 仅在安全上下文可用。GitHub Pages 与 `127.0.0.1` 均满足，`http://` 局域网 IP 不满足。

---

## 11. 验收标准

| # | 场景 | 通过条件 |
|---|---|---|
| 1 | 默认进入页面 | 无权限弹窗，FPS 与改动前一致（60） |
| 2 | 点击「手势」并授权 | 预览窗出现，检测延迟 < 100 ms |
| 3 | 右手向右挥 | 相机 yaw 向同一方向转动，无抖动、无过冲 |
| 4 | 手掌靠近摄像头 | 镜头拉近，`camDist` 在 `9.8–21.0` 内变化 |
| 5 | 张开手掌（未点亮） | 触发点亮，且只触发一次 |
| 6 | 张开手掌（已点亮） | 触发齐射烟花，冷却 1.2 s 内不重复 |
| 7 | 握拳保持 1.2 s | 星爆切换一次 |
| 8 | 剪刀手保持 | 主题按 `aurora → rose → gold → violet` 轮转一次 |
| 9 | 关闭开关 | 摄像头指示灯熄灭，`getUserMedia` 轨道全部 `readyState === 'ended'` |
| 10 | 拒绝权限 | 控制台单条 warning，页面其余功能不受影响 |
| 11 | 拔掉摄像头 / 遮挡 | 连续 3 s 无关键点 → 静默停摆，恢复遮挡后自动续上 |
| 12 | 移动端 Safari | 页面不崩，检测降频或按钮不可用 |
| 13 | 预览窗位置 | 1908×944：(20, 774.5) 200×112.5，与图例间隙 10px、与控制栏 8px；600px / 420px 窄屏自动抬到控制栏上方 8px，**三档实测均无重叠** |
| 14 | 骨架对齐 | 举右手在画面内移动，骨架镜像同步，指尖点与画面指尖目视偏差 < 4px |
| 15 | 收起 / 展开预览 | 点右上角按钮收到 44×44 圆钮，再点恢复 200×112；**两种状态下手势均持续生效**，摄像头指示灯不闪断 |
| 16 | `H` 键纯净模式 | 预览窗与其他 HUD 一同淡出（复用的是同一条 `.hud-layer` 规则），手势继续工作；再按 `H` 恢复 |
| 17 | 在预览窗上拖拽 | 3D 场景的相机纹丝不动（事件已 `stopPropagation`） |

---

## 12. 风险与回滚

| 风险 | 影响 | 缓解 |
|---|---|---|
| MediaPipe CDN 在国内不可达 | 功能不可用 | 模型与 WASM 落地到仓库 `vendor/`，`baseOptions.modelAssetPath` 指向本地路径 |
| GPU 与 WebGL2 争抢导致掉帧 | 主体验受损 | 第 9 节降级链；`delegate: "CPU"` 兜底 |
| 手势与鼠标同时输入冲突 | 相机乱转 | 手势写入与指针写入同一目标变量，天然合并；`isDragging` 为真时暂停手势写入 |
| `window.__lumina` 被移除 | 模块拿不到 engine | 在 `:4736` 保留该钩子，或改为 `export` 后由 `bootApp` 注入 |
| 单手检测在手离开画面时跳变 | 相机瞬间偏移 | 无关键点时 `clf.prev = null`，速度不累积 |
| 增加 6 MB 后 GitHub Pages 加载变慢 | 首屏变慢 | 懒加载：按钮点击才 `import()`，首屏零影响 |

**回滚**：整个功能是一个独立 `<script type="module">` 块加一枚 HUD 按钮。删除该 script 块即完全恢复原状，渲染管线未改动一行。

---

## 13. 工作量拆解

| 阶段 | 内容 | 估时 |
|---|---|---|
| P1 | 模块骨架 + 摄像头开关 + 预览窗（含 HUD 避让算法与三档视口实测） + 权限/错误处理 | 0.75 d |
| P2 | 关键点接入 + 手指掩码 + 手掌归一化，可视化调试图层 | 0.5 d |
| P3 | 相机控制（swipe / push-pull）与手感调参 | 1 d |
| P4 | 离散手势（open palm / fist / peace）与冷却、去抖 | 0.5 d |
| P5 | 性能降级链 + 移动端适配 + 17 项验收 | 1 d |
| P6 | 文档、README 更新、可选：模型本地化 | 0.5 d |
| **合计** | | **约 4.25 人日** |

---

## 14. 附录

### 14.1 调试技巧

```js
// 控制台直接驱动，验证绑定层是否正常（无需摄像头）
window.__lumina.engine.camTargetYaw -= 0.3;
window.__lumina.engine.launchGrandSalvo();
window.__lumina.engine.cycleTheme();
```

`window.__lumina` 已存在于 `:4736`，可在无摄像头环境下先行验证所有手势动作的落点。

### 14.2 常见坑

1. **`runningMode: "VIDEO"` 必须传时间戳**，且必须单调递增。传 `performance.now()`，不要传 `Date.now()`（可能被系统时间调整打断）。
2. **`detectForVideo` 不是线程安全**，上一帧未返回时不要重入。用 `busy` 标志保护。
3. **镜像**：`facingMode: 'user'` 的视频是镜像的，关键点坐标**不是**镜像的。UI 显示用 `scaleX(-1)`，逻辑里对 `x` 取反，两处别搞混。
4. **`palmScale` 除零**：手完全侧对镜头时 `|wrist − middleMCP|` 可能接近 0，必须加 `|| 1e-6`。
5. **不要用固定像素阈值**。所有距离阈值除以 `palmScale`，否则用户一靠近摄像头就全线误判。
6. **`z` 坐标不可靠**。不同设备差异极大，本方案不依赖 `z`，只用 `x`/`y` 与尺度和速度。

### 14.3 与现有代码的侵入性核对

| 文件 | 改动 | 行数 |
|---|---|---|
| `index.html` | 新增一个 `<script type="module">` 块 | +443 行，纯追加（实测见 §15.1） |
| `index.html` | HUD 控制栏新增一枚「手势」按钮 | 0 行（模块 `appendChild` 到 `.hud-controls`，动态生成） |
| `index.html` | 左下角预览窗 DOM + 样式 | 0 行（`start()` 时创建、`stop()` 时销毁；样式表也是运行时注入） |
| `README.md` | 新增「手势控制」小节 | +约 10 行 |
| 其余 | 无 | 0 |

渲染管线、着色器、粒子系统、音频合成、导出模块**均不涉及**。

## 15. 实施记录（2026-12-03）

本节记录方案落地为真实代码时，与设计稿产生的**偏差**和**踩到的坑**。设计稿停留在纸面时看不出来的问题，都在这一节：三个是方案本身的缺陷，已修正；其余是实测数据。

### 15.1 落地文件与改动量

| 文件 | 改动 | 行数 |
|---|---|---|
| `index.html` | 末尾新增一个 `<script type="module">` 块（4,748 行之后） | +477 行 |
| `models/hand_landmarker.task` | 新增，模型自托管 | 7,819,105 B |
| 其余 | 无 | 0 |

`index.html`：178,334 B / 4,748 行 → 199,392 B / 5,225 行。文件全程 CRLF，改动前后均为 0 bare LF。其中手势主体 443 行，§15.6 的说明条与 flex 栈改动再占 34 行。

按钮、预览窗 DOM、样式表**全部运行时创建**，HUD 的 HTML 区一行未动——这点与 §14.3 一致。

### 15.2 落地时修正的四个方案缺陷

#### 缺陷一：官方模型 CDN 在本机不可达

```
PROBE storage.googleapis.com/model  {"error":"Failed to fetch"}
PROBE gstatic/model-alt             {"error":"Failed to fetch"}
PROBE jsdelivr/wasm                 {"status":200,"bytes":9423986,"ms":5682}
PROBE jsdelivr/bundle               {"status":200,"bytes":136870,"ms":138}
```

`https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task`（官方文档给的地址）在 curl 和浏览器里都拿不到。同域名的 `mediapipe-assets` 备用路径同样失败。

**处置**：模型自托管。从 HuggingFace `litert-community/MediaPipe-HandLandmarker-Full` 下载，存为 `models/hand_landmarker.task`，代码里写 `MODEL = "./models/hand_landmarker.task"`。

校验：7,819,105 B，是标准 zip 容器，内含 `hand_detector.tflite`（2,339,878 B）+ `hand_landmarks_detector.tflite`（5,478,949 B），与官方 `.task` 结构一致。

wasm 仍然走 jsDelivr（`@mediapipe/tasks-vision@0.10.14`，9.4 MB / 5.7 s 首载），9.4 MB 不入库，且国内速度可接受。

#### 缺陷二：归一化坐标的 x/y 量纲不同，横向几何全失真

MediaPipe 返回的 `x` 是「除以画布宽」，`y` 是「除以画布高」。**16:9 画面里水平方向被压缩到 0.56 倍**，直接 `Math.hypot(a.x - b.x, a.y - b.y)` 算出来的距离不是欧氏距离。

症状：一张标准的张开手掌照片，四指全判 `true`，**拇指恒判 `false`**，`mask = "01111"`，`open_palm` 永远不触发。

实测（768×1024 竖图，`aspect = 0.75`）：

| 量 | 未校正 | 已校正 |
|---|---|---|
| 拇指 `dist(4,17) / palmScale` | **0.737**（16:9 视频下） | **1.289** |
| 阈值 1.05 判定 | ✗ 收起 | ✓ 伸直 |
| 四指 `tipFromMcp / pipFromMcp` | 2.14 / 2.19 / 2.17 / 2.27 | 同量级，余量充足 |

**处置**：`GestureClassifier` 加静态字段 `AR`（宽高比），所有几何量先在等比坐标系里算：

```js
static AR = 16 / 9;

static dist(a, b) {
  const dx = (a.x - b.x) * GestureClassifier.AR;   // x 乘以宽高比，与 y 同量纲
  const dy = a.y - b.y;
  return Math.hypot(dx, dy);
}
```

`AR` 在检测循环里每帧从 `video.videoWidth / video.videoHeight` 取，摄像头换分辨率自动跟随（兜底 `16/9`）。

**这不是可选项**：任何基于归一化关键点的距离/角度判定都必须先做这步，否则横屏下所有横向手势全部失效。

#### 缺陷三：只靠冷却限流 = 周期性连发

原方案的触发条件是「手势成立 && `now > cooldown`」，冷却 1200 ms。看起来是限流，实际是**定期重启**：只要手掌一直张开，每 1.2 s 就执行一次 `launchGrandSalvo()`。

实测 20 秒，粒子数从 290 涨到 **53,812**，渲染帧率从 60 掉到 **24–28**（3D 场景本身 5 万粒子是 60 FPS 的，多出来的是烟花开销）。

**处置**：边沿触发（`latch`）。

```js
if (gesture && gesture !== this.latch && now > cd[key]) {
  out.event = gesture;
  this.latch = gesture;      // 同一手势持续保持只执行一次
} else if (!gesture) {
  this.latch = "";           // 手形改变或手离开画面 → 重新武装
}
```

冷却保留，只做防抖（避免手快速抖动时重复触发）。

修正后同一场景：`igniteCalls = 1`、`salvo = 0`（持续张手不再重复齐射），渲染回到 **54–60 FPS**。

> 顺带修掉原设计里的另一个反向 bug：冷却清理写成 `if (cd[k] > now) cd[k] = 0;`（在冷却中反而清零），会让冷却永远失效。

#### 缺陷四：拇指阈值余量只有 9%，握拳判定随握姿漂移

缺陷二修好之后，张开手掌稳定触发，**握拳仍然不出星爆**。用同一套诊断脚本量握拳照（同一张 768×1024 合成图）的关键点：

| 手势 | 拇指 `dist(4,17)/palmScale` | 四指 `tipFromMcp / pipFromMcp` |
|---|---|---|
| 张开手掌 | 1.288（阈值 1.05，余量 22%） | 2.14 / 2.19 / 2.17 / 2.27 |
| 握拳 | **0.959（余量仅 9%）** | 0.53 / 1.10 / 1.59 / 3.39 |

握拳时拇指收在掌侧，`dist(4,17)` 和 `palmScale` 几乎一样长——这个比值在真人手上完全取决于拇指压在食指还是中指上，握得稍松就翻过 1.05，`mask` 变成 `"10000"`。而判定用的是严格相等 `"00000"`，**永远匹配不上**。

四指的特征余量则在 2 倍以上（`dotSign` 全部为负），是最稳的量。

**处置**：三个手势全部改成**只认四指，拇指不参与判定**。

```js
const four = mask.slice(1);          // 丢掉拇指位

this.hold.fist  = four === "0000" ? this.hold.fist + 1 : 0;
this.hold.peace = four === "1100" ? this.hold.peace + 1 : 0;

let gesture = null;
if (four === "1111") gesture = "open_palm";
else if (this.hold.fist >= 4) gesture = "fist";
else if (this.hold.peace >= 6) gesture = "peace";
```

拇指位仍显示在预览窗的 5 位 `mask` 里，只做调试参考。顺带把 `fist` 的保持帧数从 5 降到 4（≈270 ms @15 Hz）。

**这次修改又牵出第五个问题**：清掉 `hold` 会让 `latch` 失效。

改完第一次跑，握拳确实能触发星爆了，但**每 1.2 秒触发一次**——20 秒里 `scatter` 计数 1→3→5→7→9→11，`scatterMode` 在 true/false 之间反复横跳，树在散开与聚合之间抽搐。

根因在触发分支里的两行「重置」：

```js
this.latch = gesture;
if (gesture === "fist") this.hold.fist = 0;    // ← 元凶
```

`hold.fist` 被清零 → 下一帧 `hold.fist = 1 < 4` → `gesture` 变回 `null` → 走到 `else if (!gesture) this.latch = ""` → **latch 被清空，重新武装**。冷却（1200 ms）一到又触发一次。

**处置**：删掉这两行。`hold` 保持在高位，`gesture` 恒为 `"fist"`，`latch` 才挡得住重复；松手时 `four !== "0000"` 自然把 `hold` 归零并重新武装，语义不变。

修正后「握 → 松 → 握」三轮，`scatter` 计数 1 → 2 → 3，`scatterMode` 正确翻转 true → false → true，HUD 标签显示「握拳 · 星爆」，控制台 0 错误。

> 教训：边沿检测的 `latch` 与「按帧累积的计数器」是**互相依赖**的一对——计数器一旦在触发时被重置，`gesture` 就会掉回 `null`，而「`!gesture` 时重新武装」这条规则会立刻抹掉 `latch`。重置计数器 = 隐式解除 latch，两者不能同时存在。

### 15.3 实测数据

环境：ego lite · Chromium（WebGL 2.0），1908×944 视口，mock 摄像头 = 合成手掌照片 `canvas.captureStream(30)`。

| 指标 | 数值 |
|---|---|
| 未点击时 `getUserMedia` 调用 | **0 次**（`<video>` 0 个、样式表未注入） |
| 模型 + wasm 就绪 | 2,407 ms（首载）/ 281 ms（缓存） |
| 检测帧率 | 12–14 fps（目标 15 Hz） |
| 渲染帧率（ignite 后） | 54–60 FPS |
| 手部关键点 | 21 点 / 22 边全部绘出 |
| 手势掩码（张开手掌 / 握拳） | `11111` / `00000` |
| 触发计数（持续张手 20 s） | `ignite` 1 次、`launchGrandSalvo` 0 次 |
| 触发计数（张手 ↔ 离开画面 3 轮） | `ignite` 1 次、`launchGrandSalvo` 2 次（边沿正确） |
| 触发计数（握拳 ↔ 松开 3 轮） | `toggleScatter` 3 次，`scatterMode` true → false → true |
| `scatterVal` 阻尼过渡 | 0 → 0.79 → 0.85 →（关闭）0.23 → 0.26，约 1.5 s 到位 |
| 预览窗几何 | 200×112.5 @ (20, 774.5)，`--gp-bottom: 57px`，图例间隙 10 px / 控制栏 8 px |
| 收起态 | 44×44（`aspect-ratio: auto` 生效，视频仍在播放，`readyState = 4`） |
| 关闭后 | 预览窗 DOM 移除、`<video>` 0 个、按钮 `aria-pressed="false"` |
| 二次启动 | 正常，无残留监听、无重复预览窗 |
| 控制台错误 | 0（仅 MediaPipe 内部 `gl_context.cc` 提示，无害） |

界面确认：控制栏第 10 位出现「手势」按钮，`pill-btn` 样式与其它按钮一致；点亮时按钮进入 `active` 态；预览窗内手掌骨架与镜像视频严丝合缝（视频 `scaleX(-1)`，canvas 绘制时 `mx = (1 - p.x) * W`）。

### 15.4 与 §14.3 的偏差

§14.3 说「`index.html` 新增约 200 行」，实际 **443 行**——多出来的部分是错误提示 `toast`、加载态、`syncHudOffset` 布局计算、以及三个缺陷的修复代码。

`.hud-controls` 里原有 9 个按钮，新增后 10 个。窄屏（≤640 px）下按钮组会横成两行，实测 600 px 宽时占 568×66，`syncHudOffset` 已按「取图例与控制栏顶边的较大者」处理，不重叠。

### 15.5 已知限制

1. **双手只取第一只**（`numHands: 1`）。两只手入镜时 MediaPipe 按置信度选一只，可能跳变。
2. **背光/暗光下检测率下降**。`minHandDetectionConfidence: 0.6` 是折中值，再低会误检。
3. **`file://` 打开无法使用**。`getUserMedia` 需要安全上下文，必须 `https` 或 `localhost`。
4. **首次点击要等 2–3 秒**（wasm 9.4 MB + 模型 7.8 MB），期间按钮显示「加载中」。
5. **`lumina-noel.html` 是旧副本，未同步**。它和改动前的 `index.html` 内容一致，本次未改。
6. **三个手势的确认时长不同**：张开手掌单帧成立即触发（齐射/点灯），握拳要连续 4 帧（≈270 ms），剪刀手要连续 6 帧（≈400 ms）。握拳和剪刀手故意留了更长的确认窗口，因为它们会改变场景状态（散开/换色），误触代价高；张开手掌只是放烟花，快一点没风险。
7. **手部检测失败时会清空 `latch`**（`res.landmarks.length === 0` 分支）。这是刻意的：手离开再回来应该能重新触发。但也意味着**手在画面边缘反复进出会重复触发**，预览窗的「未检测到手」提示就是给这个场景排查用的。

### 15.6 预览窗上方的操作说明条

预览窗只有摄像头画面和骨架，第一次用的人不知道三个手势分别干什么。所以在它正上方加一行小字说明：`张手 点亮 / 齐射 · 握拳 星爆 · 剪刀 换主题`。要求是「不要太明显」，做法全部落在这一行字的克制上。

**不在 DOM 里另起一层**。原来的 `.gesture-preview` 自己是 `position: fixed`，如果再加一个 fixed 的说明条，它和预览窗的相对位置就得靠 JS 算——而预览窗有两个状态会改高度（收起态 `44×44`、窄屏 `132px` 宽），每变一次都要重算一次 `bottom`。所以改成 **flex 竖栈包裹**：

```css
.gesture-stack {
  position: fixed; left: 20px; bottom: var(--gp-bottom, 52px); z-index: 21;
  display: flex; flex-direction: column; align-items: flex-start; gap: 7px;
  pointer-events: none;
  transition: opacity .55s cubic-bezier(.22,1,.36,1), transform .55s cubic-bezier(.22,1,.36,1);
}
.gesture-preview { position: relative; width: 200px; aspect-ratio: 16 / 9; /* 只留 width/height 过渡 */ }
```

`.gesture-stack` 承接原来挂在预览窗上的 `position: fixed` / `left` / `bottom` / `z-index` / 淡出过渡，预览窗退回 `position: relative` 当普通 flex 项。说明条永远在它上方 `gap: 7px`，**预览窗怎么变高变矮，说明条自动跟着走，零布局计算**。

**克制体现在四组数值上**：

| 项 | 值 | 理由 |
|---|---|---|
| 字号 | `10px` 等宽字体 | 比 HUD 图例的 `11px` 还小一档，不参与任何视觉重心竞争 |
| 颜色 | `rgba(198,220,250,0.42)` | 蓝天白降到 42% 不透明度，深色场景上刚够读 |
| 强调 | `<b>` 用 `rgba(150,214,255,0.7)` | 只提亮手势名，动作描述保持 42% |
| 分隔符 | `<i>` 用 `0.2` | 几乎消失，靠 `gap:7px` 的空白分隔词组 |
| 投影 | `0 1px 5px rgba(0,8,20,.92)` | 只在亮星粒子从字后面划过时托住可读性 |

**淡入分两段**：说明条初始 `opacity: 0`，`.gesture-stack.is-live` 生效后变 `1`，带 `transition: opacity .45s ease .12s` 的 120 ms 延迟——预览窗先浮上来，说明条随后补上，不会显得是一整块东西砸下来。`is-live` 在 `appendChild` 后的下一帧加上，避免新节点带着终态样式插进 DOM 直接硬闪。

**纯净模式（H 键）零成本联动**：`hud-layer` 这个 class 从预览窗挪到了 `.gesture-stack` 上，于是 `body.hud-hidden .hud-layer { opacity: 0 }` 一次作用到整条栈——说明条和预览窗一起淡出、一起平移 `translateY(6px)`，不需要为说明条单独写一条隐藏规则。这也是「包裹」比「两个并列 fixed 元素」更省事的地方。

**布局实测**（`Emulation.setDeviceMetricsOverride` 逐个视口量 `getBoundingClientRect`）：

| 视口 | 说明条位置 / 尺寸 | 预览窗位置 / 尺寸 | 间隙 | 重叠 |
|---|---|---|---|---|
| 1908×944 | (20, 754) / 234.7×13.5 | (20, 774.5) / 200×112.5 | 7 px | 无 |
| 1908×944（收起态） | (20, 822.5) | (20, 843) / 44×44 | 7 px | 无 |
| 600×900 | (20, 727.3) | (20, 747.8) / 132×74.3 | 7 px | 无 |
| 420×800 | (20, 627.3) | (20, 647.8) / 132×74.3 | 7 px | 无 |

说明条自然宽度 234.7 px 比预览窗的 200 px 宽 34.7 px，`align-items: flex-start` 让它左对齐悬挂，右侧多出的一截落在空处，不遮挡任何 HUD 元素。`max-width: calc(100vw - 40px)` + `flex-wrap: wrap` 是 420 px 以下的保险（实测该宽度下仍单行，尚未触发换行）。

**纯净模式实测**：按 H → `body.hud-hidden = true`、`.gesture-stack` computed `opacity: 0` / `transform: matrix(1,0,0,1,0,6)` / `pointer-events: none`；再按 H 全部复原。截图确认说明条、预览窗、左下角图例、右下角控制栏同时消失，画面只剩星空与树。

> 踩坑记录：第一次验证纯净模式时脚本往 `document` 和 `document.body` 各 dispatch 了一次 `keydown`（都带 `bubbles: true`），事件冒泡到 `window` 触发两次 `toggleHud()`，翻转两下等于没按，差点误判成「`hud-layer` 没生效」。用 `dispatchEvent` 模拟键盘时，**一次 dispatch 就够，冒泡会自己找到监听器**；连发两次反而是相互抵消。

---

## 15.7 手感调优与握拳 / 捏取隔离（2026-12-03）

上线实测暴露出四个手感问题，逐一处理。

### 15.7.1 自转速度减半再减半

树自转由 `treeRot = t * (lit ? 0.24 : 0.09)` 驱动（光点挂饰层用同一个系数，否则会与树体错位）。0.24 rad/s 意味着约 26 秒转一圈，光点刚稳定停在视野里就被转走，鼠标要不停追。

| 状态 | 改前 | 改后 | 一圈耗时 |
|---|---|---|---|
| 已点亮 | 0.24 rad/s | 0.115 rad/s | ≈ 55 s |
| 未点亮 | 0.09 rad/s | 0.045 rad/s | ≈ 140 s |

两张动效是分层的：`scatterVal`、粒子扩散、星爆都不受影响，只有整体方位角变慢。

### 15.7.2 手势推拉变慢

手势模式下前推 / 后拉直接写 `camTargetDist`，`distGain` 决定「指尖移动多少像素 → 镜头走多远」。

| 参数 | 改前 | 改后 | 效果 |
|---|---|---|---|
| `distGain` | 9.0 | 2.6 | 同样的前推距离，镜头位移降到 29%，不再一推就顶到 9.8 的近景下限 |
| `pushSpeed` | 0.25 | 0.42 | 持续前推的积分速度提上来，慢增益下仍能在两秒内推到位 |

一快一慢是配对的：单降低 `distGain` 会让「推到底」变得很费劲，所以同时提高积分速度。

### 15.7.3 握拳不再被误判成捏取

握拳时四指收拢，拇指尖到食指尖的距离本来就小，实测 `dist(4,8)/palmScale = 0.327` —— 低于捏取阈值 0.46，于是「握拳星爆」和「捏取开盒」同时成立，星爆刚起就被开盒弹窗打断。

修法不是调阈值（0.327 与真实捏取的 0.132 之间还有很大空间，但再低的阈值会牺牲真捏取的识别率），而是加一道**食指是否前伸**的闸：

```js
// 食指 tip 到 PIP 的距离 / palmScale，配合方向点积排除「指向镜头」
static indexExtended(lm, AR) { ... }

const indexUp = GestureClassifier.indexExtended(lm, GestureClassifier.AR);
const pinchNow = indexUp && pinchRatio < CONFIG.pinchEnter;
```

握拳时食指也收在掌心，`indexUp` 为假，捏取判定天然不成立。滞回带宽同时从 0.24 拉到 0.32（`pinchEnter 0.46` / `pinchExit 0.78`），避免手在半捏状态抖出连发。

另加 `pinchGuardMs = 420`：捏取成立后的 420 ms 内不累加握拳 / 剪刀手的 hold 计数，防止「捏完松手顺带甩出星爆」。

### 15.7.4 捏取命中率

指尖定位精度比鼠标差一个量级，检测只有 12–15 Hz，光点本身在缓慢移动，实测命中半径只有 22–43 px，捏十次miss八次。

- `pickGift(x, y, pad)` 支持命中区外扩；`triggerAt(x, y, source)` 里手势 `pad = 58`，鼠标 `pad = 0` —— 鼠标精准，不需要宽容；手势需要。
- 捏取边沿改用 `cur.tx / cur.ty`（目标点）判定，而不是 `cur.x / cur.y`（rAF 插值中的当前位置）。插值系数 `1 - exp(-dt*13)` 在 15 Hz 数据下滞后约 70 ms，指尖停住时插值点还在路上，用当前位置判定会稳定偏后小半个光点。

### 15.7.5 实测（mock 摄像头 + 合成手势照片，1908×944）

| 手势图 | mask / ratio | 结果 |
|---|---|---|
| 张开手掌 | `11111`，pinchRatio 1.023 | `ignite` 1 次、`launchGrandSalvo` 0 次、`pinching: false` |
| 握拳 | `00000`，pinchRatio 0.327 | `scatterMode: true`、`scatterVal: 1`、`toggleScatter` 1 次（保持 9 s 只触发一次）、**`pinching: false`（修前为 true）** |
| 捏取 | `00000`，pinchRatio 0.132 | **`pinching: true`**、`ignite` / `scatter` 均 0 次（捏取不再误触星爆） |

三轮均 0 console 错误。遗留：真实手指在光点上捏取 → 弹窗的端到端仍需人工确认（合成指针注入受私有状态 `wasPinching` 干扰，自动化结论不可靠）。

## 16. 捏取闭环、关窗回弹与手势测试台

本章记录 2026-12-03 的第二轮迭代：把「捏合」从一个单向的开门动作补成可逆的开关，给关窗补上可见的光点反馈，并把手势判定过程单独做成一个可以贴着脸调试的页面。

### 16.1 问题：弹窗开着时，捏合被当成已消费

改造前只有一行判定：

```js
if (pinch && !wasPinching && !modalEl.classList.contains("open")) triggerAt(cur.tx, cur.ty, "gesture");
```

`&& !modalEl.classList.contains("open")` 这个条件在弹窗打开后把整个分支短路掉，于是：

- 弹窗只能靠鼠标点关闭按钮或 `Esc` 关闭，手势链路断在最后一步；
- `wasPinching` 仍在每帧更新，用户松手再捏，边沿虽然成立，却什么也不做 —— 从交互上看就是"手势失灵了"。

目标因此变成：**同一个捏合动作覆盖开与关**，同时不能因为动画窗口期内的重复捏合打出"连开连关"。这是 16.2 状态机存在的原因。

### 16.2 捏取状态机

| 变量 | 取值 | 作用 |
|---|---|---|
| `PINCH_DEBOUNCE_MS` | `260` | 两次被消费的捏合之间的最小间隔 |
| `pinchEdgeAt` | 时间戳 | 上一次消费的时刻 |
| `openInFlight` | bool | `openGift` 的开盒动画窗口（620 ms） |
| `modalEntering` | bool | `showModal` 之后卡片入场窗口（620 ms，含 560 ms 动画 + 余量） |
| `modalClosing` | bool | `closeModal` 的 330 ms 收缩窗口 |
| `lastPinchAction` | `idle` / `open` / `open:miss` / `close` / `drop:busy` / `drop:debounce` | 最近一次捏合落到了哪条分支，测试台与自动化都读它 |

判定顺序（顺序本身就是设计）：

1. `pinch && !wasPinching` —— 只认上升沿；
2. `openInFlight || modalClosing || modalEntering` —— 有动画在跑，记 `drop:busy` 后**直接丢弃**；
3. `now - pinchEdgeAt < 260` —— 去抖，记 `drop:debounce`；
4. 弹窗开着 → `closeModal("gesture")`，记 `close`；
5. 弹窗关着 → `triggerAt(cur.tx, cur.ty, "gesture")`，命中记 `open`，未命中记 `open:miss`。

两个刻意的选择：

- **busy 优先于排队**。动画期内的捏合被丢掉而不是缓存下来补发 —— 若排队，关窗 330 ms 结束后会立刻执行缓存的那次"开"，用户看到的是光点闪一下又弹窗回来，比丢掉更糟。
- **去抖计时只在真正消费时刷新**。被 busy 丢掉的那次不更新 `pinchEdgeAt`，否则动画刚结束时的第一次捏合会被自己的丢弃记录挡掉。

另一半是 `wasPinching = pinch` 仍然在末尾无条件更新：下降沿不产生动作，只负责重新武装。

### 16.3 关窗回弹与 `opened` 亮度

关窗反馈由两部分叠加：常驻的 `opened` 亮度上调，和一次性 480 ms 回弹。

| 项目 | 原值 | 现值 | 理由 |
|---|---|---|---|
| `.gift.opened .gift-core` | `filter: saturate(.42) brightness(.72)` | `saturate(.52) brightness(.82)` | 已开的光点此前暗到"关机"的程度，看不出是"已开启"还是"不存在" |
| `.gift.opened .gift-halo` | `filter: brightness(.5) saturate(.45) blur(7px)` | `brightness(.62) saturate(.55) blur(7px)` | 同上，光晕比核心多提一档，保证远看仍有余晖 |
| `.gift.opened .gift-spark` | `opacity: .16` | `.20` | 兜底值；实际上被 `gift-twinkle` 关键帧（.26 → .60 → .26）完全覆盖，不产生视觉差异 |
| `.gift.resettle .gift-halo` | — | `gift-resettle-halo 480ms`：`scale 1 → 1.52 → 1`，`opacity .55 → .95 → .55`，峰值在 32%（154 ms） | 关窗后告诉用户"就是这一颗"，比全局提亮更省 |
| `.gift.resettle .gift-core` | — | `gift-resettle-core 480ms`：`scale 1 → 1.42 → 1`，峰值在 36%（173 ms） | 核心略晚于光晕到顶，回弹有层次 |

两个实现约束：

- **只动 `transform` / `opacity`**。`filter` 已经被 `.opened` 的亮度档占着，回弹动画若也写 `filter`，会因为动画优先级更高而把亮度档顶掉，回弹结束后再 snap 回来，肉眼可见地"闪一下"。分开写各管一维，互不覆盖。
- **末帧与呼吸动画的 0% 完全对齐**（`scale(1)` / `opacity: .55`），所以 480 ms 结束时移除 `resettle` class 不会跳帧 —— 呼吸动画一直在底下跑，只是被回弹短暂压住。

回退带（"稍明显一点"的上下限，超出就往回调）：

| 位置 | 当前 | 可接受区间 |
|---|---|---|
| core brightness | .82 | .78 – .86 |
| halo brightness | .62 | .58 – .66 |
| spark opacity | .20 | .18 – .22 |
| 回弹峰值 halo scale | 1.52 | 1.45 – 1.70 |
| 回弹峰值 core scale | 1.42 | 1.34 – 1.50 |

一句话风格说明：**已开启的光点是"熄了一半的蜡烛"，不是"灭掉的蜡烛"** —— 保留暖色倾向和模糊半径，只降亮度与饱和，绝不换成冷色或加描边。

### 16.4 手势测试台 `gesture-lab.html`

主页里手势是一整套黑盒：模型、判定、去抖、副作用全在同一个动画帧回调里，出现"手比划了但没反应"时无法判断是识别不到、判据不过、还是去抖吃掉。测试台把前半段单独拆出来，并且**与主页吃同一份参数**。

访问 `http://127.0.0.1:8899/gesture-lab.html`（需要先起静态服务），三种输入：

| 输入 | 用法 |
|---|---|
| 摄像头 | 点右上「开启摄像头」 |
| 拖拽 / `Ctrl+V` | 拖入图片或直接粘贴截图 |
| URL | `?img=./.tmp-pinch.png`，自动化与复现都用这条 |

页面结构：

| 区域 | 内容 |
|---|---|
| 左 | 原始画面 `<video>`，`transform: scaleX(-1)` 镜像，背景网格（画面按 contain 缩放，黑边也是信息） |
| 右 | 21 点 / 22 边骨架画布，指尖青绿、关节点白、每点带编号，拇指尖 4 ↔ 食指尖 8 一条虚线，即捏合判据的两端 |
| 下 | 判定读数：手势名、5 位 mask 芯片（拇/食/中/无名/小指）、pinch 比值 + 阈值刻度条、`indexUp`、`d(4,8)`、`palmScale`、`d(4,17)/palmScale`、`pinching`、置信度、手性、检测 fps |
| 旁 | 捏合闭环推演：与主页同规则（260 ms 去抖、620 / 330 忙碌窗口、只消费上升沿），计数「开 / 关」严格交替，可「重置」或「重放这次捏合」 |
| 底 | 参数对照表：启动时 `fetch('./index.html')` 用正则抓 `pinchEnter` / `pinchExit` / `pinchGuardMs` / `distGain` / `pushSpeed` 五个常量逐项比对，顶部 chip 显示「参数一致」或「N 项漂移」 |

统一管线与主页一致：两种输入都先画进 `640×360` 的 `work` 画布，再 `landmarker.detect(work)`。适配必须用 **contain**（`Math.min`）—— 初版用了 cover，竖幅手型照片被横向裁掉手指，模型直接检测不到手，读数为空，白排查了半小时。

骨架坐标不做 `scaleX(-1)`，而是逐点 `mx = (1 - p.x) * W`：这样骨架与镜像画面重合，而画在画布上的编号文字仍然正读。

### 16.5 自测清单（真机）

| 步骤 | 期望 |
|---|---|
| 捏合 → 松手 → 再捏合 | 第一次开窗、第二次关窗；关窗后该光点有一次 480 ms 回弹 |
| 连续快速捏合三下（间隔 < 260 ms） | 只消费第一下，读数出现 `drop:debounce` |
| 开窗瞬间（< 620 ms）再捏合 | 不动，读数 `drop:busy`；窗口结束后下一次捏合正常关窗 |
| 关窗动画中（< 330 ms）再捏合 | 不动，读数 `drop:busy`，不会出现"开了又关"的抖动 |
| 手指在光点上捏合 | 开的是**光标下方**那颗（`pad = 58` 外扩），而不是最近的那颗 |
| 手指停在空白处捏合 | `open:miss`，无弹窗 |
| `Esc` / 鼠标关窗 | 同样触发回弹，`lastPinchAction` 保持上一次值 |
| 测试台：张开手掌 / 握拳 / 捏取 | mask `11111` / `00000` / `01110`，`indexUp` true / false / true，`pinching` false / false / true |
| 测试台：骨架与手型 | 指尖落在真实指尖上，偏差 < 4 px（画布 2× DPR 下） |
| 测试台：参数 chip | 「参数一致」；改主页任一常量后刷新应报漂移 |

## 17. 真机捏取与 `open_palm` 的碰撞（2026-12-03 二次修）

### 17.1 现象

真机做捏取动作，测试台读数：`pinching true`、`pinchRatio 0.163`、`indexUp true`、**`mask 11111`**。测试台大字显示「捏取」，看起来一切正常。但主页面在这一帧会**同时**报 `open_palm`。

### 17.2 根因

主页面 `classify()` 的张开手掌分支只看四指掩码：

```js
if (four === "1111") gesture = "open_palm";
```

真机捏取时食指弯成 C 形去够拇指，**指尖离掌心仍然远**：`indexExtended()` 判据是 `tip→PIP 距离比 + 方向点积`，只对「蜷进掌心」敏感，对「弯成钩」不敏感，于是 `indexUp` 为 true；四指判定同理，`four` 拿到 `"1111"`。两条链路于是重叠：

| 链路 | 结果 |
|---|---|
| `four === "1111"` | `gesture = "open_palm"` → `bind()` 里 `engine.ignited ? launchGrandSalvo() : ignite()` |
| `pinching` | 礼盒层开窗 |

一次捏取 = 开一个弹窗 + 放一轮齐射（或首次点亮整棵树）。而且 `open_palm` 会占用 1200 ms 冷却与 latch，紧跟着的真张手会被吃掉。

合成手套图测不出这个问题：那张图 `mask` 是 `01110`，`four === "1110"` 不等于 `"1111"`，永远走不到这一支。

### 17.3 修法：用 `pinchExit` 当第二道门槛

```js
if (four === "1111" && pinchRatio > CONFIG.pinchExit) gesture = "open_palm";
```

| 判据 | 量纲 | 真张手 | 真机捏取 | 余量 |
|---|---|---|---|---|
| `pinchRatio = d(4,8) / palmScale` | 无量纲 | 1.016 / 1.019 | 0.163 / 0.206 | 4–6 倍 |

不用 `pinchGuard`（420 ms 余温）是因为它会把「捏完立刻张手」这半秒吞掉；`pinchRatio` 是瞬时量，没有这个副作用。

### 17.4 A/B 实测（同一张真机捏取截图做 fixture）

裁自用户真机截图（`PixPin_2026-12-03_13-47-58.png` 的摄像头画面区，再紧裁到手腕），mock 成 `getUserMedia` 的流喂给真实页面：

| 组 | 页面 | 输入 | `mask` | `pinchRatio` | `pinching` | `ignite` | `launchGrandSalvo` | 弹窗 |
|---|---|---|---|---|---|---|---|---|
| A | 旧逻辑 | 真机捏取 | 01111 | 0.163–0.206 | true | **1** | 0 | `open:miss` |
| B | 新逻辑 | 真机捏取 | 01111 | 0.204–0.206 | true | **0** | 0 | `open:miss` |
| C | 新逻辑 | 张开手掌 | 11111 | 1.016–1.019 | false | 1 | 0 | `idle` |

A 组那一次 `ignite` 就是「捏一下把树点亮了」的证据；C 组证明真张手仍然能触发，说明门槛没有误伤。

### 17.5 测试台同步

`gesture-lab.html` 用同一条件，并把结果标在 `判定 pinching` 那一行的右侧：

```
判定 pinching        true  [open_palm 已抑制]
```

一开始挂在 `mask` 那行后面，但左栏只有约 150 px，`mask 01111 · 四指 1111 · 拇指不计入判定` 本来就要折成两行，再追加就变三行，反而看不清。挪到表格行右侧后一行搞定。这样在测试台上就能看出「这一帧主页面不会当成张开手掌」，不用回主页面猜。

### 17.6 一条读数解读的注意事项

`mask` 显示 `11111` **不代表手是张开的**。四指判定只对「蜷到掌心」敏感，捏取时食指弯成钩、指尖仍在远端，照样记 1。判断捏取只看 `pinchRatio`，`mask` 只能当辅助信息。这也是为什么首页面的 `open_palm` 需要 `pinchRatio` 一起把关。

## 18. 真机握拳被判成捏取：改用 curlShape 的 curlAvg / asym 分离（2026-12-03 第三轮修复）

### 18.1 现象

真机握拳截图，调试台读数：`mask 01111`、`pinching true`、`pinchRatio 0.186`、`indexUp true`、`thumbRatio 0.932`、`palmScale 0.3578`。星爆永远不出——手势层只报捏取。

### 18.2 根因：`mask` 在三条路径上互相矛盾

把三张手型图分别喂给 HandLandmarker（IMAGE 静态图、VIDEO 序列、真机截图），同一只手给出的四指掩码完全不同：

| 输入 | 握拳 mask | 捏取 mask | 张开手掌 mask |
|---|---|---|---|
| 真机截图（1920×1080 画面裁剪） | `01111` | `11111` | `11111` |
| 合成/裁剪 fixture（IMAGE 模式） | `00000` | `10000` | `10000` |
| VIDEO 模式（640×480 画布） | `10000` | `10000` | `10000` |

`fingersUp()` 判的是「tip→PIP 距离 > 1.05 倍 + 方向点积 > 0」，指尖只要没真正卷回掌心它就报 1。真机握拳时手指是**半握**（指尖压在掌根上、PIP 仍朝前），于是四指全报 1，`four === "1111"` 命中张开手掌分支；同时 `pinchRatio 0.186 < pinchEnter 0.46`，捏取分支也命中。两条路一起亮，`pinchGuard` 又把 `hold.fist` 冻住，握拳计数永远是 0。

结论：**四指掩码不能当判据，只能当辅助信息**。真机、静态图、视频三条路径的 mask 互相矛盾，任何基于 `four === "...."` 的严格相等都会在某一台上永久失效。

### 18.3 新判据：四指蜷曲度和食指凸出度

```js
/* 三维距离：z 与 y 同为「掌心宽」量纲，x 先乘 AR 校正 16:9 的横向压缩 */
static dist3(a, b) {
  return Math.hypot((a.x - b.x) * GestureClassifier.AR, a.y - b.y, (a.z - b.z) * GestureClassifier.AR);
}

/* 四指蜷曲度：指尖到掌心根（lm[9]）的距离 / 掌心宽 */
static curlShape(lm, palmScale) {
  const c = [8, 12, 16, 20].map((i) => GestureClassifier.dist3(lm[i], lm[9]) / palmScale);
  const avg = (c[0] + c[1] + c[2] + c[3]) / 4;
  const asym = c[0] - (c[1] + c[2] + c[3]) / 3;   // 食指比其他三指多伸出多少
  return { c, avg, asym };
}
```

- `curlAvg` 小 → 四指都收；大 → 四指张开。用来分「拳/捏」和「张手」。
- `asym` ≈ 0 → 四指蜷得一样齐（拳）；`asym` 明显为正 → 只有食指伸出去（捏）。

判定改成：

```js
const pinching = pinchRatio < CONFIG.pinchEnter && asym >= CONFIG.asymPinch;   // 不再看 indexUp
const fistLike = curlAvg < CONFIG.curlFist && asym < CONFIG.asymFist;
this.hold.fist = (fistLike && !pinchGuard) ? this.hold.fist + 1 : 0;
if ((four === "1111" || curlAvg > CONFIG.curlOpen) && pinchRatio > CONFIG.pinchExit) gesture = "open_palm";
```

`publishPointer()` 里的指针捏合同步改成 `ratio < pinchEnter && asym >= asymPinch`，松开条件是 `ratio > pinchExit || asym < asymPinch * 0.6`。`indexExtended()` 保留但不再参与判定，只作为调试对照。

### 18.4 参数与回退带

| 参数 | 值 | 含义 | 建议回退区间 |
|---|---|---|---|
| `CONFIG.asymPinch` | 0.22 | 捏取的食指凸出下限 | 0.18–0.26 |
| `CONFIG.asymFist` | 0.18 | 握拳的食指凸出上限 | 0.14–0.21 |
| `CONFIG.curlFist` | 0.85 | 握拳的四指蜷曲上限 | 0.78–0.92 |
| `CONFIG.curlOpen` | 0.95 | 张开手掌的四指蜷曲下限 | 0.90–1.05 |

`asymFist < asymPinch` 之间留了 0.04 的死区，避免边界抖动时拳/捏同时成立。`curlFist 0.85` 与 `curlOpen 0.95` 之间同理。

### 18.5 实测分离度（fixture 四例）

| 输入 | `mask` | `curlAvg` | `asym` | `fistLike` | `pinching` | 结论 |
|---|---|---|---|---|---|---|
| 握拳紧裁（580×580） | 01111 | 0.575 | **+0.060** | true | false | ✓ 星爆 |
| 握拳原裁（934×548，含键盘上的另一只手） | 01111 | 0.614 | **+0.081** | true | false | ✓ 星爆 |
| 捏取紧裁（585×690） | 01111 | 0.587 | **+0.285** | false | true | ✓ 开盒 |
| 张开手掌（1086×1448） | 11111 | 0.916 | −0.023 | false | false | ✓ 点亮 |

**关键点：握拳和捏取的 `mask` 完全一样（都是 01111）、`curlAvg` 也几乎一样（0.575 vs 0.587），只有 `asym` 把它们分开（0.06 vs 0.285，比值 4.8 倍）。** 旧判据里握拳和捏取在真机上必然撞车，这是结构性缺陷，不是阈值没调好。

### 18.6 mock 摄像头六轮回归

用 canvas `captureStream(15)` 伪造摄像头，按 `张开手掌 2.6 s → 握拳 3.2 s → 捏取 2.6 s → 握拳 3.2 s → 无手` 的序列驱动真页面：

| 阶段 | 期望 | 实测 |
|---|---|---|
| 张开手掌 | `ignite` 1 次、不报捏取 | ✓ `ignite=1`、`pinching=false` |
| 握拳 | 星爆 toggle 1 次、持续握拳不重复 | ✓ `scatter=1` 后稳定，`phase` 内不再增加 |
| 捏取 | 只开盒、不触发星爆 | ✓ `pinching=true`、`scatter` 不增、`gift action=open` |
| 第二次握拳 | 星爆再 toggle 一次 | ✓ `scatter=2`，`scatterMode` 回到 true |
| 无手 | 手势名清空、latch 重置、可再次触发 | ✓ |

### 18.7 测试台同步（gesture-lab.html）

1. 判定函数抄同一套：新增 `dist3()` / `curlShape()`，`pinching` 换成 `pinchRatio < CFG.pinchEnter && asym >= CFG.asymPinch`，`hold.fist` 用 `fistLike`，`palmSuppressed` 加 `curlAvg > CFG.curlOpen` 分支。
2. 读数表新增三行：`四指蜷曲 curlAvg`、`食指凸出 asym`（带「四指同步（拳）」/「食指凸出（捏）」标签）、`判定 fistLike`。
3. 预设判定改口径：握拳看 `fistLike`（mask 兼容保留），捏取文案改成 `ratio / asym`。
4. 参数对比表新增四项，chip 仍显示「参数一致」才算和主页面对齐。
5. **踩坑**：测试台原来把任何输入都压进固定 640×360 画布，竖幅手掌图被 contain 到 270 px 宽，MediaPipe 的 z 估计失真——同一张图 `curlAvg` 从 1.27 掉到 0.91。改成按图片真实比例建画布（长边封顶 640）并令 `AR = 画布宽/高` 后恢复；摄像头切回 640×360 时把 `AR` 重置成 16/9。
6. 另一个坑：截图 fixture 里常有第二只手（比如搭在键盘上的那只），`numHands: 1` 时 MediaPipe 可能选它，`palmScale` 只剩 0.0995、`pinchRatio` 1.77。验证必须用**只含目标手**的紧裁图，否则读数是垃圾。

### 18.8 仍需注意

- 握拳需保持约 270 ms（4 帧 @15 Hz）才触发，这是有意的去抖，不是延迟 bug。
- `curlFist 0.85` 对「半握键盘」的手势（手指搭在桌面上）可能误判成握拳；真机上如果发现路过键盘就星爆，把 `curlFist` 收到 0.75。
- 双手仍只取第一只（`numHands: 1`）。
---

## 19. 捏取与握拳仍然打架：改用 `idxOut`（食指外伸量）做形状闸（2026-12-03 第四轮修复）

### 19.1 现象与真机读数

第三轮（§18）把判据换成 `curlAvg + asym` 之后，握拳能稳定出星爆，但**捏取开始漏判**，用户反馈「捏取的动作再优化一下，还是会和握拳有冲突」。真机测试台截图（1908×944）读数：

| 量 | 值 | 落到哪 |
| --- | --- | --- |
| `mask` | `01111` | 拇指被算作伸开，四指全收 |
| `pinchRatio` | 0.223（`d48` 0.0588 / `palmScale` 0.2600） | 手指确实够近 |
| `indexUp` | true | 2D 版判定说食指伸着 |
| `curlAvg` | 0.610 | 低于 `curlFist 0.85`，像拳头 |
| `asym` | **+0.196** | 卡在 `asymFist 0.18` 与 `asymPinch 0.22` 之间 |
| `fistLike` / `pinching` | false / false | **两个都不成立 → 这一帧什么都没发生** |

`asym` 的死区只有 0.04 宽，真机捏取恰好掉进去：捏松一点不进捏取，捏紧一点 `asym < 0.18` 又被判成握拳，于是「捏取和握拳打架」。

### 19.2 为什么 `asym` 不可靠

```
asym = curl[0] - mean(curl[1..3])，其中 curl[i] = dist3(指尖, lm[9]) / palmScale
```

`curlShape()` 用的 `dist3()` 把 z 也换算进来（`(a.z-b.z)*AR`）。MediaPipe 的 z 是单目深度估计，噪声远大于 x/y；同一个捏取姿势在 fixture 上给 +0.285（§18.5），真机上只给 +0.196。**把带 z 的量当主判据，余量会被透视噪声吃光。**

### 19.3 新判据：`indexOut()`（纯 2D）

```js
/* 食指相对掌指关节向外伸出多少（纯 2D，掌心宽归一化）：
   张手 / 捏取时手指伸出去 → 指尖比 MCP 更远离手腕 → 明显正值；
   握拳时手指卷回掌心 → 指尖比 MCP 更靠近手腕 → 负值。
   刻意不用 z：单目深度噪声比 x/y 大一个量级。 */
static indexOut(lm, palmScale) {
  return (GestureClassifier.dist(lm[8], lm[0]) - GestureClassifier.dist(lm[5], lm[0])) / palmScale;
}
```

物理含义直白：**食指指尖比掌指关节离手腕更远多少**。握拳时指尖缩回，差值为负；捏取和张手时指尖外伸，差值为正。

### 19.4 实测分离度（IMAGE 模式，`numHands 2`，`minConfidence 0.3`，长边 ≤1280）

| fixture | 尺寸 | `palmScale` | `pinchRatio` | **`idxOut`** | `idxOut3d` | `curlAvg` | `asym` | score |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 真机捏取 pinch2 | 921×534 | 0.263 | 0.223 | **+0.481** | +0.497 | 0.641 | 0.215 | 1.00 |
| 真机捏取 pinch1 | 922×526 | 0.209 | 0.197 | **+0.488** | 0.520 | 0.553 | 0.314 | 0.99 |
| 真机握拳 fist1 | 934×548 | 0.334 | 0.242 | **−0.297** | −0.130 | 0.581 | 0.007 | 1.00 |
| 合成握拳 fistS | 960×1280 | — | — | **−0.235** | −0.001 | 0.346 | 0.143 | — |
| 合成张手 palmS | 960×1280 | — | 1.492 | **+0.878** | — | 1.239 | −0.080 | — |

握拳 ≤ −0.235、捏取 ≥ +0.481，间隙 **0.72**。取 `idxOutPinch 0.35`（对捏取 3.4 倍余量）与 `idxOutFist 0.10`（对握拳 1.4 倍余量），中间留 0.25 的缓冲带——落在缓冲带里既不算捏取也不算握拳，宁可不动也不误触。

> 表里三张真机截图都含有**第二只手**（搭在键盘上）：`palmScale 0.100 / pinchRatio 1.771 / idxOut 1.327 / curlAvg 1.267`。`numHands: 2` 时必须先紧裁掉，否则会取错手，读数完全不可信。

### 19.5 主页面落地（`index.html`）

CONFIG（约 4755 行，删掉 `asymPinch` / `asymFist`）：

```js
  /* 拳/捏分离（v3）：看食指伸出去多少，不看四指掩码（三路径互相矛盾）也不吃 z 噪声。
     实测：握拳 −0.22 ~ −0.31，捏取 +0.47 ~ +0.52，张手 +0.84。 */
  idxOutPinch: 0.35,             // 食指外伸 ≥ 此值才算「伸出去」（对捏取 3.4 倍余量）
  idxOutFist: 0.10,              // < 此值才算卷回来（对握拳 1.4 倍余量）
```

`classify()`：

```js
const idxOut = GestureClassifier.indexOut(lm, palmScale);
const pinchLike = pinchRatio < CONFIG.pinchExit && idxOut >= CONFIG.idxOutPinch;
if (pinchLike) pinchGuardUntil = now + CONFIG.pinchGuardMs;
const pinchGuard = now < pinchGuardUntil;
const fistLike = curlAvg < CONFIG.curlFist && idxOut < CONFIG.idxOutFist;
```

`publishPointer()`（约 5232 行）：

```js
const idxOut   = GestureClassifier.indexOut(lm, palm);
const pinchNow = ratio < CONFIG.pinchEnter && idxOut >= CONFIG.idxOutPinch;
const pinchOff = ratio > CONFIG.pinchExit || idxOut < CONFIG.idxOutPinch * 0.6;
```

`curlAvg / asym` 保留，但只做测试台读数；`indexExtended()` 同理保留不参与判定。

### 19.6 距离阈值放宽

| 参数 | 旧 | 新 | 理由 |
| --- | --- | --- | --- |
| `pinchEnter` | 0.46 | **0.55** | 距离只做粗筛，形状由 `idxOut` 把关；真机捏取实测 0.197–0.246，放宽后松一点的捏法也能进 |
| `pinchExit` | 0.78 | **0.85** | 滞回带同步放宽，避免「捏住不放但手抖」反复开合 |

副作用可控：捏住后手半开（`ratio ≈ 0.6`）仍算捏住，要 `ratio > 0.85` 或 `idxOut < 0.21` 才松开——与「捏住不放」的操作习惯一致。真正挡住「握拳被当成捏取」的是 `idxOut < 0.10`。

### 19.7 GPU 委托在本页面会静默失效（本轮最耗时的坑）

- **症状**：页面里 `mask` 恒为空串、`gp-fps` 恒空、`window.__luminaGesture` 恒为 `null`（走 `preview.reset()` 的「未检测到手」分支），但**同一个 fixture 在测试台 IMAGE 模式下正常检出**，且 `video` 元素确有画面（中心像素 RGB 187,149,141）。
- **根因**：主页面自身在跑 52,000 粒子的 WebGL2，MediaPipe 的 GPU delegate 与它抢同一个 GPU 进程；`detect()` 返回空数组，**不抛异常、不告警**。
- **修法**（`index.html` 约 5180 行）：

```js
baseOptions: {
  modelAssetPath: MODEL,
  /* 必须显式用 CPU：本页面在跑 52k 粒子的 WebGL2，GPU delegate 会和它抢
     同一个 GPU 进程，detect() 静默返回空结果（不报错、不打日志），
     表现为「检测不到手」。CPU 委托实测 10–13 fps，足够 66 ms 间隔使用。 */
  delegate: "CPU",
},
```

改完立即检出（`mask 01111`），实测 10–13 fps、0 console 错误。

> 教训：`detect()` 返回空数组不等于「画面里没有手」，页面越重越要先怀疑 delegate。

### 19.8 帧数阈值全部改成毫秒

检测帧率在 **6–15 Hz** 之间浮动（取决于机器负载与 delegate），按帧数算「保持时间」会随机器漂移：同一份 `fist >= 4 帧`，15 Hz 下是 270 ms，7 Hz 下变成 570 ms。

| CONFIG | 旧 | 新 |
| --- | --- | --- |
| `pinchFrames: 2` | 帧数 | 删掉，改 `pinchHoldMs: 130` |
| `fist >= 4` | 帧数 | `fistHoldMs: 260` |
| `peace >= 6` | 帧数 | `peaceHoldMs: 380` |

`hold` 存的不再是帧数，而是**这一手势从哪一刻开始的**时间戳（`0` 表示不成立）：

```js
/* hold 存的是「这一手势从哪一刻开始的」，不是帧数：检测帧率在 6~15 Hz 之间浮动，
   按帧数算时间会让慢机器上的握拳多等一倍。0 表示当前不成立。 */
this.hold.fist  = (fistLike && !pinchGuard) ? (this.hold.fist || now) : 0;
this.hold.peace = (four === "1100" && !pinchGuard) ? (this.hold.peace || now) : 0;
```

```js
else if (this.hold.fist && now - this.hold.fist >= CONFIG.fistHoldMs) gesture = "fist";
else if (this.hold.peace && now - this.hold.peace >= CONFIG.peaceHoldMs) gesture = "peace";
```

捏取同理：

```js
let pinchSince = 0;                       // 之前是 let pinchFrames = 0;
if (pinchNow) { if (!pinchSince) pinchSince = now; }
else if (pinchOff) { pinchSince = 0; pinchHeld = false; }
if (!pinchHeld && pinchSince && now - pinchSince >= CONFIG.pinchHoldMs) pinchHeld = true;
```

### 19.9 mock 摄像头回归（五段序列 + 礼盒闭环）

序列：`palm 2.6s → pinch2 3.2s → fist1 3.2s → pinch1 3.2s → palm 2.6s`，hook `engine.ignite / launchGrandSalvo / toggleScatter / cycleTheme` 计数。

| 段 | `mask` | `pinchRatio` | `pinching` | 触发 | 判定 |
| --- | --- | --- | --- | --- | --- |
| palm | `11111` | 1.029 | false | `ignite 1` | ✓ 点亮一次 |
| pinch2 | `01111` | 0.246 | **true** | 无 | ✓ 只捏取，不点亮 |
| fist1 | `01111` | 0.212 | **false** | `scatter 1` | ✓ 出星爆（**与捏取 mask 完全相同，证明掩码不可判**） |
| pinch1 | `01111` | 0.209 | **true** | 无 | ✓ |
| palm 二轮 | `11111` | 1.029 | false | `salvo 1` | ✓ 已点亮时改齐射 |

礼盒闭环（用 `__luminaGifts._debug()` 的 `items[].sx/sy` + `nx/ny` 梯度解出瞄准偏移，实测 `dnx/dsx ≈ −1.0`、`dny/dsy ≈ +1.33`，映射 `gx = innerWidth*(0.5+(nx-0.5)*1.8)`）：`.gift-cursor.is-hot = true` → 捏合 → `action: close`（上一轮已开）→ 手离开再回 → `action: open`、`modalOpen: true`。截图 `dsh-workspace/.tmp-shot-open.png`。

0 console 错误；`node --check` 通过（抽出 module script 单独校验）。

### 19.10 测试台同步与两个坑

同步项（`gesture-lab.html`，885 行）：CFG 换成 `idxOutPinch 0.35 / idxOutFist 0.10`、新增 `indexOut()`、读数表加「食指外伸 idxOut 拳/捏主判据」行、`asym` 标注「仅参考」、预设的握拳改按 `fistLike` 判、`PARAM_ROWS` 换成两项 idxOut、`t-enter` 标签同步 0.55。

- **坑一：块注释漏闭合 → `fps` 恒 0、读数全 `—`**。`consume()` 里新加的块注释少写结尾，把后面 `const pinching / fistLike / four / gesture` 整段吞进注释；`const m = {… pinching …}` 抛 `ReferenceError`，被 `detectOnce()` 的 `try/catch` 吞掉，只剩 `log('detect 失败')`。表现极具迷惑性：模型 chip 仍是「模型就绪」、图片也正常载入（`#ghost` 画布尺寸正确），就是没有读数。**排查顺序：先看 `fps` chip，恒 0 且无读数 → 直接怀疑异常被 catch 吞了。**
- **坑二：`?img=` 早于模型就绪**。`img.onload` 里 `if (landmarker) detectOnce()`，若图片在 `boot()` 完成前就载入（本地缓存命中很快），这一次检测被跳过且不会重试；现在的 `loop()` 只要 `source !== 'none'` 且距上次检测 ≥ `detectIntervalMs` 就会持续检测，因此图片模式也能自动补上。

修完实测：pinch2 `idxOut +0.469 / pinching true / open_palm 已抑制`；fist1 `idxOut −0.316 / fistLike true / pinching false`；palmS `idxOut +0.839 / curlAvg 0.916`；15 fps、「参数一致」、「模型就绪」。

### 19.11 回退带与注意事项

| 参数 | 安全区间 | 调低 / 调高的后果 |
| --- | --- | --- |
| `idxOutPinch` | 0.28 – 0.42 | 低 → 更容易判捏取（可能把半握算进来）；高 → 捏不出来 |
| `idxOutFist` | 0.06 – 0.16 | 高 → 食指稍伸也算拳（捏取开头的帧会被算成拳）；低 → 握拳不出星爆 |
| `pinchEnter` | 0.50 – 0.60 | 必须显著小于 `pinchExit`，否则没有滞回、开合抖动 |
| `pinchExit` | 0.80 – 0.92 | 高 → 手要张很开才算松开；低 → 捏住时手一抖就断 |
| `pinchHoldMs` | 100 – 180 | 低 → 单帧抖动误触；高 → 捏一下没反应 |
| `fistHoldMs` | 220 – 300 | 同上 |
| `peaceHoldMs` | 320 – 450 | 同上 |

- 握拳仍需「停住」约 0.26 s；捏取 0.13 s 即可，但拇指食指必须真靠近（`pinchRatio < 0.55`）。
- `indexExtended()` 与 `curlShape().asym` 仍保留在代码里，只做调试对照，不参与任何判定。
- 双手仍只取第一只（`numHands: 1`）；截图/测试时画面里若出现第二只手，必须紧裁。

---

## 20. 新增「比心」手势：拇指食指交叉 vs 相对捏合（2026-12-03 第五轮）

### 20.1 现象

用户对着摄像头做「手指比心」（拇指与食指尖交叉成心形），测试台读数全部是 `—`，左上角显示「未检测到手」：

| 读数 | 值 |
| --- | --- |
| mask | 空 |
| pinchRatio | — |
| gesture | 未检测到手 |

### 20.2 先分清「判不出来」和「根本没有关键点」

把那张截图丢进探针页走 IMAGE 模式（`numHands: 2`、`minConfidence 0.3`、长边 1280），返回 `none: true`——**MediaPipe 一只手都没检出**，不是判定逻辑的问题。原因有两个，都是取景问题：

1. 掌根（手腕）出画：截图里手掌下半截在画面外，21 点模型需要完整手掌才稳定出点；
2. 手贴镜头：手掌占画面过大，指尖被裁。

补边（pad 25 / pad 60）也救不回来，因为缺的是掌根不是边距。**结论：比心可以识别，但前提是手掌完整入画**，这一点必须先跟用户讲清楚，否则会被当成「识别不出来」。

### 20.3 比心与捏取的几何差别

两者都是「拇指食指尖靠近」，`pinchRatio = d(4,8)/palmScale` 都很小，光看距离必然混淆。区别在指尖的相对位置：

- **捏取**：食指尖越过拇指尖，落在拇指之外 → `d(8,3) / d(4,3) > 1`
- **比心**：食指尖压在拇指 IP(3) 到指尖(4) 这一段上 → `d(8,3) / d(4,3) < 1`

```js
static fingerHeart(lm, palmScale) {
  const d48 = GestureClassifier.dist(lm[4], lm[8]);
  const d43 = GestureClassifier.dist(lm[4], lm[3]) || 1e-6;
  const d83 = GestureClassifier.dist(lm[8], lm[3]);
  return { ratio: d48 / palmScale, toBase: d83 / d43 };
}
```

纯 2D（`dist()` 内部只把 x 乘 `AR`），不吃 z——第四轮已经证明 z 在真机上不可靠。

### 20.4 落地位置（`index.html`）

| 位置 | 改动 |
| --- | --- |
| CONFIG（约 4756 行后） | `heartHoldMs: 300` / `heartPinchRatio: 0.13` / `heartToBase: 1.20` |
| `HIT_MS` | `finger_heart: 1600` |
| `GESTURE_LABEL` | `finger_heart: "比心 · 爱心烟花"` |
| 新增 `GESTURE_KEY` | `{ open_palm:"palm", fist:"fist", peace:"peace", finger_heart:"heart" }` |
| 构造 | `this.hold = { fist: 0, peace: 0, heart: 0 }`；`this.cooldown = { palm:0, fist:0, peace:0, heart:0 }` |
| `classify()` | `heartLike = ratio < heartPinchRatio && toBase < heartToBase && idxOut > -0.05`；`this.hold.heart` 存起始时间戳（与 fist/peace 同款毫秒去抖） |
| 优先级 | `if (hold.heart && now - hold.heart >= heartHoldMs) gesture = "finger_heart";` 排在最前，张手/拳/剪刀依次让位 |
| 冷却键 | `const gk = GESTURE_KEY[gesture]; cd[gk] = now + (HIT_MS[gesture] \|\| 1200)` —— 手势名与冷却键不再同名 |
| `bind()` | `case "finger_heart": if (!engine.ignited) engine.ignite(); engine.launchFirework(0.6, 5.35, -2.6, "heart", [1.75, 0.24, 0.56]); break;` |
| `publishPointer()` | `pinchNow` 增加 `&& !heartNow`，否则比心会顺手把光标捏一下、可能误开礼盒 |

`heartLike` 刻意**不吃 `pinchGuard`**：比心本身就是「拇指食指靠近」，加 guard 会互相抵消。

`launchFirework(x, y, z, kind, palette)` 是引擎既有接口，`kind = "heart"` 早已实现（粒子按心形采样），所以这里只是换了触发源。

### 20.5 fixture 分离（IMAGE 模式 / CPU 委托）

| fixture | `d48/palmScale` | `d(8,3)/d(4,3)` | `idxOut` | 判定 |
| --- | --- | --- | --- | --- |
| 合成比心 1872×1248 | **0.04** | **0.90** | +0.439 | `finger_heart` |
| 真机捏取 922×526 | 0.20 | **1.65** | +0.443 | 捏取 |
| 真机握拳 934×548 | 0.25 | 1.83 | −0.302 | 握拳 |
| 合成张手 1086×1448 | 0.99 | 4.60 | +0.838 | 张开手掌 |

`toBase` 在比心（0.90）与捏取（1.65）之间留了 0.75 的间隙，阈值取 1.20 两侧各有 30% / 27% 余量；`idxOut > -0.05` 只是把拳头挡在门外（拳头 `toBase` 也在 1.8 左右，不加这条不会误判，但加了更稳）。

### 20.6 mock 摄像头回归

序列：比心 2.6 s → 捏取 2.6 s → 握拳 3.2 s → 张手 2.6 s，采样 `window.__luminaGesture.gesture / pinching`：

| 段 | 结果 |
| --- | --- |
| 比心 | `gesture: finger_heart`（5959 ms）、`pinching: false`、`ignite: 1` |
| 捏取 | `pinching: true`（9105 ms），未触发比心 |
| 握拳 | `gesture: fist`（13430 ms）、`scatter: 1` |
| 张手 | `gesture: open_palm`（17031 ms）、`salvo: 1` |

四路互不串，0 console 错误。截图见 `gesture-heart-firework.png`（比心触发的爱心烟花）。

> 计数不能用 hook `engine.launchFirework`——引擎自身的开场烟花也会走这个函数（张手段曾把计数从 1 刷到 6）。要采样 `__luminaGesture.gesture` 的状态变化。

### 20.7 测试台同步（`gesture-lab.html`）

- `CFG` 增 `heartPinchRatio: 0.13` / `heartToBase: 1.20`；`PARAM_ROWS` 同步两项，启动时与主页比对
- 新增 `fingerHeart(lm, palmScale)`；读数表增「比心 贴合 / 交叉」「判定 fingerHeart」两行，`heartLike` 为真时标注「交叉成心」，只贴合不交叉时提示「更像捏取」
- `hold.heart >= 5`（≈330 ms @15 Hz）判定，与主页 `heartHoldMs 300` 对齐；手势名与主页一致取 `finger_heart`
- 预设增「比心」项，`dots` 显示 `d(8,3)/d(4,3) < 1.2`
- `pinching` 增加 `&& !heartLike`，与主页同一规则

**两个新坑**：

1. **GPU delegate 第二次静默失效**：同一张比心图，`cpu960 / cpu1280` 各检出 1 只手，`gpu960 / gpu1280` 都是 0，且不报错。测试台原先写死 `delegate: 'GPU'`，于是比心图恒显示「未检测到手」。已改成 `CPU`（与主页一致）。
2. **长边 640 太小**：截图里手常常只占画面一角，缩到 640 后直接检不出。改成 960，并把 `minHandDetectionConfidence / minTrackingConfidence` 从 0.6 降到 0.3——测试台是诊断工具，不该复现主页那层保守门槛。

四夹具在测试台上的实测（图片模式 4–5 fps）：

| 图 | 读数 | 手势 |
| --- | --- | --- |
| 比心 | `0.052 / 0.89`，`fingerHeart true` | 比心 |
| 捏取 | `0.200 / 1.65`，`false` | 捏取（`pinching true`） |
| 握拳 | `0.250 / 1.82`，`false` | 握拳 |
| 张手 | `0.998 / 4.54`，`false` | 张开手掌 |

### 20.8 限制与回退

- **手掌必须完整入画**（掌根 + 五指），否则 MediaPipe 直接不出点，任何判据都无从下手。对着镜头做比心时要离远一点，让手腕也进画面。
- 比心需保持约 0.3 s；触发后冷却 1.6 s，避免连发。
- 比心与捏取只差「交叉 / 越过」，手型介于两者之间时会飘，属正常；`toBase` 是最有效的旋钮。
- 回退带：

| 参数 | 安全区间 | 说明 |
| --- | --- | --- |
| `heartPinchRatio` | 0.09 – 0.16 | 高 → 指尖离得稍远也算比心（可能吃进松捏取）；低 → 必须贴紧 |
| `heartToBase` | 1.05 – 1.45 | 高 → 更容易判比心（食指越过一点也算）；低 → 只认标准交叉 |
| `heartHoldMs` | 240 – 380 | 与 `fistHoldMs` 同量级，低易抖、高要等 |
