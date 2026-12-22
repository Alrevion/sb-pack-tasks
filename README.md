# sb-pack-tasks

Содержит правила и Markdown-шаблоны для работы с обязательствами `commitment`: открытые задачи, ближайшие к сроку (7 дней), просроченные и группировка по доменам.

Это декларативный SBP-пак, а не отдельный Obsidian-плагин или автоматический task manager. Шаблоны заполняет пользователь или агент; исходные атомы не изменяются.

## Что установится

- `plugins/surfaces/sb-pack-tasks/` — манифест и правила плагина;
- `surfaces/sb-pack-tasks/open.md` — все открытые обязательства;
- `surfaces/sb-pack-tasks/due-soon.md` — обязательства со сроком до 7 дней;
- `surfaces/sb-pack-tasks/overdue.md` — просроченные обязательства;
- `surfaces/sb-pack-tasks/by-domain.md` — сводка по доменам.

## Установка

Из официального реестра SBP:

```bash
sb install alrevion/sb-pack-tasks /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

Можно установить локальный каталог вместо реестра:

```bash
sb install /path/to/sb-pack-tasks /path/to/vault
```

Release-архив также поддерживается через `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Как пользоваться

1. Установите пак и проверьте vault командами ниже.
2. Откройте нужный Markdown-шаблон или попросите агента: «Покажи открытые обязательства по доменам, ближайшие к сроку и просроченные. Не создавай и не изменяй атомы».
3. Для поиска по содержимому используйте `sb search`; проекции являются представлениями, а не новыми атомами.

Подробные правила и поля шаблонов: `plugins/**/USAGE.md`.

## Важно

- Open — все `commitment`, которые ещё не закрыты.
- Due soon — открытые обязательства с `due` от сегодняшнего дня до следующей недели.
- Overdue — открытые обязательства с `due` раньше сегодняшнего дня.
- Группируйте проекции по `domain`, затем по `due`; не считайте проекцию доказательством или новым атомом.

## Лицензия

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Коммерческая лицензия: `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
