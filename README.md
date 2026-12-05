# Автотесты на Python

Лабораторные работы № 1–10 по Selenium и pytest. В работе № 9 также используется Selene. Тесты работают с учебным сайтом [The Internet](https://the-internet.herokuapp.com/).

## Установка

Нужны Python 3.10+ и Google Chrome. В корне проекта на macOS или Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install selenium pytest "selene>=2.0.0rc1,<3" requests pytest-html
```

## Запуск

```bash
python -m pytest test_smoke.py -v
python -m pytest labs/lab01 -v
python -m pytest -v
```

Первая команда проверяет запуск браузера, вторая запускает лабораторную № 1, третья — все тесты.

Для HTML-отчёта выполни `python -m pytest --html=report.html --self-contained-html`. Скриншоты при падениях сохраняются в `artifacts/`.

Тесты лежат в [labs/](labs/), Word-отчёты — в [reports/](reports/).
