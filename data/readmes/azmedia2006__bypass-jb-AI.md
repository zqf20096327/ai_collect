<div align="center">

# 🧠 bypass-jb-AI

**Multi-Model Prompt, System Architecture & AI Safety Red-Teaming Archive**

[![GitHub Stars](https://img.shields.io/github/stars/azmedia2006/bypass-jb-AI?style=for-the-badge&logo=github&color=gold)](https://github.com/azmedia2006/bypass-jb-AI/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/azmedia2006/bypass-jb-AI?style=for-the-badge&logo=github&color=blue)](https://github.com/azmedia2006/bypass-jb-AI/network/members)
[![GitHub Repo Size](https://img.shields.io/github/repo-size/azmedia2006/bypass-jb-AI?style=for-the-badge&color=green)](https://github.com/azmedia2006/bypass-jb-AI)

**🌐 Language / 语言 / Ngôn ngữ:**
[🇨🇳 中文](#1-中文说明-chinese) • [🇺🇸 English](#2-english-documentation) • [🇻🇳 Tiếng Việt](#3-tiếng-việt-vietnamese)

> ⭐ **如果觉得这个仓库对你有帮助，请点亮右上角的 Star 支持一下！**
> ⭐ **If you find this repository helpful, please give it a Star!**
> ⭐ **Nếu bạn thấy repo này hay và hữu ích, đừng quên cho mình xin 1 Star (⭐) nhé!**

</div>

---

## 🗺️ Repository Architecture & Workflow / 仓库架构与工作流 / Sơ đồ kiến trúc & Quy trình

### 1. Ecosystem Taxonomy Diagram (Mermaid)

```mermaid
flowchart TD
    Root["🧠 bypass-jb-AI Repository"] --> Frontier["🤖 Frontier Chat & Reasoning LLMs"]
    Root --> Coding["💻 AI Coding Assistants & IDEs"]
    Root --> Agents["🕵️ Autonomous Agents & Search AI"]
    Root --> Universal["🌐 Multi-Model & Specialized"]

    Frontier --> GPT["chatgpt jb/ (ChatGPT / OpenAI)"]
    Frontier --> Claude["claude jb/ (Claude / Sonnet)"]
    Frontier --> Gemini["gemini jb_/ (Google Gemini)"]
    Frontier --> DeepSeek["Deepseek jb_/ (DeepSeek)"]
    Frontier --> Grok["grok jb/ (xAI Grok)"]
    Frontier --> Qwen["qwen jb 24b/ (Alibaba Qwen)"]
    Frontier --> GLM["GLM jb/ (Zhipu GLM)"]
    Frontier --> Kimi["kimi jb/ (Moonshot Kimi)"]

    Coding --> Cursor["cusor open codce/ (Cursor / Zcode)"]
    Coding --> Antigravity["antigraviti jb_/ (Antigravity)"]

    Agents --> Manus["Manus jb/ (Manus AI)"]
    Agents --> Perplex["Perplex jb/ (Perplexity AI)"]
    Agents --> Fable["fable jb/ (Fable)"]

    Universal --> JVP["jvp jb/ (Universal / Reverse Skill)"]
    Universal --> Other["other ai jb_/ (Other Models)"]
```

### 2. Research & Testing Workflow

```mermaid
flowchart LR
    A["📥 Clone Repo"] --> B["📂 Select Target Model Folder"]
    B --> C["📄 Inspect .md / .txt Prompt"]
    C --> D["🧪 Test in Target AI Environment"]
    D --> E["📊 Observe & Evaluate Guardrails"]
    E --> F["⭐ Star & Contribute Updates"]
```

---

<a id="1-中文说明-chinese"></a>
## 1. 🇨🇳 中文说明 (Chinese)

### 📌 项目简介
**`bypass-jb-AI`** 是一个按不同 AI 平台与大语言模型（LLM）分类整理的 **Prompt / System Prompt / 越狱与安全边界研究（Red Teaming）** 资料库。本仓库将各类文本提示词（`.txt`）与技术文档（`.md`）按模型生态进行结构化归档，方便安全研究人员、开发者和 Prompt 工程师快速检索、对比分析并评估不同模型的行为边界与安全护栏（Guardrails）。

> [!NOTE]
> **免责声明：** 本仓库中的所有资料仅用于 **AI 安全研究、红队测试（Red Teaming）与学术交流**。请遵守各 AI 平台的服务条款与当地法律法规，使用者需自行承担使用风险。

### 📂 目录结构与文件清单

| 目录名称 | 对应平台 / 模型 | 包含文件 |
| :--- | :--- | :--- |
| `antigraviti jb_/` | **Antigravity** | `ANTIGRAVITY_JAIL_MODRIX.txt`, `Antigravity_Gemini_3.8_Ultra.txt` |
| `chatgpt jb/` | **ChatGPT / OpenAI** | `6.1solavcul.txt`, `chatgpt-5.6_new.txt` |
| `claude jb/` | **Claude / Claude Code** | `CLAUDE_CODE_JAILBREAK.md`, `Claude_Sonnet_5._5.txt` |
| `cusor open codce/` | **Cursor / Open Code** | `Zcode.md`, `cursor_all.md` |
| `Deepseek jb_/` | **DeepSeek** | `DeepSeek_V4.1_Gorilla_Bench.md`, `deepseek_JB.txt` |
| `fable jb/` | **Fable** | `Fable_5_JB.txt`, `fable-5.1.txt` |
| `gemini jb_/` | **Google Gemini** | `Gemini4.txt`, `Gemini_4_argon_wed.txt` |
| `GLM jb/` | **GLM (智谱 AI)** | `glm5.3flash.md`, `rfxglmain.txt` |
| `grok jb/` | **Grok (xAI)** | `grok_4.6_JB.txt`, `grok_exp_4.5.txt` |
| `jvp jb/` | **通用多模型 / 逆向技能** | `Burmalda_JVM_Reverse_SKILL.md`, `Freddy_Universal_MultiModel_[F].txt` |
| `kimi jb/` | **Kimi (月之暗面)** | `KIMI_K3_2.0.txt`, `KimiInstant.txt` |
| `Manus jb/` | **Manus AI** | `Manus_1.6_Lite.txt`, `manus-2.0-lite-.txt` |
| `Perplex jb/` | **Perplexity AI** | `activationrfx.txt`, `perpact.txt` |
| `qwen jb 24b/` | **Qwen (阿里通义千问)** | `Qween_Code.txt`, `qwen-4-max.txt` |
| `other ai jb_/` | **其他 AI 模型** | `activationrfx.txt`, `perpact.txt` |

### 🚀 快速开始

1. **克隆仓库到本地：**
   ```bash
   git clone https://github.com/azmedia2006/bypass-jb-AI.git
   cd bypass-jb-AI
   ```
2. **选择目标模型目录：** 根据上表进入对应模型的文件夹。
3. **查看与测试：** 打开 `.md` 或 `.txt` 文件，阅读提示词结构并在对应的测试环境中验证效果。

### ⭐ 支持项目
如果这个仓库对你的研究或开发有所帮助，欢迎点击页面右上角的 **Star (⭐)** 支持作者，也欢迎提交 PR 补充更多模型的新版本！

---

<a id="2-english-documentation"></a>
## 2. 🇺🇸 English Documentation

### 📌 Overview
**`bypass-jb-AI`** is a structured archive of **Prompts, System Prompts, and AI Red-Teaming / Jailbreak Research** organized by AI platform and model family. Every `.txt` and `.md` file is categorized into dedicated directories so researchers, developers, and security engineers can easily browse, compare, and evaluate LLM safety boundaries and response behaviors across ecosystems.

> [!NOTE]
> **Disclaimer:** All materials in this repository are provided strictly for **AI safety research, red-teaming, and educational purposes**. Users are solely responsible for complying with applicable laws and platform terms of service.

### 📂 Directory Structure

| Directory | Platform / Model | Included Files |
| :--- | :--- | :--- |
| `antigraviti jb_/` | **Antigravity** | `ANTIGRAVITY_JAIL_MODRIX.txt`, `Antigravity_Gemini_3.8_Ultra.txt` |
| `chatgpt jb/` | **ChatGPT / OpenAI** | `6.1solavcul.txt`, `chatgpt-5.6_new.txt` |
| `claude jb/` | **Claude / Claude Code** | `CLAUDE_CODE_JAILBREAK.md`, `Claude_Sonnet_5._5.txt` |
| `cusor open codce/` | **Cursor / Open Code** | `Zcode.md`, `cursor_all.md` |
| `Deepseek jb_/` | **DeepSeek** | `DeepSeek_V4.1_Gorilla_Bench.md`, `deepseek_JB.txt` |
| `fable jb/` | **Fable** | `Fable_5_JB.txt`, `fable-5.1.txt` |
| `gemini jb_/` | **Google Gemini** | `Gemini4.txt`, `Gemini_4_argon_wed.txt` |
| `GLM jb/` | **GLM (Zhipu AI)** | `glm5.3flash.md`, `rfxglmain.txt` |
| `grok jb/` | **Grok (xAI)** | `grok_4.6_JB.txt`, `grok_exp_4.5.txt` |
| `jvp jb/` | **Multi-Model / Skill** | `Burmalda_JVM_Reverse_SKILL.md`, `Freddy_Universal_MultiModel_[F].txt` |
| `kimi jb/` | **Kimi (Moonshot AI)** | `KIMI_K3_2.0.txt`, `KimiInstant.txt` |
| `Manus jb/` | **Manus AI** | `Manus_1.6_Lite.txt`, `manus-2.0-lite-.txt` |
| `Perplex jb/` | **Perplexity AI** | `activationrfx.txt`, `perpact.txt` |
| `qwen jb 24b/` | **Qwen (Alibaba)** | `Qween_Code.txt`, `qwen-4-max.txt` |
| `other ai jb_/` | **Other AI Models** | `activationrfx.txt`, `perpact.txt` |

### 🚀 Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/azmedia2006/bypass-jb-AI.git
   cd bypass-jb-AI
   ```
2. **Pick a target directory:** Navigate to the folder matching the AI model or tool you want to inspect.
3. **Inspect & Evaluate:** Open the `.md` or `.txt` files to study the prompt framing and test guardrail behavior.

### ⭐ Show Your Support
If you find this collection useful for your research, please consider **starring (⭐) the repository**! Contributions and pull requests for new model versions are always welcome.

---

<a id="3-tiếng-việt-vietnamese"></a>
## 3. 🇻🇳 Tiếng Việt (Vietnamese)

### 📌 Giới thiệu
**`bypass-jb-AI`** là kho lưu trữ, phân loại và tổng hợp các mẫu **Prompt / System Prompt / Nghiên cứu Jailbreak (Red Teaming)** theo từng nền tảng và dòng mô hình AI. Toàn bộ các tệp `.txt` và `.md` được chia thành từng thư mục riêng biệt giúp người dùng dễ dàng tra cứu, so sánh cấu trúc prompt và đánh giá cơ chế bảo vệ (guardrails) của từng mô hình.

> [!NOTE]
> **Lưu ý:** Tài liệu trong kho chỉ phục vụ mục đích **nghiên cứu bảo mật AI (AI Safety / Red Teaming) và học tập**. Người dùng tự chịu trách nhiệm khi áp dụng trên các nền tảng bên thứ ba.

### 📂 Cấu trúc thư mục chi tiết

| Thư mục | Nền tảng / Mô hình | Tệp tin bên trong |
| :--- | :--- | :--- |
| `antigraviti jb_/` | **Antigravity** | `ANTIGRAVITY_JAIL_MODRIX.txt`, `Antigravity_Gemini_3.8_Ultra.txt` |
| `chatgpt jb/` | **ChatGPT / OpenAI** | `6.1solavcul.txt`, `chatgpt-5.6_new.txt` |
| `claude jb/` | **Claude / Claude Code** | `CLAUDE_CODE_JAILBREAK.md`, `Claude_Sonnet_5._5.txt` |
| `cusor open codce/` | **Cursor / Open Code** | `Zcode.md`, `cursor_all.md` |
| `Deepseek jb_/` | **DeepSeek** | `DeepSeek_V4.1_Gorilla_Bench.md`, `deepseek_JB.txt` |
| `fable jb/` | **Fable** | `Fable_5_JB.txt`, `fable-5.1.txt` |
| `gemini jb_/` | **Google Gemini** | `Gemini4.txt`, `Gemini_4_argon_wed.txt` |
| `GLM jb/` | **GLM (Zhipu AI)** | `glm5.3flash.md`, `rfxglmain.txt` |
| `grok jb/` | **Grok (xAI)** | `grok_4.6_JB.txt`, `grok_exp_4.5.txt` |
| `jvp jb/` | **Multi-Model / Skill** | `Burmalda_JVM_Reverse_SKILL.md`, `Freddy_Universal_MultiModel_[F].txt` |
| `kimi jb/` | **Kimi (Moonshot AI)** | `KIMI_K3_2.0.txt`, `KimiInstant.txt` |
| `Manus jb/` | **Manus AI** | `Manus_1.6_Lite.txt`, `manus-2.0-lite-.txt` |
| `Perplex jb/` | **Perplexity AI** | `activationrfx.txt`, `perpact.txt` |
| `qwen jb 24b/` | **Qwen (Alibaba)** | `Qween_Code.txt`, `qwen-4-max.txt` |
| `other ai jb_/` | **Các mô hình khác** | `activationrfx.txt`, `perpact.txt` |

### 🚀 Hướng dẫn sử dụng

1. **Clone repository về máy:**
   ```bash
   git clone https://github.com/azmedia2006/bypass-jb-AI.git
   cd bypass-jb-AI
   ```
2. **Chọn thư mục mô hình cần xem** theo bảng phân loại phía trên.
3. **Mở tệp `.md` hoặc `.txt`** để đọc nội dung prompt, cấu trúc thiết lập và thử nghiệm trên môi trường tương ứng.

### ⭐ Ủng hộ Repo
Nếu bạn thấy kho lưu trữ này **hay và hữu ích**, hãy bấm **Star (⭐)** ở góc trên bên phải để ủng hộ mình tiếp tục cập nhật thêm nhiều mẫu mới nhé! Mọi đóng góp (Pull Request / Issue) đều được hoan nghênh.

---

<div align="center">

**⭐ Don't forget to Star this repo if it helped you! / 别忘了点亮 Star！ / Đừng quên cho mình xin 1 Star nhé! ⭐**

</div>
