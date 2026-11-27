# Урок 6. ORM — создание, изменение и удаление записей

CRUD — четыре основные операции с данными:

- **Create (создание)** — `create()`;
- **Read (чтение)** — `search()`, `browse()` (урок 5);
- **Update (изменение)** — `write()`;
- **Delete (удаление)** — `unlink()`.

В этом уроке: создание, изменение и удаление одной и нескольких записей, архивирование, `ensure_one()`, операции над наборами записей и переопределение ORM-методов.

## 1. `create()` — создание записей

### Одна запись

```python
partner = self.env['res.partner'].create({
    'name': 'Max Mustermann',
    'email': 'max@example.com',
    'phone': '+49123456789',
})

partner_id = partner.id
partner_name = partner.name
```

Передаём словарь «поле — значение». Odoo создаёт запись и возвращает Recordset с созданной записью.

**Отличие от Django:** там `Model.objects.create(...)`, в Odoo — `self.env['model.name'].create(...)`.

### Несколько записей одним вызовом

```python
projects = self.env['project.project'].create([
    {'name': 'Website Development', 'hours': 40, 'hourly_rate': 60},
    {'name': 'Python API', 'hours': 25, 'hourly_rate': 70},
    {'name': 'Database Migration', 'hours': 15, 'hourly_rate': 50},
])
```

```
Один вызов create()
  ├─ Website Development — 40 часов
  ├─ Python API — 25 часов
  └─ Database Migration — 15 часов
            ▼
Один Recordset с тремя проектами
```

### Почему это важно

Импортируем из Excel 500 проектов.

Неудачный подход — отдельный `create()` для каждой записи:

```python
for vals in project_data:
    self.env['project.project'].create(vals)
```

Правильный подход — один вызов со списком словарей:

```python
self.env['project.project'].create(project_data)
```

Так ORM выполняет пакетную обработку (Batch Processing).

## 2. `write()` — изменение записей

### Одна запись

```python
partner = self.env['res.partner'].browse(15)
partner.write({
    'city': 'Munich',
    'phone': '+4987654321',
})
```

### Несколько записей одним вызовом

```python
projects = self.env['project.project'].search([])
projects.write({'hourly_rate': 75})
```

```
До изменения                    После изменения
Website Development  60 €       Website Development  75 €
Python API           70 €  ──►  Python API           75 €
Database Migration   50 €       Database Migration   75 €
```

`write()` применяет одинаковые значения ко всем записям Recordset. Если значения разные, нужна отдельная обработка:

```python
for project in projects:
    if project.name == 'Website Development':
        project.write({'hourly_rate': 80})
    elif project.name == 'Python API':
        project.write({'hourly_rate': 90})
```

## 3. `unlink()` — удаление записей

```python
partner = self.env['res.partner'].browse(15)
if partner.exists():
    partner.unlink()
```

Удаление по условию:

```python
projects = self.env['project.project'].search([
    ('hours', '<', 5)
])
projects.unlink()
```

`unlink()` — реальное удаление записей, а не скрытие из интерфейса. Поведение связанных записей зависит от настройки `ondelete` и ограничений базы: удаление родительской записи может удалить связанные записи или быть запрещено.

### Архивирование вместо удаления

В ERP-системах удаление может привести к потере данных и нарушить связи между документами. Поэтому часто используют Archiving (архивирование):

```python
partner.write({'active': False})
```

Запись остаётся в базе, но становится неактивной.

- Ненужные черновые записи иногда можно удалить.
- Клиентов, с которыми больше не работают, обычно архивируют.
- Бухгалтерские документы нельзя бездумно удалять: для них действуют правила учёта и отмены.

## 4. Пример CRUD на стандартных моделях

Клиент `Max Mustermann` уже существует (`partner`):

```python
# 1. Create
project = self.env['project.project'].create({
    'name': 'Website Development',
    'partner_id': partner.id,
})

# 2. Read
projects = self.env['project.project'].search([
    ('partner_id', '=', partner.id)
])

# 3. Update
projects.write({'name': 'Website Development 2027'})

# 4. Archive
projects.write({'active': False})
```

## 5. `ensure_one()` — проверка одной записи

`self` может содержать ноль, одну или несколько записей. Если метод должен работать строго с одной записью:

```python
def calculate_project_price(self):
    self.ensure_one()
    return self.hours * self.hourly_rate
```

```python
project = self.env['project.project'].browse(1)
price = project.calculate_project_price()     # работает

projects = self.env['project.project'].search([])
price = projects.calculate_project_price()    # ошибка, если записей больше одной
```

