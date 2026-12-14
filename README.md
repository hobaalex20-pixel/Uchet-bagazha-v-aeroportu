# Система учёта багажа в аэропорту
Учебное приложение для регистрации багажа, отслеживания статусов и экспорта отчётов.
## Запуск
Python 3.10+. Из корня проекта: `python -m src.baggage_system.main`
Используются только стандартные библиотеки Python и SQLite.
## Функции
Просмотр багажа; регистрация; изменение статуса; история операций; экспорт CSV/JSON.
## Структура
`database/schema.sql` — БД; `src/baggage_system` — код; `docs/diagrams` — PlantUML; `tests` — тесты.
## Публикация на GitHub
`git init` → `git add .` → `git commit -m "Initial project"` → создать пустой GitHub-репозиторий →
`git remote add origin URL` → `git branch -M main` → `git push -u origin main`.
