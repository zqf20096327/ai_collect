<a id="readme-top"></a>

<div align="center">
  <h1>human-docs</h1>

  <p>
    Bộ skill cho AI agent viết tài liệu tiếng Việt như người viết và trình bày tệp Word đúng thể thức.<br>
    Dùng cho đồ án, báo cáo, tài liệu hướng dẫn và công văn theo Nghị định 30/2020/NĐ-CP, chạy được trên Claude Code, Codex, Cursor và các agent đọc chuẩn Agent Skills.
  </p>

  <p>
    <a href="#cài-đặt"><strong>Cài đặt</strong></a>
    &middot;
    <a href="#dùng-thử">Dùng thử</a>
    &middot;
    <a href="https://github.com/trhlow/human-docs/releases/latest">Bản phát hành</a>
    &middot;
    <a href="https://github.com/trhlow/human-docs/issues">Báo lỗi</a>
    &middot;
    <a href="#english">English</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/version-1.1.1-blue" alt="Phiên bản 1.1.1">
    <img src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white" alt="Python 3">
    <a href="https://github.com/trhlow/human-docs/actions/workflows/test.yml"><img src="https://github.com/trhlow/human-docs/actions/workflows/test.yml/badge.svg" alt="Kiểm thử trên GitHub Actions"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="Giấy phép MIT"></a>
  </p>
</div>

<details>
  <summary><strong>Mục lục</strong></summary>

