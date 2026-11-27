# Урок 5. ORM — окружение, наборы записей и поиск

ORM (Object-Relational Mapping — объектно-реляционное отображение) — механизм, который позволяет работать с данными базы через Python-объекты, не написав вручную SQL-запрос для каждой операции.

В этом уроке: `self`, `env` и Recordset, поиск через `search()` и домены, `browse()`, `exists()`, `search_count()`, `search_read()`, обработка наборов через `filtered()`, `mapped()`, `sorted()` и окружение Odoo. Создание, изменение и удаление записей — в уроке 6.

В примерах используется стандартная модель `project.project`, в которую мы через `_inherit` добавили поля `hours`, `hourly_rate`, `total_price` и `state`.

## 1. ORM в Odoo и Django

В Django:

```python
Customer.objects.all()
```

В Odoo похожая операция:

```python
self.env['res.partner'].search([])
```

Оба варианта получают записи из базы, но API (программный интерфейс) разный.

```
Python-код (модели и методы Odoo)
        │
        ▼
     Odoo ORM
        │
        ▼
PostgreSQL (таблицы, строки, связи)
```

Когда мы создаём клиента через ORM, Odoo сама формирует SQL-команды для PostgreSQL.

## 2. `self` — набор записей

В Python `self` — ссылка на текущий экземпляр класса. В Odoo `self` внутри метода модели обычно представляет не одну запись, а Recordset (набор записей).

```python
class ResPartner(models.Model):
    _inherit = 'res.partner'

    def print_partner(self):
        for record in self:
            print(record.name)
```

- `self` — набор записей, на которых вызван метод;
- `record` — одна запись из набора;
- `record.name` — значение поля.

Метод модели должен учитывать, что `self` может содержать одну, несколько или ноль записей.

## 3. Recordset — набор записей

Recordset — объект, содержащий одну или несколько записей определённой модели.

```python
partners = self.env['res.partner'].search([])

len(partners)               # количество записей

for partner in partners:    # перебор
    print(partner.name)

first_partner = partners[:1]  # первая запись (тоже Recordset)
```

| Тип | Пример |
|---|---|
| Пустой | `self.env['project.project'].browse([])` |
| Одна запись | `self.env['project.project'].browse(1)` |
| Несколько записей | `self.env['project.project'].search([])` |

Все три варианта — Recordset. Даже одна запись остаётся Recordset.

**Важно:** Recordset — не обычный Python-список. Он даёт возможности ORM: поиск, изменение, удаление, фильтрацию и объединение записей.

## 4. `search()` — поиск записей

Допустим, в базе находятся проекты:

| ID | Project Name | Hours | Total Price |
|---|---|---|---|
| 1 | Website Development | 40 | 2400 € |
| 2 | Mobile Application | 80 | 4800 € |
| 3 | Logo Design | 10 | 600 € |
| 4 | Online Shop | 60 | 3600 € |

```python
projects = self.env['project.project'].search([])
```

- `self.env['project.project']` — обращение к модели;
- `search([])` — поиск без условий: возвращаются все записи, доступные текущему пользователю.

Результат — Recordset, поэтому к полям обращаемся через точку:

```python
for project in projects:
    print(project.name)
```

## 5. Search Domain — условия поиска

Domain (домен) — список условий, по которым ORM выбирает записи.

В Django:

```python
Customer.objects.filter(city='Berlin')
```

В Odoo:

```python
partners = self.env['res.partner'].search([
    ('city', '=', 'Berlin')
])
```

Условие состоит из трёх частей:

| Элемент | Значение |
|---|---|
| `city` | Название поля |
| `=` | Оператор сравнения |
| `'Berlin'` | Значение для сравнения |

### Операторы сравнения

| Оператор | Значение | Пример |
|---|---|---|
| `=` | Равно | `('hours', '=', 40)` |
| `!=` | Не равно | `('hours', '!=', 40)` |
| `>` | Больше | `('hours', '>', 40)` |
| `>=` | Больше или равно | `('hours', '>=', 40)` |
| `<` | Меньше | `('hours', '<', 40)` |
| `<=` | Меньше или равно | `('hours', '<=', 40)` |
| `in` | Входит в список | `('hours', 'in', [10, 40])` |
| `not in` | Не входит в список | `('hours', 'not in', [10, 40])` |
| `like` | Поиск по шаблону | `('name', 'like', 'Web')` |
| `ilike` | Поиск без учёта регистра | `('name', 'ilike', 'web')` |

