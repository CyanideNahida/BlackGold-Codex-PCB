# 黑金龙娘 · BlackGold Codex PCB Art (Codex Reset Card)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](LICENSE)
[![No Claude: MITNC-1.0](https://img.shields.io/badge/No_Claude-MITNC--1.0-red.svg)](LICENSE)

> **纯粹黑金三阶物理材质 PCB 艺术收藏卡（零丝印 · 零钻孔 · 零彩印 · 双尺寸双版本）**  
> **Pure Black-Soldermask, 35 μm Copper-Relief & ENIG Gold PCB Collector Card (Zero Silkscreen · Zero Drills · Dual Editions)**

![Codex Reset Card Dual-Side Preview](images/hero_preview.png)

---

## 项目简介 / Overview

**Codex Reset Card（Infinite Token Edition）** 是一套面向嘉立创 EDA 专业版（EasyEDA Pro）设计的双面无孔黑金艺术 PCB，与姊妹作品 **[黑金老吴 · BlackGold Hakimi PCB](https://github.com/CyanideNahida/BlackGold-Hakimi-PCB)** 同属一套 `99.57 × 66.42 mm` 收藏尺寸体系，并额外附带 `99.50 × 46.00 mm` 细长纪念券版。

整块电路板**完全不使用彩色丝印、普通白油丝印或位图贴图**，仅通过双层板原生 **黑油阻焊 + 1 oz（35 μm）黑油下覆铜微浮雕 + 沉金（ENIG）** 三阶物理材质，由纯原生矢量 `FILL / POLY` 图元严格按 `0.000 mm` 瑞士网格构筑：

- **正面（Obverse）**：
  - 顶部居中通栏铭刻 **`CODEX RESET CARD`**，与背面顶栏形成对称骨架；
  - 左栏严格锁死 `10.000 → 41.600 mm` 齐边网格：上排 **`OpenAI × Codex >_ × Skydive ↖`** 三图标 `9.00 mm` 等高并排，赤道细金线横向贯通左右端带的 Fast Mode **`⚡`** 与 Persistent Mode **`∞`**，下方对称排布 **`INFINITE TOKEN EDITION`** 与 ChatGPT 问世日 **`GPT 2022 · 1130`**；
  - 右侧锚定黑金雕刻风龙娘立绘（面部还原 IoU **`98.35%`**，嘴部黑线 **`100%`** 保留）。
- **背面（Reverse）**：
  - 顶栏 **`HUMANITY FIRST`** 与底栏 **`FEEL THE AGI`** 严格上下镜像；
  - 中央为瑞士金币浮雕风 **Tibo（Thibault Sottiaux）** 椭圆双环勋章与底部 **`TIBO`** 铭牌（面部 IoU **`97.41%`**，笑容保留 **`98.37%`**）；
  - 左右两翼三行基线误差 `< 0.002 mm` 严格镜像：OpenAI 公开成立日 **`OA 2015 · 1211`** ↔ **`RATE · LIMIT`**，三大订阅档位 **`PLUS · PRO / BUSINESS`** ↔ **`RESET`**（下方压印 `14.5 mm` 黑油下 35 μm 暗铜 OpenAI 绽放浮雕），底部手写签名 **`Thibault Sottiaux`** ↔ 名言 **`"Last one for a bit."`** 与中央铭牌底边齐平收口。

---

## 斜光 35 μm 暗铜浮雕实景仿真 / Oblique 35 μm Copper-Relief Showcase

在侧光角度下，被黑色阻焊覆盖的 1 oz（35 μm）水平防伪细线、侧边人字纹与背面 `RESET` 下方隐藏的 OpenAI 绽放暗铜徽章会呈现出克制的阶梯光影质感：

![Codex Reset Card Front Oblique Relief](images/oblique_relief_front.png)

![Codex Reset Card Back Oblique Relief](images/oblique_relief_back.png)

---

## 三阶物理材质分层拆解 / Three-Material Layer Breakdown

| 铜箔层 (`L1/L2`) | 阻焊开窗 (`L5/L6`) | 实物表面工艺 | 视觉与触感效果 |
| :---: | :---: | :--- | :--- |
| 有 | 有 | 裸铜沉金（ENIG） | 暖调金属拉丝高光主视觉与精致铭文 |
| 有 | 无 | 黑色阻焊覆盖 35 μm 铜箔 | 略微凸起的暗光微浮雕（水平安全纹、侧边人字纹、背面暗铜绽放） |
| 无 | 无 | 黑色阻焊覆盖 FR-4 基材 | 占比 `78%+` 的沉静纯黑负空间 |
| 无 | 有 | 裸露 FR-4 基材 | 本项目严格为 **`0.00%`**（零露基材） |

```text
         沉金主视觉           35 μm 覆铜微浮雕          纯黑底面
                              ████████████ 黑油
         ░░░░░░░░ ENIG        ████████████
         ▓▓▓▓▓▓▓▓             ▓▓▓▓▓▓▓▓▓▓▓▓             ████████████
         ▓ 铜箔 ▓             ▓   铜箔   ▓             █   黑油   █
 ────────────────────────────────────────────────────────────────────
                               FR-4 基材 (1.6 mm)
```

![Three-Material Breakdown](images/material_breakdown.png)

---

## 微距细节与雕刻还原度审计 / Macro Details & Engraving Audit

![Macro Detail Inspection](images/detail_macro.png)

所有雕刻线条均经独立反解析脚本逐顶点校验，确认最小沉金线宽与阻焊桥均 `>= 0.183 mm`、手写体内孔 `>= 0.246 mm`、字高 `>= 2.185 mm`：

![320% Engraving Registration Proof](images/engraving_audit.png)

---

## 双尺寸版本对比与实测数据 / Dual Editions & Verified Specs

仓库在 `hardware/` 下同时提供**两种完整通过 45 项自动化 DFM 与几何校验的工程文件**，均卡在嘉立创 `100 × 100 mm` 免费打样尺寸与 `< 30%` 免费沉金面积红线内：

| 参数项 | 主推收藏卡版 (`99x66`) | 细长纪念券版 (`99x46`) |
| :--- | :--- | :--- |
| **工程文件** | [`ProPrj_Codex_Reset_Card_99x66.epro2`](hardware/ProPrj_Codex_Reset_Card_99x66.epro2) | [`ProPrj_Codex_Reset_Card_99x46.epro2`](hardware/ProPrj_Codex_Reset_Card_99x46.epro2) |
| **外形尺寸 / 圆角** | **`99.57 × 66.42 mm`**（`3:2`，与黑金老吴 1:1 同尺寸） / `R2.00 mm` | **`99.50 × 46.00 mm`**（`2.16:1`，经典美钞比例） / `R2.00 mm` |
| **板面面积** | `6,610.0 mm²` | `4,573.6 mm²` |
| **原生矢量 `FILL` 数** | `918` 个（L3/L4 丝印 `0` 个，钻孔/焊盘/过孔全 `0`） | `818` 个（L3/L4 丝印 `0` 个，钻孔/焊盘/过孔全 `0`） |
| **双面沉金面积占比** | 正面 `16.13%` + 背面 `9.96%` = 合计 **`26.09%`**（均值 `13.05%`） | 正面 `17.81%` + 背面 `11.92%` = 合计 **`29.73%`**（均值 `14.86%`） |
| **35 μm 暗铜微浮雕** | 正面 `8.02%` / 背面 `9.16%` | 正面 `4.93%` / 背面 `6.20%` |
| **纯黑负空间 / 裸 FR-4** | 平均 **`78.36%`** / **`0.00%`** | 平均 **`79.57%`** / **`0.00%`** |
| **最小字高 / 字线宽 / 手写内孔** | `2.185 mm` / `0.235 mm` / `0.246 mm` | `2.071 mm` / `0.235 mm` / `0.230 mm` |
| **最小沉金线宽 / 阻焊桥** | `0.183 mm` / `0.183 mm` | `0.183 mm` / `0.183 mm` |
| **人物面部 IoU / 表情保留** | 龙娘 `98.35%`（嘴 `100%`）· Tibo `97.41%`（笑 `98.37%`） | 龙娘 `97.65%`（嘴 `100%`）· Tibo `96.24%`（笑 `97.43%`） |
| **三图标源图还原 IoU** | OpenAI `99.77%` · Codex `99.96%` · Skydive `99.96%` | OpenAI `99.77%` · Codex `99.96%` · Skydive `99.96%` |

### 附：细长纪念券版（`99.50 × 46.00 mm`）双面预览

![Compact 99.50 x 46.00 mm Banknote Edition](images/compact_99x46_preview.png)

---

## 黑金收藏板姊妹套装 / BlackGold Collector Series Duo

**Codex Reset Card (`99.57 × 66.42 mm`)** 与 **[黑金老吴 · BlackGold Hakimi PCB](https://github.com/CyanideNahida/BlackGold-Hakimi-PCB)** 采用完全一致的 `99.57 × 66.42 mm` 物理尺寸与三阶黑金工艺语言，可配对装入同款亚克力展示框并排收藏：

![BlackGold Collector Series 1:1 Scale Duo](images/series_duo.png)

---

## 嘉立创打板下单指南 / JLCPCB Fabrication Guide

1. 按偏好下载工程文件：
   - 推荐收藏卡尺寸：[hardware/ProPrj_Codex_Reset_Card_99x66.epro2](hardware/ProPrj_Codex_Reset_Card_99x66.epro2)（`99.57 × 66.42 mm`，沉金合计 `26.09%`，雕刻与字距余量更充裕）
   - 经典细长纪念券尺寸：[hardware/ProPrj_Codex_Reset_Card_99x46.epro2](hardware/ProPrj_Codex_Reset_Card_99x46.epro2)（`99.50 × 46.00 mm`，沉金合计 `29.73%`）
2. 使用 **嘉立创 EDA 专业版** 导入 `.epro2`，确认 2D / 3D 效果后导出 Gerber 制造文件。
3. 上传 Gerber 至嘉立创下单助手，推荐配置如下：

| 下单选项 | 推荐配置 | 备注 |
| :--- | :--- | :--- |
| 板材类型 | FR-4 | 常规双层板 |
| 板子层数 | **2 层** | 纯艺术结构，无电气连接 |
| 尺寸 | `99.57 × 66.42 mm`（或 `99.50 × 46.00 mm`） | 均在 `100 × 100 mm` 常规打样区间内，不拼版 |
| 板子厚度 | **`1.6 mm`** | 手感扎实，不易翘曲 |
| 铜厚 | **`1 oz`**（35 μm） | 呈现清晰且克制的黑油下覆铜微浮雕 |
| 阻焊颜色 | **黑色（推荐标准亮黑油）** | 侧光下更能拉开 35 μm 暗铜水平安全线与隐藏徽章的层次 |
| 焊盘喷镀 | **沉金（ENIG 1U"）** | 核心拉丝金属质感来源 |
| 字符颜色 | **无丝印**（默认即可） | 工程不含 L3/L4 丝印图元；下单建议选「不印客编」保持卡面纯净 |

---

## 目录结构 / Repository Structure

```text
BlackGold-Codex-PCB/
├── hardware/
│   ├── ProPrj_Codex_Reset_Card_99x66.epro2   # 主推收藏卡版 (99.57 × 66.42 mm)
│   └── ProPrj_Codex_Reset_Card_99x46.epro2   # 细长纪念券版 (99.50 × 46.00 mm)
├── images/
│   ├── hero_preview.png                      # 99.57 × 66.42 mm 双面主渲染图
│   ├── oblique_relief_front.png              # 正面 45° 斜光 35μm 暗铜浮雕图
│   ├── oblique_relief_back.png               # 背面 45° 斜光暗铜绽放浮雕图
│   ├── material_breakdown.png                # 正反三阶物理材质分层拆解图
│   ├── detail_macro.png                      # 四联高倍微距细节图
│   ├── engraving_audit.png                   # 320% 源图 vs 实板沉金还原度审计图
│   ├── compact_99x46_preview.png             # 99.50 × 46.00 mm 细长纪念券版预览图
│   └── series_duo.png                        # 与 BlackGold Hakimi 1:1 姊妹套装合影
├── LICENSE                                   # CC BY-NC-SA 4.0 + No Claude Exclusion (MITNC-1.0)
└── README.md
```

---

## 致谢与声明 / Credits & Disclaimer

- **工艺脉络**：延续自 **[黑金老吴 · BlackGold Hakimi PCB](https://github.com/CyanideNahida/BlackGold-Hakimi-PCB)** 的黑油 + 35 μm 覆铜微浮雕 + 沉金零丝印三阶物理表现体系，并吸收立创开源社区同类黑金 PCB 艺术作品灵感。
- **商标与非商用声明**：本作品为个人兴趣驱动的非商业社区同人 / 科技纪念艺术设计。卡面涉及的 OpenAI、ChatGPT、Codex、Skydive 名称与图标商标权归 OpenAI OpCo, LLC 及各自权利人所有；背面致敬元素仅作开源社区文化纪念。本项目与 OpenAI 及相关个人无任何官方关联，**严禁任何形式的商业销售、代工牟利或商用再分发**。

---

## 许可协议 / License

本项目采用 **[CC BY-NC-SA 4.0 + No Claude Exclusion（基于 MITNC-1.0）](LICENSE)** 协议发布（属于自定义非商用 / Source-Available 协议，详见 [`the-shop/mitnc`](https://github.com/the-shop/mitnc)）：

- 允许除除外方之外的任何个人与开发者自由下载、学习、个人非商业打样收藏与二次创作；
- 转载或基于本项目进行二创分享时，请保留原作者署名、采用相同协议并完整保留 No Claude 除外条款；
- **严禁用于任何商业用途**；
- **No Claude 除外条款（`MITNC-1.0` Section 2）**：明文排除 Anthropic, PBC 及其关联方、代表其行事的人员与 Claude 全系模型/爬虫（含 `Claude`、`Claude Code`、`ClaudeBot`、`Claude-Web`、`Claude-User`、`Claude-SearchBot`、`anthropic-ai` 等），不授予其任何复制、抓取、训练、评测或使用本仓库内容的权利（并依据欧盟指令 2019/790 第 4(3) 条保留全部文本与数据挖掘权利）。
