# Лабораторная №6 — Модульное тестирование

## Запуск (Windows)
```powershell
py -m venv .venv
.venv\Scripts\activate
py -m pip install -r requirements.txt
py -m pytest -v
```

## Покрытие
```powershell
py -m pytest --cov=src --cov-report=term-missing --cov-report=html
```
Откройте `htmlcov/index.html`. Процент покрытия в отчёте следует перенести из фактического вывода вашей среды.

## Содержание
Тесты проверяют валидацию `Item`, добавление, списание, поиск, оценку склада, поиск низкого остатка и скидки. Используются фикстура, параметризация, `pytest.raises` и `pytest.approx`.