Примеры:

```python
# Клиенты, в имени которых есть Müller
partners = self.env['res.partner'].search([
    ('name', 'ilike', 'Müller')
])

# Проекты стоимостью более 1000 €
projects = self.env['project.project'].search([
    ('total_price', '>', 1000)
])

# Активные проекты
projects = self.env['project.project'].search([
    ('active', '=', True)
])
```

`ilike` особенно полезен для поиска текста: `('name', 'ilike', 'web')` найдёт Website Development, Web Application, E-commerce Website.

### Логические операторы

**AND (И)** — по умолчанию условия в списке объединяются через AND:

```python
projects = self.env['project.project'].search([
    ('hours', '>', 40),
    ('total_price', '>', 3000),
])
```

**OR (ИЛИ)** — оператор `|`:

```python
partners = self.env['res.partner'].search([
    '|',
    ('city', '=', 'Berlin'),
    ('city', '=', 'München'),
])
```

**NOT (НЕ)** — оператор `!`:

```python
projects = self.env['project.project'].search([
    '!',
    ('hours', '>', 40),
])
```

Логические операторы `|` и `!` используют префиксную запись: оператор ставится перед условиями. В сложных комбинациях нужно внимательно соблюдать порядок элементов.

### Связь моделей через домен

Метод клиента, возвращающий его активные проекты:

```python
from odoo import models


class ResPartner(models.Model):
    _inherit = 'res.partner'

    def get_active_projects(self):
        self.ensure_one()
        return self.env['project.project'].search([
            ('partner_id', '=', self.id),
            ('active', '=', True),
        ])
```

`('partner_id', '=', self.id)` — ищем проекты, у которых клиент равен текущему. `ensure_one()` проверяет, что `self` содержит ровно одну запись (подробно в уроке 6).

## 6. Параметры `search()`: limit, offset, order

```python
projects = self.env['project.project'].search(
    [('active', '=', True)],
    limit=10,
    order='name asc',
)
```

- `limit=10` — максимум 10 записей;
- `offset=10` — пропустить первые 10 записей (постраничный вывод, Pagination);
- `order='name asc'` — сортировка по возрастанию, `desc` — по убыванию.

```python
# 10 самых дорогих проектов
projects = self.env['project.project'].search(
    [],
    order='total_price desc',
    limit=10,
)

# Найти одну запись
partner = self.env['res.partner'].search(
    [('email', '=', 'max@example.com')],
    limit=1,
)
```

## 7. `search_count()` — подсчёт записей

```python
count = self.env['project.project'].search_count([
    ('total_price', '>', 2000)
])
```

| Метод | Результат |
|---|---|
| `search()` | Recordset |
| `search_count()` | Количество записей (целое число) |

Не стоит загружать тысячи записей только ради `len()`, если нужно лишь количество.

## 8. `search_read()` — поиск и чтение значений

```python
partners = self.env['res.partner'].search_read(
    [('city', '=', 'Berlin')],
    ['name', 'email', 'phone'],
    limit=10,
)
```

Результат `search_read()` — список словарей Python, а не Recordset.

## 9. `browse()` и `exists()` — получение записей по ID

```python
project = self.env['project.project'].browse(3)
print(project.name)

projects = self.env['project.project'].browse([1, 2, 4])
```

`browse()` не проверяет, существует ли запись с указанным ID: он лишь формирует Recordset. Чтобы проверить существование, используем `exists()`:

```python
project = self.env['project.project'].browse(999).exists()
if project:
    print(project.name)
else:
    print('Project not found')
```

Если записи нет, `exists()` вернёт пустой Recordset.

| `search()` | `browse()` |
|---|---|
| Ищет записи по условиям | Формирует Recordset по ID |
| Использует Domain | Использует ID |
| Сам определяет подходящие записи | Не выполняет поиск и не проверяет существование |

## 10. `filtered()` — фильтрация Recordset

`filtered()` отбирает записи из уже полученного Recordset:

