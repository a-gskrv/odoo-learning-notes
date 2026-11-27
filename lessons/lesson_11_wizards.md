# Урок 11. Wizards и TransientModel — мастера и временные модели

У нас есть проект Website Development: клиент указан, работа выполнена, стоимость рассчитана. Нужно создать счёт (Invoice).

Можно добавить кнопку, которая сразу создаёт документ. Но обычно пользователю нужно сначала указать параметры: проект, клиента, дату счёта, сумму, описание. Для этого удобно открыть диалоговое окно, заполнить форму и нажать Confirm (подтвердить). Именно для таких задач предназначен Wizard.

## 1. Что такое Wizard (мастер)

Wizard — диалоговое окно, которое позволяет выполнить операцию через временную форму или несколько шагов.

```
┌ Create Customer Invoice ─────────────┐
│ Project:       Website Development   │
│ Customer:      ABC GmbH              │
│ Invoice Date:  24.11.2026            │
│ Amount:        2 400,00 €            │
│                                      │
│              [Cancel]  [Confirm]     │
└──────────────────────────────────────┘
```

После Confirm Odoo выполняет операцию, например создаёт счёт. После Cancel окно закрывается без создания документа.

**Главная идея:** Wizard — временный интерфейс для выполнения конкретной операции. Сам он не является постоянной бизнес-моделью.

## 2. `models.Model` и `models.TransientModel`

### Обычная модель

`project.project` хранит постоянные данные:

| ID | Project Name | Hours |
|---|---|---|
| 1 | Website Development | 40 |
| 2 | Mobile Application | 80 |
| 3 | ERP Customization | 25 |

Эти записи остаются в базе данных.

### Временная модель

```python
from odoo import models, fields


class FreelancerInvoiceWizard(models.TransientModel):
    _name = 'freelancer.invoice.wizard'
    _description = 'Freelancer Invoice Wizard'

    invoice_date = fields.Date(string='Invoice Date')
```

Главное отличие — `models.TransientModel` вместо `models.Model`. Такая модель хранит данные временно: пользователь открыл окно, указал дату и сумму, но ещё не нажал Confirm — эти данные находятся во временной записи Wizard.

Временные записи хранятся в базе и периодически удаляются механизмом очистки Odoo (Vacuum). TransientModel не означает, что запись исчезает сразу после закрытия окна.

| Характеристика | Model | TransientModel |
|---|---|---|
| Назначение | Постоянные данные | Временные данные |
| Хранение | Постоянное | Временное |
| Автоматическая очистка | Нет | Да |
| Использование | Клиенты, проекты, счета | Wizard |
| Базовый класс | `models.Model` | `models.TransientModel` |

```
Постоянные модели (Model)          Временные модели (TransientModel)
- project.project — проекты        - freelancer.invoice.wizard — создание счёта
- res.partner — клиенты            - freelancer.report.wizard — формирование отчёта
- account.move — счета             - freelancer.payment.wizard — регистрация платежа
```

Для TransientModel, как и для обычной модели, нужно описать права доступа в `ir.model.access.csv` (урок 12).

## 3. Открытие Wizard: `target: 'new'`

Wizard открывается через `ir.actions.act_window` с параметром `'target': 'new'` — форма открывается в диалоговом окне (Modal Window) поверх текущего интерфейса:

```python
def action_open_invoice_wizard(self):
    return {
        'type': 'ir.actions.act_window',
        'name': 'Create Invoice',
        'res_model': 'freelancer.invoice.wizard',
        'view_mode': 'form',
        'target': 'new',
    }
```

| Параметр | Значение |
|---|---|
| `type` | Тип действия |
| `name` | Заголовок окна |
| `res_model` | Модель Wizard, по которой строится форма |
| `view_mode` | Form |
| `target` | `new` — диалоговое окно |

## 4. Передача данных в Wizard через context

Пользователь находится в проекте и нажимает Create Invoice. Wizard должен автоматически получить текущий проект:

