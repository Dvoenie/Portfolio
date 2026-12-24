# Dvoenie — портфолио

Статическое портфолио из семи проектов. Не требует Node.js, npm, сервера приложения или API-ключей.

## Локальный просмотр

Откройте `index.html` в браузере или запустите простой HTTP-сервер:

```bash
python -m http.server 8000
```

Перейдите по адресу http://localhost:8000.

## GitHub Pages

1. Создайте публичный репозиторий `dvoenie.github.io` (или `portfolio`).
2. Загрузите содержимое архива в корень репозитория, включая папку `assets` и `.nojekyll`. Файл `index.html` должен находиться в корне, не во вложенной папке.
3. Откройте Settings → Pages → Build and deployment → Source: Deploy from a branch.
4. Выберите `main` и `/(root)`, нажмите Save.
5. После публикации сайт будет по адресу https://dvoenie.github.io/ (или https://dvoenie.github.io/portfolio/).

## Структура

- `index.html` — разметка
- `style.css` — Liquid Glass, адаптивность и анимации
- `projects.js` — описания и скриншоты проектов
- `app.js` — фильтры, переходы, галерея
- `assets/` — изображения и миниатюры

Документация: https://docs.github.com/en/pages/quickstart