```python
projects = self.env['project.project'].search([])

large_projects = projects.filtered(lambda p: p.hours > 40)
```

- `lambda` — анонимная функция;
- `p` — текущая запись;
- результат — новый Recordset.

Несколько условий — через Python `and` / `or`:

```python
projects.filtered(lambda p: p.hours > 40 and p.total_price > 3000)
done_projects = projects.filtered(lambda p: p.state == 'done')
```

Короткая форма по имени поля оставляет записи с истинным значением:

```python
active_projects = projects.filtered('active')
```

### `search()` или `filtered()`?

| `search()` | `filtered()` |
|---|---|
| Поиск в базе данных | Фильтрация уже полученного Recordset |
| Использует Domain | Использует Python-функцию или имя поля |
| Подходит для больших объёмов | Удобен для дополнительной обработки |

Если условие известно заранее, обычно лучше `search()`. `filtered()` не заменяет эффективный поиск для больших объёмов данных.

## 11. `mapped()` — получение значений полей

```python
names = projects.mapped('name')
# ['Website Development', 'Mobile Application', 'Logo Design', 'Online Shop']

total_hours = sum(projects.mapped('hours'))
# 190
```

`mapped()` проходит и по связям:

```python
customer_names = projects.mapped('partner_id.name')  # имена клиентов
customers = projects.mapped('partner_id')            # Recordset клиентов
```

Для relational-полей результатом будет Recordset связанных записей без повторов: если у нескольких проектов один клиент, он попадёт в результат один раз.

- `mapped('name')` — значения поля;
- `mapped('partner_id')` — связанные записи;
- `mapped('partner_id.name')` — значения поля связанных записей.

## 12. `sorted()` — сортировка Recordset

```python
by_hours = projects.sorted(key=lambda p: p.hours)
by_hours_desc = projects.sorted(key=lambda p: p.hours, reverse=True)
by_name = projects.sorted(key=lambda p: p.name)
by_hours_then_name = projects.sorted(key=lambda p: (p.hours, p.name))
```

| `order` в `search()` | `sorted()` |
|---|---|
| Сортировка в базе данных | Сортировка в Python |
| При получении данных из БД | Для дополнительной обработки Recordset |

Для больших объёмов данных обычно предпочтительнее сортировать в базе данных.

| Метод | Назначение | Результат |
|---|---|---|
| `filtered()` | Отобрать записи | Recordset |
| `mapped()` | Получить значения | Список или Recordset |
| `sorted()` | Отсортировать записи | Recordset |

## 13. Environment — окружение Odoo

`self.env` — объект, который даёт доступ к моделям, текущему пользователю, компании, контексту и базе данных.

| Выражение | Назначение |
|---|---|
| `self.env['model.name']` | Доступ к модели |
| `self.env.uid` | ID текущего пользователя |
| `self.env.user` | Запись текущего пользователя (`res.users`) |
| `self.env.company` | Текущая компания |
| `self.env.companies` | Доступные пользователю компании |
| `self.env.context` | Контекст выполнения |
| `self.env.cr` | Курсор базы данных |

### Доступ к моделям

```python
projects = self.env['project.project'].search([])
users = self.env['res.users'].search([])
invoices = self.env['account.move'].search([
    ('move_type', '=', 'out_invoice')
])
```

### Текущий пользователь

`self.env.uid` возвращает только ID, а `self.env.user` — запись с полями:

```python
user = self.env.user
print(user.name)
print(user.login)
print(user.email)
```

Проекты, за которые отвечает текущий пользователь:

```python
projects = self.env['project.project'].search([
    ('user_id', '=', self.env.uid)
])
```

Проверка принадлежности к группе:

```python
if self.env.user.has_group('base.group_system'):
    print('User is administrator')
```

`base.group_system` — XML ID стандартной группы администраторов. Проверка в Python-методе не заменяет механизмы безопасности Odoo (урок 12).

### Текущая компания

```python
company = self.env.company
print(company.name)
print(company.currency_id.name)  # EUR
```

Полезно при создании финансовых документов, где нужно учитывать валюту компании.

### Контекст

Context — словарь Python с дополнительными параметрами выполнения:

```python
print(self.env.context)
# {'lang': 'de_DE', 'tz': 'Europe/Berlin', 'allowed_company_ids': [1, 2]}

active_id = self.env.context.get('active_id')
```

Собственные параметры передаются через `with_context()`:

```python
projects = self.env['project.project'].with_context(
    custom_value=True
).search([])
```

`custom_value` не имеет специального смысла для Odoo — его использует наша собственная логика. Context — одна из составляющих Environment, а не то же самое.

## 14. Ограничения доступа и `sudo()`

При выполнении

```python
partners = self.env['res.partner'].search([])
```

Odoo учитывает Access Rights (права доступа), Record Rules (правила доступа к записям), текущего пользователя, компании и контекст. Поэтому два пользователя могут получить разные результаты одного и того же запроса.

```python
projects = self.env['project.project'].sudo().search([])
```

`sudo()` выполняет операции с повышенными привилегиями, обходя обычные проверки прав. Если сотрудник должен видеть только свои проекты, лишний `sudo()` может открыть ему чужие данные. Используй его осознанно, особенно с финансовыми и персональными данными.

## 15. Практический пример: статистика проектов пользователя

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    hours = fields.Float(string='Hours')
    total_price = fields.Monetary(
        string='Total Price',
        currency_field='currency_id',
    )
    state = fields.Selection(
        [
            ('draft', 'Draft'),
            ('in_progress', 'In Progress'),
            ('done', 'Done'),
        ],
        default='draft',
    )

    @api.model
    def get_user_project_statistics(self):
        user = self.env.user

        projects = self.search([
            ('user_id', '=', user.id)
        ])

        project_count = self.search_count([
            ('user_id', '=', user.id)
        ])

        done_projects = projects.filtered(lambda p: p.state == 'done')
        project_names = projects.mapped('name')
        total_hours = sum(projects.mapped('hours'))
        sorted_projects = projects.sorted(
            key=lambda p: p.total_price,
            reverse=True,
        )

        return {
            'user': user.name,
            'project_count': project_count,
            'done_count': len(done_projects),
            'project_names': project_names,
            'total_hours': total_hours,
            'top_project': sorted_projects[:1].name,
        }
```

| Код | Назначение |
|---|---|
| `self.env.user` | Текущий пользователь |
| `self.search()` | Поиск проектов |
| `self.search_count()` | Подсчёт проектов |
| `projects.filtered()` | Завершённые проекты |
| `projects.mapped()` | Названия и часы |
| `projects.sorted()` | Сортировка по стоимости |

`@api.model` означает, что метод работает на уровне модели, а не конкретной записи: здесь не нужна предварительно выбранная запись проекта.

## 16. Сравнение с Django и 1С

| Odoo ORM | Django ORM | Назначение |
|---|---|---|
| `search()` | `filter()` | Поиск записей |
| `search_count()` | `count()` | Подсчёт |
| `browse(id)` | `get(pk=id)` | Получение по ID |
| `filtered()` | Фильтрация в Python | Обработка Recordset |
| `mapped()` | `values_list()` / атрибуты | Получение значений |
| `sorted()` | `order_by()` или Python `sorted()` | Сортировка |
| `self.env.user` | `request.user` | Текущий пользователь |

Сравнение концептуальное: например, `browse()` не проверяет существование записи так, как Django `get()`. В 1С похожие задачи решаются запросами к информационной базе, а доступ к пользователю и сеансу организован другими средствами.

## Что нужно запомнить

| Метод / свойство | Назначение |
|---|---|
| `search()` | Найти по домену |
| `search_count()` | Посчитать |
| `search_read()` | Найти и прочитать в виде словарей |
| `browse()` | Получить по ID без проверки существования |
| `exists()` | Оставить только существующие записи |
| `filtered()` | Отфильтровать Recordset |
| `mapped()` | Извлечь значения или связанные записи |
| `sorted()` | Отсортировать Recordset |
| `self.env` | Окружение Odoo |
| `self.env.user` / `uid` | Текущий пользователь / его ID |
| `self.env.company` | Текущая компания |
| `self.env.context` | Контекст выполнения |
| `sudo()` | Повышенные привилегии, использовать осторожно |

`self` — не обязательно одна запись.