Без `ensure_one()` при обращении к полю через `self` с несколькими записями возникнет ошибка `Expected singleton`. `ensure_one()` проверяет это заранее и даёт понятное место ошибки.

| Ситуация | Использовать `ensure_one()`? |
|---|---|
| Метод работает с одной записью | Да |
| Метод обрабатывает записи через `for` | Нет |
| Метод возвращает значение конкретной записи | Да |
| Метод массово изменяет записи | Обычно нет |

`ensure_one()` не выбирает первую запись: он проверяет количество и требует ровно одну.

## 6. Операции над наборами записей

```python
Project = self.env['project.project']
projects_a = Project.browse([1, 2, 3])
projects_b = Project.browse([3, 4, 5])
```

Запись № 3 есть в обоих наборах.

| Оператор | Значение | Результат |
|---|---|---|
| `a \| b` | Объединение без повторов | `[1, 2, 3, 4, 5]` |
| `a & b` | Пересечение | `[3]` |
| `a - b` | Разность | `[1, 2]` |
| `b - a` | Разность | `[4, 5]` |
| `a + b` | Конкатенация с сохранением порядка и повторов | `[1, 2, 3, 3, 4, 5]` |

- `|` — объединение без повторов;
- `+` — соединение с сохранением повторов и порядка.

## 7. Переопределение ORM-методов

В Odoo можно переопределять (Method Overriding) стандартные методы ORM, добавляя свою логику и сохраняя стандартное поведение через `super()`.

### 7.1. `create()` и `@api.model_create_multi`

Автоматически присвоим проекту внутренний код при создании:

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    internal_code = fields.Char(
        string='Internal Code',
        copy=False,
        readonly=True,
    )

    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            if not vals.get('internal_code'):
                vals['internal_code'] = 'FR-NEW'
        records = super().create(vals_list)
        return records
```

1. `@api.model_create_multi` — метод поддерживает создание нескольких записей за один вызов.
2. `vals_list` — список словарей с данными будущих записей, например `[{'name': 'Project A'}, {'name': 'Project B'}]`.
3. `for vals in vals_list` — обрабатываем каждый словарь.
4. `super().create(vals_list)` — стандартный ORM фактически создаёт записи, применяет проверки и возвращает результат.
5. `return records` — возвращаем созданный Recordset.

Код `FR-NEW` здесь одинаковый для всех проектов; в реальном модуле его заменяет автоматическая последовательность (`FR-00001`, `FR-00002`).

### 7.2. `write()`

Запишем в журнал сообщение об изменении ставки:

```python
def write(self, vals):
    result = super().write(vals)
    if 'hourly_rate' in vals:
        for record in self:
            record.message_post(body='Hourly rate was changed.')
    return result
```

1. `super().write(vals)` выполняет стандартное изменение — без него данные не изменятся.
2. Если менялось `hourly_rate`, в журнал добавляется сообщение.
3. Метод возвращает результат.

`message_post()` работает с системой сообщений Odoo, если у модели подключена `mail.thread` (у `project.project` она есть).

Пример с проверкой значения в `write()`:

```python
from odoo.exceptions import ValidationError


def write(self, vals):
    if 'hours' in vals and vals['hours'] < 0:
        raise ValidationError('Hours cannot be negative!')
    return super().write(vals)
```

Проверка применяется ко всем записям, изменяемым одним вызовом. Для бизнес-правил проверки данных в Odoo правильнее использовать `@api.constrains` (урок 8); здесь пример нужен для понимания механизма.

### 7.3. `unlink()`

Запретим удаление проекта, у которого есть задачи:

```python
from odoo.exceptions import UserError


def unlink(self):
    for record in self:
        if record.task_ids:
            raise UserError('You cannot delete a project with tasks.')
    return super().unlink()
```

1. Проверяем каждый проект.
2. Если хотя бы у одного есть задачи — ошибка.
3. Иначе вызываем стандартный `unlink()`.

Иногда правильнее не запрещать удаление, а использовать архивирование.

**Почему нельзя забывать `super()`:** без него можно нарушить стандартную логику Odoo. При расширении ORM-методов цепочку вызовов почти всегда нужно сохранять.

## 8. Практический пример Freelancer ERP

Требования:

1. Нельзя создавать и сохранять проекты с отрицательным количеством часов.
2. Нельзя удалять проекты в работе.
3. Метод расчёта стоимости вызывается только для одной записи.
4. Общая стоимость рассчитывается автоматически (вычисляемое поле, урок 7).

```python
from odoo import models, fields, api
from odoo.exceptions import UserError, ValidationError


