# dygyn

Сайт с результатами Игр Дыгына на предыдущие годы.

Статический сайт на [Hugo](https://gohugo.io/) с темой [PaperMod](https://github.com/adityatelange/hugo-PaperMod), развёртывается на GitHub Pages из ветки `main`. Домен: `dygyn.com`.

## Быстрый старт

```bash
# Убедиться, что подключены сабмодули темы
git submodule update --init --recursive

# Локальный сервер с черновиками (http://localhost:1313/)
hugo server -D

# Сборка в ./public
hugo

# Продакшен-сборка с минификацией (как в CI)
hugo --minify
```

## Структура контента

- `content/posts/YYYY.md` — одна страница на год (фронт-маттер TOML, разделитель `+++`).
- Фото победителей: `static/images/winners/YYYY-name.jpg` (квадратное, 400×400+).
- Кастомные шорткоды в `layouts/shortcodes/`: `winner-card`, `ranking-table`, `sport-tabs`.
- Кастомные стили: `assets/css/extended/rankings.css`.
- `public/` и `resources/` — сборочные артефакты, в git не коммитятся.

## Основные моменты

- Тема `themes/PaperMod` — **git submodule**. При клонировании обязательно: `git clone --recurse-submodules` или `git submodule update --init --recursive`, иначе сборка сломается.
- Оценка обратная: чем меньше сумма очков (`очко`), тем выше место.
- Весь контент на русском с названиями якутских видов спорта: тутум, мас, ох, суруру, хапсаҕай, таас.
- Версия Hugo: 0.147.2 (extended).

## Развёртывание

Сайт сейчас жив на GitHub Pages по адресу `dygyn.com` (кастомный домен через `CNAME`).

Пуш в `main` запускает `.github/workflows/hugo.yml` — сборка через `hugo --minify` с рекурсивными сабмодулями и выкат на GitHub Pages.

Подробнее про шорткоды и добавление результатов нового года — в `.github/copilot-instructions.md`.

## Инструменты для агентов (OpenCode)

Установлены в репозитории в `.opencode/skills/`:

- `hugo-expert` — лучшие практики Hugo (шаблоны, темы, конфиг, деплой, обновления). Требует `find-docs`/Context7 (есть в `opencode.json`).
- `hugo-write-post` — написание поста в стиле автора. Требует companion навык `social-content` (не установлен), без него генерация прозы не работает.

