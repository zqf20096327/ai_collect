<p align="center">
  <img src="assets/astro_logo.png" alt="astroai" width="104" />
</p>

<h1 align="center">astroai</h1>

<p align="center">
  <strong>Лёгкий локальный ИИ и нативный шахматный движок Astro Gambit 1 для Android.<br/>
  Работает полностью офлайн прямо на вашем устройстве.</strong>
</p>

<p align="center">
  <a href="https://github.com/Milkes06st/astroai/releases/latest">
    <img src="https://img.shields.io/badge/Android-8.0%2B%20%7C%20arm64--v8a-EBBF44?style=for-the-badge&logo=android&logoColor=0A0A0B&labelColor=1A1A1F" alt="Android Download" />
  </a>
  <a href="https://github.com/Milkes06st/astroai/releases/latest">
    <img src="https://img.shields.io/badge/Release-v1.0.34%20%7C%2025%20MB-EBBF44?style=for-the-badge&labelColor=1A1A1F" alt="Release" />
  </a>
  <a href="https://huggingface.co/Milkes0/astro-1-smoke-gguf">
    <img src="https://img.shields.io/badge/astro%201%20smoke-GGUF-EBBF44?style=for-the-badge&labelColor=1A1A1F" alt="astro 1 smoke" />
  </a>
  <a href="https://huggingface.co/Milkes0/astro-gambit-1">
    <img src="https://img.shields.io/badge/Astro%20Gambit%201-NNUE%20v9-EBBF44?style=for-the-badge&labelColor=1A1A1F" alt="Astro Gambit 1" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-EF4444?style=for-the-badge&labelColor=1A1A1F" alt="License" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Milkes06st/astroai/releases/latest/download/astroai.apk"><strong>Скачать APK (v1.0.34)</strong></a> ·
  <a href="https://astrohub.ink">Официальный сайт</a> ·
  <a href="https://github.com/Milkes06st/astroai-desktop">Версия для Windows</a>
</p>

---

## Возможности

- **Полностью локально и офлайн:** модели запускаются прямо на смартфоне через `llama.cpp` (`arm64-v8a`), без интернета, серверов и подписок.
- **Свои и партнёрские модели:**
  - `astro 1 smoke` (`85.9M`, `Q8_0` 89.2 МБ / `F16` 165.9 МБ) — веса доступны на [Hugging Face](https://huggingface.co/Milkes0/astro-1-smoke-gguf)
  - Партнёрские модели `LGTEAMai` (`Nano 1.3 Lite`, `Nano 1.3 Fast`, `Nano 1.3 Plus`)
  - Загрузка любых `.gguf`-моделей с **Hugging Face** (по репозиторию или прямой ссылке) и импорт файлов прямо с памяти телефона
  - Автоматическое определение встроенного `chat_template` из GGUF (Qwen, Llama 3, Gemma 4, Mistral и др.)
- **Режим размышлений (`<think>` и Gemma 4):** переключатель в один тап в чате и настройках, сворачиваемая карточка «Ход мыслей» (поддерживаются `<think>...</think>` и `<|channel>thought...<channel|>`).
- **Нативные шахматы — Astro Gambit 1:**
  - C++20 битбордный движок (`libastro_gambit.so`, `arm64-v8a`) + веса **`NNUE v9`** (`393 КБ`, 24M Lichess SF) с загрузкой с [Hugging Face](https://huggingface.co/Milkes0/astro-gambit-1)
  - Плавные анимации скольжения и взятия фигур, 5 уровней сложности, игра за белых/чёрных, оценка позиции, телеметрия (`depth`, `nodes`, `nps`), подсказки, отмена хода и **ссылки на партии** с веб-доской и кнопкой «Продолжить игру в astroai»
- **Богатое форматирование ответов:** таблицы, списки, формулы LaTeX (`$...$`, `$$...$$`, `\[...\]`), подсветка кода и интерактивный рендер **SVG** (превью, код, скачивание `.svg`).
- **E2EE-обмен чатами с фото:** генерация короткой ссылки `https://share.astrohub.ink/<id>#<key>` с просмотром кода/таблиц/SVG/формул/фото в браузере и кнопкой «Продолжить чат» для открытия в приложении.
- **Фоновая загрузка и автообновления:** скачивание моделей не прерывается при сворачивании приложения; обновления APK приходят по воздуху (OTA).
- **Приватность:** история чатов на устройстве шифруется через Android Keystore (`AES-256-GCM`).

## Установка

1. Перейдите в раздел **[Releases](https://github.com/Milkes06st/astroai/releases/latest)** и скачайте `astroai.apk` (Android 8.0+, `arm64-v8a`).
2. Установите APK на устройство.
3. При первом запуске выберите и скачайте модель (например, `astro 1 smoke` или любую модель с Hugging Face).

## Настройки генерации

- Режим размышлений (`<think>` / Gemma 4)
- Температура, `Top-K`, `Top-P`, штраф за повторения
- Максимальная длина ответа (до `4096` токенов) и количество потоков CPU

---

## Лицензия

© 2026 **Milkes06st** ([astrohub.ink](https://astrohub.ink)). **All Rights Reserved** — подробнее в файле [LICENSE](LICENSE).

Без предварительного письменного разрешения правообладателя **запрещено** копировать, распространять, продавать, переупаковывать или ребрендить исходный код, APK, дизайн, иконки и бренд **astroai**, а также удалять уведомления об авторских правах.

> Отдельно лицензируемые компоненты: шахматный движок **Astro Gambit 1** (`astro_gambit_nnue.cpp` и веса NNUE) распространяется под лицензией **MIT** ([Hugging Face](https://huggingface.co/Milkes0/astro-gambit-1)). Сторонние зависимости остаются под своими исходными лицензиями.
