# semi-vector-sticker-prompts

半矢量透明底角色贴图生成提示词体系 — 针对 ChatGPT Images 2.0 / 4o Image Generation 的完整 Prompt 模版技能包。

---

## 简介

从角色立绘提取元素或从零生成半矢量风格透明底贴图，产出可直接在 Photoshop 中使用的 PNG 素材。本仓库包含一整套可流程化复刻的提示词模版，覆盖角色全身立绘、部件拆分、图标徽标、剪影色块等多种贴图类型。

---

## 内容

| 文件 | 说明 |
|------|------|
| `semi-vector-sticker-prompts.skill` | Cowork 技能包文件，安装后可通过 `/semi-vector-sticker-prompts` 直接调用 |
| `semi-vector-sticker-prompt-system.md` | 完整提示词体系文档，含 7 大板块、8 个 Prompt 模版、PS 后处理速查 |

---

## 技能覆盖

- **风格定调** — 每次新对话锁定审美约束
- **从零生成** — 角色设定 → 全身立绘 → 部件拆分 → 逐个独立输出
- **从立绘提取** — 上传分析 → 半矢量翻新 → 拆件提取
- **图标/徽标** — 角色头像、Logo 级简化符号
- **剪影/色块** — 纯色剪影、色块印象板、动态线稿

---

## 快速使用

安装 .skill 文件到 Cowork 后，在对话中输入：

```
/semi-vector-sticker-prompts
```

即可加载完整提示词体系，按 Phase 0 → 1 → 2 流程操作。

---

## 技术栈

| 分类 | 工具 |
|------|------|
| 生图引擎 | ChatGPT Images 2.0 / 4o Image Generation |
| 后期处理 | Adobe Photoshop |
| 目标格式 | 透明底 PNG |

---

## 许可证

本项目仅供个人学习和创作使用。
