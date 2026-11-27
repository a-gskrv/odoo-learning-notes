# Урок 10. Actions, Menus и Buttons — действия, меню и кнопки

Мы умеем описывать модели и представления. Теперь научимся управлять тем, как пользователь открывает модели, переходит между разделами и запускает операции. Для этого в Odoo три механизма:

1. Actions (действия) — что нужно выполнить.
2. Menus (меню) — где пользователь найдёт действие.
3. Buttons (кнопки) — как пользователь запускает операцию из формы.

## 1. Как всё соединяется

```
Menu (меню)        — пользователь нажимает Projects
      ▼
Action (действие)  — открывает модель project.project
      ▼
Views              — List View и Form View
      ▼
Model              — project.project, реальные данные
```

1. Пользователь нажимает пункт меню.
2. Odoo запускает действие.
3. Действие открывает нужную модель.
4. Odoo показывает данные через представления.

## 2. Actions — действия

**Action — объект, который описывает, какое действие должна выполнить система:** какую модель открыть, какое представление использовать, какие записи показать, открыть окно в текущем интерфейсе или отдельно, какие параметры передать.

### Сравнение с Django и 1С

| Платформа | Аналогичная концепция |
|---|---|
| Odoo | Actions |
| Django | URL + View |
| 1С | Команды, обработчики команд, открытие форм |

Механизмы не одинаковые, но назначение похожее.

### Типы действий

| Тип | Назначение |
|---|---|
| `ir.actions.act_window` | Открытие окна с данными |
| `ir.actions.server` | Выполнение серверного действия |
| `ir.actions.report` | Формирование отчёта или документа |
| `ir.actions.client` | Выполнение клиентского действия |
| `ir.actions.url` | Открытие URL-адреса |

Чаще всего при разработке модулей используется `ir.actions.act_window`.

### 2.1. Window Action — действие открытия окна

Файл `views/project_views.xml`:

```xml
<odoo>
    <record id="action_freelancer_projects" model="ir.actions.act_window">
        <field name="name">Projects</field>
        <field name="res_model">project.project</field>
        <field name="view_mode">list,form</field>
    </record>
</odoo>
```

| Элемент | Значение |
|---|---|
| `record` | Создаёт запись в базе данных Odoo |
| `id` | Внешний идентификатор (External ID) |
| `model="ir.actions.act_window"` | Системная модель, в которой создаётся запись |
| `name` | Название действия в интерфейсе |
| `res_model` | Модель, данные которой нужно открыть |
| `view_mode` | Доступные представления |

`list,form` — сначала пользователь видит список, затем может открыть форму отдельной записи.

### 2.2. Дополнительные параметры

**Domain (домен — фильтр записей):**

```xml
<field name="domain">[('active', '=', True)]</field>
```

Показывает только активные записи.

**Context (контекст — дополнительные параметры):**

```xml
<field name="context">{'default_active': True}</field>
```

Например, при создании новой записи поле `active` будет иметь значение `True`.

**Target (цель открытия):**

```xml
<field name="target">current</field>
```

- `current` — в текущем окне;
- `new` — в диалоговом окне.

`domain` фильтрует отображаемые записи, а `context` передаёт дополнительные параметры. Это разные механизмы.

## 3. Menus — меню

Меню создаются через системную модель `ir.ui.menu` и определяют структуру навигации. Для Freelancer ERP:

```
Freelancer ERP
├── Clients (клиенты)
├── Projects (проекты)
│   └── Tasks (задачи)
├── Timesheets (учёт времени)
├── Expenses (расходы)
└── Invoices (счета)
```

Меню бывают корневыми (Root Menu), родительскими (Parent Menu) и дочерними (Child Menu).

### 3.1. Корневое меню

```xml
<menuitem
    id="menu_freelancer_root"
    name="Freelancer ERP"
    sequence="10"
/>
```

- `id` — уникальный внешний идентификатор;
- `name` — название для пользователя;
- `sequence` — порядок: чем меньше значение, тем выше пункт среди элементов одного уровня.

### 3.2. Дочернее меню с действием

```xml
<menuitem
    id="menu_freelancer_projects"
    name="Projects"
    parent="menu_freelancer_root"
    action="action_freelancer_projects"
    sequence="10"
/>
```

- `parent` — родительское меню: Projects будет внутри Freelancer ERP;
- `action` — действие, которое запускается при нажатии.

### 3.3. Полный пример

