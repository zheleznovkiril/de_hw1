# ДЗ-1 ETL из REST API в Postgre

## Источник

В качестве источника выбран публичный API для тестовых запросов https://jsonplaceholder.typicode.com. Он доступен без смс и регистрации, а также не требует ключ, что упрощает загрузку. 
В выбранном API выбран эндпоинт posts, который возвращает 100 строк. 

### Схема источника

userId - integer  
id - integer  
title - string  
body - string  

Пример:

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit suscipit recusandae consequuntur expedita et cum"
}
```

## Целевая таблица

Таблица stg.posts создаётся init/init.sql

post_id - INTEGER PRIMARY KEY  
user_id - INTEGER NOT NULL  
title - TEXT NOT NULL  
body - TEXT NOT NULL  
loaded_at - TIMESTAMP  

## Архитектура

JSONPlaceholder API (/posts) -> Jupyter Notebook (Extract/Transform/Load) -> PostgreSQL (stg.posts)

## Как запустить

Для запуска надо Docker Desktop и Python 3.10+ (далее команды для Windows)

1. Надо склонировать проект и перейти в папку

   ```powershell
   git clone <ссылка на репозиторий>
   cd hw1
   ```

2. Дальше надо сделать локальную конфигурацию:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Дальше надо поднять контейнер с бд:

   ```powershell
   docker compose up -d
   docker compose ps
   ```

4. Сделать venv и установить библиотеки из requirements:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   jupyter lab
   ```

5. Запустить ноутбук. Повторный запуск не создаст новых записей, тк это предусмотрено в загрузке `ON CONFLICT (post_id) DO NOTHING` (всегда последняя ячейка долджна давать 100 строк)

## Результат
![alt text](image.png)
![alt text](image-1.png)

## Что можно улучшить

- повторные попытки при недоступности API
- запуск по расписанию через оркестратор