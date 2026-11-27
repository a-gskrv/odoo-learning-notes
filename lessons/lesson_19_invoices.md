# Урок 19. Счета из кода — `account.move`

В уроке 11 Wizard создавал черновик счёта без строк. Теперь сделаем полноценный счёт по проекту: со строками, ценой, налогом, аналитикой и подтверждением.

## 1. Модель `account.move`

`account.move` — универсальная модель бухгалтерских документов. Тип документа задаётся полем `move_type`:

| `move_type` | Документ |
|---|---|
| `out_invoice` | Счёт клиенту (Customer Invoice) |
| `out_refund` | Кредит-нота клиенту (Credit Note) |
| `in_invoice` | Счёт поставщика (Vendor Bill) |
| `in_refund` | Возврат поставщику |
| `entry` | Обычная бухгалтерская проводка |

### Сравнение с 1С

В 1С счёт на оплату, реализация и проводки — разные документы и регистры. В Odoo счёт клиенту сразу является бухгалтерским документом: при подтверждении он сам создаёт проводки по счетам. Подтверждение (Post) похоже на проведение документа в 1С.

## 2. Основные поля счёта

| Поле | Значение |
|---|---|
| `partner_id` | Клиент |
| `invoice_date` | Дата счёта |
| `invoice_date_due` | Срок оплаты |
| `invoice_payment_term_id` | Условия оплаты (например, 14 дней) |
| `currency_id` | Валюта |
| `invoice_line_ids` | Строки счёта |
| `amount_untaxed` | Сумма без налога |
| `amount_tax` | Налог |
| `amount_total` | Итого |
| `amount_residual` | Остаток к оплате |
| `state` | `draft`, `posted`, `cancel` |
| `payment_state` | Статус оплаты |
| `name` | Номер счёта, присваивается при подтверждении |

## 3. Строки счёта `invoice_line_ids`

Строки — это записи модели `account.move.line`. Создаются вместе со счётом через `Command.create` (урок 4):

| Поле строки | Значение |
|---|---|
| `product_id` | Продукт или услуга |
| `name` | Описание |
| `quantity` | Количество |
| `price_unit` | Цена за единицу |
| `tax_ids` | Налоги |
| `analytic_distribution` | Аналитика |

## 4. Создание счёта по проекту

```python
from odoo import models, fields, Command
from odoo.exceptions import UserError


class ProjectProject(models.Model):
    _inherit = 'project.project'

    def action_create_invoice(self):
        self.ensure_one()

        if not self.partner_id:
            raise UserError('Please set a customer on the project.')
        if not self.hours:
            raise UserError('There are no hours to invoice.')

        line_vals = {
            'name': f'{self.name}: {self.hours} h',
            'quantity': self.hours,
            'price_unit': self.hourly_rate,
        }
        if self.account_id:
            line_vals['analytic_distribution'] = {
                str(self.account_id.id): 100,
            }

        invoice = self.env['account.move'].create({
            'move_type': 'out_invoice',
            'partner_id': self.partner_id.id,
            'invoice_date': fields.Date.context_today(self),
            'freelancer_project_id': self.id,
            'invoice_line_ids': [Command.create(line_vals)],
        })

        return {
            'type': 'ir.actions.act_window',
            'res_model': 'account.move',
            'res_id': invoice.id,
            'view_mode': 'form',
            'target': 'current',
        }
```

1. Проверяем, что есть клиент и часы — иначе `UserError` (урок 8).
2. Строка счёта: часы × ставка.
3. Аналитика строки — на аналитический счёт проекта: выручка попадёт в прибыльность проекта.
4. Создаём счёт со строкой через `Command.create`.
5. Открываем созданный счёт.

`fields.Date.context_today(self)` — сегодняшняя дата с учётом часового пояса пользователя.

## 5. Налоги и счета доходов

Если строке не указать `tax_ids` и `account_id`, Odoo подставит значения по умолчанию:

- из продукта, если задан `product_id`;
- из настроек журнала продаж и компании.

Лучший вариант — использовать продукт-услугу, например «Development hour». В нём настроены счёт доходов, налог (в Германии обычно 19 % USt) и единица измерения:

```python
product = self.env.ref('freelancer_erp.product_development_hour')

line_vals = {
    'product_id': product.id,
    'quantity': self.hours,
    'price_unit': self.hourly_rate,
}
```

Продукт создаётся в data-файле модуля (урок 13). Налоги лучше не задавать в коде вручную: они зависят от локализации, страны клиента и фискальной позиции. Odoo применит их через продукт и фискальную позицию клиента.

Для немецкой бухгалтерии нужен модуль локализации `l10n_de` с планом счетов SKR03 или SKR04.

## 6. Связь счетов с проектом

Добавим в счёт ссылку на проект и stat button в проекте:

```python
class AccountMove(models.Model):
    _inherit = 'account.move'

    freelancer_project_id = fields.Many2one(
        'project.project',
        string='Project',
        copy=False,
    )


class ProjectProject(models.Model):
    _inherit = 'project.project'

    freelancer_invoice_ids = fields.One2many(
        'account.move',
        'freelancer_project_id',
        string='Invoices',
    )
    freelancer_invoice_count = fields.Integer(
        compute='_compute_freelancer_invoice_count',
    )

    def _compute_freelancer_invoice_count(self):
        for project in self:
            project.freelancer_invoice_count = len(project.freelancer_invoice_ids)

    def action_open_freelancer_invoices(self):
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'name': 'Invoices',
            'res_model': 'account.move',
            'view_mode': 'list,form',
            'domain': [('freelancer_project_id', '=', self.id)],
            'context': {
                'default_move_type': 'out_invoice',
                'default_freelancer_project_id': self.id,
                'default_partner_id': self.partner_id.id,
            },
        }
```

`copy=False` — при копировании счёта ссылка на проект не копируется.

## 7. Подтверждение счёта: `action_post()`

```python
invoice.action_post()
```

При подтверждении:

1. Проверяются обязательные данные (клиент, строки, счета).
2. Счёту присваивается номер журнала, например `INV/2026/00017`.
3. Создаются бухгалтерские проводки.
4. `state` становится `posted`.

После подтверждения счёт нельзя просто изменить или удалить. Для исправления используется кредит-нота или возврат в черновик (`button_draft()`), если это разрешено настройками и счёт ещё не оплачен.

| `state` | Значение |
|---|---|
| `draft` | Черновик, можно редактировать |
| `posted` | Подтверждён, проводки созданы |
| `cancel` | Отменён |

## 8. Статус оплаты `payment_state`

| `payment_state` | Значение |
|---|---|
| `not_paid` | Не оплачен |
| `partial` | Частично оплачен |
| `in_payment` | Платёж зарегистрирован, ожидает сверки с банком |
| `paid` | Оплачен |
| `reversed` | Сторнирован кредит-нотой |

Регистрация платежей — урок 20.

## 9. Кредит-нота

Кредит-нота (Credit Note) уменьшает или отменяет подтверждённый счёт. В интерфейсе — кнопка Credit Note на счёте, которая открывает Wizard `account.move.reversal` (урок 11). Счёт не удаляется: в бухгалтерии остаётся и исходный документ, и его сторно.

## 10. Права доступа

| Группа | Права |
|---|---|
| Invoicing / Billing | Создание и подтверждение счетов |
| Invoicing / Billing Administrator | Полный доступ к счетам и настройкам |
| Accounting / Accountant | Бухгалтерия (в Enterprise) |

Метод `action_create_invoice()` выполняется с правами текущего пользователя: если у него нет прав на счета, Odoo выдаст ошибку доступа. Не используй `sudo()`, чтобы обойти это (урок 5).

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `account.move` | Бухгалтерский документ, в том числе счёт |
| `move_type='out_invoice'` | Счёт клиенту |
| `invoice_line_ids` | Строки счёта (`account.move.line`) |
| `Command.create()` | Создание строк вместе со счётом |
| `analytic_distribution` | Выручка на аналитический счёт проекта |
| `action_post()` | Подтверждение, номер и проводки |
| `state` | `draft`, `posted`, `cancel` |
| `payment_state` | Статус оплаты |
| Кредит-нота | Исправление подтверждённого счёта |

Налоги и счета доходов лучше получать из продукта и настроек локализации, а не задавать в коде.
