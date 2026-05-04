# Books API

Простой REST API для управления библиотекой книг.

## Возможности

- Создание, чтение, обновление и удаление книг (CRUD)
- Автоматическая документация Swagger (/docs)
- SQLite для хранения данных

## Запуск

### Локально

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```
