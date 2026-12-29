# Интеграция 1С:Предприятие 8.3 с LLM API (Ollama, DeepSeek, GPT, Claude, 152-ФЗ)

[![Listed in awesome-onec-neurofish](https://img.shields.io/badge/awesome--onec--neurofish-listed-2ea44f)](https://github.com/1c-neurofish/awesome-onec-neurofish)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitFlic Mirror](https://img.shields.io/badge/GitFlic-RU%20Mirror-orange)](https://gitflic.ru/project/hjijing/1c-llm-api-integration)

Готовый серверный модуль на встроенном языке **1С (BSL)** через штатные объекты `HTTPСоединение` / `HTTPЗапрос` / `ЗаписьJSON` / `ПрочитатьJSON` — без внешних компонент, расширений и COM-объектов.

Работает с **любым** OpenAI-совместимым API:
- локальной **Ollama / vLLM** внутри корпоративного контура (`127.0.0.1:11434`, без облака и API-ключа);
- локальным прокси маскирования ПДн под 152-ФЗ [**`llm-pii-mask-proxy`**](https://github.com/uniteonline/llm-pii-mask-proxy) (`127.0.0.1:8787`);
- официальным **DeepSeek API** (`api.deepseek.com`) или любым собственным шлюзом;
- российским узлом [**Modelseed**](https://modelseed.dev/) (`ruapi.modelseed.dev`, по умолчанию — прямое подключение из РФ без VPN и оплата в рублях).

Подробное руководство по архитектуре, обезличиванию данных и расчёту бюджета:
👉 [Нейросеть для 1С-программиста и HTTP-запросы к LLM API из 1С](https://modelseed.dev/docs/neyroset-dlya-1c-programmirovanie-api/)

---

## Что внутри

- [`LLMGateway1C.bsl`](LLMGateway1C.bsl) — готовый общий серверный модуль 1С 8.3:
  - `ОтправитьЗапросLLM(ТекстЗапроса, APIКлюч, Модель, СистемныйПромпт, МаксТокенов, Хост, Порт, ИспользоватьTLS, Таймаут, ПутьAPI)` — отправка запроса в `/v1/chat/completions` со строгой кодировкой **UTF-8 без BOM** (`ИспользованиеByteOrderMark.НеИспользовать`), настраиваемым хостом/портом/TLS и разбором `choices[0].message.content`.
  - `ПроверитьСписокМоделей(APIКлюч, Хост, Порт, ИспользоватьTLS, Таймаут, ПутьAPI)` — бесплатная диагностика доступности шлюза, TLS и ключа через `GET /v1/models`.

> **Почему важен UTF-8 без BOM?** В 1С:Предприятие 8.3 при передаче JSON без явного `ИспользованиеByteOrderMark.НеИспользовать` в начало тела попадают 3 байта `EF BB BF`, из-за чего большинство LLM API отвечают `HTTP 400 Invalid JSON`. В модуле это уже учтено.

---

## Примеры вызова из 1С

### 1. Локальный прокси 152-ФЗ (`llm-pii-mask-proxy`) — рекомендовано для рабочих баз

Перед отправкой запроса во внешний API прокси [`llm-pii-mask-proxy`](https://github.com/uniteonline/llm-pii-mask-proxy) (MIT, 0 зависимостей, в оперативной памяти) заменяет ИНН, СНИЛС, ФИО, телефоны, email, номера карт и секреты на плейсхолдеры и автоматически восстанавливает их в ответе:

```bash
# На сервере 1С или в соседнем контейнере:
node ./bin/cli.mjs --port 8787 --upstream https://ruapi.modelseed.dev --mode all
```

```bsl
Ответ = LLMGateway1C.ОтправитьЗапросLLM(
    "Разбери обращение клиента и выдели суть проблемы: " + ТекстПисьма,
    Константы.APIКлючLLM.Получить(),
    "deepseek-v4-1-flash",
    "Отвечай кратко на русском языке.",
    800,
    "127.0.0.1",
    8787,
    Ложь // локальный HTTP-прокси на том же сервере
);
```

### 2. Полностью локальная Ollama / vLLM (100% оффлайн)

```bsl
Ответ = LLMGateway1C.ОтправитьЗапросLLM(
    "Сформируй краткое описание товара для карточки: Насос циркуляционный 25/60 180мм",
    "",              // для локальной Ollama ключ не нужен
    "qwen2.5:14b",
    "Ты редактор каталога товаров.",
    600,
    "127.0.0.1",
    11434,
    Ложь
);
```

### 3. Официальный DeepSeek API или любой OpenAI-совместимый шлюз

```bsl
Ответ = LLMGateway1C.ОтправитьЗапросLLM(
    "Проверь запрос 1С на типовые ошибки производительности: " + ТекстЗапроса1С,
    Константы.DeepSeekAPIKey.Получить(),
    "deepseek-chat",
    "Ты эксперт по оптимизации запросов 1С:Предприятие 8.3.",
    1000,
    "api.deepseek.com",
    443,
    Истина
);
```

### 4. Прямое подключение из РФ без VPN (параметры по умолчанию — `ruapi.modelseed.dev`)

```bsl
// Быстрая проверка ключа и соединения (0 токенов):
СписокМоделей = LLMGateway1C.ПроверитьСписокМоделей(Константы.APIКлючModelseed.Получить());

// Рабочий запрос (нормализация прайса в JSON):
Ответ = LLMGateway1C.ОтправитьЗапросLLM(
    "Разбери строку прайса в JSON (бренд, модель, объём): Смартфон Samsung Galaxy S25 256GB чёрный",
    Константы.APIКлючModelseed.Получить(),
    "deepseek-v4-1-flash"
);
```

---

## Типовые бизнес-сценарии в 1С

1. **Нормализация номенклатуры и прайс-листов поставщиков** (разбор наименования, артикула, характеристик и НДС в строгий JSON).
2. **Классификация входящих обращений и писем клиентов** с маршрутизацией по менеджерам.
3. **Генерация описаний карточек товаров** для выгрузки на Ozon / Wildberries / сайт.
4. **Помощь 1С-программисту** при разборе запросов, СКД и рефакторинге BSL-кода.

## Безопасность и 152-ФЗ

- Для персональных данных (ФИО, телефоны, ИНН физлиц, паспортные данные, СНИЛС) используйте локальный инференс (Ollama/vLLM) либо прокси обратимого маскирования [**`llm-pii-mask-proxy`**](https://github.com/uniteonline/llm-pii-mask-proxy).
- Задавайте отдельному API-ключу для 1С жёсткий лимит расходов в личном кабинете шлюза и храните ключ в защищённой константе/хранилище на сервере.

## Полезные ссылки и зеркала

- 🇷🇺 **Зеркало в РФ (GitFlic):** [gitflic.ru/project/hjijing/1c-llm-api-integration](https://gitflic.ru/project/hjijing/1c-llm-api-integration)
- 🛡️ **Локальный прокси 152-ФЗ (MIT):** [github.com/uniteonline/llm-pii-mask-proxy](https://github.com/uniteonline/llm-pii-mask-proxy)
- 🔌 **MCP-сервер и CLI диагностики (MIT):** [github.com/uniteonline/modelseed-mcp](https://github.com/uniteonline/modelseed-mcp)
- 📚 [Полное руководство по 1С + LLM API](https://modelseed.dev/docs/neyroset-dlya-1c-programmirovanie-api/)
- 💰 [Тарифы в рублях и калькулятор токенов](https://modelseed.dev/pricing/)
- ⚙️ [DeepSeek API в России](https://modelseed.dev/models/deepseek/)
- 📊 [Сравнение API-шлюзов в РФ (ProxyAPI / VseGPT / Modelseed)](https://modelseed.dev/docs/proxyapi-vsegpt-analog-sravnenie/)

## Лицензия

[MIT](LICENSE)
