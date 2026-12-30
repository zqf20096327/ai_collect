<div align="center">

<img src="docs/images/hero.svg" alt="Vomic" width="100%">

<h3>Real-time AI voice changer (RVC) for Windows</h3>

<a href="https://github.com/eYushaa/Vomic-RVC-Voice-Changer/releases"><img src="https://img.shields.io/github/v/release/eYushaa/Vomic-RVC-Voice-Changer?style=for-the-badge&labelColor=23231f&color=f0513f" alt="Release"></a> <a href="https://github.com/eYushaa/Vomic-RVC-Voice-Changer/releases"><img src="https://img.shields.io/badge/Windows-10%20%2F%2011-d99a6c?style=for-the-badge&labelColor=23231f" alt="Windows 10 / 11"></a> <a href="docs/RVC_INTEGRATION.md"><img src="https://img.shields.io/badge/RVC-v1%20%2F%20v2-d99a6c?style=for-the-badge&labelColor=23231f" alt="RVC v1 / v2"></a> <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-76746b?style=for-the-badge&labelColor=23231f" alt="License MIT"></a>

<b>English</b> · <a href="docs/readme/README.tr.md">Türkçe</a> · <a href="docs/readme/README.de.md">Deutsch</a> · <a href="docs/readme/README.fr.md">Français</a> · <a href="docs/readme/README.ru.md">Русский</a> · <a href="docs/readme/README.zh.md">中文</a> · <a href="docs/readme/README.ja.md">日本語</a> · <a href="docs/readme/README.he.md">עברית</a> · <a href="docs/readme/README.ar.md">العربية</a> · <a href="docs/readme/README.fa.md">فارسی</a>

</div>

https://github.com/user-attachments/assets/c8377b94-05bf-4023-ad8f-357d6fd1cb49

**Speak live with any RVC voice: load a model, talk, and your voice comes out as the new one about 40 ms later (RTX 3060).**

Use it in Discord, in games and on stream. 35 effects, a noise filter and recording are built in. Everything runs on your own computer and nothing is uploaded.

<p align="center"><img src="docs/images/screenshot.png" alt="Vomic" width="92%"><br><img src="docs/images/effect-deep.png" alt="Deep Voice" width="46%"><img src="docs/images/effect-warm.png" alt="Warm Voice" width="46%"></p>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top"><h3>🎭 AI voices</h3>Load any RVC v1 or v2 model and speak with it live. On an RTX 3060 the sound is only about 40 ms behind you.</td>
<td width="50%" valign="top"><h3>🎛️ 35 effects and tools</h3>Radio, robot, cathedral, helium, equalizer, compressor and more. They work on the AI voice too.</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🔇 Noise filter</h3>A neural network removes fans, keyboards and hiss before your voice is changed.</td>
<td width="50%" valign="top"><h3>🎧 Virtual microphone</h3>Send the new voice to Discord, OBS or games through VB-CABLE.</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>⏺️ Recording</h3>Record the changed voice, your original voice, or both, as WAV, FLAC or MP3.</td>
<td width="50%" valign="top"><h3>🔌 <a href="docs/API.md">Local API</a></h3>Bots, games and stream decks can switch voices, listen live and convert files over HTTP and WebSocket.</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🪟 Stays in the tray</h3>Close the window and your voice keeps running.</td>
<td width="50%" valign="top"><h3>🔒 Private</h3>No account and no cloud. Recordings and models stay on your computer.</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🌍 Ten languages</h3>English, German, French, Turkish, Russian, Japanese, Chinese, Arabic, Persian and Hebrew.</td>
<td width="50%" valign="top"><h3>🧭 Two layouts</h3>The classic window, or a side bar with voices, noise filter, effects and recordings.</td>
</tr>
</table>

## 🆕 New in 2.0.2

- A more natural AI voice: with short chunks there was a faint robotic buzz under it. It is gone.
- Recordings are stereo and can be saved as WAV, FLAC or MP3.
- The app speaks ten languages and follows your computer.
- Two layouts: **Classic**, or **Sidebar** with everything behind icons at the left edge.
- Click a waveform or drag along it to play from there. A finished recording can also wait behind the microphone, ready to play.
- AI voices can be deleted, and there are 21 new icons to tell them apart.
- The icon next to the clock switches **AI Voice** on and off and opens the settings.
- More animation, which you can turn off, and no more freezing when a page or panel opens.

