# goit-markup-hw-04

Домашнє завдання з HTML та CSS: односторінковий сайт **WebStudio**.
У цій роботі додано фонове зображення, SVG-спрайт іконок, псевдоелементи та ефекти hover з переходами.

## Посилання

- Репозиторій: https://github.com/olenayenkova-lang/goit-markup-hw-04
- Жива сторінка: https://olenayenkova-lang.github.io/goit-markup-hw-04/

## Опис

Сторінка складається з хедера з навігацією та контактами, секцій Hero,
Features, Team і Portfolio та футера. Розмітка семантична, секції
розташовані одна під одною, контент обмежений контейнером шириною 1158px.

## Структура проєкту

```
goit-markup-hw-04/
├── css/
│   ├── main.css
│   ├── common.css
│   ├── header.css
│   ├── hero.css
│   ├── features.css
│   ├── team.css
│   ├── portfolio.css
│   └── footer.css
├── images/ (hero.jpg, icons.svg, фото)
├── index.html
├── README.md
└── .gitignore
```

## Організація стилів

- `main.css` містить лише імпорти інших файлів.
- `common.css` описує базові стилі, `.container`, `.section` і `.sr-only`.
- Решта файлів стилізує відповідні блоки сторінки.
- `modern-normalize` підключено через CDN перед основними стилями.
- Шрифти Raleway та Roboto підключено з Google Fonts одним посиланням.

## Запуск

Запускайте сторінку лише через розширення
Live Server у VS Code (інакше SVG-іконки не відображаються).

## Технології

- HTML5
- CSS3 (Flexbox, переходи, псевдоелементи)
- SVG-спрайт
- modern-normalize
- Prettier