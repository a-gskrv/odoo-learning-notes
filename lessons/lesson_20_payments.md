# Урок 20. Платежи — `account.payment` и сверка

Счёт подтверждён (урок 19), клиент перевёл деньги. Теперь нужно зарегистрировать платёж и связать его со счётом, чтобы счёт получил статус «оплачен».

## 1. Как проходит оплата в Odoo

```
Подтверждённый счёт (posted, not_paid)
      ▼  Register Payment
Платёж account.payment
      ▼  сопоставление (reconciliation)
Счёт: in_payment
      ▼  сверка с банковской выпиской
Счёт: paid
```

**Reconciliation (сверка)** — сопоставление строк проводок: задолженность клиента по счёту закрывается суммой платежа. Пока строки не сопоставлены, Odoo не считает счёт оплаченным.

### Сравнение с 1С

Сверка похожа на зачёт оплаты по документу расчётов в 1С: платёж закрывает задолженность по конкретному счёту, и остаток долга уменьшается.

## 2. Модель `account.payment`

| Поле | Значение |
|---|---|
| `payment_type` | `inbound` (входящий) или `outbound` (исходящий) |
| `partner_type` | `customer` или `supplier` |
| `partner_id` | Контрагент |
| `amount` | Сумма |
| `currency_id` | Валюта |
| `date` | Дата платежа |
| `journal_id` | Журнал: банк или касса |
| `memo` | Назначение платежа |
| `state` | Статус платежа |

## 3. Регистрация платежа в интерфейсе

В подтверждённом счёте кнопка Register Payment открывает Wizard `account.payment.register` (урок 11). Пользователь выбирает журнал, дату и сумму и нажимает Create Payment. Wizard создаёт платёж и сразу сопоставляет его со счётом.

## 4. Регистрация платежа из кода

Тот же Wizard можно вызвать программно. Это стандартный способ, которым пользуется и сама Odoo, в том числе в тестах:

```python
bank_journal = self.env['account.journal'].search([
    ('type', '=', 'bank'),
    ('company_id', '=', invoice.company_id.id),
], limit=1)

payment_register = self.env['account.payment.register'].with_context(
    active_model='account.move',
    active_ids=invoice.ids,
).create({
    'journal_id': bank_journal.id,
    'payment_date': fields.Date.context_today(self),
})

payments = payment_register._create_payments()
```

1. Находим банковский журнал компании счёта.
2. Создаём Wizard с контекстом `active_model` и `active_ids` — так Wizard знает, какие счета оплачиваются (урок 11).
3. Сумма и контрагент по умолчанию берутся из счёта.
4. `_create_payments()` создаёт платежи и сопоставляет их со счетами.

Почему через Wizard, а не `account.payment.create()`? Wizard выполняет и создание, и сверку, учитывает частичную оплату, валюту и несколько счетов сразу. Повторять эту логику вручную не нужно.

## 5. Частичная оплата

Если клиент заплатил часть суммы, укажем `amount`:

```python
payment_register = self.env['account.payment.register'].with_context(
    active_model='account.move',
    active_ids=invoice.ids,
).create({
    'journal_id': bank_journal.id,
    'amount': 1000.0,
})
payment_register._create_payments()
```

```
Счёт:    2 400 €
Платёж:  1 000 €
Остаток: 1 400 €   (amount_residual)
payment_state = partial
```

## 6. Статусы оплаты

| `payment_state` счёта | Когда |
|---|---|
| `not_paid` | Платежей нет |
| `partial` | Оплачена часть суммы |
| `in_payment` | Платёж зарегистрирован, но ещё не сверен с банковской выпиской |
| `paid` | Оплачен и сверен |

Переход `in_payment` → `paid` зависит от настройки счетов незавершённых платежей (Outstanding Accounts) в банковском журнале. Если они настроены, счёт становится `paid` после сверки платежа с банковской выпиской. Если нет — сразу после регистрации платежа.

## 7. Банковские выписки

Bank Statement (банковская выписка) — строки движения денег по банковскому счёту. Они попадают в Odoo:

- импортом файлов (CAMT.053, MT940, CSV);
- через синхронизацию с банком (в Enterprise);
- вручную.

При сверке выписки (Bank Reconciliation) строка выписки сопоставляется с платежом или напрямую со счётом. В Community-версии сверка банка выполняется в меню Accounting базового модуля `account`, в Enterprise есть отдельный удобный интерфейс.

## 8. Отображение оплаты в проекте

Добавим в проект сумму оплаченных счетов (урок 19 — связь `freelancer_invoice_ids`):

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    amount_invoiced = fields.Monetary(
        string='Invoiced',
        currency_field='currency_id',
        compute='_compute_invoice_amounts',
    )
    amount_due = fields.Monetary(
        string='Amount Due',
        currency_field='currency_id',
        compute='_compute_invoice_amounts',
    )

    @api.depends(
        'freelancer_invoice_ids.amount_total',
        'freelancer_invoice_ids.amount_residual',
        'freelancer_invoice_ids.state',
    )
    def _compute_invoice_amounts(self):
        for project in self:
            invoices = project.freelancer_invoice_ids.filtered(
                lambda m: m.state == 'posted' and m.move_type == 'out_invoice'
            )
            project.amount_invoiced = sum(invoices.mapped('amount_total'))
            project.amount_due = sum(invoices.mapped('amount_residual'))
```

- учитываем только подтверждённые счета клиенту;
- `amount_residual` — остаток к оплате каждого счёта;
- поля не хранятся (`store` не указан): суммы всегда актуальны при открытии проекта.

Это упрощённый расчёт: он не учитывает кредит-ноты и разные валюты.

## 9. Напоминания об оплате

Просроченные счета находятся доменом:

```python
overdue_invoices = self.env['account.move'].search([
    ('move_type', '=', 'out_invoice'),
    ('state', '=', 'posted'),
    ('payment_state', 'in', ('not_paid', 'partial')),
    ('invoice_date_due', '<', fields.Date.context_today(self)),
])
```

Такой поиск удобно запускать по расписанию (урок 22) и создавать ответственному активность «Напомнить клиенту об оплате» (урок 16).

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `account.payment` | Платёж |
| `account.payment.register` | Wizard регистрации платежа |
| `active_model`, `active_ids` | Какие счета оплачиваются |
| `_create_payments()` | Создать платежи и сопоставить со счетами |
| Reconciliation | Сопоставление платежа и задолженности |
| `amount_residual` | Остаток к оплате |
| `payment_state` | `not_paid`, `partial`, `in_payment`, `paid` |
| Bank Statement | Банковская выписка для сверки |

Платежи из кода регистрируются через Wizard, а не прямым созданием `account.payment`.
