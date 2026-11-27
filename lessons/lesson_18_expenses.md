# Урок 18. Expenses — расходы по проектам

В уроке 7 расходы проекта хранились в поле `expenses`, которое вводилось вручную. Но расходы — это конкретные документы: билет на поезд к клиенту, лицензия на ПО, хостинг. У каждого есть дата, сумма, чек и статус оплаты. В Odoo для этого есть стандартный модуль `hr_expense` (приложение Expenses).

## 1. Модель `hr.expense`

| Поле | Значение |
|---|---|
| `name` | Описание расхода |
| `employee_id` | Сотрудник, который понёс расход |
| `product_id` | Категория расхода (продукт с флажком «Can be Expensed») |
| `date` | Дата расхода |
| `total_amount_currency` | Сумма в валюте расхода |
| `total_amount` | Сумма в валюте компании |
| `currency_id` | Валюта расхода |
| `payment_mode` | Кто платил: сотрудник (`own_account`) или компания (`company_account`) |
| `analytic_distribution` | Распределение по аналитическим счетам |
| `state` | Статус |

Модель наследует `mail.thread` и `mail.activity.mixin` (урок 16): у расхода есть Chatter, к нему прикрепляют фото чека.

## 2. Процесс расхода в Odoo 19

```
Draft — расход создан
   ▼  Submit
Submitted — отправлен на утверждение
   ▼  Approve (может выполняться автоматически)
Approved — утверждён
   ▼  Post
Posted — создана бухгалтерская проводка
   ▼  оплата / возмещение
Paid
```

**Важное изменение в Odoo 19:** отчёты о расходах (модель `hr.expense.sheet`) удалены. Раньше расходы группировались в отчёт, и утверждался отчёт целиком. Теперь каждый расход проходит процесс самостоятельно. В материалах по Odoo 17 и 18 ты встретишь Expense Reports — в 19 их больше нет.

## 3. Категории расходов

Категория расхода — это продукт (`product.product`) с включённой опцией Can be Expensed. Например:

| Категория | Пример |
|---|---|
| Travel | Билеты, проезд |
| Software | Лицензии, подписки |
| Hosting | Серверы, домены |

Категория определяет бухгалтерский счёт расходов и налоги.

## 4. Связь расхода с проектом: аналитика

Стандартный способ привязать расход к проекту — `analytic_distribution` (аналитическое распределение). Это JSON-словарь «ID аналитического счёта → процент»:

```python
expense = self.env['hr.expense'].create({
    'name': 'Train ticket to customer',
    'employee_id': employee.id,
    'product_id': travel_product.id,
    'total_amount_currency': 89.0,
    'payment_mode': 'own_account',
    'analytic_distribution': {
        str(project.account_id.id): 100,
    },
})
```

- `project.account_id` — аналитический счёт проекта (урок 17);
- `100` — 100 % расхода относится к этому проекту;
- ключ словаря — ID счёта в виде строки.

Распределение можно делить: `{'12': 60, '15': 40}` — 60 % на один проект, 40 % на другой.

После проведения (Post) расход попадает в аналитику проекта и учитывается в его прибыльности в стандартных отчётах Odoo.

## 5. Расходы проекта в нашей модели

Для учебной модели добавим прямую связь расхода с проектом и будем считать поле `expenses` проекта из реальных расходов. Это наше расширение стандартной модели через `_inherit` (урок 3):

```python
from odoo import models, fields, api


class HrExpense(models.Model):
    _inherit = 'hr.expense'

    freelancer_project_id = fields.Many2one(
        'project.project',
        string='Project',
    )

    @api.onchange('freelancer_project_id')
    def _onchange_freelancer_project_id(self):
        if self.freelancer_project_id.account_id:
            self.analytic_distribution = {
                str(self.freelancer_project_id.account_id.id): 100,
            }


class ProjectProject(models.Model):
    _inherit = 'project.project'

    freelancer_expense_ids = fields.One2many(
        'hr.expense',
        'freelancer_project_id',
        string='Expenses',
    )

    expenses = fields.Monetary(
        string='Expenses',
        currency_field='currency_id',
        compute='_compute_expenses',
        store=True,
    )

    @api.depends('freelancer_expense_ids.total_amount', 'freelancer_expense_ids.state')
    def _compute_expenses(self):
        for project in self:
            approved = project.freelancer_expense_ids.filtered(
                lambda e: e.state not in ('draft', 'refused')
            )
            project.expenses = sum(approved.mapped('total_amount'))
```

1. В расходе выбираем проект — `onchange` подставляет аналитическое распределение на счёт проекта (подсказка в форме, урок 7).
2. В проекте `freelancer_expense_ids` — обратная сторона связи (урок 4).
3. `expenses` считается из расходов, кроме черновиков и отклонённых.
4. Цепочка из урока 7 сохраняется: `expenses` → `profit`.

Префикс `freelancer_` в именах полей защищает от совпадения с полями, которые могут добавить стандартные модули.

Манифест:

```python
'depends': ['project', 'hr_timesheet', 'hr_expense'],
```

## 6. Перевыставление расходов клиенту

Иногда расход оплачивает клиент: например, билеты на поездку к нему. Для этого в категории расхода есть поле `expense_policy` (Re-Invoice Expenses), доступное с модулем продаж:

| `expense_policy` | Поведение |
|---|---|
| `no` | Не перевыставлять |
| `cost` | Перевыставить по себестоимости |
| `sales_price` | Перевыставить по цене продажи продукта |

В расходе выбирается заказ клиента (`sale_order_id`), и после проведения расход добавляется строкой в этот заказ. Затем он попадает в счёт клиенту (урок 21).

## 7. Права доступа

| Группа | Права |
|---|---|
| Expenses / Team Approver | Утверждать расходы своей команды |
| Expenses / All Approver | Утверждать все расходы |
| Expenses / Administrator | Настройка и полный доступ |

Обычный сотрудник видит и создаёт только свои расходы.

## 8. Прибыль проекта: что теперь из чего считается

```
Timesheets (account.analytic.line)  →  hours
hours × hourly_rate                 →  total_price  (выручка)
hr.expense (approved)               →  expenses
total_price − expenses              →  profit
```

Это учебная модель прибыли. В стандартной Odoo прибыльность проекта (Project Profitability) строится по аналитике: выручка из счетов, затраты из времени и расходов.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `hr_expense` | Модуль расходов |
| `hr.expense` | Расход |
| `product_id` | Категория расхода |
| `payment_mode` | Кто платил: сотрудник или компания |
| `analytic_distribution` | Привязка расхода к аналитическому счёту проекта |
| `hr.expense.sheet` | Удалена в Odoo 19, расходы утверждаются по одному |
| `expense_policy` | Перевыставление расхода клиенту |
| `freelancer_project_id` | Наша прямая связь расхода с проектом |
