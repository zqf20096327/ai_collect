# GunEx
<img width="1652" height="1102" alt="GunEx" src="https://github.com/user-attachments/assets/2f36d5e3-a043-483f-aab7-0ee201ab618c" />

**내 PC에서, 내 LLM으로, 내 업무를 자동화하세요.**

Ollama · vLLM · OpenAI Compatible API

코드 작성부터 서버 점검, 문서 작업, 반복 업무 자동화까지 — GunEx는 개인의 요청을 실행하는 AI 업무 에이전트입니다.
<img width="700" height="378" alt="gunex-demo" src="https://github.com/user-attachments/assets/074800ff-393b-4e7f-ac7c-84c73bb07a82" />

> ☞ 제품 소개와 무료 다운로드는 회사 홈페이지에서 만나보세요: **[www.ebsoft.kr/gunex](https://www.ebsoft.kr/gunex)** · **[무료 다운로드](https://www.ebsoft.kr/gunex/free)**

## 다운로드

- [Windows 무료 다운로드](https://github.com/ebsoft-kr/gunex/releases/latest) — 최신 릴리스에서 설치 파일을 받아 바로 설치하세요.
- 회원가입이 필요 없습니다. 개인 및 회사 내 개인 사용은 무료이며, LLM API 비용만 별도로 발생합니다.

## 설치 방법

1. [최신 릴리스](https://github.com/ebsoft-kr/gunex/releases/latest)에서 설치 파일을 다운로드합니다.
2. 설치 파일을 실행하고 사용권 계약을 동의한 뒤 **Next**를 누릅니다.
3. 설치 폴더를 지정합니다. 별도 경로 없이 기본 값(`C:\Program Files\GunEx`)을 그대로 사용하셔도 됩니다.
4. **Install**를 눌러 설치를 진행하고, **Finish**로 설치를 마무리합니다.
5. GunEx를 실행한 뒤 사용할 LLM 연결(Ollama, vLLM, OpenAI Compatible API 중 하나)을 설정하면 바로 업무를 시작할 수 있습니다.

> **중요:** GunEx가 정상 동작하려면 **Microsoft .NET Hosting Bundle**이 함께 설치되어 있어야 합니다. 설치 중에 자동으로 안내되지만, 없는 환경에서는 Microsoft 공식 다운로드 페이지 [Download .NET](https://dotnet.microsoft.com/en-us/download/dotnet)에서 사용할 .NET 버전을 선택한 뒤, ASP.NET Core Runtime 항목의 Windows 행에 있는 **Hosting Bundle** 설치 파일을 받아 설치하고 GunEx를 실행해 주세요.

### 초기 LLM 연결 설정

GunEx를 처음 실행하면 사용할 LLM을 연결해야 합니다. **직접 연결**로 Ollama, vLLM 등 로컬 모델이나 OpenAI Compatible API를 바로 연결할 수 있습니다.

1. 왼쪽 아래 **G 아바타 버튼**을 누릅니다.
2. **설정 → LLM 연결 → 직접 연결** 탭으로 이동합니다.
3. **새 연결**을 선택하고 사용할 LLM의 **서버 주소(Base URL)**를 입력합니다. API 인증키가 있는 경우 함께 입력합니다.
4. **연결 테스트**를 눌러 성공을 확인한 뒤 **저장**합니다.
5. 연결이 확인되면 새 채팅에서 바로 업무를 시작할 수 있습니다.

## 주요 기능

- **개발 업무** — 코드 작성·리뷰, 서버 점검, 배포 지원
- **문서 작업** — 보고서 정리, 문서 디지털화, Office/한글 문서 자동화
- **반복 업무 자동화** — 스케줄 작업, RPA 연결, MCP 도구 연동
- **내장 LLM 지원** — Ollama, vLLM 등 로컬 모델로 오프라인 실행 가능

## 요구 사항

- Windows 10/11 (x64)
- **Microsoft .NET Hosting Bundle** (GunEx와 반드시 함께 설치해야 합니다)
- 로컬 LLM(Ollama 등) 또는 OpenAI Compatible API 접근 환경

---

# GunEx (English)

**Automate your work on your PC, with your own LLM.**

Ollama · vLLM · OpenAI Compatible API

From writing code and checking servers to document work and repetitive-task automation — GunEx is an AI work agent that turns your requests into results.

## Download

- [Free for Windows](https://github.com/ebsoft-kr/gunex/releases/latest) — grab the installer from the latest release.
- No sign-up required. Free for personal use at home and in your company; only your LLM API costs apply.

## Installation

1. Download the installer from the [latest release](https://github.com/ebsoft-kr/gunex/releases/latest).
2. Run the installer, accept the license agreement, and click **Next**.
3. Choose the installation folder. The default (`C:\Program Files\GunEx`) works fine for most users.
4. Click **Install** and finish the setup with **Finish**.
5. Launch GunEx and configure your LLM connection (Ollama, vLLM, or any OpenAI Compatible API) to start working right away.

> **Important:** GunEx requires the **Microsoft .NET Hosting Bundle** to run properly. The installer will guide you if it is missing; otherwise, go to the official Microsoft [Download .NET](https://dotnet.microsoft.com/en-us/download/dotnet) page, pick the .NET version you need, and under ASP.NET Core Runtime download the **Hosting Bundle** installer from the Windows row, install it, and then launch GunEx.

### First-time LLM connection

When you launch GunEx for the first time, connect the LLM you want to use. With **Direct connection**, you can hook up local models such as Ollama or vLLM, or any OpenAI Compatible API.

1. Click the **G avatar button** at the bottom left.
2. Go to **Settings → LLM Connection → Direct connection**.
3. Choose **New connection** and enter the **server address (Base URL)** of your LLM. Add the API key if your provider requires one.
4. Click **Test connection**, then **Save** once the test succeeds.
5. Once connected, open a new chat and start working right away.

## Highlights

- **Development** — write and review code, inspect servers, assist deployments
- **Documents** — reports, document digitization, Office/HWP automation
- **Automation** — scheduled jobs, RPA links, MCP tool integrations
- **Local LLMs** — run offline with Ollama, vLLM, and other local models

## Requirements

- Windows 10/11 (x64)
- **Microsoft .NET Hosting Bundle** (must be installed alongside GunEx)
- A local LLM (Ollama, etc.) or OpenAI Compatible API access

---

## 회사 소개 / About EBSoft

**이비소프트(EBSoft)**는 기업 업무현장의 AI 자동화 솔루션을 연구·개발하는 소프트웨어 기업입니다. GunEx를 비롯해 SR 관리, 결함 분석, 문서 디지털화 등 기업 업무에 바로 쓰이는 AI 제품을 직접 설계하고 공급합니다.

EBSoft builds enterprise AI automation software, including GunEx, SR management, defect analysis, and document digitization products.

- 회사 홈페이지 / Website: https://www.ebsoft.kr
- 제품 소개 / Product: https://www.ebsoft.kr/gunex
- 무료 다운로드 / Free download: https://www.ebsoft.kr/gunex/free
- 기업용(GunEx Enterprise) 문의 / Enterprise inquiry: https://www.ebsoft.kr/?service=gunex#contact

## 라이선스 / License

GunEx는 무료 설치 프로그램입니다. 설치 파일의 재배포 및 상업적 이용은 제한될 수 있습니다. 자세한 내용은 EBSoft로 문의해 주세요.
GunEx is distributed as a free installer. Redistribution and commercial use of the installer may be restricted. Contact EBSoft for details.

© EBSoft
