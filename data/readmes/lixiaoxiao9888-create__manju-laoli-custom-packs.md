<div align="center">

# 🎬 漫剧老李 · 定制技能双包

**两个定制版技能，一个仓库取用** · 韩系电影感全流程 ｜ 小苏记唯美资产分镜

![Packs](https://img.shields.io/badge/%E5%AE%9A%E5%88%B6%E5%8C%85-2-6a5acd?style=for-the-badge)
![Model](https://img.shields.io/badge/Seedance-2.5%20%7C%202.0-9d4edd?style=for-the-badge)
![Ratio](https://img.shields.io/badge/%E7%94%BB%E5%B9%85-16%3A9-38bdf8?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-ffca3a?style=for-the-badge)

</div>

> 两个包都是**纯规则包**（只含 Markdown 规则、索引与判据，无脚本、无成稿示例、无凭据），互不依赖，按需安装其中一个或两个同时安装。

---

## 📦 两个包，怎么选

| | 🎥 韩系电影感全流程 | 🌸 小苏记唯美资产分镜 |
|:---|:---|:---|
| **目录** | `short-drama-director-custom/` | `xiaosuji-aesthetic-asset-storyboard/` |
| **版本** | V6.9.8-CUSTOM v4.3.4 | V1.3.0 |
| **范围** | **全流程**：剧本 → 资产 → 分镜 → 原生分块投喂词 → 机检 | **零编剧层**：只做资产提示词 + 分镜投喂词 |
| **风格** | 韩系写实人像 · ARRI ALEXA LF 光学质感 · 八格定妆 | 女性向唯美高氛围 · 通道 C 五色光影锁 |
| **模型 / 画幅** | Seedance 2.5 · 16:9（均唯一，出厂锁定） | Seedance 2.5（≤30s）/ 2.0（≤15s）· 16:9 |
| **机检** | P0~P5 全流程 + K1~K16 出稿机检 | C1~C87 门内判据 |
| **适合** | 要一套完整生产链、对标韩剧质感 | 已有剧本/小说，只要资产与分镜的唯美落地 |

**一句话选法**：
- 从零做一集，且要韩系电影感 → **韩系电影感全流程**
- 手上已有文本，只要把画面锁成小苏记那种唯美质感 → **小苏记唯美资产分镜**

## ⚙️ 安装

两个目录都是独立技能，分别拷贝到技能目录即可（可并存）：

```bash
# 韩系电影感全流程（方法标识 short-drama-director-custom，不覆盖主线 short-drama-director）
C:/Users/<用户名>/.workbuddy/skills/short-drama-director-custom/

# 小苏记唯美资产分镜
C:/Users/<用户名>/.workbuddy/skills/xiaosuji-aesthetic-asset-storyboard/
```

> ⚠️ 解压 / 拷贝时请用资源管理器、7-Zip 或 Bandizip——Git Bash 自带 `unzip` 不认 UTF-8 文件名标志，会把中文名解成乱码。

## 🗂 仓库结构

```
manju-laoli-custom-packs/
├── README.md                                   # 本页
├── LICENSE
├── short-drama-director-custom/                # 韩系电影感全流程（41 文件）
│   ├── SKILL.md
│   ├── references/                             # 27 份方法论规则库
│   ├── custom/                                 # 11 份交付形态权威
│   └── README.md
└── xiaosuji-aesthetic-asset-storyboard/        # 小苏记唯美资产分镜（32 文件）
    ├── SKILL.md
    ├── MANIFEST.md
    ├── references/                             # 26 份规则库
    └── README.md
```

各包详细说明见子目录内 `README.md`。

## 🧾 包体声明

- 两个包均为**纯规则包**：不含可执行脚本、成稿示例、凭据与第三方素材；
- 角色与场景参考图一律由 AI/CG 生成，不使用现实人物影像；
- 输出内容须自行遵守所在平台的内容规范与素材授权要求。

## 📄 License

[MIT](./LICENSE)

---

<div align="center">

# 🇬🇧 English

## Manju Laoli · Custom Skill Duo

**Two custom-built skill packs in one repository** — Korean-cinematic full pipeline ｜ Xiaosuji aesthetic asset & storyboard

</div>

> Both packs are **pure rule packs** — Markdown rules, indexes and criteria only: no scripts, no sample scripts, no credentials. They are independent; install one or both.

### 📦 Which pack?

| | 🎥 Korean-Cinematic Full Pipeline | 🌸 Xiaosuji Aesthetic Asset & Storyboard |
|:---|:---|:---|
| **Folder** | `short-drama-director-custom/` | `xiaosuji-aesthetic-asset-storyboard/` |
| **Version** | V6.9.8-CUSTOM v4.3.4 | V1.3.0 |
| **Scope** | Full pipeline: script → assets → storyboard → native chunked feed prompts → QC | **No screenwriting layer**: asset prompts + storyboard feed prompts only |
| **Style** | Korean live-action portrait · ARRI ALEXA LF look · eight-panel character sheets | Female-oriented aesthetic · Channel C five-colour light lock |
| **Model / ratio** | Seedance 2.5 · 16:9 (both fixed at build time) | Seedance 2.5 (≤30 s) / 2.0 (≤15 s) · 16:9 |
| **QC** | P0–P5 flow + K1–K16 output checks | C1–C87 in-pack criteria |
| **Best for** | Building an episode from scratch with a Korean-film look | You already have a script or novel and only need aesthetic assets + storyboard |

**One-line pick**
- Starting from zero and want a Korean cinematic look → **Korean-Cinematic Full Pipeline**
- Already have the text and only need the Xiaosuji aesthetic look on screen → **Xiaosuji Aesthetic Asset & Storyboard**

### ⚙️ Install

```bash
# Korean-cinematic full pipeline (id short-drama-director-custom; does not overwrite short-drama-director)
C:/Users/<you>/.workbuddy/skills/short-drama-director-custom/

# Xiaosuji aesthetic asset & storyboard
C:/Users/<you>/.workbuddy/skills/xiaosuji-aesthetic-asset-storyboard/
```

> Extract with Explorer / 7-Zip / Bandizip — Git Bash's bundled `unzip` ignores the UTF-8 filename flag and mangles Chinese names.

### 🗂 Layout

```
manju-laoli-custom-packs/
├── README.md
├── LICENSE
├── short-drama-director-custom/          # 41 files · Korean-cinematic full pipeline
└── xiaosuji-aesthetic-asset-storyboard/  # 32 files · Xiaosuji aesthetic assets & storyboard
```

### 🧾 Package statement

Both packs are pure rule packs: no executable scripts, no sample scripts, no credentials, no third-party assets. Character and scene reference images are AI/CG generated — no real-person footage is used. Output must comply with your platform's content policies and asset licences.

### 📄 License

MIT
