# Интеллектуальная среда проектирования локальных RAG-ассистентов (`ostis-ann`)

## 1. Общее описание системы

**«Нейро Мастер» (`ostis-ann`)** — веб-платформа для проектирования нейросетевых моделей, работы с каталогом моделей ИИ и диалогового консультирования пользователей с интеграцией в семантическую базу знаний **OSTIS**.

### Базовая платформа
* **Frontend (`app/frontend`, порт `8080`):** SPA-приложение на React, TypeScript, Vite, Tailwind CSS и shadcn/ui. Навигация включает разделы *«Панель управления»* (`/`), *«Конструктор ИНС»* (`/create`), *«Библиотека моделей»* (`/models`), *«Проекты»* (`/projects`), *«Сравнение моделей»* (`/compare`), *«ИИ-ассистент»* (`/assistant`) и *«Документация»* (`/docs`). Авторизация и проксирование API-запросов выполняются через Keycloak и API Gateway (`VITE_GATEWAY_BASE`).
* **Backend (`problem-solver/py/unified_service`, порт `8000`):** REST-сервис на Python и FastAPI. Хранит метаданные моделей (категории `LLM`, `Embedding`, `OCR`, `VL`, синхронизируемые из Excel-таблиц скриптами `sync_*.py`), историю диалогов и загруженные документы в SQLite (`unified_rag_app.db`), а векторные индексы пользовательских файлов — в ChromaDB.
* **Исходные режимы чата (`POST /api/v1/chat`):**
  1. `auto` (*Автоматически*) — автоматическая маршрутизация запроса через `TaskClassifier`.
  2. `consultant` (*Консультант*) — ответы по загруженным документам (`PDF`, `DOCX`, `TXT`, `HTML`) через `RAGService` и локальную LLM в Ollama.
  3. `designer` (*Проектировщик*) — пошаговый сбор параметров через `DataCollector` и подбор классических ML-архитектур (`RF`, `LR`, `GRB`, `NN`, `SVM`, `DT`, `KNN`, `LinR`).

### Цель расширения
В рамках проекта платформа дополнена **сквозным 5-агентным конвейером проектирования локальных RAG-ассистентов (`rag-designer-5agents`)** на базе `LangGraph` и базы знаний `OSTIS`. Интеграция выполнена **строго аддитивно внутри существующей вкладки «ИИ-ассистент» (`/assistant`)** — без создания отдельных страниц в левом меню и без нарушения работы прежних режимов (`auto`, `consultant`, `designer`).

---

## 2. Архитектура 5-агентного конвейера (`LangGraph`)

Оркестратор `build_master_workflow` управляет общим состоянием `DesignState` (`StateGraph` + `MemorySaver`) и последовательно проводит запрос пользователя через пять специализированных агентов:

1. **Агент 1 — Аналитик требований (`rag_agents/agent1/`):**
   * Извлекает из свободного диалога на естественном языке параметры задачи (`language`, `domain`, `max_context_length`, `privacy_required`, `parallel_sessions`, приоритеты качества, скорости и памяти) и аппаратную конфигурацию сервера (`gpu_name`, `gpu_count`, `vram_gb`, `ram_gb`, `cpu`, `os`, `allow_cpu_offload`).
   * Поддерживает многошаговый контекст диалога (`chat_history`): при нехватке критичных сведений приостанавливает граф (`needs_clarification`) и возвращает уточняющие вопросы в чат и форму параметров.
   * При повторном обращении в том же диалоге (например, при переносе проекта на другую видеокарту) объединяет новые ограничения с исходной задачей.

2. **Агент 2 — Исследователь моделей (`rag_agents/agent2/`):**
   * Выполняет поиск и фильтрацию кандидатов по трём обязательным ролям RAG-контура: **LLM**, **Embedding** и **Reranker**.
   * Использует локальную SQLite-базу знаний (`knowledge_base.sqlite3`, 225+ предзагруженных моделей) и мост синхронизации `kb_bridge.py`, импортирующий записи из таблиц `llm_knowledge_base` и `embedding_knowledge_base` основной БД `unified_rag_app.db`.
   * Каждая характеристика модели сопровождается объектом доказательности `EvidenceItem` (`value`, `source`, `status`: `catalog`, `declared`, `benchmark`, `estimated` или `unknown`).

3. **Агент 3 — Селектор комплектов (`rag_agents/agent3/`):**
   * Формирует согласованные тройки `LLM + Embedding + Reranker`.
   * Ранжирует комплекты по целевой функции с учётом пользовательских приоритетов, формирует основной (`Primary`) и экономичный (`Fallback`) варианты и фиксирует причины отклонения неподходящих моделей (`rejected_reasons`).

