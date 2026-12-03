<div align="center">

# 🇻🇳 PyVN — Ngôn ngữ Lập trình Tiếng Việt Độc lập (Programming Language)

**PyVN là một ngôn ngữ lập trình tiếng Việt thực thụ** — sở hữu bộ Lexer Unicode, Parser, Trình biên dịch Bytecode, Optimizer và Stack VM độc lập đang phát triển, cùng Bridge sang hệ sinh thái Python 3.10+, `pyvn.ml`, Web IDE & LSP riêng.

[![Version](https://img.shields.io/badge/version-1.0.1--alpha.1-blue.svg)](https://github.com/tranhuykhang31032013-koocbiet/Pyvn/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/tranhuykhang31032013-koocbiet/Pyvn/blob/main/LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![CI](https://github.com/tranhuykhang31032013-koocbiet/Pyvn/actions/workflows/ci.yml/badge.svg)](https://github.com/tranhuykhang31032013-koocbiet/Pyvn/actions/workflows/ci.yml)
[![Made in Vietnam](https://img.shields.io/badge/Made%20in-Vietnam-da251d.svg)](#)

</div>

> **Trạng thái:** Phát hành công khai **PyVN v1.0.1-alpha.1** (Alpha, mã nguồn mở theo giấy phép [MIT](LICENSE)). API vẫn đang tiếp tục hoàn thiện; phù hợp cho học tập, nghiên cứu trình biên dịch và thử nghiệm.


## Cài đặt trực tiếp (Windows / Linux / macOS)

Không cần cài sẵn Python hay Node.js:

- **Windows (PowerShell):**
  ```powershell
  irm https://raw.githubusercontent.com/tranhuykhang31032013-koocbiet/Pyvn/main/scripts/install.ps1 | iex
  ```
  Hoặc tải trực tiếp bộ cài **`PyVN-Setup-windows-x64.exe`** / bản portable **`pyvn-windows-x64.zip`** tại [GitHub Releases](https://github.com/tranhuykhang31032013-koocbiet/Pyvn/releases).

- **Linux & macOS:**
  ```sh
  curl -fsSL https://raw.githubusercontent.com/tranhuykhang31032013-koocbiet/Pyvn/main/scripts/install.sh | sh
  ```
  Trên Ubuntu/Debian có thể tải và cài trực tiếp gói `.deb`:
  ```sh
  sudo apt install ./pyvn_amd64.deb
  ```

Mỗi bản cài đặt đều đi kèm cả hai lệnh: `pyvn` (Python Bridge + `pyvn.ml` kèm NumPy) và `pyvn-engine` (lõi VM Node.js độc lập).

## Điểm nổi bật

- **Cú pháp tiếng Việt tự nhiên & song ngữ Việt–Anh:** Hỗ trợ từ khóa (`hàm`, `trả về`, `nếu`, `cho`, `trong`, `hằng`, `trì_hoãn`), toán tử hiện đại (`|>`, `?.`, `??`, `..`/`..=`), nhận diện cả Unicode NFC lẫn NFD, và bộ từ vựng chuẩn tiếng Việt.
- **Kiến trúc Dual-Runtime:**
  - **Lõi độc lập (`engine/`):** Lexer Unicode, Parser, Bytecode Compiler, Constant-Folding Optimizer, Stack VM & LSP viết bằng Node.js ESM thuần — **không cần CPython**.
  - **Bridge Python (`pyvn/`):** Transpiler sang Python 3.10+, Linter, Formatter, DataFrame, Web Framework, Web IDE, Crypto và LSP.
- **Framework Học máy `pyvn.ml`:** Tensor đa chiều, autograd đảo chiều, `nn` (`Linear`, `Conv1d/2d`, `RNN/LSTM/GRU`, `MultiheadAttention`), `optim` (`SGD`, `Adam`, `AdamW`), `classical`, `llm` adapter và JSON checkpoint (không dùng `pickle`), chạy thuần Python hoặc tăng tốc với NumPy tùy chọn.
- **Bảo mật thực dụng:** Cache `.pyc` xác thực chữ ký **HMAC-SHA256**, Web IDE chỉ chạy `127.0.0.1` chống CSRF/DNS-rebinding bằng `X-PyVN-Token` + kiểm tra `Host`/`Origin`, và mã hóa **PBKDF2-HMAC-SHA256** 600.000 vòng.
- **Đóng gói 1 tệp duy nhất:** Chạy trực tiếp với `pyvn_single.py` (Bridge thuần stdlib) hoặc `pyvn_single_ml.pyz` (kèm đầy đủ `pyvn.ml`).

---

| Thành phần | Nền tảng | Mục đích |
| --- | --- | --- |
| Bridge `1.0.1-alpha.1` | Python 3.10+ | Biên dịch sang Python, tích hợp ML, DataFrame, Web IDE & thư viện chuẩn |
| Lõi độc lập `1.0.1-alpha.1` | Node.js 18+ | Máy ảo bytecode độc lập (`.pvc`), không phụ thuộc CPython |

Lõi độc lập không dịch chương trình sang Python hay JavaScript để `eval`/`exec`. Node/V8 là môi trường thực thi máy ảo bytecode; đây **không phải** trình biên dịch native AOT hay bản thay thế hoàn toàn CPython.

## Chạy lõi độc lập (Node.js)

Không cần cài Python hoặc thư viện npm ngoài:

```sh
node engine/cli.mjs demo_samples/demo_independent_engine.pvn
node engine/cli.mjs -c 'in("Xin chào", 2 ** 100)'
node engine/cli.mjs check demo_samples/demo_independent_engine.pvn
node engine/cli.mjs compile demo_samples/demo_independent_engine.pvn -o demo.pvc
node engine/cli.mjs run demo.pvc
node engine/cli.mjs dis demo.pvc
node engine/cli.mjs repl
node engine/cli.mjs lsp
node engine/cli.mjs doctor
node engine/cli.mjs bench --json
```

Trên Windows có thể dùng `pyvn.cmd` thay cho `node engine/cli.mjs`. Lệnh `npm start -- <đối số>` cũng chạy lõi độc lập; `npm test` chạy bộ kiểm thử Node.js.

**Ngân sách VM (opcode budget):** mỗi lần chạy của lõi Node giới hạn mặc định **10.000.000 bước opcode** (đổi bằng `--max-steps N`). Vượt ngân sách sẽ dừng an toàn với lỗi `E_STEP_LIMIT`.

## Kiến trúc lõi độc lập

```text
Mã nguồn .pvn / .pyvn
  -> Lexer Unicode NFC, INDENT/DEDENT, vị trí nguồn gốc
  -> Parser độc lập & AST riêng
  -> Compiler bytecode (.pvc v2)
  -> Bộ kiểm tra bytecode & tối ưu gấp hằng số tùy chọn
  -> Stack VM, lexical environments & thư viện chuẩn
```

- `engine/lexer.mjs`: định danh Unicode NFC, giữ nguyên chuỗi ký tự, số nguyên lớn, cụm từ khóa tiếng Việt, thụt lề.
- `engine/parser.mjs`, `engine/compiler.mjs`: phân tích cú pháp, biên dịch bytecode và disassembly.
- `engine/values.mjs`, `engine/vm.mjs`: mô hình giá trị, closure, hàm, lớp, ngoại lệ và thực thi opcode.
- `engine/stdlib.mjs`, `engine/index.mjs`: builtin, module chuẩn (`math`/`toán`, `json`, `time`/`thời_gian`, `path`/`đường_dẫn`, `itertools`) và nạp module `.pvn`/`.pyvn`.
- `engine/artifact.mjs`: định dạng bytecode phiên bản 2, kiểm tra toán hạng/khối/ngăn xếp trước khi chạy và đóng băng chunk sau xác minh.
- `engine/optimizer.mjs`: gấp hằng số scalar có giới hạn và cập nhật địa chỉ nhảy an toàn.
- `engine/lsp.mjs`: LSP stdio riêng hỗ trợ diagnostics, completion, hover, document symbols và đồng bộ UTF-16.

## Cú pháp cốt lõi

```python
hằng TÊN = "PyVN"

hàm tạo_bộ_nhân(hệ_số):
    hàm nhân(x):
        trả về x * hệ_số
    trả về nhân

gấp_ba = tạo_bộ_nhân(3)
kết_quả = [x * x cho x trong range(10) nếu x % 2 == 0]
in(TÊN, kết_quả, 7 |> gấp_ba, 2 ** 200)
```

Lõi hỗ trợ hàm/closure, đối số mặc định/positional-only/mở rộng, lambda, lớp/kế thừa C3, `super()`, `staticmethod`, `classmethod`, `property`, descriptor, vòng lặp, list/tuple/dict/set, slicing, comprehension, f-string, ngoại lệ, `hằng`, `trì_hoãn`, pipeline `|>`, `??`, `?.` và dãy `..`/`..=`.

Thư viện mẫu viết bằng chính PyVN chạy trên VM nằm tại `engine/lib/dai_so.pvn` (`đại_số`) và `engine/lib/du_lieu.pvn` (`dữ_liệu`).

## Bridge Python & Framework `pyvn.ml`

```sh
python -m pyvn demo_samples/demo_ai_neural_net.pvn
python -m pyvn demo_samples/demo_dataframe.pvn
python -m pyvn demo_samples/demo_tensor_matrix.pvn
python -m pyvn demo_samples/demo_crypto_security.pvn
python -m pyvn ide
python -m pyvn lint demo_samples
python -m pyvn lsp
python -m pyvn doctor
```

Ví dụ `pyvn.ml`:

```python
from pyvn.ml import Sequential, Linear, Activation, Adam, Trainer, TensorDataset

model = Sequential(Linear(2, 8), Activation("tanh"), Linear(8, 1), Activation("sigmoid"))
trainer = Trainer(model, Adam(model.parameters(), lr=0.05), seed=7)
trainer.fit(TensorDataset([[0, 0], [0, 1], [1, 0], [1, 1]], [[0], [1], [1], [0]]), epochs=200)
```

Backend mặc định của `pyvn.ml` là Python thuần. Có thể bật backend NumPy tùy chọn bằng `PYVN_ML_BACKEND=numpy` hoặc `set_default_backend("numpy")` sau khi cài `pip install '.[numpy]'`.

Bản đóng gói một tệp:
- `pyvn_single.py`: bản Bridge gọn một tệp (cần Python 3.10+, không nhúng `pyvn.ml`).
- `pyvn_single_ml.pyz`: gói zipapp tự chứa cả `pyvn` và `pyvn.ml`.

## Năng lực Mở rộng & Chế độ Bảo mật (1.0.1-alpha.1)

- **Lõi Node VM:** Hỗ trợ `async/await` (`bất_đồng_bộ`/`chờ` + `asyncio`), generator `yield`/`yield from` (`nhường`), `match/case` (`khớp`/`trường_hợp`), `metaclass` (`siêu_lớp`), cùng các module builtin `ml`, `dataframe`, `web` và cầu nối `py_bridge` sang CPython/C-extension.
- **Tăng tốc GPU (`pyvn.ml`):** Hỗ trợ `GPUBackend` (PyTorch CUDA/MPS và CuPy) tự động nhận diện phần cứng GPU khi khả dụng (`PYVN_ML_BACKEND=gpu`).
- **Chế độ `--sandbox`:** Lõi Node VM (`node engine/cli.mjs --sandbox`) cô lập truy cập tệp, mạng và `py_bridge` trong VM riêng; Bridge Python (`python -m pyvn --sandbox`) áp dụng kiểm tra AST + restricted builtins để chặn I/O, module hệ thống và leo frame/module (khuyến nghị kết hợp cô lập cấp OS/container cho mã hoàn toàn không tin cậy).
- **Mã hóa AEAD (`pyvn.crypto_aead`):** Hỗ trợ AES-256-GCM và ChaCha20-Poly1305 qua `cryptography` khi cài đặt, kèm fallback Encrypt-then-MAC thuần stdlib.

## Kiểm thử & Xác minh

```sh
npm test
python -m pytest -q
python scripts/build_single.py --check
python scripts/build_single_ml.py --check
python scripts/check_lexicon.py
```

## Đóng góp, Bảo mật & Giấy phép

- Xem hướng dẫn đóng góp tại [CONTRIBUTING.md](CONTRIBUTING.md) và lịch sử thay đổi tại [CHANGELOG.md](CHANGELOG.md).
- Báo cáo lỗ hổng bảo mật theo quy trình tại [SECURITY.md](SECURITY.md).
- Dự án phát hành theo giấy phép **[MIT License](LICENSE)** — Copyright © 2026 **Khang** (`tranhuykhang31032013-koocbiet`).

## Giới hạn hiện tại & Lưu ý an toàn

- **Trạng thái Alpha:** PyVN là dự án thử nghiệm phục vụ học tập và nghiên cứu trình biên dịch; chưa khuyến nghị dùng cho hệ thống production quan trọng.
- **Lõi Node.js (`engine/`):** Chậm hơn CPython (do thực thi bytecode VM bằng JavaScript trên V8) và chỉ hỗ trợ một tập con thư viện chuẩn (`math`, `json`, `time`, `path`, `itertools`, `re`, `collections`, `random`, `datetime`, `dataclasses` cơ bản, `asyncio` mô phỏng đồng bộ); chưa hỗ trợ `async for`, `async with` hay event loop bất đồng bộ thực.
- **Chế độ `--sandbox`:** Chỉ là giới hạn mềm ở tầng ứng dụng (chặn một số module/thuộc tính nguy hiểm), **không phải** sandbox cách ly hệ điều hành hay container bảo mật cho mã nguồn không đáng tin cậy.
- **Mã hóa (`pyvn/crypto.py`):** Chưa qua kiểm định bảo mật độc lập (independent security audit); chỉ nên dùng cho mục đích học tập hoặc thử nghiệm nội bộ.
- **`pyvn.ml`:** Chạy trên CPU bằng Python thuần hoặc NumPy tùy chọn, chưa hỗ trợ GPU/CUDA.
