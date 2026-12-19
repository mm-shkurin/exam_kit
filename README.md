# Комплект демоэкзамена

Подготовка к демонстрационному экзамену по дисциплине «Практикум по программированию».

Репозиторий: https://github.com/mm-shkurin/exam_kit

## Что внутри

| Путь | Содержание |
|---|---|
| `solution/exam-kit/` | шаблоны модулей А, В, С: README, рецепты, пустые `Report_*.ipynb`, примеры, `requirements.txt`, инструкция окружения, `snippets.md` |
| `materials/exam/` | исходные файлы экзамена: `data.csv`, `labels.csv`, `data_prep.csv`, PDF заданий, список библиотек |
| `materials/notes/` | текстовые выжимки PDF заданий и описания данных |

## С чего начать

1. Открыть в VS Code папку `solution/exam-kit`.
2. Пройти `solution/exam-kit/A/SETUP.md`: венв, `requirements.txt`, ядро ноутбука.
3. Читать `solution/exam-kit/00_CHEATSHEET.md`, затем README нужного модуля. Короткие вызовы `Pipeline`, `GridSearchCV` и `joblib`: `solution/exam-kit/snippets.md`.

Исходные CSV лежат в `materials/exam/`. Рецепты ищут их там же, если ноутбук запущен из папки модуля.

`Report_A.ipynb`, `Report_B.ipynb` и `Report_C.ipynb` — пустые каркасы сдачи. Их заполняют на экзамене и сохраняют как `Report_[N].ipynb`, где `N` — номер рабочего места.

`Example_A.ipynb` и `Example_B.ipynb` — учебные прогоны одного пути, не файлы сдачи.