4. **Агент 4 — Конфигуратор инференса (`rag_agents/agent4/`):**
   * Выполняет расчёт совместного потребления видеопамяти (VRAM) и системной памяти (RAM) с детализацией по факторам (`EvidenceFactor`): веса LLM с учётом квантизации (`AWQ`, `GPTQ`, `GGUF`, `FP16`), KV-кэш под заданный контекст и число параллельных сессий, веса Embedding и Reranker, накладные расходы среды выполнения.
   * Определяет распределение компонентов между `GPU` и `CPU` (при разрешённом `allow_cpu_offload`), подбирает движки (`vLLM`, `llama.cpp`, `Ollama`, `TEI`) и генерирует готовые CLI-команды запуска для каждого сервиса.
   * При смене оборудования в рамках проекта вычисляет таблицу различий (`hardware_diff`: *Было → Стало*).

5. **Агент 5 — Рефлексивный агент и шлюз OSTIS (`rag_agents/agent5/`):**
   * Проводит эпистемическую классификацию утверждений итогового решения (`confirmed_fact`, `hypothesis`, `requires_verification`), выделяя расчётные допущения.
   * Генерирует SCs-описание проектного решения для семантической памяти OSTIS, проверяет дедупликацию по хэшу (`deduplication_hash`) и связывает новый кейс с похожими проектами (`similar_project_id`).
   * Работает через шлюз `ConfigurableOstisGateway`: при заданной переменной окружения `OSTIS_HTTP_URL` отправляет и читает кейсы через `HttpOstisGateway` по HTTP API OSTIS, а при её отсутствии или недоступности внешнего сервиса автоматически использует локальное хранилище `LocalDictionaryOstisGateway` с генерацией `.scs`-файлов.

---

## 3. Структура созданных и изменённых компонентов

### Созданные модули
* `unified_service/rag_agents/agent1/` — модуль извлечения и валидации требований и профиля оборудования из естественного языка (`schemas.py`, `llm_adapter.py`, `validator.py`, `requirements_agent.py`).
* `unified_service/rag_agents/agent2/` — каталог и поиск моделей-кандидатов с доказательной базой (`agent.py`, `catalog_adapter.py`, `kb_storage.py`, `schemas.py`).
* `unified_service/rag_agents/agent3/` — комбинаторный подбор и ранжирование троек `LLM + Embedding + Reranker`.
* `unified_service/rag_agents/agent4/` — расчёт совместной VRAM/RAM, подбор движков инференса, генерация CLI-команд и расчёт `hardware_diff`.
* `unified_service/rag_agents/agent5/` — эпистемическая рефлексия, генерация SCs-кода и шлюзы OSTIS (`reflection_agent.py`, `ostis_ontology.py`).
* `unified_service/rag_agents/orchestrator/` — граф состояний `LangGraph` и трассировка агентов (`graph.py`, `state.py`, `adapters.py`).
* `unified_service/services/kb_bridge.py` — мост синхронизации моделей из таблиц Excel/SQLite (`unified_rag_app.db`) в базу знаний Агента 2.
* `unified_service/services/rag_architect_service.py` — сервис интеграции 5-агентного графа в чат, генерации уточняющих полей формы, расчёта различий оборудования и управления `ConfigurableOstisGateway`.
* `unified_service/routers/rag_designer_router.py` — REST-эндпоинты `/api/v1/rag-designer/health`, `/sync-catalog`, `/projects/{project_id}/export` (экспорт в `JSON` и `YAML`) и `/ostis/cases`.
* `app/frontend/src/components/assistant/RagDesignResultCard.tsx` — встроенная карточка результата проектирования в чате с 7 вкладками (**Задача**, **Оборудование**, **Модели**, **Размещение**, **Инференс**, **Объяснение**, **Trace**) и экспортом спецификации.

### Изменённые файлы существующей системы
* `unified_service/requirements.txt` — добавлены `langgraph>=0.2.0,<0.5.0`, `pyyaml`, `huggingface-hub`, `openai`.
* `unified_service/main.py` — подключён роутер `rag_designer_router`.
* `unified_service/models.py` — добавлены `TaskCategory.RAG_DESIGN`, `ChatMode.RAG_DESIGNER` и поле `rag_design` в `ChatResponse`.
* `unified_service/services/classifier.py` — добавлено распознавание запросов на проектирование RAG-ассистентов (`_is_rag_design_query`).
* `unified_service/routers/chat.py` — добавлен обработчик `_handle_rag_design` с сохранением прежней логики для `INFORMATIONAL`, `BUILD_MODEL` и `UNCLEAR`.
* `app/frontend/src/library/utils.ts` — расширены типы чата и добавлены методы `api.exportRagProject()` и `api.listOstisCases()`.
* `app/frontend/src/components/assistant/ChatInterface.tsx` — добавлен режим создания диалога *«Проектировщик RAG»*, рендер `RagDesignResultCard` и авто-растягиваемое поле ввода.
* `app/frontend/src/pages/Assistant.tsx` — в правый блок *«Подсказки»* добавлена вкладка **RAG** с готовыми сценариями для проверки.

---

## 4. Базовые сценарии работы во вкладке «ИИ-ассистент»

