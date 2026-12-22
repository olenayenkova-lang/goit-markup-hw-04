# goit-markup-hw-03

Домашнє завдання з HTML та CSS: односторінковий сайт **WebStudio**.
У цій роботі додано стилізацію геометрії та позиціювання елементів за макетом.

## Посилання

- Репозиторій: https://github.com/olenayenkova-lang/goit-markup-hw-03
- Жива сторінка: https://olenayenkova-lang.github.io/goit-markup-hw-03/

## Опис

Сторінка складається з хедера з навігацією та контактами, секцій Hero,
Features, Team і Portfolio та футера. Розмітка семантична, секції
розташовані одна під одною, контент обмежений контейнером шириною 1158px.

## Структура проєкту

```
goit-markup-hw-03/
├── css/
│   ├── main.css
│   ├── common.css
│   ├── header.css
│   ├── hero.css
│   ├── features.css
│   ├── team.css
│   ├── portfolio.css
│   └── footer.css
├── images/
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

Відкрийте `index.html` у браузері або запустіть його через розширення
Live Server у VS Code.

## Технології

- HTML5
- CSS3 (Flexbox)
- modern-normalize
- Prettier