1. [Giới thiệu](#giới-thiệu)
2. [Ví dụ](#ví-dụ)
3. [Tính năng](#tính-năng)
4. [Cách hoạt động](#cách-hoạt-động)
5. [Cài đặt](#cài-đặt)
6. [Dùng thử](#dùng-thử)
7. [Khi kết quả chưa đúng](#khi-kết-quả-chưa-đúng)
8. [Cập nhật](#cập-nhật)
9. [Phát triển và kiểm thử](#phát-triển-và-kiểm-thử)
10. [Cấu trúc thư mục](#cấu-trúc-thư-mục)
11. [Tài liệu](#tài-liệu)
12. [Góp ý](#góp-ý)
13. [Giấy phép](#giấy-phép)
14. [Tác giả](#tác-giả)
15. [Lời cảm ơn](#lời-cảm-ơn)
16. [English](#english)

</details>

## Giới thiệu

Nhờ agent viết một chương đồ án hay soạn một công văn, bạn thường nhận về văn có giọng chatbot ("không chỉ... mà còn", "mạnh mẽ", "đóng vai trò quan trọng") và tệp Word phải sửa tay: chữ màu, tiêu đề gõ số bằng tay, lề sai quy định, bảng có ô xuống dòng còn một chữ. human-docs gồm hai skill xử lý hai việc đó, mỗi skill kèm một máy quét để agent tự kiểm trước khi giao.

human-docs giúp:

- sinh viên có tệp đồ án, khóa luận đúng khổ khi trường không phát mẫu;
- người làm văn phòng có báo cáo, tài liệu hướng dẫn trình bày thống nhất;
- người soạn công văn, quyết định, tờ trình có đủ thể thức theo Phụ lục I của Nghị định 30/2020/NĐ-CP;
- ai viết bằng AI có văn bản đọc như người viết, không bịa số liệu hay nguồn.

> [!NOTE]
> Mẫu của nơi nhận luôn thắng. Trường, khoa hay công ty có tệp mẫu riêng thì đưa tệp đó cho agent; bộ định dạng dựng sẵn chỉ lấp chỗ mẫu không nói.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Ví dụ

<div align="center">
  <img src="docs/cong-van-mau.png" alt="Trang công văn mẫu do docx-layout dựng theo bộ admin: tên cơ quan và Quốc hiệu hai bên, số ký hiệu, trích yếu, Kính gửi, nội dung, nơi nhận và chức vụ người ký" width="480">
  <p>Công văn mẫu dựng bằng bộ <code>admin</code>, xuất PDF bằng Word. <code>check_docx.py --profile admin</code> báo 0 chỗ cần xem lại.</p>
</div>

Máy quét văn phong chạy trên một câu điển hình:

```console
$ python skills/humanize-writing/scripts/check.py doan.md
doan.md:1: [A1] mang lại giá trị to lớn
doan.md:1: [A8] mạnh mẽ
doan.md:1: [B3] không chỉ mang lại giá trị to lớn mà còn
3 chỗ cần xem lại (dấu hiệu, chưa phải lỗi chắc chắn).
```

Mã trong ngoặc vuông là số quy tắc trong `SKILL.md`, agent tra quy tắc đó để biết sửa thế nào.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Tính năng

### humanize-writing: viết như người

- 35 quy tắc chia năm nhóm: A nội dung (9), B từ ngữ và ngữ pháp (10), C dấu câu và trình bày (8), D lời chatbot lọt vào văn bản (5), E trích dẫn (3).
- Áp dụng cho tiếng Việt và tiếng Anh; mô tả kích hoạt viết hai thứ tiếng nên yêu cầu bằng tiếng Anh cũng gọi được.
- `scripts/check.py` quét từ vựng kiểu chatbot, cấu trúc sáo, dấu gạch dài và nhịp câu dài đều nhau; đọc tệp hoặc đầu vào chuẩn, chỉ dùng thư viện chuẩn của Python.
- Không bịa: số liệu, nguồn, tên không có thì agent báo thiếu, không tự điền.

### docx-layout: trình bày tệp Word

- 11 quy tắc nhóm F cho chữ, đoạn, tiêu đề, bảng, ảnh, danh sách và thuộc tính tệp.
- Bốn bộ định dạng dựng sẵn:

  | Bộ | Dùng cho | Điểm chính |
  |---|---|---|
  | `thesis` | Đồ án, khóa luận, luận văn khi trường không phát mẫu | "CHƯƠNG 1: ..." / 1.1 / 1.1.1 do Word đánh số, cỡ 13, giãn dòng 1,5 |
  | `report` | Báo cáo, đề xuất, kế hoạch trong công ty | 1. / 1.1. / 1.1.1., đoạn thụt đầu dòng 1,27 cm |
  | `guide` | Tài liệu hướng dẫn, quy trình | Như `report`, các bước đánh số bằng `steps` |
  | `admin` | Văn bản hành chính theo Nghị định 30/2020/NĐ-CP | Đủ thể thức, cỡ 14, số trang ở lề trên, không hiện ở trang đầu |

- Thông số của `thesis` chọn từ khảo sát quy định trình bày của 22 trường (26/11/2026): một lựa chọn vào bộ định dạng khi chiếm từ 80 % số văn bản có nêu nó.
- `scripts/word_style.py` dựng tệp: `setup`, `table`, `picture`, `bullets`, `steps`, `code`, `admin_header`, `admin_signature`, `kinh_gui` và các hàm khác.
- `scripts/check_docx.py` tìm chữ màu, tiêu đề gõ số tay, ô bảng xuống dòng còn một chữ, lề sai bộ định dạng; nếu `humanize-writing` nằm cạnh thì quét luôn văn phong của chữ trong tệp.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Cách hoạt động

```mermaid
flowchart LR
    U["Yêu cầu của bạn"] --> A["AI agent"]
    A -->|"phần chữ"| H["humanize-writing<br/>check.py"]
    A -->|"tệp Word"| D["docx-layout<br/>word_style.py"]
    D --> F[".docx"]
    F --> C["check_docx.py"]
    C --> P["Xuất PDF,<br/>xem từng trang"]
```

Agent thấy việc đang làm khớp mô tả của skill nên tự gọi skill, bạn không cần gõ lệnh.

Với phần chữ, agent không chỉ đổi những từ "nghe giống AI". Nó đọc từng đoạn và hỏi: đoạn này có tên, số, ngày, việc cụ thể không? Câu thay tên dự án khác vào mà vẫn đúng là câu rỗng, phải viết lại. Sau đó `check.py` bắt phần máy bắt được.

Với tệp Word, agent hỏi trước bạn có mẫu của nơi nhận không. Có thì dựng trên mẫu đó, không thì chọn bộ định dạng theo loại tài liệu. Agent dựng tệp bằng python-docx, chạy `check_docx.py`, rồi xuất PDF xem từng trang, vì có lỗi chỉ thấy khi nhìn trang như ảnh mờ hay trang trống.

Cần một tài liệu mới mà chưa có mẫu, chưa có nội dung, agent hỏi đúng một lần trong một tin nhắn: những gì nó không tự suy ra được, quyền đọc thư mục dự án (không đụng tới `.env`, khóa, mật khẩu) và quyền chạy các lệnh chỉ đọc hoặc đo như chạy test. Khi giao tệp, nó nói rõ đã chọn gì thay bạn và mỗi con số lấy từ đâu.

Với công văn, tên cơ quan, số văn bản, người ký là thông tin của bạn: agent hỏi, hoặc để dấu chấm như mẫu của Nghị định, không đặt tên giả.

| Thành phần | Công nghệ |
|---|---|
| Skill | `SKILL.md` theo chuẩn Agent Skills (frontmatter YAML, kiểm bằng YAML chặt trong CI) |
| Dựng và kiểm tệp Word | Python 3, python-docx |
| Đo bề rộng chữ (không bắt buộc) | PyMuPDF, đo bằng font Times New Roman thật để đoán chỗ Word ngắt dòng trong ô bảng |
| Xem trang | Microsoft Word (Windows) hoặc LibreOffice để xuất PDF |
| Kiểm thử | Selftest của hai máy quét, GitHub Actions trên Windows, macOS, Linux |

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Cài đặt

### Yêu cầu

- Python 3 và `python-docx` (`pip install python-docx`) để dựng và kiểm tệp Word.
- `pymupdf` (`pip install pymupdf`), không bắt buộc.
- Microsoft Word hoặc LibreOffice để xuất PDF và xem trang.

Mỗi công cụ cài riêng. Dùng nhiều công cụ thì cài cho từng cái.

### Claude Code

1. Thêm marketplace của repo này:
   ```bash
   /plugin marketplace add trhlow/human-docs
   ```
2. Cài plugin (gửi riêng, sau lệnh trên):
   ```bash
   /plugin install human-docs@human-docs
   ```

Từ terminal thì dùng `claude plugin marketplace add trhlow/human-docs` và `claude plugin install human-docs@human-docs`. Hai skill có tên `/human-docs:humanize-writing` và `/human-docs:docx-layout`; Claude cũng tự gọi khi việc đang làm khớp mô tả.

### Codex

Cài bằng CLI [skills](https://github.com/vercel-labs/skills) (cần Node.js 22.20 trở lên). Skill vào `~/.agents/skills`, thư mục Codex đọc:

```bash
npx skills add trhlow/human-docs -g -a codex
```

Trong Codex, gọi skill bằng `$humanize-writing` hoặc `$docx-layout`, hoặc chỉ cần mô tả việc cần làm. Cách gõ `/human-docs:humanize-writing` là của Claude Code.

### Cursor, Gemini CLI, GitHub Copilot, OpenCode, Antigravity

```bash
npx skills add trhlow/human-docs -g
```

Lệnh hỏi chọn agent. Muốn chỉ định thì thêm `-a cursor`, `-a gemini-cli`, `-a github-copilot`, `-a opencode` hoặc `-a antigravity`. Bỏ `-g` để chỉ cài vào dự án hiện tại. Chỉ cần một skill thì thêm `--skill docx-layout` hoặc `--skill humanize-writing`.

### Chép tay

Chép hai thư mục trong `skills/` vào thư mục skill của agent, ví dụ `~/.claude/skills/` cho Claude Code, `~/.agents/skills/` cho Codex. Giữ hai thư mục nằm cạnh nhau để `check_docx.py` tìm được `check.py`.

### claude.ai

Tải `humanize-writing.zip` và `docx-layout.zip` ở trang [Releases](https://github.com/trhlow/human-docs/releases/latest) rồi đưa lên phần Skills của claude.ai. Script chỉ chạy được khi bật chức năng chạy mã.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Dùng thử

1. Mở agent trong một thư mục dự án bất kỳ, gõ: "Soạn công văn gửi các phòng ban đề nghị nộp báo cáo năm 2026, xuất ra Word."
2. Agent gọi `docx-layout` với bộ `admin` và hỏi một lần những gì còn thiếu: tên cơ quan, số ký hiệu, người ký. Trả lời, hoặc bảo để trống.
3. Agent dựng tệp `.docx`, chạy `check_docx.py --profile admin` và báo số chỗ cần xem lại.
4. Mở tệp trong Word: Quốc hiệu và tên cơ quan nằm hai bên, chữ Times New Roman đen cỡ 14, "Kính gửi", nơi nhận và chữ ký đúng vị trí như ảnh ở mục [Ví dụ](#ví-dụ).
5. Thử phần chữ: dán một đoạn văn do AI viết và nhờ "viết lại cho tự nhiên". Agent gọi `humanize-writing`, sửa nội dung rỗng chứ không chỉ đổi từ, rồi chạy `check.py` trên bản mới.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Khi kết quả chưa đúng

- Máy quét văn phong báo dấu hiệu, chưa phải lỗi chắc chắn. Văn trang trọng hay dùng từ nối không tự động là văn AI; nhiều dấu hiệu dồn trong một đoạn mới đáng sửa.
- Tệp Word khác yêu cầu của trường hay cơ quan: đưa tệp mẫu cho agent.
- Ô bảng vẫn còn một chữ ở dòng cuối sau khi tự chia cột: sửa câu chữ của ô cho ngắn hoặc dài ra.
- Extension Codex trên VS Code báo "Failed to fetch dynamically imported module ... webview/assets/....js": đây là lỗi giao diện của extension, không do skill (skill không có tệp .js nào). Thử Developer: Reload Window hoặc khởi động lại VS Code.
- Lỗi của skill hoặc script: mở [issue](https://github.com/trhlow/human-docs/issues), kèm tệp .docx (đã bỏ thông tin riêng) và lệnh đã chạy.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Cập nhật

- Claude Code: `claude plugin marketplace update human-docs`, rồi `claude plugin update human-docs@human-docs` và khởi động lại Claude Code.
- Cài bằng `npx skills`: `npx skills update`.

### Cập nhật trên Windows khi dùng Codex

Đừng nhờ Codex chạy lệnh cập nhật: Codex chạy lệnh trong sandbox không có mạng, nên `npx` tải gói không được và lệnh đứng im. Tự chạy trong một cửa sổ dòng lệnh thường:

1. Mở Command Prompt (cmd). PowerShell mặc định chặn tệp `npx.ps1`; nếu dùng PowerShell thì gõ `npx.cmd` thay cho `npx`.
2. Chạy:
   ```
   npx skills update
   ```
3. Ở mục "Update scope", dùng phím mũi tên chọn phạm vi toàn máy (global), không nhấn Enter ngay ở "Project". Chọn Project khi đứng ở thư mục người dùng thì lệnh báo "No project skills to update" và không cập nhật gì. Nếu trước đây cài vào một dự án (không có `-g`), `cd` vào thư mục dự án đó rồi mới chạy và giữ Project.
4. Khởi động lại Codex.

Vẫn không được thì cài đè bằng lệnh cài ban đầu: `npx skills add trhlow/human-docs -g -a codex`. Không dùng được `npx` thì tải `humanize-writing.zip` và `docx-layout.zip` ở trang [Releases](https://github.com/trhlow/human-docs/releases/latest), giải nén đè lên hai thư mục cùng tên trong `%USERPROFILE%\.agents\skills\`, giữ hai thư mục nằm cạnh nhau.

Kiểm tra đã lên bản mới: mở `%USERPROFILE%\.agents\skills\humanize-writing\SKILL.md`, tìm dòng bắt đầu bằng "E3." (có từ bản 1.1.1).

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Phát triển và kiểm thử

Cần Python 3, `python-docx`; `pymupdf` và `pyyaml` để chạy đủ như CI.

```bash
pip install python-docx pymupdf pyyaml
python skills/humanize-writing/scripts/check.py --selftest
python skills/docx-layout/scripts/check_docx.py --selftest
claude plugin validate --strict .
```

| Bộ kiểm thử | Lệnh | Kết quả (08/12/2026, Python 3.13, python-docx 1.2.0) |
|---|---|---|
| Máy quét văn phong | `check.py --selftest` | `selftest ok` |
| Máy quét tệp Word | `check_docx.py --selftest` | `selftest ok` |
| Công văn mẫu | `check_docx.py --profile admin` | 0 chỗ cần xem lại |

[GitHub Actions](.github/workflows/test.yml) chạy hai selftest và kiểm frontmatter của `SKILL.md` bằng YAML chặt trên Windows, macOS và Linux sau mỗi lần push. Thay đổi về trình bày còn phải dựng một tệp mẫu, xuất PDF và xem trang; quy trình đầy đủ ở [AGENTS.md](AGENTS.md).

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Cấu trúc thư mục

```
├── .claude-plugin/          marketplace.json, plugin.json cho Claude Code
├── .github/                 CI chạy selftest, mẫu issue "Đề xuất quy tắc"
├── docs/                    ảnh dùng trong README
├── skills/
│   ├── humanize-writing/    SKILL.md, scripts/check.py
│   └── docx-layout/         SKILL.md, references/, scripts/word_style.py, scripts/check_docx.py
├── AGENTS.md                quy tắc cho người và agent sửa repo này
└── LICENSE
```

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Tài liệu

| Tài liệu | Tệp |
|---|---|
| Quy tắc viết như người (A đến E) và nguồn | [skills/humanize-writing/SKILL.md](skills/humanize-writing/SKILL.md) |
| Quy trình trình bày Word và quy tắc F | [skills/docx-layout/SKILL.md](skills/docx-layout/SKILL.md) |
| Thông số và nguồn của bốn bộ định dạng | [skills/docx-layout/references/profiles.md](skills/docx-layout/references/profiles.md) |
| Khảo sát quy định trình bày của 22 trường | [skills/docx-layout/references/survey.md](skills/docx-layout/references/survey.md) |
| Thu thập nội dung cho tài liệu mới | [skills/docx-layout/references/gather.md](skills/docx-layout/references/gather.md) |
| Cách làm và các bẫy của python-docx | [skills/docx-layout/references/word-howto.md](skills/docx-layout/references/word-howto.md) |

Thông số của `admin` trích nguyên văn từ Phụ lục I của Nghị định, ghi số mục. Ba bộ còn lại là mặc định của skill, nằm trong khoảng Nghị định cho phép, và được ghi rõ là mặc định.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Góp ý

Thấy lỗi thì mở [issue](https://github.com/trhlow/human-docs/issues). Muốn thêm loại tài liệu hay sửa thông số thì dùng mẫu "Đề xuất quy tắc", kèm văn bản gốc của quy định. Trước khi sửa code, đọc [AGENTS.md](AGENTS.md): quy tắc nguồn cho thông số và các lệnh kiểm tra nằm ở đó.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Giấy phép

Phát hành theo [giấy phép MIT](LICENSE).

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Tác giả

trhlow, GitHub [@trhlow](https://github.com/trhlow).

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Lời cảm ơn

- Trang Wikipedia [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing): nguồn chính cho các dấu hiệu văn AI của `humanize-writing`; các nguồn khác liệt kê cuối `SKILL.md`.
- Nghị định 30/2020/NĐ-CP về công tác văn thư: thể thức của bộ `admin`.
- [vercel-labs/skills](https://github.com/vercel-labs/skills): CLI cài skill cho Codex, Cursor và các agent khác.
- [obra/superpowers](https://github.com/obra/superpowers): mẫu bố cục repo, `AGENTS.md` và CI cho bộ skill.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## English

human-docs gives coding agents two skills for Vietnamese (and English) documents. `humanize-writing` keeps prose free of AI tells: concrete content over inflated claims, no chatbot phrasing, natural rhythm, no invented sources, plus a pattern scanner. `docx-layout` lays out Word files with python-docx by document type: `thesis`, `report`, `guide`, and `admin` for Vietnamese administrative documents per Decree 30/2020/ND-CP. A recipient's template always wins. It also ships a checker.

Install in Claude Code with `/plugin marketplace add trhlow/human-docs`, then `/plugin install human-docs@human-docs`. In Codex, Cursor, Gemini CLI, GitHub Copilot and other agents, run `npx skills add trhlow/human-docs -g` (add `-a <agent>` to target one). It requires Python 3 and `python-docx`; `pymupdf` is optional. The skill text is in Vietnamese, but the trigger descriptions are bilingual, so English requests work too.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>
