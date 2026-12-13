# Решение кейса metrix — как запустить

**Python 3.13.7** (Windows 11; должно работать и на Python 3.10+). Версии библиотек зафиксированы в `requirements.txt`.

## Запуск одной командой

Из корня архива кейса (рядом лежат папки `data/` и `solution/`):

```bash
pip install -r solution/requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 solution/solutionProcess.ipynb
```

Запуск занимает около 18 минут на обычном ноутбуке (проверено: 17 мин 21 с, 12 потоков; модели используют 4). Из них ~4 мин — раздел 7b: проверка альтернатив (XGBoost, RandomForest, ExtraTrees, kNN) и ~1 мин — раздел 8.5: устойчивость категорий; ответ они не меняют. Повторный запуск с пустой папки `submission/` даёт побайтно те же `forecast.csv`, `categories.csv` и `plan.csv`.

## Что получится

Папка `submission/` (создаётся, если её нет) с файлами:

| Файл | Что внутри |
|---|---|
| `forecast.csv` | прогноз `units_per_month` для всех 4 000 пар из `test_pairs.csv` |
| `categories.csv` | категория для всех 120 000 пар: 6 уровней ожидаемых продаж и «сеть» |
| `plan.csv` | `current` / `new` (≤ 15 на ТП) / `do_not_sell`, плюс колонка `reason` |
| `method.md` | одна страница о решении (копируется из `solution/method.md`) |

Дополнительно: графики в `solution/figures/`, таблицы экспериментов и сводка для супервайзеров в `solution/artifacts/`.

## Настройки

- Путь к данным задаётся в одном месте — `DATA = Path("../data")` в первой ячейке кода ноутбука. Путь считается от папки `solution/`.
- Папка ответа — `OUT = Path("../submission")`.
- Случайность зафиксирована: `SEED = 42`; LightGBM — `deterministic=True`, `force_row_wise=True`, `num_threads=4`; CatBoost — `random_seed=42`, `thread_count=4`. Повторный запуск даёт те же файлы.
- Код читает только файлы из `data/` и свои собственные.

## Документы

- `solutionProcess.ipynb` — весь код: EDA, очистка, валидация, признаки, модели, ответ.
- `importantDecision.md` — журнал решений с доказательствами.
- `forPresentation.md` — материалы для защиты.
- `method.md` — одна страница о методе по шаблону кейса.
