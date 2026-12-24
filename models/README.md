# Model instruction files

This directory contains self-contained operating guides for the generation models used in AI Creative Library projects.

Each model gets its own file. A file should be useful when copied or attached to a separate AI assistant that has no access to the rest of the repository.

## Purpose

The instruction file teaches the assistant how to work with one exact model/version. It is not just a list of links or a generic prompt template.

It should explain:
- what the model and version can do;
- which task modes and inputs are supported;
- how prompts must be structured for the relevant mode;
- what information each prompt section should contain;
- how reference images are interpreted and how their roles/order should be specified;
- which settings and parameters are available, what they control, and which values are documented;
- workflow requirements, dependencies, and known constraints;
- limitations and recurring failure modes;
- complete examples and patterns actually tested.

## Evidence standard

Every important statement must be identifiable as one of:

- **Official** — explicitly documented by the model developer.
- **Observed** — found in a real experiment; include the test context.
- **Validated** — repeatedly confirmed in tests within a stated scope.
- **Unknown / unverified** — not confirmed; do not invent an answer.

Keep personal observations separate from official capabilities. Record the model/version and research date. Re-check the file when the developer changes documentation or releases a materially different version.

## File naming

Use a predictable name, for example:

- `qwen-image-<version>.md`
- `flux-<model-or-version>.md`
- `minimax-h3-<version>.md`
- `wan-<version>.md`

Choose exact names only after confirming the model/version the owner actually uses.

## Template

Use [MODEL_INSTRUCTION_TEMPLATE.md](MODEL_INSTRUCTION_TEMPLATE.md) when creating a model guide. Do not create model-specific files by copying assumptions from another model.

## Available model cards

### Qwen Image 2.1

**Что это:** универсальная модель для генерации и редактирования изображений. Подходит для рекламных предметных изображений, портретов, fashion/editorial-визуалов, дизайнерских постеров и композиций с точной типографикой.

**Для чего использовать:**
- создавать изображения по текстовому описанию (Text-to-Image);
- собирать композиции на основе нескольких референсов;
- редактировать существующее изображение;
- создавать изображения с прозрачным фоном (RGBA).

**Текущий профиль в ComfyUI:** базовая версия Qwen Image 2.1, BF16; 1024 × 1024, 25 steps, CFG 1, Euler / Simple, Prompt Enhancer выключен. Это зафиксированный рабочий стартовый профиль, а не универсально оптимальные настройки.

**Статус:** инструкция готова для подготовки T2I-промптов под текущий workflow. Возможности multi-reference, image editing и RGBA описаны по официальной документации модели, но их работу в локальном workflow ещё нужно отдельно проверить.

**Инструкция для Мишки перед работой:** [Qwen Image 2.1 — AI Working Instructions](qwen-image-2.1.md)

> Перед созданием промпта Мишка должен прочитать инструкцию целиком. В ней описаны особенности именно базовой Qwen Image 2.1; не переносить в неё настройки Turbo или Pro.

### Qwen Image 2.1 — Image Editing

**Отдельная инструкция:** [Qwen Image 2.1 — AI Working Instructions: Image Editing](qwen-image-2.1-image-edit.md)

**Статус:** исследовательский черновик на основе официальной документации QwenLM и Comfy-Org и трёх локальных тестов на MacBook M5 Max (статус результатов — Observed, не Validated). Зафиксированы вопросы сохранения лица, изменения позы, фактуры ткани и интеграции освещения; отдельно записано ускорение примерно в 2 раза после перехода на INT8 Text Encoder (наблюдение владельца, без контролируемого замера). Четвёртый полный промпт с более лаконичным описанием света одобрен для следующего запуска, но ещё не сгенерирован. Инструкция охватывает single-image editing, multi-reference editing, локальные правки, настройки ComfyUI и отдельный необязательный Prompt Enhancer PE-I2I.

> Это отдельный режим работы. Не переносить автоматически правила T2I на Image Edit и не считать Prompt Enhancer обязательным.

### MiniMax H3 — Reference-to-Video (R2V)

**Что это:** режим генерации видео и синхронного аудио по тексту и нескольким референсам. В R2V изображения могут задавать внешность персонажа, одежду, локацию, стиль, композицию и другие визуальные характеристики.

**Для чего использовать:**
- сохранять внешность персонажа по отдельному референсу;
- переносить утверждённые локации и визуальные детали в новые сцены;
- создавать видео по нескольким изображениям с явно назначенными ролями;
- задавать движение, камеру, звук и диалоги в едином структурированном описании.

**Важно:** R2V — не то же самое, что I2V/FL2VA. Референс персонажа или локации не становится автоматически первым кадром. Для R2V используется отдельная структура из шести частей и собственная модельная ветка Ref2VA.

**Статус:** исследовательский черновик на основе официального руководства MiniMax H3 и документации Comfy-Org. Подтверждены порядок нумерации референсов, лимиты входов, структура R2V-промпта и основные параметры ComfyUI. Первый проектный тест подготовлен, но ещё не сгенерирован; локальная точность удержания персонажей и локаций, влияние нерелевантных референсов и производительность пока не проверены.

**Инструкция для Мишки перед работой:** [MiniMax H3 — Reference-to-Video (R2V)](minimax-h3-r2v.md)

> Перед каждым промптом Мишка должен прочитать инструкцию целиком, подтвердить порядок референсов и назначить каждому изображению конкретную роль. Не переносить в R2V правила I2V/FL2VA или T2VA.