class ProjectProject(models.Model):
    _inherit = 'project.project'

    hours = fields.Float(string='Hours')
    hourly_rate = fields.Float(string='Hourly Rate')
    state = fields.Selection(
        [
            ('draft', 'Draft'),
            ('in_progress', 'In Progress'),
            ('done', 'Done'),
        ],
        string='Status',
        default='draft',
    )
    total_price = fields.Float(
        string='Total Price',
        compute='_compute_total_price',
        store=True,
    )

    @api.depends('hours', 'hourly_rate')
    def _compute_total_price(self):
        for record in self:
            record.total_price = record.hours * record.hourly_rate

    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            if vals.get('hours', 0) < 0:
                raise ValidationError('Hours cannot be negative!')
        return super().create(vals_list)

    def write(self, vals):
        if 'hours' in vals and vals['hours'] < 0:
            raise ValidationError('Hours cannot be negative!')
        return super().write(vals)

    def unlink(self):
        for project in self:
            if project.state == 'in_progress':
                raise UserError('Projects in progress cannot be deleted!')
        return super().unlink()

    def calculate_price(self):
        self.ensure_one()
        return self.hours * self.hourly_rate
```

| Механизм | Что делает |
|---|---|
| `create` | Не позволяет создавать проекты с отрицательными часами |
| `write` | Не позволяет устанавливать отрицательные часы при изменении |
| `unlink` | Запрещает удалять проекты в работе |
| `ensure_one` | `calculate_price()` вызывается для одной записи |
| Computed Field | Автоматически рассчитывает стоимость |

### Использование через ORM

```python
Project = self.env['project.project']

projects = Project.create([
    {'name': 'Website Development', 'hours': 40, 'hourly_rate': 60},
    {'name': 'Python API', 'hours': 25, 'hourly_rate': 70},
    {'name': 'Database Migration', 'hours': 15, 'hourly_rate': 50},
])

# Ставка 75 € для всех проектов
projects.write({'hourly_rate': 75})

# Проекты дороже 1500 €
expensive_projects = projects.filtered(lambda p: p.total_price > 1500)

# Их названия
names = expensive_projects.mapped('name')

# Сортировка по часам, от большего к меньшему
sorted_projects = projects.sorted(key=lambda p: p.hours, reverse=True)

# Удаляем черновики
draft_projects = projects.filtered(lambda p: p.state == 'draft')
draft_projects.unlink()
```

Не нужно каждый раз делать новый `search()`, если подходящий Recordset уже есть: используй его методы, когда это позволяет логика задачи.

## 9. ORM и база данных

| ORM | Что делает |
|---|---|
| `create()` | Создаёт записи |
| `write()` | Изменяет записи |
| `unlink()` | Удаляет записи |
| `search()` | Находит записи |

ORM формирует нужные операции с базой данных. Не нужно заменять их прямыми SQL-запросами без веской причины: ORM обеспечивает работу прав доступа, связей, вычисляемых полей и других механизмов Odoo.

Стандартные `create()`, `write()`, `unlink()` и `search()` учитывают Access Rights и Record Rules. `sudo()` обходит эти проверки — использовать его нужно осторожно.

Изменения через ORM выполняются в рамках транзакций (Transactions). Odoo сама управляет фиксацией и откатом; вызывать `commit()` в обычной бизнес-логике не нужно.

## 10. Правила работы с ORM

| Правило | Объяснение |
|---|---|
| Используй batch create | Создавай несколько записей одним вызовом |
| Используй batch write | Изменяй одинаковые поля сразу у нескольких записей |
| Не злоупотребляй циклом с `write` | Избегай лишних отдельных ORM-вызовов |
| Используй `ensure_one` | Когда метод требует ровно одну запись |
| Используй `super()` | Сохраняй стандартную логику при переопределении |
| Проверяй перед `unlink` | Не допускай случайного удаления важных данных |
| Используй `filtered` и `mapped` | Упрощай обработку Recordset |
| Не предполагай singleton | `self` может содержать несколько записей |

## Что нужно запомнить

| Метод / оператор | Назначение |
|---|---|
| `create()` | Создание одной или нескольких записей |
| `@api.model_create_multi` | Пакетное создание при переопределении |
| `write()` | Изменение записей |
| `unlink()` | Удаление записей |
| `active = False` | Архивирование вместо удаления |
| `ensure_one()` | Проверка одной записи |
| `super()` | Вызов родительского метода |
| `\|`, `&`, `-`, `+` | Объединение, пересечение, разность, конкатенация |

Три принципа:

1. `self` не обязательно содержит одну запись.
2. Одна ORM-операция может обрабатывать сразу множество записей.
3. Пакетная обработка делает модули эффективными.
