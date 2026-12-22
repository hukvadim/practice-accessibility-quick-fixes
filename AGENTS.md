# AGENTS.md — Щоб сайтом могли користуватись люди з порушеннями зору

Завдання DevGuide: https://devguide.com.ua/practice/accessibility-quick-fixes · starter v1.0.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `contrast`: Текст читабельний, контраст відповідає вимогам README.
- `keyboard`: Меню, кнопки та поля доступні з клавіатури, фокус видно.
- `alt`: Зображення мають змістовний опис, декоративні мають порожній alt.
- `labels`: Усі поля мають доступні назви, заголовки та мова документа логічні.
- `layout`: На телефоні немає зайвого скролу, дизайн суттєво не змінено.
- `audit`: Є ручні перевірки та реальний звіт автоматизованого аудиту, якщо доступний.

Паспорт: `task.slug` = `accessibility-quick-fixes`, `task.version` = `1.0.0`.