1. **Проектирование с нуля (RTX 5090):** пользователь описывает задачу и сервер в одном сообщении (*локальный русскоязычный RAG по технической документации, 5 сессий, NVIDIA GeForce RTX 5090, 64 ГБ RAM, Linux*). Система подбирает комплект `LLM + Embedding + Reranker`, рассчитывает размещение в 32 ГБ VRAM, формирует CLI-команды запуска и записывает SCs-кейс в OSTIS.
2. **Перенос на другое оборудование (RTX 4090):** в том же диалоге пользователь просит перенести решение на RTX 4090 (24 ГБ VRAM) с выносом embedding/reranker на CPU. Система пересчитывает план, открывает вкладку **«Оборудование»** с таблицей изменений (*Было → Стало*) и связывает новый кейс с исходным проектом в OSTIS.
3. **Уточняющий диалог и экспорт:** при отправке неполного запроса Агент 1 приостанавливает конвейер и запрашивает недостающие параметры в чате и форме; после получения ответов система завершает расчёт и позволяет скачать спецификацию в **JSON** и **YAML**.

---

## 5. Инструкция по развёртыванию после замены папки `problem-solver/py`

После копирования или замены директории `problem-solver/py` внутри вашего репозитория `ostis-ann` откройте терминал в **корневой папке проекта (`<путь_к_ostis-ann>`)** и выполните следующие шаги:

### Шаг 1. Проверьте файл конфигурации окружения `.env`
Убедитесь, что в папке `problem-solver/py/unified_service` присутствует файл `.env` (если его нет, создайте копию из `.env.example`):

**PowerShell (Windows):**
```powershell
cd problem-solver/py/unified_service
if (-not (Test-Path ".env") -and (Test-Path ".env.example")) {
    Copy-Item ".env.example" ".env"
}
cd ../../..
```

**Bash (Linux / macOS / Git Bash):**
```bash
cd problem-solver/py/unified_service
[ ! -f .env ] && [ -f .env.example ] && cp .env.example .env
cd ../../..
```

При необходимости добавьте в `.env` (или в секцию `environment` сервиса `ostis-ann-unified-api` в `docker-compose.yml`) дополнительные параметры:
* `OSTIS_HTTP_URL=http://<хост_ostis>:<порт>` — адрес внешнего HTTP-сервиса OSTIS для перевода Агента 5 на `HttpOstisGateway` (если переменная не задана, автоматически используется локальное хранилище SCs-словарей).
* `RAG_DESIGNER_AGENT3_LLM=none` — режим работы Агента 3 (`none` — детерминированное ранжирование, `ollama` или `openai` — с подключением LLM).

### Шаг 2. Пересоберите и перезапустите Docker-контейнеры
Из корневой директории `ostis-ann` (где находится `docker-compose.yml`) выполните пересборку образов, чтобы новые Python-зависимости, агенты и изменения фронтенда попали в контейнеры:

```bash
docker compose up -d --build
```

### Шаг 3. Дождитесь завершения старта бэкенда
При первом запуске контейнер `ostis-ann-unified-api` загружает модель эмбеддингов `all-MiniLM-L6-v2` для ChromaDB. Отследите завершение запуска в логах:

```bash
docker logs -f ostis-ann-unified-api
```

Дождитесь появления строки `INFO: Application startup complete.` и закройте просмотр логов нажатием `Ctrl + C`.

### Шаг 4. Загрузите модели из Excel-таблиц в базы данных
После пересборки образа база `unified_rag_app.db` внутри контейнера создаётся заново. Выполните импорт таблиц `LLM`, `Embedding`, `OCR` и `VL`, а затем синхронизируйте каталог с базой знаний Агента 2:

```bash
# 1. Загрузка Excel-таблиц в основную БД (для «Библиотеки моделей» и «Сравнения моделей»)
docker exec -it ostis-ann-unified-api sh -c "pip install openpyxl pandas && python sync_llm_db.py && python sync_embedding_db.py && python sync_ocr_db.py && python sync_vl_db.py"
```

```powershell
# 2. Импорт загруженных моделей в базу знаний Агента 2 (PowerShell)
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/v1/rag-designer/sync-catalog"

# Для Linux / macOS / Git Bash вместо Invoke-RestMethod:
# curl -X POST http://localhost:8000/api/v1/rag-designer/sync-catalog
```

### Шаг 5. Проверка работоспособности
1. Откройте `http://localhost:8080/models` и `http://localhost:8080/compare`, нажмите `Ctrl + F5` и убедитесь, что карточки моделей отображаются.
2. Откройте вкладку **«ИИ-ассистент»** (`http://localhost:8080/assistant`), нажмите `Ctrl + F5`, выберите в правой карточке *«Подсказки» → вкладка `RAG` → «Сценарий 1: RAG-ассистент на RTX 5090»* и отправьте запрос. В ответе должна появиться интерактивная карточка с 7 вкладками и кнопками скачивания `JSON` / `YAML`.
