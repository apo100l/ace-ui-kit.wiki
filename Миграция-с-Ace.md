# Миграция с Ace / Bootstrap 3

Kit задуман как замена Ace Admin (Bootstrap 3.0, jQuery, десяток jQuery-плагинов). Переход идёт по
шагам, и на каждом шаге админка работает.

## 1. Инвентаризация

Скрипт находит в проекте классы Ace / Bootstrap 3, атрибуты `data-*`, вызовы jQuery-плагинов и
подключённые старые ассеты и для каждого пишет, чем его заменить
([`scripts/inventory/rules.mjs`](https://github.com/apo100l/ace-ui-kit/blob/main/scripts/inventory/rules.mjs)).

```bash
cp ../ace-ui-kit/scripts/inventory/config.example.json docs/admin-ui-inventory/inventory.config.json
node ../ace-ui-kit/scripts/inventory/inventory.mjs --config docs/admin-ui-inventory/inventory.config.json --root .
```

Перед началом снимите эталонные скриншоты основных экранов — с ними сравнивать после каждого шага.

## 2. Слой совместимости вместо Ace и Bootstrap

Подключите kit и compat **вместо** `ace*.css`, `bootstrap.min.css` и `bootstrap.js`; шаблоны не меняются:

```ts
import '@apo100l/ace-ui-kit/css';
import '@apo100l/ace-ui-kit/compat.css';
import { init } from '@apo100l/ace-ui-kit';
import { initCompat } from '@apo100l/ace-ui-kit/compat';

init();
initCompat(); // dropdown / modal / tab / закрытие alert
```

```html
<html data-ak-theme="ace">  <!-- привычная палитра Ace на время перехода -->
```

`initCompat(options, root)`:

| Опция | По умолчанию | Что делает |
|---|---|---|
| `bootstrap` | `true` | заменяет bootstrap.js: `data-toggle="dropdown|modal|tab"`, `data-dismiss`, клавиатура для триггеров-ссылок, прокладки для jQuery-вызовов |
| `ace` | `false` | поведение каркаса Ace: сворачивание сайдбара, подменю `.nav-list`, спиннеры. Не включайте, если свои скрипты админки уже это делают — иначе каждый клик сработает дважды |
| `drawer` | `true` | сайдбар старой разметки выезжает на узком экране по `.menu-toggler` / `[data-ak-sidebar-toggle]` |

Из кода доступны `showModal()`, `hideModal()`, `showTab()`, `toggleDropdown()`.

compat.css перекрашивает старые классы токенами kit: сетку `row` / `col-*`, `btn*`, формы,
`input-group`, таблицы, `nav-tabs`, `dropdown`, `modal`, `alert`, `label`, `widget-*`, шапку и
сайдбар Ace. Поэтому тёмный режим и палитры работают и на старой разметке. Примеры — Storybook,
*Compat/Legacy Ace markup*.

## 3. Плагины

| Было | Стало |
|---|---|
| select2 | `select[data-ak-combobox]` |
| bootstrap-datepicker | `input[data-ak-date]` |
| fuelux spinner | `ak-stepper` |
| Bootstrap modal / dropdown / tab | `<dialog class="ak-dialog">`, `.ak-menu[popover]`, `ak-tabs` |
| уведомления, gritter | `toast()` |
| Font Awesome | спрайт Lucide, см. [[Иконки]] |

Редакторы (CodeMirror, TinyMCE / CKEditor) и файловый менеджер в kit не входят — хост подключает их сам
из npm. После этого jQuery обычно можно убрать.

## 4. Шаблоны на `ak-*`

Переписывайте общие партиалы (карточка-виджет, поле формы, таблица, кнопки, крошки, сайдбар, шапка,
подтверждение удаления) на компоненты kit по образцам *Examples/Screens*. Один переписанный партиал
обновляет все экраны, которые его используют. Рекомендуемый порядок:

1. списки: `ak-card` + `ak-table` + `ak-table-toolbar` / `ak-table-footer`;
2. формы редактирования: `ak-page-header--record`, `ak-split`, `ak-field`, `ak-switch` вместо
   «Да / Нет», `ak-tabs`;
3. меню сайдбара: `.ak-nav` в виде «строками» (`data-ak-nav="rows"`);
4. каркас: `.ak-app` вместо `.navbar` и `#sidebar`.

Сообщения сервера (flash) выводите как `<template data-ak-toast="positive">…</template>`.

## 5. Убрать старое

Когда инвентаризация не находит старых классов, удалите Ace / Bootstrap / jQuery и их плагины из
ассетов и проверьте каждый экран по эталонам. `compat.css` и `initCompat()` можно оставить, пока в
шаблонах остаются отдельные старые классы (например, сетка `row` / `col-*`).

## Как проверить compat без правки шаблонов

Локально в DevTools отключите `link` на `ace*.css` / `bootstrap.min.css` и подключите
`dist/ace-ui-kit.css` и `dist/ace-compat.css` через `new CSSStyleSheet()` →
`document.adoptedStyleSheets`. Строгий CSP это пропускает. Персональные данные на снимках
маскируйте.