<p align="center"><img src="docs/images/sidebar.png" alt="Vomic" width="80%"></p>

<details open>
<summary><h2>📊 Real benchmark</h2></summary>

For a more comfortable experience, visit [our page](https://vomic-rvc.github.io/#benchmark).

Vomic and [w-okada v3](https://github.com/w-okada/voice-changer) changed the same 22 recordings on the same RTX 3060: eleven languages, a man and a woman in each, 15 seconds long, fed at the speed of speech.

**Fastest conversion: 5.8 ms** with Vomic, 13.1 ms with w-okada v3 (both with 10 ms chunks).

<p align="center"><b>Time to convert one chunk (shorter is better)</b><br><img src="docs/images/convert.svg" alt="Time to convert one chunk (shorter is better)" width="92%"></p>

| Chunk | Vomic | w-okada v3 | Vomic<br>sound (0–10) | w-okada v3<br>sound (0–10) |
| :-- | :-: | :-: | :-: | :-: |
| 10 ms | **5.8 ms**<br>🟢 **better sound** | 13.1 ms<br>🔴 **can’t keep up** | **8.5** | 2.0 |
| 20 ms | **8.5 ms**<br>🟢 **better sound** | 13.8 ms | **8.6** | 3.1 |
| 40 ms | **8.2 ms**<br>🟢 **better sound** | 16.5 ms | **8.3** | 3.6 |
| 80 ms | **8.5 ms**<br>🟢 **better sound** | 27.9 ms | **8.2** | 3.9 |

**An AI listener (Gemini) that was not told which program it was hearing preferred Vomic in all 88 comparisons.** Vomic is faster at every chunk length. A chunk has to be converted faster than it lasts, or the voice breaks up.

<details>
<summary><h3>🔊 Listen</h3></summary>

Each number is a chunk length in ms and opens the sound.

<details open>
<summary><b>English</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/en_m.mp3) | [10](https://vomic-rvc.github.io/bench/en_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/en_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/en_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/en_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/en_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/en_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/en_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/en_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/en_f.mp3) | [10](https://vomic-rvc.github.io/bench/en_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/en_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/en_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/en_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/en_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/en_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/en_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/en_f_o80.mp3) |

</details>

<details open>
<summary><b>Türkçe</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/tr_m.mp3) | [10](https://vomic-rvc.github.io/bench/tr_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/tr_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/tr_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/tr_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/tr_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/tr_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/tr_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/tr_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/tr_f.mp3) | [10](https://vomic-rvc.github.io/bench/tr_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/tr_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/tr_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/tr_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/tr_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/tr_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/tr_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/tr_f_o80.mp3) |

</details>

<details open>
<summary><b>Deutsch</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/de_m.mp3) | [10](https://vomic-rvc.github.io/bench/de_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/de_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/de_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/de_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/de_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/de_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/de_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/de_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/de_f.mp3) | [10](https://vomic-rvc.github.io/bench/de_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/de_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/de_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/de_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/de_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/de_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/de_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/de_f_o80.mp3) |

</details>

<details>
<summary><b>Français</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/fr_m.mp3) | [10](https://vomic-rvc.github.io/bench/fr_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/fr_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/fr_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/fr_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/fr_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/fr_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/fr_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/fr_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/fr_f.mp3) | [10](https://vomic-rvc.github.io/bench/fr_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/fr_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/fr_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/fr_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/fr_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/fr_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/fr_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/fr_f_o80.mp3) |

</details>

<details>
<summary><b>Русский</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/ru_m.mp3) | [10](https://vomic-rvc.github.io/bench/ru_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/ru_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/ru_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/ru_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/ru_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/ru_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/ru_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/ru_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/ru_f.mp3) | [10](https://vomic-rvc.github.io/bench/ru_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/ru_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/ru_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/ru_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/ru_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/ru_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/ru_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/ru_f_o80.mp3) |

</details>

<details>
<summary><b>中文</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/zh_m.mp3) | [10](https://vomic-rvc.github.io/bench/zh_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/zh_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/zh_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/zh_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/zh_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/zh_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/zh_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/zh_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/zh_f.mp3) | [10](https://vomic-rvc.github.io/bench/zh_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/zh_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/zh_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/zh_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/zh_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/zh_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/zh_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/zh_f_o80.mp3) |

</details>

<details>
<summary><b>日本語</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/ja_m.mp3) | [10](https://vomic-rvc.github.io/bench/ja_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/ja_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/ja_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/ja_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/ja_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/ja_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/ja_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/ja_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/ja_f.mp3) | [10](https://vomic-rvc.github.io/bench/ja_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/ja_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/ja_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/ja_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/ja_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/ja_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/ja_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/ja_f_o80.mp3) |

</details>

<details>
<summary><b>Español</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/es_m.mp3) | [10](https://vomic-rvc.github.io/bench/es_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/es_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/es_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/es_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/es_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/es_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/es_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/es_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/es_f.mp3) | [10](https://vomic-rvc.github.io/bench/es_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/es_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/es_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/es_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/es_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/es_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/es_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/es_f_o80.mp3) |

</details>

<details>
<summary><b>עברית</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/he_m.mp3) | [10](https://vomic-rvc.github.io/bench/he_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/he_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/he_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/he_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/he_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/he_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/he_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/he_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/he_f.mp3) | [10](https://vomic-rvc.github.io/bench/he_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/he_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/he_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/he_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/he_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/he_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/he_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/he_f_o80.mp3) |

</details>

<details>
<summary><b>فارسی</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/fa_m.mp3) | [10](https://vomic-rvc.github.io/bench/fa_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/fa_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/fa_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/fa_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/fa_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/fa_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/fa_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/fa_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/fa_f.mp3) | [10](https://vomic-rvc.github.io/bench/fa_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/fa_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/fa_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/fa_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/fa_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/fa_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/fa_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/fa_f_o80.mp3) |

</details>

<details>
<summary><b>العربية</b></summary>

| Direction | Original | Vomic | w-okada v3<br><sub>🔴 10 ms: can’t keep up</sub> |
| :-- | :-: | :-: | :-: |
| man → woman | [▶](https://vomic-rvc.github.io/bench/ar_m.mp3) | [10](https://vomic-rvc.github.io/bench/ar_m_v10.mp3) · [20](https://vomic-rvc.github.io/bench/ar_m_v20.mp3) · [40](https://vomic-rvc.github.io/bench/ar_m_v40.mp3) · [80](https://vomic-rvc.github.io/bench/ar_m_v80.mp3) | [10](https://vomic-rvc.github.io/bench/ar_m_o10.mp3) · [20](https://vomic-rvc.github.io/bench/ar_m_o20.mp3) · [40](https://vomic-rvc.github.io/bench/ar_m_o40.mp3) · [80](https://vomic-rvc.github.io/bench/ar_m_o80.mp3) |
| woman → man | [▶](https://vomic-rvc.github.io/bench/ar_f.mp3) | [10](https://vomic-rvc.github.io/bench/ar_f_v10.mp3) · [20](https://vomic-rvc.github.io/bench/ar_f_v20.mp3) · [40](https://vomic-rvc.github.io/bench/ar_f_v40.mp3) · [80](https://vomic-rvc.github.io/bench/ar_f_v80.mp3) | [10](https://vomic-rvc.github.io/bench/ar_f_o10.mp3) · [20](https://vomic-rvc.github.io/bench/ar_f_o20.mp3) · [40](https://vomic-rvc.github.io/bench/ar_f_o40.mp3) · [80](https://vomic-rvc.github.io/bench/ar_f_o80.mp3) |

</details>

</details>

Vomic ran FP16. w-okada runs only FP32 on this card. The voices were read by Fish Audio S3.

[All numbers, the method and the sound files](https://vomic-rvc.github.io/#benchmark)

**What Gemini heard:** Vomic sounds natural, clean and smooth (8.4 out of 10 on average). w-okada v3 often sounds metallic, with loud, raspy breaths (3.1 out of 10).

**Test card:** NVIDIA GeForce RTX 3060, the version with 12 GB of VRAM.

**Tested version:** w-okada v3.0.3 (newest version)

**AI listener:** Gemini 4 Neon, thinking level: high

**Test date:** 26–27 December 2026

</details>

## ⚡ Vomic and w-okada

[w-okada/voice-changer](https://github.com/w-okada/voice-changer) is a well-known open-source real-time voice changer. We ran both programs on the same computer with an RTX 3060, using the same voice models.

**In short:** on this card Vomic answers sooner and sounds cleaner live. w-okada runs on far more hardware and is a much smaller download.

<p align="center"><b>Delay from microphone to virtual cable (shorter is better)</b><br><img src="docs/images/latency.svg" alt="Delay from microphone to virtual cable (shorter is better)" width="92%"></p>

| RTX 3060 | Vomic<br>10 ms chunks | w-okada v3<br>20 ms chunks | w-okada v3<br>80 ms chunks (default) |
| :-- | :-: | :-: | :-: |
| Total delay (ms) | **39–42** | ≈ 71 | ≈ 175 |
| Sound rating (0–10) | **8.5** | 5.9 | 6.3 |
| Misunderstood words (of 85) | **2** | 5 | 2 |
| Long recording: sound rating (0–10) | **9.0** | 5.4 | 7.0 |
| Long recording: misunderstood words (of 341) | **1** | 14 | 7 |
| Long recording: chunks that came too late | **0 / 10954** | 6 / 5547 | 0 / 1386 |

### What they offer

| | Vomic | w-okada v3 |
| :-- | :-- | :-- |
| **Live AI voice runs on** | NVIDIA graphics cards | Any DirectX 12 graphics card, Apple silicon, or the processor alone |
| **Systems** | Windows 10 / 11 | Windows, macOS, Linux |
| **RVC models** | v1 and v2 | v2 |
| **Pitch detection** | RMVPE, FCPE, CREPE, Harvest | RMVPE |
| **Shortest chunk that keeps up on an RTX 3060** | 10 ms | 20 ms |
| **Against noise** | Neural noise filter | Noise gate, high-pass and low-pass filter |
| **Voice effects** | 35, also on the AI voice | — |
| **Recording** | ✅ | — |
| **API for other programs** | ✅ | ✅ |
| **Use from a browser on another device** | — | ✅ |
| **Interface languages** | 10 languages | 14 languages |
| **Download** | 40 MB, plus 3.3 GB for AI voices | 11 MB, plus 360 MB |
| **Licence** | MIT | MIT |

<sub>“—” means that the program’s documentation does not mention it.</sub>

<details>
<summary><b>How we measured</b></summary>

- Computer: RTX 3060 and Ryzen 5 5600X, December 2026. w-okada 3.0.3 ran with DirectML. Both used RMVPE and no index.
- The delay does not include the virtual cable’s own delay. w-okada’s values are for its faster exclusive mode. With the noise filter on, Vomic needs about 52 ms.
- The sound was rated by an AI (Gemini) that was not told which program it was hearing: three short recordings and one of 109 seconds, with two voices in total. That is a small test.
- With 1-second chunks w-okada scored 8.3, so its engine is good. The difference comes from short chunks, for which Vomic uses specially trained networks.
- Without a graphics card, w-okada converts 80 ms of sound in 62 ms. Vomic needs 287 ms, which is too slow for live use.
- These measurements come from the Vomic project itself. Try both and trust your own ears.

</details>

## 🚀 Installation

1. Download `Vomic_2.0.2_x64-setup.exe` from [Releases](https://github.com/eYushaa/Vomic-RVC-Voice-Changer/releases) and run it. It needs no administrator rights. The file is not signed, so Windows may show a warning.
2. Start Vomic. A short tour shows you around.

## 📖 How to use it

### 🎙️ First steps

1. Choose your microphone at the bottom left and speak. The level bar should move.
2. Click an effect in the list. It works right away. **Intensity** sets how strong it is, **Advanced** opens its details.
3. To hear yourself, put on headphones and click the headphone icon at the bottom right.
4. Switch on **Noise filter** if a fan, keyboard or room noise can be heard. A low strength keeps your voice most natural.

### 🎭 Speaking with an AI voice

<p align="center"><img src="docs/images/ai-voice.png" alt="Speaking with an AI voice" width="80%"></p>

1. For AI voices, open the **AI Voice** card and click **Set up AI Voice** once. This downloads about 3.3 GB with an NVIDIA card.
2. Click **Add voice** and choose an RVC model. If an `.index` file lies next to it, Vomic finds it by itself.
3. Turn on the switch on the card and speak. The card shows how many milliseconds the voice is behind you.
4. Set **Pitch** until the voice sounds natural. You can put any effect from the list on top.

| Setting | What it does |
| :-- | :-- |
| **Pitch** | In semitones. From a deep to a high voice try about +12, the other way about −12. |
| **Likeness** | Moves the sound closer to the voice the model was trained on. Needs an `.index` file. |
| **Chunk** | 10 has the least delay. If the voice stutters, choose 20 or 40. |
| **Pitch detection (F0)** | RMVPE is the most accurate, FCPE the lightest for the graphics card. Harvest and CREPE are only for long chunks. |
| **Precision** | FP16 is faster and sounds the same. |
| **Protect consonants** | Keeps breaths and sounds like “s” and “t” natural. Works together with an `.index` file. |
| **Look-ahead** | More sounds smoother but adds delay. |

### 🎧 Discord, OBS and games

1. Install [VB-CABLE](https://vb-audio.com/Cable/) and restart the computer.
2. In Vomic, choose **CABLE Input** as the output at the bottom right.
3. Discord: *User Settings → Voice & Video → Input Device →* **CABLE Output**. Turn off noise suppression there, it can damage changed voices.
4. OBS: add an *Audio Input Capture* source and choose **CABLE Output**.
5. Games: choose **CABLE Output** as the microphone. If the game has no such setting, make it the default microphone in the Windows sound settings.

### ⏺️ Recording

<p align="center"><img src="docs/images/ai-recording.png" alt="Recording" width="80%"></p>


<p align="center"><img src="docs/images/recordings.png" alt="Recording" width="80%"></p>

- Click the red button to start and click it again to stop.
- Under **Recordings** you can play, rename, star, trim, export and delete your recordings.
- Click a waveform or drag along it to play from there.
- What happens when you stop is up to you: *Settings → Recording* → **After recording**.
- To keep your unchanged voice as well, switch on **Also keep original** in *Settings → Recording*.

### 🎛️ Building your own effect

<p align="center"><img src="docs/images/voice-lab.png" alt="Building your own effect" width="80%"></p>

1. Open **Voice Lab** and click **New preset**.
2. Use **Add module** to add building blocks such as echo, pitch or equalizer. The arrows change their order.
3. With **Original** and **Processed** you compare the two while speaking.

### ⌨️ Shortcuts

| | |
| :-- | :-- |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> | Mute the microphone |
| <kbd>Ctrl</kbd>+<kbd>R</kbd> | Start or stop recording |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> | Pause or resume recording |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> | Hear yourself on / off |
| <kbd>Ctrl</kbd>+<kbd>]</kbd> | Next effect |
| <kbd>Ctrl</kbd>+<kbd>Space</kbd> | Push to talk |
| <kbd>Ctrl</kbd>+<kbd>,</kbd> | Open settings |

You can change them in *Settings → Shortcuts*.

### 🩹 If something does not work

- **Nobody hears me.** The output in Vomic must be **CABLE Input** and the microphone in the other program **CABLE Output**.
- **The level bar does not move.** Allow microphone access for desktop apps in Windows under *Settings → Privacy & security → Microphone*.
- **The AI voice stutters.** Choose a longer chunk, set the precision to FP16 and close other programs that use the graphics card.
- **I hear an echo.** Use headphones, or switch off hearing yourself.
- **Vomic is still running after I closed it.** That is intended. Right-click its icon next to the clock and choose **Quit**.

## 🤝 Use it responsibly

Do not imitate real people without their consent, and do not use a changed voice to deceive anyone. Every voice model has its own terms of use.

## 📄 Licence

[MIT](LICENSE). The noise filter is based on [DPDFNet](https://github.com/ceva-ip/DPDFNet) (Apache 2.0).
