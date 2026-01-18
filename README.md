# MovieLens analytics (Movies / Ratings / Tags / Links + IMDb)

Небольшой учебный проект для анализа датасета **MovieLens** (CSV) и получения части метаданных с **IMDb** (через парсинг HTML). Проект реализован в виде 4 классов: `Movies`, `Ratings`, `Tags`, `Links`, а также содержит набор автотестов на `pytest`. В репозитории/папке также есть ноутбук с демонстрацией работы и мини-отчётом.

---

## Что умеет проект

### `Movies` (movies.csv, первые 1000 строк)
- читает `movies.csv` и парсит сложные CSV-строки (кавычки/запятые в названии)
- извлекает год из названия вида `(...1995...)`
- строит:
  - распределение фильмов по годам релиза: `dist_by_release()`
  - распределение по жанрам: `dist_by_genres()`
  - топ фильмов по количеству жанров: `most_genres(n)`

### `Ratings` (movies.csv + ratings.csv, первые 1000 строк)
- читает `ratings.csv` (1000 строк) и `movies.csv` (1000 строк)
- делает join по `movieId` → получает `self.data` (оценка + поля фильма)
- вложенные классы:
  - `Ratings.Movies`:
    - распределение оценок по годам (по timestamp): `dist_by_year()`
    - распределение по значениям rating: `dist_by_rating()`
    - топ по числу оценок: `top_by_num_of_ratings(n)`
    - топ по среднему/медиане: `top_by_ratings(n, metric="average"|"median")`
    - топ “самых спорных” по дисперсии: `top_controversial(n)`
  - `Ratings.Users`:
    - распределение пользователей по числу оценок: `dist_by_num_of_ratings()`
    - распределение средних/медианных оценок пользователей: `dist_by_ratings(metric=...)`
    - топ “самых спорных” пользователей по дисперсии: `top_controversial(n)`

### `Tags` (tags.csv, первые 1000 строк)
- читает `tags.csv` (1000 строк), корректно обрабатывает кавычки в tag
- умеет:
  - теги с максимальным числом слов: `most_words(n)`
  - самые длинные теги по длине строки: `longest(n)`
  - пересечение двух предыдущих списков: `most_words_and_longest(n)`
  - самые популярные теги: `most_popular(n)`
  - поиск тегов содержащих слово: `tags_with(word)`

### `Links` (links.csv, первые n строк) + IMDb
- читает `links.csv` и хранит `movieId -> imdbId`
- `get_imdb(list_of_movie_ids, list_of_fields)`:
  - ходит на `https://www.imdb.com/title/tt{imdbId}/`
  - парсит поля (`title`, `runtime`, `director`, `budget`, `gross` и др.)
  - кэширует результат в `self.imdb_cache`
- аналитические методы (используют IMDb-данные):
  - `top_directors(n)` — топ режиссёров по количеству фильмов в выборке
  - `most_expensive(n)` — самые дорогие фильмы по бюджету
  - `most_profitable(n)` — самые прибыльные (gross - budget)
  - `longest(n)` — самые длинные фильмы по runtime
  - `top_cost_per_minute(n)` — “самая дорогая минута” (budget / runtime)

⚠️ **Важно:** IMDb парсится через HTTP → это может быть **медленно**, а иногда IMDb может отдавать неполные поля (`"Unknown field"`). Поэтому в Colab/ноутбуке обычно задают небольшое `n` в `Links("links.csv", n)` (например 50–200).

---

## Требования

- Python 3.10+ (подойдёт и 3.11/3.12)
- зависимости:
  - `requests`
  - `beautifulsoup4`
  - `pytest` (если запускать тесты)

---

## Структура файлов (ожидаемая)

Минимально в папке должны лежать CSV:

- `movies.csv`
- `ratings.csv`
- `tags.csv`
- `links.csv`

Код проекта (пример):
- `movielens_report_new_2.py` — реализация классов + тесты
- `movielens_report.ipynb` — ноутбук-отчёт/демонстрация

---

## Установка зависимостей

```bash
pip install -U requests beautifulsoup4 pytest
