# Разработка

## Окружение

Python-часть собрана как рабочее пространство [uv](https://docs.astral.sh/uv/) из ядра `packages/kdcheck` и API `backend`, версии закреплены в `uv.lock`.

```bash
uv sync --all-packages --all-extras    # окружение .venv со всеми зависимостями и инструментами
uv run pre-commit install              # ruff, import-linter, uv.lock и requirements.txt при коммите
sh scripts/fetch_ppocr.sh              # файлы PP-OCRv5 для тестов распознавателя
uv run python scripts/fetch_lexicon.py # словарь словоформ
cd frontend && npm ci                  # зависимости веб-интерфейса
```

## Проверки

```bash
uv run pytest
uv run ruff check . && uv run ruff format --check . && uv run mypy && uv run lint-imports
cd frontend && npm run typecheck && npm run lint && npm test && npm run build
```

После изменения зависимостей:

```bash
sh scripts/export_requirements.sh      # обновить backend/requirements.txt из uv.lock
sh scripts/check_licenses.sh           # в поставке нет AGPL
```

После изменения `kdcheck.schemas`:

```bash
sh scripts/export_schema.sh            # docs/report.schema.json и frontend/src/api/report.generated.ts
cd backend && python -m arm_web build-demo   # демо-отчёт frontend/public/demo
```

CI (`.github/workflows/ci.yml`) выполняет те же проверки на Ubuntu с Python 3.11 и 3.12 и на macOS с Python 3.11, проверяет, что `backend/requirements.txt` совпадает с `uv.lock`, и лицензии, собирает веб-интерфейс, собирает образ Docker и обрабатывает в нём демо-комплект с лимитом памяти задания.

## Тесты

Тесты ядра и API лежат в `packages/kdcheck/tests` и `backend/tests`. Ячейки сканов в тестах читает Tesseract, потому что `conftest.py` подставляет пустой каталог моделей. Тесты распознавателя PP-OCRv5 берут файлы фикстурой `ppocr_models` и пропускаются, если `models/ppocr` пуст.

У каждого правила Блока 1 в `test_completeness.py` есть тест, где оно срабатывает, и тест на близкий случай, где оно молчит. Демо-комплект `samples/demo_kit` с эталоном `samples/demo_kit_truth.json` проверяет весь конвейер: тесты API сверяют с эталоном расхождения и статусы проблемных файлов, тесты ядра — значения основных надписей, прочитанные с текстового слоя и распознаванием.

## Правила кода

- Логика проверки живёт только в ядре. API и веб-интерфейс вызывают ядро и показывают его отчёт.
- Выходы стадий описаны моделями pydantic в `kdcheck.schemas`. Изменение схемы поднимает `schema_version`, перегенерирует JSON Schema и типы веба и обновляет демо-отчёт.
- У каждого извлечённого значения есть источник `SourceRef`: документ, страница, область, способ чтения, движок и его версия, уверенность.
- Один плохой файл или лист не останавливает прогон: ошибка ловится на уровне файла и листа, записывается в отчёт с категорией, обработка продолжается.
- Где хватает геометрии ГОСТ, текстового слоя PDF и регулярных выражений, работают они. OCR и модели добавляются, когда правил не хватает.
- Пороги, шаблоны форм, словари и выбор моделей лежат в `configs/*.yaml`, в коде их нет.
- Промпты модели хранятся версионными файлами в `prompts/`; имена и версии моделей пишутся в отчёт.
- Правило Блока 1 получает код вида `B1.NAME.001`, русское сообщение для отчёта и два теста.
- Документы заказчика не отправляются на внешние серверы, пока это не разрешено настройкой `allow_remote`.
- Зависимости поставки берутся с лицензиями Apache-2.0, MIT или BSD. Компонент под AGPL допустим только за адаптером и вне `backend/requirements.txt`.
- Код, идентификаторы, комментарии и сообщения коммитов пишутся по-английски. Сообщения отчёта, интерфейс и доменные данные (названия разделов ГОСТ, регулярные выражения для кириллицы) остаются русскими.

## Как добавить

Правило Блока 1. Код, тип и русское сообщение записываются в `kdcheck/checks/rules.py`, проверка оформляется методом `_check_…` в `kdcheck/checks/completeness.py` и вызывается из `run`, пороги и важность задаются в `configs/checks.yaml`. Тесты на срабатывание и на близкий случай добавляются в `packages/kdcheck/tests/test_completeness.py`, строка правила в каталог [report-format.md](report-format.md#правила-блока-1-discrepanciesrule_id).

Грамматику обозначений. Раздел `designations` в `configs/dictionaries.yaml`: шаблон, примеры и контрпримеры. Комплект читается грамматиками, которые видны в именах его файлов, и теми, что включены всегда. Примеры проверяет `packages/kdcheck/tests/test_designations.py`.

Форму основной надписи. Раздел `title_block.forms` в `configs/forms.yaml`: линии формы и ячейки в миллиметрах от угла рамки, как у форм 1, 2 и 2а ГОСТ 2.104. Форму на растре ищет `kdcheck/layout/raster.py`, на векторе форма находится по текстовому слою; тесты в `test_raster.py` и `test_extract.py`.

Шаблон параметра. Формулировки технических требований задаются в `patterns` файла `configs/dictionaries.yaml` (ГОСТ 25670, ГОСТ 30893.1), разбор размеров, резьб, шероховатости и рамок допусков в `kdcheck/params/parameters.py`, таблицы допусков и квалитетов в `configs/tolerances.yaml`, пороги критичности в `configs/criticality.yaml`; тесты в `test_params.py`.

Промпт модели. Изменённый промпт сохраняется новым файлом со следующей версией, имя прописывается в `configs/models.yaml`, старый файл остаётся, чтобы прежние отчёты можно было повторить.

## Словарь терминов

| Термин | Идентификатор |
| --- | --- |
| Комплект КД | `kit` |
| Основная надпись | `title_block` |
| Спецификация, строка спецификации | `specification`, `spec_row` |
| Обозначение, наименование | `designation`, `name` |
| Литера, номер изменения | `litera`, `change_number` |
| Сборочная единица, деталь | `assembly`, `part` |
| Сборочный чертёж (СБ) | `assembly_drawing` |
| Деталь без чертежа (БЧ) | `no_drawing_part` |
| Первичная применяемость, архивный номер | `first_use`, `archive_number` |
| Технические требования | `tech_requirements` |
| Квалитет, предельные отклонения | `it_grade`, `limit_deviations` |
| Шероховатость | `roughness` |
| Допуски формы и расположения | `gdt` |
| Термообработка, покрытие | `heat_treatment`, `coating` |
| Расхождение | `discrepancy` |
| Способ чтения значения: текстовый слой, OCR, модель | `SourceRef.method` |
| Дерево изделия | `product_tree` |
