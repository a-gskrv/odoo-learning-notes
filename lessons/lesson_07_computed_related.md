# Урок 7. Computed и Related Fields — вычисляемые и связанные поля

В реальной ERP-системе многие значения не нужно вводить вручную: Odoo может получать их из связанных моделей и автоматически выполнять расчёты. Для Freelancer ERP это стоимость работ, прибыль, данные клиента в проекте.

## 1. Computed Fields — вычисляемые поля

Для каждого проекта храним:

- Hours (количество часов);
- Hourly Rate (почасовая ставка);
- Total Price (общая стоимость).

```
Total Price = Hours × Hourly Rate
40 часов × 60 € = 2 400 €
```

Вместо ручного ввода поручим расчёт Odoo:

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    hours = fields.Float(string='Hours')
    hourly_rate = fields.Float(string='Hourly Rate')

    total_price = fields.Float(
        string='Total Price',
        compute='_compute_total_price',
        store=True,
    )

    @api.depends('hours', 'hourly_rate')
    def _compute_total_price(self):
        for record in self:
            record.total_price = record.hours * record.hourly_rate
```

**`compute='_compute_total_price'`** — какой метод рассчитывает значение поля.

**`@api.depends('hours', 'hourly_rate')`** — Decorator (декоратор), который сообщает Odoo, от каких полей зависит результат. Если изменится `hours` или `hourly_rate`, Odoo пересчитает `total_price`. Он работает с механизмом вычисляемых полей ORM, а не просто вызывает функцию при каждом изменении поля в форме.

## 2. `store=True` — сохраняемые вычисляемые поля

По умолчанию вычисляемые поля не сохраняются в базе данных и рассчитываются при чтении.

| `store=False` (по умолчанию) | `store=True` |
|---|---|
| Значение вычисляется при обращении к полю | Значение сохраняется в БД |
| Отдельного столбца нет | Создаётся столбец |
| Поиск и сортировка ограничены | Можно искать и сортировать через ORM |

Для денежных сумм, отчётов и больших объёмов данных `store=True` полезен, но использовать его нужно осознанно.

## 3. Вычисление для набора записей

Методы вычисления должны корректно обрабатывать Recordset. Поэтому используем:

```python
for record in self:
```

`self` может содержать одну запись, несколько записей или пустой набор: Odoo может выполнять вычисления сразу для нескольких проектов. Нельзя без необходимости писать код, который предполагает, что `self` всегда содержит одну запись.

## 4. Related Fields — связанные поля

У проекта есть клиент:

```python
partner_id = fields.Many2one('res.partner', string='Customer')
```

Мы хотим видеть имя клиента прямо в модели проекта. Можно было бы написать вычисляемое поле, но это излишне. Для этого есть Related Field:

```python
partner_name = fields.Char(
    string='Customer Name',
    related='partner_id.name',
)
```

`related='partner_id.name'` означает:

1. Найти `partner_id`.
2. Перейти к связанной записи `res.partner`.
3. Получить значение поля `name`.

```
project.project
  name         = Website Development
  partner_id   = ABC GmbH
  partner_name = ABC GmbH
        │
        ▼
res.partner
  name = ABC GmbH
```

Отдельный метод вычисления не нужен.

### Related Field и `store=True`

По умолчанию Related Field не сохраняется в базе как отдельное значение. Можно указать:

```python
partner_name = fields.Char(
    string='Customer Name',
    related='partner_id.name',
    store=True,
)
```

Значение будет храниться в базе и обновляться при изменении зависимых данных. Это полезно для поиска, сортировки и группировки, но не нужно добавлять `store=True` ко всем связанным полям автоматически.

## 5. Computed или Related?

| Computed Field | Related Field |
|---|---|
| Вычисляет значение по собственной логике | Получает значение через связь |
| Использует `compute` | Использует `related` |
| Может выполнять сложные расчёты | Обычно просто передаёт значение |
| Например, прибыль проекта | Например, email клиента |

```python
# Computed Field
profit = fields.Float(compute='_compute_profit', store=True)

# Related Field
partner_email = fields.Char(related='partner_id.email')
```

Нужно рассчитать — Computed Field. Нужно получить значение из связанной модели — Related Field.

## 6. Monetary Fields — денежные поля

Для финансовых расчётов лучше использовать `fields.Monetary`, а не `fields.Float`: денежное значение должно быть связано с валютой.

```python
currency_id = fields.Many2one(
    'res.currency',
    string='Currency',
    default=lambda self: self.env.company.currency_id,
)

hourly_rate = fields.Monetary(
    string='Hourly Rate',
    currency_field='currency_id',
)

total_price = fields.Monetary(
    string='Total Price',
    compute='_compute_total_price',
    store=True,
    currency_field='currency_id',
)
```

- `res.currency` — стандартная модель валют;
- `currency_id` — поле валюты, по умолчанию валюта текущей компании;
- `fields.Monetary` — денежное поле;
- `currency_field` — какое поле определяет валюту суммы.

В стандартной модели `project.project` поле `currency_id` уже есть, поэтому в ней его не нужно объявлять заново: денежные поля просто ссылаются на него через `currency_field='currency_id'`.

## 7. Цепочка вычислений: прибыль проекта

Добавим Expenses (расходы) и рассчитаем Profit (прибыль):

```
Profit = Total Price − Expenses
2 400 € − 350 € = 2 050 €
```

```python
expenses = fields.Monetary(
    string='Expenses',
    currency_field='currency_id',
)