```python
def action_open_invoice_wizard(self):
    self.ensure_one()
    return {
        'type': 'ir.actions.act_window',
        'name': 'Create Invoice',
        'res_model': 'freelancer.invoice.wizard',
        'view_mode': 'form',
        'target': 'new',
        'context': {
            'default_project_id': self.id,
        },
    }
```

1. Пользователь открывает проект.
2. Нажимает Create Invoice.
3. Odoo получает ID текущего проекта.
4. Передаёт его в контекст.
5. Wizard получает значение по умолчанию для поля `project_id`.

В Wizard должно существовать поле `project_id`:

```python
project_id = fields.Many2one('project.project', string='Project')
```

Префикс `default_` Odoo использует для установки значений по умолчанию при создании записи: `'default_project_id': 15` — поле `project_id` получит значение 15.

## 5. Кнопки Confirm и Cancel

Кнопки Wizard обычно описываются в секции `footer`:

```xml
<form string="Create Invoice">
    <group>
        <field name="project_id"/>
        <field name="invoice_date"/>
        <field name="amount"/>
    </group>
    <footer>
        <button
            name="action_confirm"
            string="Confirm"
            type="object"
            class="btn-primary"
        />
        <button
            string="Cancel"
            special="cancel"
            class="btn-secondary"
        />
    </footer>
</form>
```

**Confirm:** `name` — Python-метод, `type="object"` — вызов метода модели. При нажатии вызывается `action_confirm()`.

**Cancel:** Python-метода нет. `special="cancel"` закрывает окно без выполнения операции.

## 6. Практический пример: Invoice Wizard

Задача: Wizard, который создаёт счёт клиенту на основании проекта.

### Шаг 1. TransientModel

Файл `wizard/freelancer_invoice_wizard.py`:

```python
from odoo import models, fields


class FreelancerInvoiceWizard(models.TransientModel):
    _name = 'freelancer.invoice.wizard'
    _description = 'Freelancer Invoice Wizard'

    project_id = fields.Many2one(
        'project.project',
        string='Project',
        required=True,
    )
    partner_id = fields.Many2one(
        'res.partner',
        string='Customer',
        related='project_id.partner_id',
        readonly=True,
    )
    invoice_date = fields.Date(
        string='Invoice Date',
        default=fields.Date.today,
        required=True,
    )
    currency_id = fields.Many2one(
        'res.currency',
        string='Currency',
        default=lambda self: self.env.company.currency_id,
    )
    amount = fields.Monetary(
        string='Amount',
        currency_field='currency_id',
    )

    def action_confirm(self):
        self.ensure_one()
        invoice = self.env['account.move'].create({
            'move_type': 'out_invoice',
            'partner_id': self.partner_id.id,
            'invoice_date': self.invoice_date,
        })
        return {
            'type': 'ir.actions.act_window',
            'res_model': 'account.move',
            'res_id': invoice.id,
            'view_mode': 'form',
            'target': 'current',
        }
```

| Поле | Назначение |
|---|---|
| `project_id` | Выбор проекта |
| `partner_id` | Клиент проекта (Related Field `project_id.partner_id`) |
| `invoice_date` | Дата счёта, по умолчанию сегодня |
| `currency_id` | Валюта, по умолчанию валюта компании |
| `amount` | Сумма |

`action_confirm()`:

1. Проверяет, что Wizard содержит одну запись.
2. Обращается к модели `account.move`.
3. Создаёт клиентский счёт (`move_type='out_invoice'`) с клиентом и датой.
4. Открывает созданный счёт.

`self.env['account.move'].create(...)` — обычная ORM-операция Create. Wizard выступает посредником между пользователем и постоянной моделью счёта.

Этот код создаёт черновик счёта без строк. Для полноценного счёта нужно создать `invoice_line_ids` (строки счёта), указать услуги и цены и обеспечить корректную настройку бухгалтерских счетов и налогов. Это учебный каркас механизма Wizard.

