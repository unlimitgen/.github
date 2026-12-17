# UnlimitGen

Единая подписка в рублях с часовыми лимитами для создания изображений, видео, озвучки, расшифровки речи и текстов: веб-студия, OpenAI-совместимый HTTP API и удалённый MCP-сервер.

> **English summary:** UnlimitGen is a fixed-price ruble subscription with hourly quotas for images (including Nano Banana 3), speech synthesis, audio transcription, short video, and text models — accessible via web studio (`studio.unlimitgen.com`), public HTTP API (`https://api.unlimitgen.com/v1`), and Streamable HTTP MCP (`https://api.unlimitgen.com/mcp`).

[Открыть сайт и посмотреть условия](https://unlimitgen.com/?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=quickstart)

## Быстрые ссылки

- Сайт: [https://unlimitgen.com](https://unlimitgen.com?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- Тарифы и лимиты: [https://unlimitgen.com/pricing](https://unlimitgen.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- Документация API и MCP: [https://unlimitgen.com/docs](https://unlimitgen.com/docs?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- Подключение AI-клиентов по MCP: [https://unlimitgen.com/connect](https://unlimitgen.com/connect?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- Журнал (гайды по изображениям, видео, озвучке и SMM): [https://unlimitgen.com/blog](https://unlimitgen.com/blog?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- Индекс для LLM: [https://unlimitgen.com/llms.txt](https://unlimitgen.com/llms.txt?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) и [https://unlimitgen.com/llms-full.txt](https://unlimitgen.com/llms-full.txt?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- Спецификация OpenAPI 3.1: [https://unlimitgen.com/openapi.json](https://unlimitgen.com/openapi.json?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- Веб-студия и API-ключи: [https://studio.unlimitgen.com](https://studio.unlimitgen.com)
- Поддержка в Telegram: [@Unlimitgen_bot](https://t.me/Unlimitgen_bot) ([страница поддержки](https://unlimitgen.com/support?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide))

## Тарифы и модель часовых квот

Оплата на 30 дней в рублях через **Antilopay** по **Системе быстрых платежей (СБП)**: QR-код или ссылка из приложения банка. **Автопродления нет** — подписка продлевается только вручную.

| Параметр | Creator | Pro | Business |
| --- | --- | --- | --- |
| Цена за 30 дней | 2 990 ₽ | 4 990 ₽ | 12 000 ₽ |
| Для кого | Личные проекты и регулярный контент | Ежедневная работа и автоматизации | Команды, агентства и большие объёмы |
| Изображения | 125 в час | 500 в час | 1 000 в час |
| Озвучка | 200 000 символов в час | 500 000 символов в час | 1 000 000 символов в час |
| Расшифровка речи | 30 минут в час | 60 минут в час | 240 минут в час |
| Текст | 200 000 токенов в час | 500 000 токенов в час | 2 000 000 токенов в час |
| Видео | 60 кредитов на 30 дней | 150 кредитов на 30 дней | 600 кредитов на 30 дней |
| Задач одновременно | 5 | 15 | 25 |

Почасовые лимиты обновляются каждый час; видеокредиты учитываются за 30-дневный период подписки. Подробнее — на странице [тарифов](https://unlimitgen.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide).

## Каталог моделей

Актуальный список моделей аккаунта всегда можно запросить через `GET /v1/models` (с фильтром `?operation=chat|image|speech|transcription|video`).

| Категория | Название | ID модели | Примечание |
| --- | --- | --- | --- |
| Изображения | Nano Banana 3 | `nano-banana-3` | Генерация изображений |
| Изображения | Nano Banana 2.1 | `nano-banana-2.1` | Генерация изображений |
| Изображения | Nano Banana Pro | `nano-banana-pro` | Генерация изображений |
| Изображения | Nano Banana 2 Lite | `nano-banana-2-lite` | Генерация изображений |
| Изображения | ChatGPT Image 2.6 Fast | `chatgpt-image-2.6-fast` | Генерация изображений |
| Изображения | ChatGPT Image 2.6 Thinking | `chatgpt-image-2.6-thinking` | Генерация изображений |
| Голос | ElevenLabs v4 | `eleven_v4` | Синтез речи |
| Голос | ElevenLabs v4 Turbo | `eleven_v4_turbo` | Быстрый синтез речи |
| Голос | Gemini TTS 3.8 Flash | `gemini-3.8-flash-tts` | Синтез речи |
| Расшифровка речи | Gemini 3.5 Transcribe | `gemini-3.5-transcribe` | PCM WAV → текст |
| Видео | Gemini Omni 1.2 Flash | `gemini-omni-1.2-flash` | клипы до 8 с, 720p |
| Видео | Veo 3.1 Lite | `veo-3.1-lite` | Генерация видео |
| Текст | Gemini 4 Hydrogen | `gemini-4-hydrogen` | Чат и текст |
| Текст | Gemini 3.5 Flash Lite | `gemini-3.5-flash-lite` | Чат и текст |
| Текст | GPT-6.1 Terra | `gpt-6.1-terra` | Чат и текст |
| Текст | Claude Sonnet 5.5 | `claude-sonnet-5-5` | Чат и текст |
| Текст | Claude Haiku 5.5 | `claude-haiku-5-5` | Чат и текст |

## Публичный HTTP API и MCP

- **HTTP API Base URL:** `https://api.unlimitgen.com/v1` ([документация](https://unlimitgen.com/docs/api?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide), [OpenAI SDK](https://unlimitgen.com/docs/compatibility?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide), [OpenAPI 3.1](https://unlimitgen.com/openapi.json?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide))
- **Авторизация:** `Authorization: Bearer <ключ>` — ключи с префиксом `ug_` создаются в кабинете `https://studio.unlimitgen.com/client/keys` и показываются один раз.
- **Идемпотентность:** на каждый новый POST-запрос генерации передавайте уникальный `Idempotency-Key` (UUID или строка 8–128 символов). После разрыва сети статус и результат восстанавливаются через `GET /v1/requests/{id}`.
- **Эндпоинты:** `GET /v1/models`, `GET /v1/usage`, `POST /v1/chat/completions`, `POST /v1/images/generations`, `POST /v1/audio/speech`, `POST /v1/audio/transcriptions`, `POST /v1/videos/generations`, `GET /v1/videos/generations/{id}`, `GET /v1/requests/{id}`, `GET /v1/files/{id}`.
- **Удалённый MCP-сервер:** `https://api.unlimitgen.com/mcp` (транспорт Streamable HTTP, `Authorization: Bearer <ключ>`, инструменты: `models`, `usage`, `create_request`, `request_status`). Пошаговая настройка для Claude Code, Codex, Cursor, VS Code, Gemini CLI и n8n — на [unlimitgen.com/connect](https://unlimitgen.com/connect?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) и в [документации MCP](https://unlimitgen.com/docs/mcp?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide).

## Стартовые репозитории

| Репозиторий | Назначение | Стек / особенности |
| --- | --- | --- |
| [`unlimitgen-api-python-starter`](https://github.com/unlimitgen/unlimitgen-api-python-starter) | Стартер публичного HTTP API UnlimitGen: `GET /v1/models`, чат, изображения (`nano-banana-3`), `Idempotency-Key` и расчёт часовых квот | Python 3.10+, только stdlib, офлайн `--dry-run` |
| [`unlimitgen-mcp-starter`](https://github.com/unlimitgen/unlimitgen-mcp-starter) | Генератор и валидатор конфигураций MCP для Claude Code, Codex, Cursor, VS Code, Gemini CLI и n8n без хранения секретов в файлах | Python 3.10+, Streamable HTTP, офлайн-проверка |
| [`unlimitgen-marketing-pipeline-starter`](https://github.com/unlimitgen/unlimitgen-marketing-pipeline-starter) | Планировщик пакетного контент-производства для маркетологов и SMM с учётом часовых лимитов и параллелизма `5 / 15 / 25` | Python 3.10+, Nano Banana 3 + ElevenLabs v4 + Gemini Omni 1.2 Flash + Claude Sonnet 5.5 |
