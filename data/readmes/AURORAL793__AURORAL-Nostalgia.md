# AURORAL Nostalgia · 极光旧梦

> **Krea 2 光影增强 LoRA** ｜ 电影感光照 + 复古胶片调 ｜ 无需触发词 ｜ 保留人物与构图

[![Civitai](https://img.shields.io/badge/Civitai-AURORAL%20Nostalgia-1971c2)](https://civitai.com/models/3001800)
[![Krea 2](https://img.shields.io/badge/Base%20Model-Krea%202-7048e8)](https://civitai.com/models/3001800)
[![Version](https://img.shields.io/badge/Latest%20free-v1.1-2f9e44)](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/tag/v1.1)

[简体中文](README.md) ｜ **English → [README.en.md](README.en.md)**

极光旧梦不改变你画面里的角色与构图，只改变**光怎么落在画面上**：暖调定向光、金色轮廓光、柔和泛光、更丰富的中间调过渡，最后收一层细腻胶片颗粒。二次元、半写实、写实人像都能用——写 `cel shading` 出动漫，写 `photograph` 出写实摄影感。

![v1.0（左）与 v1.1（右）同提示词、同种子对照](examples/compare-side-by-side.jpg)

*同提示词、同种子（20261025）、同参数，唯一差别是挂载的 LoRA 版本：左 v1.0，右 v1.1。*

## 下载

| 版本 | 发布 | 定位 | 下载 |
| --- | --- | --- | --- |
| **v1.1**（推荐） | 2026-10-25 | 双风格；修复 v1.0 的服饰偏移，摄影光感更强 | **[⬇ 下载 v1.1](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/tag/v1.1)** |
| **v1.0** | 2026-10-14 | 初版双风格（保留存档，用于复现旧图） | **[⬇ 下载 v1.0](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/tag/v1.0)** |

每个版本提供 **4 个档位**（内容与用法相同，只差 LoRA rank，**只加载一个文件**）：

| 版本 | 档位 | Release 文件 | 大小 | 直链 |
| --- | --- | --- | --- | --- |
| **v1.1** | rank128（完整，官方样图用） | `krea2_auroraNostalgia-AURORAL-1.1.safetensors` | 872 MB | [⬇](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/download/v1.1/krea2_auroraNostalgia-AURORAL-1.1.safetensors) |
| v1.1 | rank64 | `krea2_auroraNostalgia-AURORAL-1.1_rank64_svd.safetensors` | 436 MB | [⬇](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/download/v1.1/krea2_auroraNostalgia-AURORAL-1.1_rank64_svd.safetensors) |
| v1.1 | rank32 | `krea2_auroraNostalgia-AURORAL-1.1_rank32_svd.safetensors` | 218 MB | [⬇](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/download/v1.1/krea2_auroraNostalgia-AURORAL-1.1_rank32_svd.safetensors) |
| v1.1 | rank16 | `krea2_auroraNostalgia-AURORAL-1.1_rank16_svd.safetensors` | 109 MB | [⬇](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/download/v1.1/krea2_auroraNostalgia-AURORAL-1.1_rank16_svd.safetensors) |
| **v1.0** | rank128（完整） | `krea2_auroraNostalgia-AURORAL-1.0.safetensors` | 872 MB | [⬇](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/download/v1.0/krea2_auroraNostalgia-AURORAL-1.0.safetensors) |
| v1.0 | rank64 | `krea2_auroraNostalgia-AURORAL-1.0_rank64_svd.safetensors` | 436 MB | [⬇](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/download/v1.0/krea2_auroraNostalgia-AURORAL-1.0_rank64_svd.safetensors) |
| v1.0 | rank32 | `krea2_auroraNostalgia-AURORAL-1.0_rank32_svd.safetensors` | 218 MB | [⬇](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/download/v1.0/krea2_auroraNostalgia-AURORAL-1.0_rank32_svd.safetensors) |
| v1.0 | rank16 | `krea2_auroraNostalgia-AURORAL-1.0_rank16_svd.safetensors` | 109 MB | [⬇](https://github.com/AURORAL793/AURORAL-Nostalgia/releases/download/v1.0/krea2_auroraNostalgia-AURORAL-1.0_rank16_svd.safetensors) |

**档位怎么选**：**推荐下载 rank128（完整权重，画质最好）**；rank64 体积减半（肉眼几乎无差）；rank32 低显存 / 批量；rank16 草稿。四档浓度一致，`strength_model` 都填 1.0。完整 SHA-256 与校验方法见 [docs/checksums.md](docs/checksums.md)。

> GitHub 不允许 Release 附件名带中文和括号（会被替换成 `.`），所以 Release 用 ASCII 文件名；内容与 Civitai 原文件**完全一致**（SHA-256 已逐个核对）。想用回原名 `krea2_auroraNostalgia(极光旧梦)-AURORAL-1.1.safetensors`，下载后重命名即可。

**国内镜像 · Hugging Face / hf-mirror**：8 个文件已同步到 <https://huggingface.co/wangyunf/AURORAL-Nostalgia>。镜像上保留**中文原名**（带「极光旧梦」），国内把域名换成 `hf-mirror.com` 即可加速，例如：

```text
https://hf-mirror.com/wangyunf/AURORAL-Nostalgia/resolve/main/krea2_auroraNostalgia%28%E6%9E%81%E5%85%89%E6%97%A7%E6%A2%A6%29-AURORAL-1.1.safetensors
```

（浏览器/下载器会自动编码中文，直接复制 HF 页面上的文件名拼到 `resolve/main/` 后面也能用；GitHub Release 那边仍是 ASCII 文件名，内容完全相同。）

## v1.3 已免费开放下载（2026-12-23 起）

v1.3：修复服饰 / 阴阳脸缺陷，画面质感提升（服饰与光影问题的根源在基础模型，v1.3 已尽量缓解）。**2026-12-23 起免费**，四档文件已提供。

- v1.3 仓库（文档 + 下载）：[GitHub AURORAL-Nostalgia-v1.3](https://github.com/AURORAL793/AURORAL-Nostalgia-v1.3) ｜ [Hugging Face](https://huggingface.co/wangyunf/AURORAL-Nostalgia-v1.3)
- v1.3 Release：<https://github.com/AURORAL793/AURORAL-Nostalgia-v1.3/releases/tag/v1.3>
- C 站版本页：<https://civitai.com/models/3001800?modelVersionId=3518667>
- v1.1 使用教程（B 站，通用流程）：<https://www.bilibili.com/video/BV15zk9zeEpU/>

## 购买 v1.2（付费版）

v1.0 / v1.1 / v1.3 免费；v1.2 是付费版，三个平台的购买口径一致：

- **Civitai 站内**：<https://civitai.com/models/3001800>（1000 Buzz）
- **独立站（货摊）· 推荐**：<https://auroral.wsells.com/>（支持支付宝，文件获取更方便）
- **小红书（搜索「云霄天宫」）**：<https://xhslink.com/o/4DNdcv0H70L>
- **淘宝**：<https://item.taobao.com/item.htm?ft=t&id=1107022692561>
- **作者直购**：C 站私信 [@qingjiubenqing](https://civitai.com/user/qingjiubenqing)，或 QQ / 邮箱 1907927628@qq.com（微信 / 支付宝，具体私聊）

价格以各商品页为准；各渠道拿到的是同一套 v1.2 文件（SHA-256 一致）。

## 视频教程

- B 站（中文，ComfyUI 保姆级，适合新手）：[极光旧梦 1.1 使用教程](https://www.bilibili.com/video/BV15zk9zeEpU/) —— UP 主「小飞在摸鱼」，从装模型到出第一张图全程演示。

## 30 秒上手

1. 把 `.safetensors` 放进 `ComfyUI/models/loras/`（可建子目录，如 `Krea 2专属模型/`），刷新列表。
2. 底模 **Krea 2 Turbo**：`krea2_turbo_nvfp4`；文本编码器 `qwen3vl_4b_fp8_scaled`（`type = krea2`）；VAE `qwen_image_vae`。
3. 用 **LoraLoaderModelOnly** 一个节点即可（本 LoRA 只含 DiT 权重），`strength_model = 1.0`。
4. 采样器 **euler / simple**，**10 步**，**CFG 1.0**，短边 **1024**；负向提示词留空。

> CFG 必须保持 1.0：Turbo 底模调高 CFG 会过曝。

## 推荐参数

| 项目 | 推荐值 | 说明 |
| --- | --- | --- |
| 权重 `strength_model` | **1.0** | 设计强度，内容完整、光感自然 |
| 权重（光效更浓） | **1.3 – 1.5** | 官方画廊样图用 1.5，泛光与胶片感更重 |
| 采样步数 | 8 – 10 | Turbo 底模 |
| CFG | 1.0 | 不可调高 |
| 采样器 / 调度器 | euler / simple（或 dpmpp_2m / simple） | — |
| 分辨率 | 短边 1024 起 | 常见 1536×864、1088×1920、1024×1024 |
| 负向提示词 | 留空 | 风格靠正向长段落压 |

在量化 / Turbo 底模上，效果会比全精度 raw bf16 底模稍弱，可适当把权重提高 0.1–0.2。

## 提示词怎么写

极光旧梦是「**长段落驱动**」型，不是 tag 堆砌型。按 6 段写，顺序不要乱：

1. **主体**：人数、发色/发饰、服装、配饰、道具、表情、眼神（短句逗号分隔）
2. **镜头**：景别 + 角度 + 焦段感
3. **光线**：正面柔光 + 轮廓光
4. **背景**：环境元素、远近层次
5. **色调**：冷暖分离、饱和倾向
6. **风格**：媒介 + 笔触 + 质感（LoRA 在这一段发力最猛）

结尾建议固定加一句面部补光，避免脸部吃阴影：

```text
soft even frontal fill light on the face, both eyes clearly lit and visible, no shadow crossing the face
```

完整模板、可直接抄的示例与负向提示词见 [docs/prompt-guide.md](docs/prompt-guide.md)。

## 版本怎么选

| | v1.0 | v1.1 |
| --- | --- | --- |
| 风格跨度 | 动漫 ↔ 写实双风格 | 动漫 ↔ 写实双风格（同） |
| 服饰偏移 | 「白衬衫+裙子」易漂成日式校服元素 | **已修复**，同提示词同种子 3/3 → 0/3 |
| 摄影光感 | 基础 | 窗光、丁达尔光柱、台灯暖光、逆光轮廓更明确 |
| 建议用途 | 复现 2026-10-14 前后生成的旧图 | 日常新图首选 |

> **v1.2 呢？** v1.2 是 v1.1 的「锁定半写实」变体（不再支持双风格），在 Civitai 以 1000 Buzz 付费下载，不在本仓库分发。要题材跨度选 v1.0 / v1.1；要稳定半写实电影感选 v1.2。

## 文件档位说明

同一个版本提供 4 个档位，内容与用法相同，只有 LoRA rank（体积 / 细节保留率）不同——**只加载一个文件，不要同时挂多个**：

| 档位 | 体积 | 说明 |
| --- | --- | --- |
| rank128 | 872 MB | **推荐**，完整权重，本仓库提供；画质最好（大图 / 特写优先） |
| rank64 | 436 MB | 体积减半，肉眼几乎无差 |
| rank32 | 218 MB | 低显存 / 批量出图，细节略钝 |
| rank16 | 109 MB | 最小档，风格骨架，草稿用 |

小档是 SVD 低秩截断（Eckart–Young 最优近似），不是删层删通道，风格主调完整保留。换档位不需要改任何参数；同一 seed 换档位会得到另一张构图，这是扩散模型的正常行为。

## 目录结构

```text
├─ README.md              中文说明（本文件）
├─ README.en.md           English README
├─ CHANGELOG.md           版本历史（中英双语）
├─ LICENSE.md             授权条款
├─ docs/                  中文文档
│  ├─ install.md          安装与 ComfyUI 工作流参数
│  ├─ prompt-guide.md     提示词六段结构与示例
│  ├─ versions.md         v1.0 / v1.1 / v1.2 详细差异
│  ├─ faq.md              常见问题与排错
│  └─ checksums.md        文件 SHA-256 与校验方法
├─ docs/en/               英文文档（与 docs/ 一一对应）
├─ examples/              示例图（v1.0 vs v1.1 同提示词对照）
└─ tools/verify.py        下载后一键校验哈希
```

## 授权

- **允许**：商用出图、二创、融合改模、接单交付
- **禁止**：转售模型文件；把模型文件未经授权再分发到其他平台 / 网盘 / 仓库
- 官方分发渠道只有两个：[Civitai 模型页](https://civitai.com/models/3001800) 与本 GitHub 仓库的 Release

详见 [LICENSE.md](LICENSE.md)。

## 链接

- Civitai 模型页：<https://civitai.com/models/3001800>
- 作者主页：<https://civitai.com/user/qingjiubenqing>
- 问题反馈：<https://github.com/AURORAL793/AURORAL-Nostalgia/issues>

---

**English:** [README.en.md](README.en.md) — full English version of this page. English docs live in [docs/en/](docs/en/).
