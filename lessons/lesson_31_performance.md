# Урок 31. Производительность ORM

Пока в базе десяток проектов, любой код работает быстро. Через год работы — тысячи задач и десятки тысяч записей времени, и неудачный код открывает форму проекта по нескольку секунд. Разберём, как ORM выполняет запросы и как писать код, который не замедляется с ростом данных.

## 1. Проблема N+1

Классическая ошибка: запрос в цикле.

```python
for project in projects:
    count = self.env['project.task'].search_count([
        ('project_id', '=', project.id),
    ])
```

Для 500 проектов это 500 SQL-запросов. Название проблемы: 1 запрос на список + N запросов на каждый элемент.

Правильно — один групповой запрос на все проекты (раздел 4).

### Сравнение с Django

Та же проблема известна по Django ORM. Там её решают `select_related` и `prefetch_related`; в Odoo часть работы делает prefetch, а для агрегатов используется `_read_group()`.

## 2. Prefetch — пакетная загрузка полей

```python
projects = self.env['project.project'].search([])
for project in projects:
    print(project.name, project.partner_id.name)
```

Здесь Odoo не делает запрос на каждую запись. При первом обращении к `project.name` ORM загружает поле сразу для всех записей Recordset (prefetch, предварительная загрузка), а при первом обращении к `partner_id.name` — имена всех клиентов этих проектов одним запросом.

Prefetch работает, пока записи получены одним Recordset. Он теряется, если записи по одной создаются через `browse(id)` в цикле:

```python
# Плохо: каждый browse() — новый Recordset
for project_id in project_ids:
    project = self.env['project.project'].browse(project_id)
    print(project.name)

# Хорошо: один Recordset
for project in self.env['project.project'].browse(project_ids):
    print(project.name)
```

## 3. Кэш ORM

Прочитанные значения хранятся в кэше окружения. Повторное обращение к тому же полю той же записи не делает запрос. Кэш сбрасывается после изменений, поэтому после `write()` ORM получит актуальные данные.

## 4. `_read_group()` — агрегаты одним запросом

Количество задач по проектам:

```python
data = self.env['project.task']._read_group(
    domain=[('project_id', 'in', projects.ids)],
    groupby=['project_id'],
    aggregates=['__count'],
)
task_count = {project.id: count for project, count in data}
```

- `domain` — условия (урок 5);
- `groupby` — поля группировки;
- `aggregates` — агрегаты: `__count` (количество), `поле:sum`, `поле:avg`, `поле:max`, `поле:min`;
- результат — список кортежей: значения группировки и агрегатов по порядку.

Сумма часов по проектам:

```python
data = self.env['account.analytic.line']._read_group(
    domain=[('project_id', 'in', projects.ids)],
    groupby=['project_id'],
    aggregates=['unit_amount:sum'],
)
hours = {project.id: total for project, total in data}
```

Один SQL-запрос с `GROUP BY` вместо цикла по записям.

В Odoo 19 метод `read_group()` устарел: в коде модулей используется `_read_group()`.

### Вычисляемое поле на `_read_group()`

Счётчик задач из урока 10, переписанный для больших объёмов:

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    freelancer_task_count = fields.Integer(
        compute='_compute_freelancer_task_count',
    )

    def _compute_freelancer_task_count(self):
        data = self.env['project.task']._read_group(
            [('project_id', 'in', self.ids)],
            ['project_id'],
            ['__count'],
        )
        counts = {project.id: count for project, count in data}
        for project in self:
            project.freelancer_task_count = counts.get(project.id, 0)
```

Для списка из 80 проектов — один запрос вместо загрузки всех задач каждого проекта.

## 5. `store=True` — когда хранить вычисляемые поля

| Не хранить | Хранить (`store=True`) |
|---|---|
| Значение нужно только в форме одной записи | Поле в списках, Pivot, Graph |
| Расчёт дешёвый | Расчёт дорогой |
| Зависимости меняются очень часто | Нужен поиск, сортировка, группировка |

Хранимое поле пересчитывается при изменении зависимостей: если от поля зависят тысячи записей, массовый `write()` вызовет массовый пересчёт. Это цена быстрого чтения.

## 6. Индексы

Поля, по которым часто ищут, стоит индексировать:

```python
internal_code = fields.Char(index=True)
```

Составной индекс в Odoo 19 объявляется атрибутом модели:

```python
class ProjectProject(models.Model):
    _inherit = 'project.project'

    _state_partner_idx = models.Index('(state, partner_id)')
```

А ограничения — через `models.Constraint` (урок 8):

```python
    _internal_code_unique = models.Constraint(
        'UNIQUE(internal_code)',
        'Internal code must be unique.',
    )
```

Индекс ускоряет поиск, но замедляет запись и занимает место. Индексируют то, что действительно используется в доменах и сортировке. Many2one-поля, по которым ищут связанные записи, обычно индексируются.

## 7. `search()` вместо `filtered()` на больших объёмах

Повторим правило урока 5 с точки зрения производительности:

```python
# Плохо: загружаются все проекты, фильтр в Python
projects = self.env['project.project'].search([]).filtered(lambda p: p.hours > 40)

# Хорошо: фильтр в SQL
projects = self.env['project.project'].search([('hours', '>', 40)])
```

Второй вариант работает только для хранимых полей: по нехранимому вычисляемому полю база искать не может.

## 8. Пакетные операции

Из урока 6:

```python
# Плохо
for vals in vals_list:
    self.env['project.task'].create(vals)

# Хорошо
self.env['project.task'].create(vals_list)
```

То же с `write()`: один вызов для набора записей вместо цикла, если значения одинаковые.

## 9. Как найти медленное место

**Лог SQL-запросов.** Запуск сервера с параметром:

```
--log-level=debug_sql
```

В логе видны все SQL-запросы. Десятки одинаковых запросов подряд — признак N+1.

**Профилировщик.** В режиме разработчика в меню отладки есть Profiling: он записывает запросы и время выполнения для действий в интерфейсе.

**Тест с подсчётом запросов.** В тестах (урок 32) можно проверить, что операция укладывается в заданное число запросов:

```python
with self.assertQueryCount(5):
    projects._compute_freelancer_task_count()
```

## 10. Чек-лист

| Признак | Решение |
|---|---|
| `search()` или `search_count()` в цикле | `_read_group()` или один `search()` |
| `browse(id)` по одному в цикле | Один `browse(ids)` |
| `create()` / `write()` в цикле | Пакетный вызов |
| `filtered()` на всей таблице | Домен в `search()` |
| Поле в списке медленно считается | `store=True` или `_read_group()` |
| Медленный поиск по полю | `index=True` |

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| N+1 | Запрос в цикле — главный источник медленного кода |
| Prefetch | Пакетная загрузка полей Recordset |
| `_read_group()` | Агрегаты одним SQL-запросом (`read_group()` устарел) |
| `store=True` | Быстрое чтение и поиск ценой пересчёта |
| `index=True`, `models.Index` | Индексы |
| `models.Constraint` | SQL-ограничения в Odoo 19 |
| `--log-level=debug_sql` | Лог SQL-запросов |
| `assertQueryCount` | Контроль числа запросов в тестах |