profit = fields.Monetary(
    string='Profit',
    compute='_compute_profit',
    store=True,
    currency_field='currency_id',
)

@api.depends('total_price', 'expenses')
def _compute_profit(self):
    for record in self:
        record.profit = record.total_price - record.expenses
```

Мы зависим от `total_price` и `expenses`, а не напрямую от `hours` и `hourly_rate`, потому что `total_price` уже рассчитывается своим методом. Odoo отслеживает цепочку зависимостей:

```
Hours    Hourly Rate
   └──────┬──────┘
          ▼
     Total Price  (Hours × Hourly Rate)
          │   + Expenses
          ▼
       Profit     (Total Price − Expenses)
```

Если изменится количество часов, Odoo пересчитает стоимость, а затем прибыль.

## 8. Inverse — обратное вычисление

Иногда пользователю нужно разрешить вручную изменить вычисляемое значение. Для этого есть параметр `inverse`:

```python
total_price = fields.Float(
    compute='_compute_total_price',
    inverse='_inverse_total_price',
)

@api.depends('hours', 'hourly_rate')
def _compute_total_price(self):
    for record in self:
        record.total_price = record.hours * record.hourly_rate

def _inverse_total_price(self):
    for record in self:
        if record.hours:
            record.hourly_rate = record.total_price / record.hours
```

Пользователь ввёл Hours = 40, Hourly Rate = 60, получил Total Price = 2 400. Затем вручную изменил Total Price на 3 000. Метод `_inverse_total_price()` пересчитает ставку: 3000 / 40 = 75 € за час.

`inverse` нужен не всегда. Если значение должно быть только результатом расчёта, оставь поле только вычисляемым.

## 9. Onchange — реакция на изменение формы

`@api.onchange` позволяет реагировать на изменение поля в интерфейсе формы:

```python
@api.onchange('hours', 'hourly_rate')
def _onchange_hours_rate(self):
    self.total_price = self.hours * self.hourly_rate
```

Когда пользователь меняет часы или ставку, значение обновляется на экране.

| Computed Field | Onchange |
|---|---|
| Вычисляет значение поля ORM | Реагирует на изменение в форме |
| Работает на уровне ORM | Работает при взаимодействии с интерфейсом |
| Срабатывает при создании и изменении записей через API | Не срабатывает автоматически при обычном `create()` или `write()` |
| Для бизнес-расчётов | Для удобства пользователя |

**`onchange` не заменяет `compute`.** Он не гарантирует расчёт при создании или изменении записи через ORM, импорт или API. Если значение должно рассчитываться правильно независимо от способа создания записи, используй Computed Field. Для `total_price` достаточно Computed Field — дублировать расчёт в Onchange не нужно.

## 10. Полная модель Freelancer ERP

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    hours = fields.Float(string='Hours')

    hourly_rate = fields.Monetary(
        string='Hourly Rate',
        currency_field='currency_id',
    )

    total_price = fields.Monetary(
        string='Total Price',
        compute='_compute_total_price',
        store=True,
        currency_field='currency_id',
    )

    expenses = fields.Monetary(
        string='Expenses',
        currency_field='currency_id',
    )

    profit = fields.Monetary(
        string='Profit',
        compute='_compute_profit',
        store=True,
        currency_field='currency_id',
    )

    partner_email = fields.Char(
        string='Customer Email',
        related='partner_id.email',
    )

    @api.depends('hours', 'hourly_rate')
    def _compute_total_price(self):
        for record in self:
            record.total_price = record.hours * record.hourly_rate

    @api.depends('total_price', 'expenses')
    def _compute_profit(self):
        for record in self:
            record.profit = record.total_price - record.expenses
```

Добавили:

- `hours` — отработанные часы;
- `hourly_rate` — почасовая ставка;
- `total_price` — стоимость проекта;
- `expenses` — расходы;
- `profit` — прибыль;
- `partner_email` — email клиента через связь.

Поле `partner_id` в `project.project` необязательное, поэтому `partner_email` будет пустым, если клиент не указан. Для реальной финансовой системы нужно также продумать валюту каждого проекта, правила округления, налоги и связь расходов с бухгалтерскими документами. Это учебная модель, а не готовая бухгалтерия.

## 11. Декораторы Odoo

| Декоратор | Назначение |
|---|---|
| `@api.depends()` | Зависимости вычисляемого поля |
| `@api.onchange()` | Реакция на изменение в форме |
| `@api.constrains()` | Проверка ограничений (урок 8) |
| `@api.model` | Метод уровня модели |
| `@api.model_create_multi` | Создание одной или нескольких записей |
| `@api.depends_context()` | Зависимость вычисления от контекста |

## Что нужно запомнить

| Механизм | Для чего нужен |
|---|---|
| `compute` | Рассчитать значение |
| `@api.depends` | Определить зависимости |
| `store=True` | Сохранить результат в БД |
| `related` | Получить значение через связь |
| `inverse` | Обратное изменение вычисляемого поля |
| `@api.onchange` | Реагировать на изменение формы |
| `fields.Monetary` | Денежные значения с валютой |
