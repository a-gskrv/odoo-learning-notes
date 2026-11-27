# Урок 3. Inheritance — наследование моделей

Наследование позволяет расширять стандартные приложения Odoo: добавлять собственные поля и методы и внедрять новую бизнес-логику, не переписывая исходный код системы. Наследование представлений (интерфейса) разбирается в уроке 9.

## 1. Зачем нужно наследование

В Odoo уже есть модель `res.partner` — контакты. Она хранит клиентов, поставщиков, сотрудников и компании и интегрирована со всеми приложениями.

Допустим, мы хотим добавить контактам два поля:

- `is_freelancer` — является ли контакт фрилансером;
- `hourly_rate` — почасовая ставка.

Можно было бы создать совершенно новую модель, но это плохое решение. Правильнее расширить существующую. Это и называется Inheritance (наследование).

## 2. Классическое наследование Python

```python
class Person:
    def __init__(self, name):
        self.name = name

    def say_hello(self):
        return f"Hello, {self.name}"


class Freelancer(Person):
    def __init__(self, name, hourly_rate):
        super().__init__(name)
        self.hourly_rate = hourly_rate
```

- `Person` — родительский класс;
- `Freelancer` — дочерний класс;
- `super()` — обращение к реализации родительского класса.

В Odoo идея похожая, но у механизма наследования моделей свои особенности.

## 3. `_inherit` — расширение существующей модели

Самый часто используемый вариант.

```python
from odoo import models, fields


class ResPartner(models.Model):
    _inherit = 'res.partner'

    is_freelancer = fields.Boolean(string='Is Freelancer')
    hourly_rate = fields.Float(string='Hourly Rate')
```

`_inherit = 'res.partner'` без `_name` означает: расширяем уже существующую модель. Новая таблица не создаётся, новые поля добавляются в существующую модель.

```
До расширения              После расширения
res.partner                res.partner
- name                     - name
- email                    - email
- phone                    - phone
- address                  - address
                           - is_freelancer
                           - hourly_rate
```

Все приложения Odoo, которые используют `res.partner`, продолжают работать с этой же моделью и видят новые поля.

Точно так же мы расширяем модель проектов:

```python
class ProjectProject(models.Model):
    _inherit = 'project.project'

    hours = fields.Float(string='Hours')
    hourly_rate = fields.Float(string='Hourly Rate')
```

## 4. `_inherit` — расширение методов

Наследовать можно не только поля, но и методы. Например, расширим подтверждение заказа на продажу:

```python
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    def action_confirm(self):
        result = super().action_confirm()
        # Additional business logic
        return result
```

1. Вызывается стандартный метод Odoo.
2. Выполняется наша дополнительная логика.
3. Возвращается результат стандартного метода.

`super()` здесь особенно важен. Если забыть его вызвать там, где нужно сохранить стандартное поведение, можно нарушить работу приложения: например, подтверждение заказа перестанет выполнять предусмотренные Odoo действия.

## 5. `_name` и `_inherit` — в чём разница

| Конструкция | Что происходит |
|---|---|
| `_name` | Создаётся новая модель |
| `_inherit` | Расширяется существующая модель |
| `_name` + `_inherit` | Создаётся новая модель на основе существующей |

Третий вариант:

```python
from odoo import models


class FreelancerSpecialist(models.Model):
    _name = 'freelancer.specialist'
    _inherit = 'res.partner'
    _description = 'Freelancer Specialist'
```

Odoo создаёт отдельную модель, которая получает поля и методы `res.partner`, но хранит свои записи отдельно. Это не расширение всех контактов, а другая архитектура с другим результатом.

## 6. `_inherits` — наследование через делегирование

При `_inherits` новая модель использует другую модель через связь `Many2one`. Данные родительской модели физически остаются в её таблице.

```python
from odoo import models, fields


class FreelancerSpecialist(models.Model):
    _name = 'freelancer.specialist'
    _description = 'Freelancer Specialist'
    _inherits = {'res.partner': 'partner_id'}

    partner_id = fields.Many2one(
        'res.partner',
        required=True,
        ondelete='cascade',
    )
    hourly_rate = fields.Float(string='Hourly Rate')
```

1. Создаётся отдельная модель `freelancer.specialist`.
2. Она связана с `res.partner` через `partner_id`.
3. Поля родительской модели доступны через делегирование.
4. Собственное поле `hourly_rate` хранится в модели специалиста.

```
freelancer.specialist           res.partner
- partner_id  ── Many2one ──►   - name
- hourly_rate                   - email
                                - phone
                                - address
```

К делегированным полям можно обращаться так, как будто они являются полями дочерней модели. Но это не то же самое, что расширение через `_inherit`.

### Сравнение трёх механизмов

| Механизм | Результат |
|---|---|
| `_inherit` | Расширяем существующую модель |
| `_name` + `_inherit` | Создаём новую модель на основе другой |
| `_inherits` | Создаём новую модель с делегированием полей другой модели |

Чаще всего в собственных модулях нужен первый вариант — `_inherit`.

## 7. Организация файлов и зависимости

```
freelancer_erp/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   ├── partner.py
│   └── project.py
└── views/
    └── partner_views.xml
```

Модуль, который расширяет модель, должен зависеть от модуля, где эта модель объявлена:

```python
'depends': ['base', 'project'],
```

Если расширяем `sale.order`, нужна зависимость от `sale`; если `account.move` — от `account`.

## 8. Когда какой механизм использовать

| Задача | Что использовать |
|---|---|
| Добавить поле в стандартные контакты | `_inherit` |
| Добавить метод в заказ на продажу | `_inherit` |
| Изменить стандартную бизнес-логику | `_inherit` и переопределение метода с `super()` |
| Создать отдельную модель специалиста на основе контакта | `_name` + `_inherit` или `_inherits`, в зависимости от задачи |
| Добавить поле в стандартную форму | View Inheritance (урок 9) |

Для Freelancer ERP мы будем расширять стандартные модели:

- `res.partner` — клиенты и контакты;
- `sale.order` — заказы на продажу;
- `project.project` — проекты;
- `project.task` — задачи;
- `account.move` — счета и бухгалтерские документы.

## Что нужно запомнить

```python
_inherit = 'res.partner'
```
Расширяем существующую модель.

```python
_name = 'freelancer.specialist'
_inherit = 'res.partner'
```
Создаём новую модель на основе другой.

```python
_inherits = {'res.partner': 'partner_id'}
```
Используем делегирование полей.

При переопределении методов сохраняем стандартное поведение через `super()`.
