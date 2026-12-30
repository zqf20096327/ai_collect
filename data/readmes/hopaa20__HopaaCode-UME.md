# HopaaCode UME

**Universal Model Engine â€” ONE ENGINE. EVERY MODEL. UNLIMITED POSSIBILITIES.**

HopaaCode UME is a native Windows desktop application for running GGUF language models on
your own hardware, with optional cloud providers, agents, multi-model pipelines, plugins and
an authenticated local OpenAI-compatible API. It opens a real Win32 + WebView2 window â€” not a
browser tab.

- **Version:** 0.4.0
- **Platform:** Windows 10 (1809+) and Windows 11, x64
- **Website:** https://hopaa20.github.io/HopaaCode-UME/
- **Owner:** HopaaCode â€” https://www.facebook.com/share/1AH7px8mXe/

## Download

| File | Size | SHA-256 |
| --- | --- | --- |
| [Windows installer — All-in-One (CPU + CUDA 12.4 + Vulkan)](https://github.com/hopaa20/HopaaCode-UME/releases/latest/download/HopaaCode_UME_AllInOne_Setup_x64.exe) | 366.4 MB | `1f2ed8f7f787df77d837dd097e2a8a3859eaac480b73a5246d088525ce3dbfcf` |
| [Source archive](https://github.com/hopaa20/HopaaCode-UME/releases/latest/download/HopaaCode_UME_Source.zip) | 3.5 MB | `84b8f49f32b50941a0dba3cbdf01e81288b33a33d0b4e322d62f3d22e2e59e01` |
| [Release notes (PDF)](https://github.com/hopaa20/HopaaCode-UME/releases/latest/download/RELEASE_NOTES.pdf) | 13 KB | `d672135b7a1a8b69a1cda3360330249963fe0480ef1f589ec8ab82670d351350` |

The full checksum list is available as
[SHA256SUMS.txt](https://github.com/hopaa20/HopaaCode-UME/releases/latest/download/SHA256SUMS.txt)
and in [SHA256SUMS.txt](SHA256SUMS.txt).

> **Update 2026-12-09 — 0.4.0.** External toolchains (Ghidra, the APK toolchain with
> apktool/Egyca, and ILSpy) are detected, really tested and launched from the workbench
> and through the agent; settings pages gained sticky headers and scroll controls.
> Download again and check the new SHA-256 digests.

> **Unsigned build.** SmartScreen may warn. Verify every file against the published SHA-256
> digest before running it.

## Highlights

- Native Windows shell (`ume_shell.exe`) hosting the UI in WebView2.
- Real local inference through llama.cpp with streamed output and measured throughput.
- Model library, GGUF inspection, runtime manager and measured benchmarks.
- OpenAI-compatible and Anthropic adapters with DPAPI-stored keys and model discovery.
- Chat model-source selector: local engine or a configured provider, with its live model list.
- Agent workspace and inline agent chat, planner/worker/critic pipelines, persisted
  run history, interactive approvals and the GodMode multi-model race filter.
- Reverse-engineering toolchain detection & launch (Ghidra / APK / ILSpy) from the UI and the agent.
- Out-of-process plugins with a hard timeout and an invoke tester.
- Authenticated loopback API, update check and SHA-256 verified downloads.
- English and full Arabic (RTL), seven themes, seventeen sections.
- One All-in-One installer with CPU, CUDA 12.4 and Vulkan backends.

## What this release does not claim

- DirectML is not implemented; the app reports it as unavailable.
- Cloud adapters are verified against a local mock, not a live paid provider call.
- The installers are unsigned; code signing is pending a certificate.
- Plugins are process-isolated with a timeout, not OS-sandboxed or signature-verified.
- Clean-VM installation validation has not been performed yet.

## Membership

Membership is handled through GitHub. Open a
[membership request](https://github.com/hopaa20/HopaaCode-UME/issues/new?template=membership.yml);
the maintainer reviews it and applies the `member` label. There is no separate password and
no imitation login. The site shows the real count of approved requests.

Discussion happens in the [community forum](https://github.com/hopaa20/HopaaCode-UME/discussions)
(Announcements, General, Ideas, Q&A, Polls, Show and tell).

## Admin

The [admin console](https://hopaa20.github.io/HopaaCode-UME/admin.html) links to GitHub
repository settings, issues, releases, actions and Pages. Access is enforced by GitHub; the
page itself stores no credentials and grants nothing.

## Source code

The full source repository is private (owner-only). A source archive
(`HopaaCode_UME_Source.zip`) is attached to the release for inspection and building under the
proprietary license; no model weights are included. This repository hosts the public site,
documentation and release downloads.

## License

Proprietary. See [LICENSE](LICENSE). No license is granted to copy, modify or redistribute
the software without written permission from the copyright holder. Third-party components
keep their own licenses.

## Contact

- Facebook page: https://www.facebook.com/profile.php?id=61597264150286
- Facebook (personal profile): https://www.facebook.com/share/1AH7px8mXe/