```xml
<odoo>
    <!-- Window Action -->
    <record id="action_freelancer_projects" model="ir.actions.act_window">
        <field name="name">Projects</field>
        <field name="res_model">project.project</field>
        <field name="view_mode">list,form</field>
    </record>

    <!-- Root Menu -->
    <menuitem
        id="menu_freelancer_root"
        name="Freelancer ERP"
        sequence="10"
    />

    <!-- Projects Menu -->
    <menuitem
        id="menu_freelancer_projects"
        name="Projects"
        parent="menu_freelancer_root"
        action="action_freelancer_projects"
        sequence="10"
    />
</odoo>
```

| Odoo | Django | 1С |
|---|---|---|
| Menu | Ссылка в навигации | Команда интерфейса |
| Window Action | URL + View | Открытие формы |
| Parent Menu | Вложенная навигация | Группа команд |

## 4. Buttons — кнопки

Кнопки позволяют выполнять действия прямо из формы записи. Например, в форме проекта: Open Tasks (открыть задачи), Create Invoice (создать счёт), Mark as Done (отметить завершённым).

Кнопка может:

1. Вызывать Python-метод.
2. Запускать заранее созданный Action.
3. Выполнять другие предусмотренные интерфейсом действия.

### 4.1. `type="object"` — вызов Python-метода

Нужно открыть задачи именно текущего проекта. Файл `models/project.py`:

```python
from odoo import models


class ProjectProject(models.Model):
    _inherit = 'project.project'

    def action_open_project_tasks(self):
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'name': 'Project Tasks',
            'res_model': 'project.task',
            'view_mode': 'list,form',
            'domain': [('project_id', '=', self.id)],
            'target': 'current',
        }
```

- `self.ensure_one()` — открываем задачи конкретного проекта, поэтому нужна ровно одна запись;
- `return` — возвращаем словарь с описанием действия, Odoo по нему понимает, что открыть.

| Параметр | Значение |
|---|---|
| `type` | Тип действия |
| `name` | Название окна |
| `res_model` | Модель задач |
| `view_mode` | Список и форма |
| `domain` | Фильтр задач текущего проекта |
| `target` | Текущее окно |

`domain` `[('project_id', '=', self.id)]` — показать только задачи, у которых `project_id` равен ID текущего проекта:

| Задача | project_id |
|---|---|
| Create Homepage | 15 |
| Design Logo | 15 |
| Prepare Invoice | 18 |
| Fix Navigation | 15 |

Для проекта с ID 15 откроются Create Homepage, Design Logo и Fix Navigation.

### 4.2. Кнопка в форме через наследование представления

Файл `views/project_views.xml`:

```xml
<odoo>
    <record id="view_project_form_inherit_freelancer" model="ir.ui.view">
        <field name="name">project.project.form.freelancer.buttons</field>
        <field name="model">project.project</field>
        <field name="inherit_id" ref="project.edit_project"/>
        <field name="arch" type="xml">
            <xpath expr="//header" position="inside">
                <button
                    name="action_open_project_tasks"
                    type="object"
                    string="Open Tasks"
                    class="oe_highlight"
                />
            </xpath>
        </field>
    </record>
</odoo>
```

- `inherit_id` — расширяем стандартную форму проекта `project.edit_project`;
- `xpath expr="//header" position="inside"` — найти `header` и добавить внутрь кнопку;
- `name` — название Python-метода;
- `type="object"` — при нажатии вызвать метод модели;
- `string` — текст на кнопке;
- `class="oe_highlight"` — стандартный CSS-класс Odoo для выделения кнопки.

```
Пользователь нажимает Open Tasks
      ▼
XML Button, type="object"
      ▼
Python-метод action_open_project_tasks()
      ▼
Возвращается словарь действия
      ▼
Открывается список задач проекта
```

Эта последовательность очень часто встречается при разработке модулей.

### 4.3. `type="action"` — запуск существующего Action

Иногда Python-метод не нужен — можно запустить уже созданное действие:

```xml
<button
    name="%(action_freelancer_projects)d"
    type="action"
    string="Open Projects"
/>
```

| Параметр | `type="object"` | `type="action"` |
|---|---|---|
| Что запускается | Python-метод | Существующий Action |
| `name` | Название метода | Внешний ID действия в форме `%(...)d` |
| Нужен Python-код | Да | Не обязательно |
| Дополнительная логика | Через Python | Через настройки Action |

| Задача | Что использовать |
|---|---|
| Открыть список проектов | Action |
| Открыть задачи текущего проекта | Object |
| Создать счёт с дополнительными проверками | Object |
| Открыть общий список расходов | Action |
| Рассчитать итоговую стоимость проекта | Object |

## 5. Stat Buttons — кнопки со счётчиками

Stat Button (статистическая кнопка) показывает значение и позволяет перейти к связанным данным:

