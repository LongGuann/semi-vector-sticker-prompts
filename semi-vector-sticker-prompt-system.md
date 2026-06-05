# 半矢量透明底角色贴图 · ChatGPT Images 2.0 / 4o Image Generation 提示词体系

> 目标：从角色立绘提取元素 / 从零生成，产出可直接在 PS 中使用的透明底 PNG 贴图
> 风格锚点：**潮流插画风 × 扁平 Live2D 风** → 干净利落的线条 + 清晰色块 + 保留体积感的半矢量质感
> 生图引擎：**ChatGPT Images 2.0 / 4o Image Generation** → 最新一代多模态图像生成系统，支持透明背景渲染与风格上下文保持

---

## 目录

1. [核心原则](#1-核心原则)
2. [工作流总览](#2-工作流总览)
3. [Prompt 模版体系](#3-prompt-模版体系)
   - [3A · 从零生成角色贴图素材包](#3a-从零生成角色贴图素材包)
   - [3B · 从已有立绘提取元素](#3b-从已有立绘提取元素)
   - [3C · 角色图标/徽标](#3c-角色图标徽标)
   - [3D · 剪影 & 色块印象提取](#3d-剪影--色块印象提取)
4. [风格定调 Prompt](#4-风格定调-prompt)
5. [保持批次一致性的调参技巧](#5-保持批次一致性的调参技巧)
6. [生图后 PS 处理速查](#6-生图后-ps-处理速查)
7. [完整工作流示例](#7-完整工作流示例)

---

## 1. 核心原则

| 原则 | 说明 |
|------|------|
| **半矢量感** | 线条干净（无杂笔触），色块平涂 + 少量明暗体积渐变色，边缘不羽化 |
| **透明底** | 所有输出必须强调纯透明背景（transparent background / isolated on transparent / no bg） |
| **部件隔离** | 每个元素单独输出，避免元素间重叠粘连 |
| **流程化** | 同一角色的所有贴图在同一次对话中生成，利用 ChatGPT Images 2.0 的上下文保持风格一致 |
| **PS 友好** | 去底干净、边缘硬朗，无需二次抠图即可拖入使用 |

---

## 2. 工作流总览

```
┌─────────────────────────────────────────┐
│            STEP 0 · 风格定调              │
│  给 ChatGPT Images 2.0 / 4o Image Generation 注入风格参考和审美约束 │
│  用一次对话→保持上下文，后续所有生成风格一致   │
└────────────────┬────────────────────────┘
                 ▼
┌─────────────────────────────────────────┐
│         STEP 1 · 角色基模建立              │
│  从零 → 角色设定描述                       │
│  从已有 → 上传立绘图 + 要求分析角色元素       │
└────────────────┬────────────────────────┘
                 ▼
┌─────────────────────────────────────────┐
│         STEP 2 · 批量元素生成              │
│  A. 全身/半身去底立绘（主贴图）              │
│  B. 部件拆分布局（一张图展示所有拆分部件）     │
│  C. 逐个部件单独输出（发型 / 面部 / 服饰…）   │
│  D. 图标级简练表达                          │
│  E. 剪影 / 色块 / 印象元素                   │
└────────────────┬────────────────────────┘
                 ▼
┌─────────────────────────────────────────┐
│         STEP 3 · PS 后期处理              │
│  微调位置 / 大小 / 叠加文字 / 效果          │
└─────────────────────────────────────────┘
```

---

## 3. Prompt 模版体系

### 3A · 从零生成角色贴图素材包

#### 3A-1 ⚡ 角色基础形象（全身去底 PNG）

```
Create a full-body character illustration in a clean semi-vector flat illustration style, trending Chinese-Korean game art aesthetic with clear bold outlines and flat color blocks with minimal soft shading.

Character description:
- [性别/年龄/体型]
- [发型/发色]
- [面部特征/表情]
- [服装描述]
- [标志性配饰/武器]
- [主色调：列举 2-4 个核心色]
- [气质关键词]

Technical requirements:
- Pure transparent background (no background, no floor, no shadow underneath)
- The character must be fully contained in frame (head to toe visible)
- Clean exterior outlines with slightly thicker strokes
- Color-block shading style (flat base + 1-2 tone shadow, no airbrush)
- Centered composition, slight dynamic pose
- Output as a clean PNG-ready image — the character edge must be easily selectable
- No text, no watermarks, no logos
```

#### 3A-2 ⚡ 部件拆分布局（参考索引图）

```
Create a layout sheet showing ALL the detachable visual elements of the character described above, arranged in a clean grid on a pure transparent background.

Elements to show:
1. Hairstyle (front view, as a separate piece)
2. Face with main expression
3. Top/Jacket as a separate clothing piece
4. Bottoms/Skirt as a separate clothing piece
5. Main accessory/weapon
6. Shoes

Style constraints:
- Semi-vector, flat color blocks, clear outlines
- Each element separated by generous spacing
- Elements arranged in a 2-column or 3-column grid
- Each element is a standalone cutout — no overlapping
- Pure transparent background (only the elements visible)
- Label each element with small text beneath it in [Chinese]

Use the exact same color palette and styling from the full-body version above.
```

#### 3A-3 ⚡ 单个部件输出（逐个生成）

对于上一步布局图中的每个部件，逐个生成独立贴图：

```
Now generate ONLY the [部件名称] as a standalone PNG sticker.

- Same semi-vector flat style and exact same color palette
- Pure transparent background
- Centered in frame, properly cropped around the element
- Clean outer edge with no stray pixels
- Slightly thicker outline on the exterior edge
- Resolution suitable for direct use in Photoshop (at least 512x512 area)
- No text, no watermark, no label
```

> 逐个生成的好处：ChatGPT Images 2.0 对单元素输出质量远高于密集布局图，去底也更干净。

---

### 3B · 从已有立绘提取元素

#### 3B-1 ⚡ 上传立绘 → 分析角色元素

```
I've uploaded a character portrait/illustration. Please analyze it and extract the following character design information:

1. Color palette — list the 3-6 main colors (hex or name)
2. Hairstyle and hair color
3. Key visual features of the face
4. Clothing structure (layers, main garments)
5. Signature accessories / props / weapons
6. Overall silhouette shape (compact / flowing / bulky…)
7. Best angle for sticker extraction (front view preferred, or 3/4 view)

After analysis, confirm that you understand the "semi-vector flat illustration / trendy game art style" — clean bold outlines, flat color blocks, minimal soft shading — and are ready to recreate this character's elements in that style.
```

#### 3B-2 ⚡ 提取元素 → 半矢量翻新

```
Based on the uploaded character, create a semi-vector restyled version as a transparent PNG:

Style conversion:
- Convert the original art into a clean semi-vector flat illustration style
- Clear bold outlines (thicker trace lines along the exterior silhouette)
- Flat base color blocks with 1-2 tone shadow volumes (no gradient, no airbrush)
- Simplify details — keep only the essential visual information
- Smooth, clean curves — no texture brushes or rough edges

Layout:
- [全身 / 半身 / 仅头部] view
- Centered composition
- Character in a gentle dynamic standing pose (for full body)
- [表情参考：默认 / 微笑 / 战斗…]

Technical:
- Pure transparent background, absolutely no background elements
- The character edge must be crisp and clean for easy selection in Photoshop
- No shadows on the ground
- No text, no watermarks
```

#### 3B-3 ⚡ 拆件提取

在完成 3B-1 分析 + 3B-2 翻新全身后，参考 3A-2 / 3A-3 的方式逐部件提取。

额外技巧：使用 **"layer separation" 表述** 获得类似 Live2D 分层的效果：

```
Create a "layer separation" view of the character's [头部 / 发 / 上衣 / 下装 / 配件].

Visual style: same semi-vector flat style as above, matching the color palette exactly.

Separate the element as if it's a game asset sprite sheet cutout:
- The element should be shown as a flat, standalone piece
- Slight drop shadow can be added beneath to show depth (but NO background)
- The connection edge (e.g. neck base for head) should be straight/clean as if it plugs into the body
- Pure transparent background
```

> 这个 "plugs into the body" 的表述非常关键——ChatGPT Images 2.0 / 4o Image Generation 理解游戏资产切分逻辑，会产出去底更干净的部件。

---

### 3C · 角色图标 / 徽标

#### 3C-1 ⚡ 角色头像图标

```
Create a character portrait icon / avatar in semi-vector flat style.

- Frame: tightly cropped around the head and shoulders (like a social avatar)
- Semi-vector illustration style — clean lines, flat color blocks
- [表情]
- [如果有标志性头饰/帽子也包含]
- Background: pure transparent
- The icon should have a slight rounded-corner feel to the silhouette (organic but neat)
- Resolution: at least 800x800 px effective area
- No text, no watermark
```

#### 3C-2 ⚡ 标志性视觉符号 / Logo 级简化

```
Create a minimalist icon / visual symbol that represents this character, in a semi-vector flat graphic style.

Reduce the character to its MOST iconic visual signature:
- [核心视觉元素1]
- [核心视觉元素2]
- [核心色 2-3 色]

Style constraints:
- Flat vector illustration style, simplified to logo-level abstraction
- Clean geometric shapes mixed with organic curves
- Thick consistent outlines (2-3px visual weight)
- Pure transparent background
- The symbol should be recognizable as this character at a glance
- Compact composition, square-friendly aspect ratio
- One single unified shape (not a scattered composition)
```

> 这个非常适合做水印 / 角标 / 头像 / 印章效果。

---

### 3D · 剪影 & 色块印象提取

#### 3D-1 ⚡ 纯色剪影（Silhouette）

```
Create a solid black silhouette of the character's full body, as a transparent PNG.

- Solid black (#000000) fill, no interior details whatsoever
- The silhouette must accurately reflect the character's distinctive outline shape
- [包含 / 不包含] signature weapon/accessory in the silhouette
- Pure transparent background
- Centered in frame, full body from head to toe
- The exterior edge should be clean with slight anti-aliasing (no jagged pixels)
- This will be used as a graphic element, so the silhouette proportion should be aesthetically pleasing
```

> PS 技巧：用这个剪影叠在渐变映射上，可以快速做出各种氛围版本。

#### 3D-2 ⚡ 色块印象板（Color Palette Abstract）

```
Create an abstract color composition that captures the character's visual essence using only color blocks and shapes.

- Use ONLY the character's core color palette: [色1], [色2], [色3], [色4]
- Abstract geometric / organic shape composition
- No character details, no face, no recognizable features — pure color & shape
- Semi-vector style: clean edges, flat color blocks, some overlapping
- Composition should feel like it "belongs" to this character
- Pure transparent background
- Square aspect ratio (1:1)
- This is essentially a "color mood board" as a graphic element
```

> 用于 PPT 背景、视频包装、封面装饰。把角色色彩语言视觉化。

#### 3D-3 ⚡ 骨骼线 / 动态线提取（Gesture Line）

```
Create a minimal gesture line drawing of the character's pose.

- Pure white lines on transparent background
- Only the essential gesture lines: spine angle, limb flow, head tilt
- Inspired by fashion illustration gesture sketches — elegant continuous lines
- No facial features, no clothing details — pure dynamic form
- The line weight should vary slightly (thicker at structural points, thinner at extremities)
- Elegant, artistic, minimal
- Centered in frame
```

> 适合做排版装饰线、名片设计元素、动态叠层。

---

## 4. 风格定调 Prompt

在每次新对话开始时，先用以下 prompt "校准" ChatGPT Images 2.0 / 4o Image Generation 的视觉审美：

```
I want you to generate images in a specific visual style. Before I send the actual generation request, please internalize the following style guide:

━━ STYLE REFERENCE ━━
Name: "Semi-Vector Flat Illustration / Trendy Game Art"
Vibe: Clean, modern, game-asset-ready

VISUAL RULES:
1. OUTLINES: Clean, slightly thicker exterior lines (2-3px equivalent), thinner interior detail lines
2. COLOR: Flat base color with exactly ONE shade of soft shadow per area — no gradient blends, no airbrush, no cell-shading hard binary shadow
3. TEXTURE: Zero texture. No brush strokes, no paper grain, no noise
4. EDGES: Hard-edged selection-friendly edges (not feathered)
5. PROPORTION: Stylized but anatomically readable — [日系九头身 / 中等比例 / Q版] proportions
6. PALETTE: Restrained — no more than 6 colors per element

ALWAYS:
- Transparent background unless specified otherwise
- Centered composition
- Enough padding around the element

NEVER:
- Add backgrounds, gradients-as-background, or environmental context
- Add text, watermarks, logos
- Use airbrush or soft brushes
- Let elements touch the edge of the frame

Confirm you understand this style guide by replying "STYLE LOCKED" — then I'll start sending generation requests.
```

等待 GPT 回复 "STYLE LOCKED" 后，后续同一个对话内的所有生图请求都会自动沿用这套视觉约束。

---

## 5. 保持批次一致性的调参技巧

| 痛点 | 解决方案 |
|------|----------|
| 同角色两张图风格/配色不一致 | 在一次对话中完成所有生成；每次请求前用中文/英文描述 "same style and palette as the previous image" |
| 部件大小不一致 | 指定统一占框比 e.g. "the element should occupy approximately 60% of the frame" |
| 去底不干净 | 在 prompt 末尾强调 "absolutely no background — if there is any background, the output is useless" |
| 线条粗细跳跃 | 锁定描述 "exterior outline ~2px, interior lines ~1px, consistent stroke weight throughout" |
| 连续生图后逐渐偏离 | 重发一次风格定调 prompt 拉回，或新开对话重新定调 |
| 部件拼接处不齐 | 用 "the bottom edge of the head should be a clean horizontal cut (as if it plugs into a body)" 这类描述 |

---

## 6. 生图后 PS 处理速查

ChatGPT Images 2.0 / 4o Image Generation 的输出已接近成品，但以下情况建议进 PS 微调：

| 情况 | 处理方法 |
|------|----------|
| 边缘有残留像素/光晕 | 图层 → 修边 → 去边（1-2px）/ 用「色彩范围」选中 transparent 区域 refine edge |
| 色块不匀 | 用魔棒选中色块区域 → 填充纯色（取色自色板） |
| 线条断线 | 用画笔手动补线，或直接用「阈值」调整层提取线条重描 |
| 需要统一加描边 | 图层样式 → 描边 → 外部 2-3px → 颜色统一（黑或主色） |
| 批量调色 | 所有贴图放入同一组 → 加「色相/饱和度」或「渐变映射」调整层 → 剪切到组 |
| 转 PS 笔刷 | 剪影/线稿 → 编辑 → 定义画笔预设 |
| 做 Live2D 分层 | 部件单独一个 PSD 文件，每个部件一个图层，命名规范：`layer_部件名` |

---

## 7. 完整工作流示例

### 场景：从零为「花木兰」创作一套贴图素材包

```
对话流程：

[1] 风格定调 prompt → 得到 "STYLE LOCKED"

[2] 3A-1 全身生成 →
    "Create a full-body character... Female warrior, long black hair tied in a high ponytail,
     red and gold armor, jade pendant, determined expression, dominant colors: red (#C41E3A),
     gold (#FFD700), jade green (#2E8B57), black (#1A1A1A)..."

[3] 3A-2 部件拆分布局 →
    (保持上下文) "Now create a layout sheet showing all detachable elements..."

[4] 逐个 3A-3 →
    "Now generate ONLY the high ponytail hairstyle as a standalone PNG sticker..."

[5] 逐个生成其他部件

[6] 3C-1 头像图标 →
    "Create a character portrait icon tightly cropped head and shoulders..."

[7] 3C-2 Logo 级简化 →
    "Create a minimalist icon... a crescent blade silhouette combined with a jade pendant shape..."

[8] 3D-1 剪影 →
    "Create a solid black silhouette of the full body..."

[9] 3D-2 色块印象 →
    "Create an abstract color composition using only #C41E3A, #FFD700, #2E8B57, #1A1A1A..."
```

### 场景：从已有的角色立绘提取

```
[1] 上传立绘 → 发送 3B-1 分析 prompt

[2] 根据分析结果，确认配色和元素清单

[3] 3B-2 半矢量翻新 → 获得整身去底版

[4] 参考 3A 系列逐件提取部件

[5] 3C 系列做图标和 Logo

[6] 3D 系列做剪影和色块印象
```

---

## 附录：推荐 Prompt 术语中英对照表

| 中文意图 | 英文关键词（直接放入 prompt） |
|----------|-----------------------------|
| 透明底 | transparent background, isolated on transparent, no background |
| 半矢量 | semi-vector, flat illustration, vector-like, clean vector aesthetic |
| 部件独立 | standalone element, separate piece, detachable part |
| 游戏资产 | game asset, sprite sheet style, character piece |
| 可选中 | easily selectable in Photoshop, clean edge, hard edge |
| 统一风格 | same style as above, consistent with previous, style-locked |
| 无阴影 | no shadows, no ground shadow, flat lighting |
| 去底干净 | no background bleeding, clean cutout |

---

> **使用建议**：将本文档保存为与 ChatGPT Images 2.0 对话时的参考底本。新项目开始时，复制对应场景的 prompt 按需填入角色参数即可。
