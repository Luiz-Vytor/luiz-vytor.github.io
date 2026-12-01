# dx0t1011.github.io

Сайт-визитка для трудоустройства: портфолио Data/ML инженера.
Статическая страница без сборки и зависимостей — `index.html` + `styles.css` + PDF-резюме.

## Что заменить перед отправкой в отклики

| Что | Где | Сейчас |
|---|---|---|
| Telegram | `index.html`, кнопка в блоке `#contact` | ссылка на `https://t.me/` и подпись «@ник» |
| Резюме | `assets/resume.pdf` | собрано из `assets/resume.html`, раздел «Образование и опыт» пустой |
| Название третьего проекта | `index.html`, карточка 03 | «рабочее название — ещё не выбрано» |
| Ссылки проекта 03 | там же | «ссылки появятся после релиза» |
| Город / формат работы | резюме и hero | Москва, удалёнка |

## Как править

1. Тексты — прямо в `index.html`, классы подписаны (`project`, `problem`, `tags`, `links`).
2. Стили — `styles.css`, токены в `@layer tokens`: цвета, шрифты, отступы, радиусы.
3. Резюме — правится в `assets/resume.html`, PDF пересобирается командой:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="assets/resume.pdf" \
  "file://$PWD/assets/resume.html"
```

## Локальный просмотр

```bash
python3 -m http.server 8921
```

## Публикация

Репозиторий называется `dx0t1011.github.io`, поэтому GitHub Pages отдаёт его с корня:
**https://dx0t1011.github.io/**

```bash
git add -A && git commit -m "..." && git push
```

## Технические детали

- Один файл разметки, один файл стилей, ни одного внешнего запроса — страница открывается офлайн и грузится мгновенно.
- Тёмная тема зафиксирована (`color-scheme: dark`), шрифты системные.
- Карточки проектов сворачиваются по своей ширине (container queries), а не по ширине окна.
- Анимации отключаются при `prefers-reduced-motion: reduce`.