```
PROJECT: WEBSITE DEVELOPMENT
[ 12 Tasks ]  [ 85 Hours ]  [ 3 Invoices ]
```

Нажатие на «12 Tasks» открывает эти двенадцать задач.

### 5.1. Python: количество задач

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    freelancer_task_count = fields.Integer(
        string='Task Count',
        compute='_compute_freelancer_task_count',
    )

    @api.depends('task_ids')
    def _compute_freelancer_task_count(self):
        for record in self:
            record.freelancer_task_count = len(record.task_ids)
```

- вычисляемое поле (урок 7);
- `record.task_ids` — задачи проекта в стандартной модели;
- `len()` — количество элементов набора.

### 5.2. XML: Stat Button

```xml
<xpath expr="//div[@name='button_box']" position="inside">
    <button
        name="action_open_project_tasks"
        type="object"
        class="oe_stat_button"
        icon="fa-tasks">
        <field name="freelancer_task_count" widget="statinfo" string="Tasks"/>
    </button>
</xpath>
```

- `oe_stat_button` — оформление статистической кнопки;
- `icon` — иконка;
- `widget="statinfo"` — специальный вид отображения статистики;
- используется уже созданный метод `action_open_project_tasks()`.

Поле счётчика должно быть доступно в представлении. При реальной реализации учитывай производительность вычислений для большого количества проектов.

## 6. Server Actions — серверные действия

Server Action выполняет операцию на сервере: изменить статус, обновить несколько записей, запустить Python-код, выполнить массовую операцию. Модель — `ir.actions.server`.

```xml
<record id="action_archive_projects" model="ir.actions.server">
    <field name="name">Archive Projects</field>
    <field name="model_id" ref="project.model_project_project"/>
    <field name="state">code</field>
    <field name="code">records.write({'active': False})</field>
</record>
```

- `model_id` — модель, для которой создаётся действие;
- `state` — тип выполнения;
- `code` — Python-код серверного действия;
- `records` — набор записей, над которыми выполняется действие.

Действие архивирует выбранные проекты. Server Action — не то же самое, что Python-метод кнопки: это отдельный механизм, который может быть доступен через контекстное меню и массовые действия. Нужно учитывать права доступа и не разрешать пользователям выполнять непроверенный Python-код.

## 7. Сценарий: создание счёта

```
Menu: Invoices (счета)
      ▼
Action: Open Invoices — открывает модель account.move
      ▼
Invoice List (список счетов)
      ▼
Button: New (создать)
      ▼
Invoice Form (форма счёта)
```

Используем стандартную модель бухгалтерских документов `account.move`, а не собственную модель счетов.

| Элемент | Для чего используется |
|---|---|
| `project.project` | Проекты |
| `project.task` | Задачи |
| `res.partner` | Клиенты |
| `account.move` | Счета и другие бухгалтерские документы |
| `ir.actions.act_window` | Открытие моделей |
| `ir.ui.menu` | Навигация |
| `ir.actions.server` | Серверные действия |
| `button` | Запуск операций из интерфейса |

## 8. Файлы и порядок загрузки

```
freelancer_erp/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── project.py
├── views/
│   ├── project_views.xml
│   └── freelancer_menus.xml
└── security/
    └── ir.model.access.csv
```

- `project.py` — Python-модели и методы;
- `project_views.xml` — представления, кнопки и действие;
- `freelancer_menus.xml` — меню.

```python
{
    'name': 'Freelancer ERP',
    'version': '19.0.1.0.0',
    'depends': ['base', 'project', 'account'],
    'data': [
        'security/ir.model.access.csv',
        'views/project_views.xml',
        'views/freelancer_menus.xml',
    ],
    'installable': True,
}
```

Сначала загружаем представления и действие, затем меню, потому что меню ссылается на Action. **Порядок файлов в `data` важен, если одни XML-записи ссылаются на другие.**

## 9. Как увидеть это в интерфейсе

1. Открой Odoo и включи Developer Mode (режим разработчика).
2. Найди техническое меню.
3. Открой Actions → Window Actions и посмотри существующие действия: Model, View Mode, Domain, Context.
4. Открой User Interface → Menu Items и посмотри, как меню связано с действием и какое меню является родительским.

Названия пунктов могут немного отличаться в зависимости от версии и конфигурации.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| Action | Что нужно выполнить |
| Menu | Где находится действие |
| Button | Как пользователь запускает операцию |
| `ir.actions.act_window` | Открытие окна с данными |
| `ir.actions.server` | Серверная операция |
| `type="object"` | Вызвать Python-метод |
| `type="action"` | Запустить существующий Action |
| Stat Button | Статистика и переход к связанным данным |
| `xpath` | Поиск элемента в XML-представлении |
