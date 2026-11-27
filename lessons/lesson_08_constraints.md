# Урок 8. Constraints и Validation — ограничения и проверка данных

В ERP-системе ошибка в одном поле может привести к неправильным счетам, отчётам и финансовым результатам. Поэтому данные нужно проверять.

## 1. Зачем нужны ограничения

Пользователь создаёт проект и вводит:

| Поле | Значение | Проблема |
|---|---|---|
| Hours (часы) | -10 | Отрицательное количество часов |
| Hourly Rate (ставка) | -50 € | Отрицательная ставка |
| Expenses (расходы) | -200 € | Отрицательные расходы |
| Start Date (дата начала) | 20.11.2026 | — |
| End Date (дата окончания) | 15.11.2026 | Окончание раньше начала |

Такие данные нельзя допускать. В Odoo есть несколько способов проверки:

1. **Field attributes (атрибуты полей)** — например, обязательность заполнения.
2. **Python Constraints** — проверки Python-кодом.
3. **SQL Constraints** — проверки на уровне PostgreSQL.
4. **Onchange** — подсказки пользователю в интерфейсе.

## 2. Атрибуты полей

```python
from odoo import models, fields


class ProjectProject(models.Model):
    _inherit = 'project.project'

    hourly_rate = fields.Float(
        string='Hourly Rate',
        required=True,
        default=50.0,
    )
    hours = fields.Float(
        string='Hours',
        default=0.0,
    )
    internal_code = fields.Char(
        string='Internal Code',
        copy=False,
    )
```

| Параметр | Значение |
|---|---|
| `required=True` | Поле обязательно для заполнения |
| `default=50.0` | Значение по умолчанию |
| `readonly=True` | Поле только для чтения |
| `copy=False` | Не копировать значение при дублировании записи |

`readonly=True` управляет прежде всего интерфейсом и не защищает поле от изменения через Python-код или API. `required=True` не заменяет проверки бизнес-логики.

## 3. Python Constraints — `@api.constrains`

```python
from odoo import models, fields, api
from odoo.exceptions import ValidationError


class ProjectProject(models.Model):
    _inherit = 'project.project'

    hours = fields.Float(default=0.0)
    hourly_rate = fields.Float(default=50.0)

    @api.constrains('hours', 'hourly_rate')
    def _check_hours_rate(self):
        for record in self:
            if record.hours < 0:
                raise ValidationError('Hours cannot be negative.')
            if record.hourly_rate < 0:
                raise ValidationError('Hourly rate cannot be negative.')
```

- `@api.constrains(...)` — какие поля запускают проверку;
- `_check_hours_rate()` — метод проверки;
- `for record in self` — перебираем все проверяемые записи;
- `raise ValidationError(...)` — сообщаем об ошибке и отменяем операцию.

Что происходит:

1. Odoo сохраняет изменения через ORM.
2. Выполняется проверка.
3. Если часы отрицательные, возникает ошибка.
4. Запись не сохраняется.

`@api.constrains` запускается при изменении указанных полей через ORM. Он не гарантирует проверку при изменении базы данных в обход ORM.

## 4. Проверка дат

В `project.project` дата начала хранится в поле `date_start`, а дата окончания — в поле `date`:

```python
@api.constrains('date_start', 'date')
def _check_dates(self):
    for record in self:
        if (
            record.date_start
            and record.date
            and record.date < record.date_start
        ):
            raise ValidationError(
                'End date cannot be earlier than start date.'
            )
```

Проверяются три условия: дата начала заполнена, дата окончания заполнена, окончание не раньше начала.

## 5. SQL Constraints — ограничения базы данных

Python Constraint проверяет данные логикой Odoo, а SQL Constraint — непосредственно в PostgreSQL.

Концептуально SQL-проверка выглядит так:

```sql
CHECK(expenses >= 0)
```

База данных не позволит сохранить запись с отрицательными расходами.

В актуальных версиях Odoo способ объявления SQL-ограничений в модели отличается от старого `_sql_constraints`: используется API `models.Constraint`.

| Ситуация | Подход |
|---|---|
| Часы не могут быть отрицательными | Python или SQL Constraint |
| Ставка должна быть положительной | Python или SQL Constraint |
| Дата окончания позже даты начала | Python Constraint |
| Email должен соответствовать бизнес-правилам | Python Constraint |
| Код клиента должен быть уникальным | SQL UNIQUE |
| Показать подсказку при вводе | Onchange |

Для действительно уникальных значений лучше использовать UNIQUE в базе данных. Проверка через `search()` сама по себе не защищает от одновременного создания двух одинаковых записей в параллельных транзакциях.

## 6. ValidationError и UserError

Оба исключения импортируются из `odoo.exceptions`.

**ValidationError (ошибка проверки)** — введённые данные нарушают правила:

```python
from odoo.exceptions import ValidationError

raise ValidationError('Hourly rate must be greater than zero.')
```

**UserError (ошибка пользователя)** — операция невозможна по бизнес-правилам:

```python
from odoo.exceptions import UserError

raise UserError('You cannot close a project with unpaid invoices.')
```

- Неправильные данные → `ValidationError`.
- Невозможное действие → `UserError`.

## 7. Onchange — подсказка, а не проверка

```python
@api.onchange('hourly_rate')
def _onchange_hourly_rate(self):
    if self.hourly_rate < 0:
        return {
            'warning': {
                'title': 'Warning',
                'message': 'Hourly rate should not be negative.',
            }
        }
```

- `onchange` помогает пользователю при заполнении формы;
- `constrains` проверяет данные при операциях ORM;
- SQL Constraint защищает данные на уровне базы.

Для серьёзной бизнес-логики нельзя полагаться только на `onchange`: обычные `create()`, `write()` и API не обязаны его запускать.

## 8. Правила для Freelancer ERP

| Модель | Поле | Ограничение |
|---|---|---|
| `project.project` | `name` | Название обязательно |
| `project.project` | `hours` | Не меньше нуля |
| `project.project` | `hourly_rate` | Не меньше нуля |
| `project.project` | `expenses` | Не меньше нуля |
| `project.project` | `date_start`, `date` | Конец не раньше начала |
| `res.partner` | `email` | Проверка формата, если заполнен |
| `account.move` | суммы | Правила бухгалтерского учёта |

Для счетов используем стандартную модель `account.move` с её встроенными бухгалтерскими механизмами, а не собственную модель счетов.

## Что нужно запомнить

- `required`, `default`, `readonly`, `copy=False` — атрибуты полей.
- `@api.constrains` + `ValidationError` — проверка данных через ORM.
- SQL Constraints и UNIQUE — защита на уровне базы, в том числе от параллельных транзакций.
- `ValidationError` — неправильные данные, `UserError` — невозможное действие.
- `onchange` — подсказка в форме, не серверная проверка.