### Шаг 2. XML-форма

Файл `wizard/freelancer_invoice_wizard_views.xml`:

```xml
<odoo>
    <record id="view_freelancer_invoice_wizard" model="ir.ui.view">
        <field name="name">freelancer.invoice.wizard.form</field>
        <field name="model">freelancer.invoice.wizard</field>
        <field name="arch" type="xml">
            <form string="Create Invoice">
                <group>
                    <field name="project_id"/>
                    <field name="partner_id"/>
                    <field name="invoice_date"/>
                    <field name="amount"/>
                    <field name="currency_id" invisible="1"/>
                </group>
                <footer>
                    <button
                        name="action_confirm"
                        string="Confirm"
                        type="object"
                        class="btn-primary"
                    />
                    <button
                        string="Cancel"
                        special="cancel"
                    />
                </footer>
            </form>
        </field>
    </record>
</odoo>
```

### Шаг 3. Кнопка в проекте

В модели проекта:

```python
from odoo import models


class ProjectProject(models.Model):
    _inherit = 'project.project'

    def action_open_invoice_wizard(self):
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'name': 'Create Invoice',
            'res_model': 'freelancer.invoice.wizard',
            'view_mode': 'form',
            'target': 'new',
            'context': {
                'default_project_id': self.id,
            },
        }
```

В XML формы проекта (через наследование представления, урок 10):

```xml
<button
    name="action_open_invoice_wizard"
    string="Create Invoice"
    type="object"
    class="btn-primary"
/>
```

### Как работает процесс

```
Project Form — кнопка Create Invoice
      ▼
Открывается Wizard (TransientModel)
      ▼
Пользователь выбирает дату и сумму
      ▼
Confirm — вызов action_confirm()
      ▼
Создаётся постоянная запись account.move
```

Wizard собирает данные, а затем создаёт постоянный документ.

## 7. Структура файлов

```
freelancer_erp/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── project.py
├── wizard/
│   ├── __init__.py
│   ├── freelancer_invoice_wizard.py
│   └── freelancer_invoice_wizard_views.xml
├── security/
│   └── ir.model.access.csv
└── views/
    └── project_views.xml
```

`wizard/__init__.py`:

```python
from . import freelancer_invoice_wizard
```

Корневой `__init__.py`:

```python
from . import models
from . import wizard
```

`__manifest__.py`:

```python
'depends': ['project', 'account'],
'data': [
    'security/ir.model.access.csv',
    'wizard/freelancer_invoice_wizard_views.xml',
    'views/project_views.xml',
],
```

## 8. Что ещё важно знать о Wizard

**`default_get()`** — механизм, которым Odoo определяет начальные значения полей. Его можно переопределить, если передачи `default_` через контекст недостаточно.

**`active_id`, `active_ids`, `active_model`** — Odoo часто передаёт в контексте ID текущей записи, ID выбранных записей и имя текущей модели:

```python
project_id = self.env.context.get('active_id')
```

**`ensure_one()`** — метод Wizard работает с одной записью.

**Несколько шагов.** Wizard может состоять из нескольких шагов (выбор проекта → выбор услуг → подтверждение). Для этого используют несколько временных моделей или состояние внутри Wizard.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `models.Model` | Постоянные модели |
| `models.TransientModel` | Временные модели |
| Wizard | Диалоговый мастер |
| `target: 'new'` | Открыть модальное окно |
| `context` | Передать дополнительные данные |
| `default_<поле>` | Установить значение по умолчанию |
| `active_id` | ID текущей записи |
| `type="object"` | Вызвать Python-метод |
| `special="cancel"` | Закрыть окно без подтверждения |
| `action_confirm()` | Выполнить подтверждающую операцию |

Wizard — временный интерфейс для операции. TransientModel хранит данные этого интерфейса, а после подтверждения Wizard создаёт или изменяет постоянные записи через ORM.
