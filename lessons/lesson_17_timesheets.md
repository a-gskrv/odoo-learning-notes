# Урок 17. Timesheets — учёт рабочего времени

До сих пор часы проекта хранились в нашем поле `hours`, которое пользователь вводил вручную. В реальной работе фрилансер отмечает время по задачам каждый день, а часы проекта складываются из этих записей. В Odoo для этого есть стандартный модуль `hr_timesheet` (приложение Timesheets).

## 1. Цепочка данных

```
res.partner — клиент
      ▼
project.project — проект
      ▼
project.task — задача
      ▼
account.analytic.line — запись времени (timesheet)
      ▼
account.move — счёт (уроки 19 и 21)
```

Запись времени — это строка модели `account.analytic.line` (аналитическая строка), привязанная к проекту и задаче.

## 2. Что даёт модуль `hr_timesheet`

| Модель | Что добавляется |
|---|---|
| `project.project` | `allow_timesheets` — разрешить учёт времени, `timesheet_ids` — записи времени проекта |
| `project.task` | `timesheet_ids` — записи времени задачи, `allocated_hours`, `effective_hours`, `remaining_hours`, `progress` |
| `account.analytic.line` | Поля проекта, задачи и сотрудника |
| `hr.employee` | Стоимость часа сотрудника `hourly_cost` |

Модуль зависит от `hr` (сотрудники), `project` и `analytic` (аналитика).

## 3. Сотрудник и пользователь

Время в Odoo записывает сотрудник (`hr.employee`), а не пользователь (`res.users`). У пользователя, который вводит время, должна быть связанная карточка сотрудника. Иначе Odoo не даст сохранить запись времени.

| Модель | Что описывает |
|---|---|
| `res.users` | Учётная запись для входа в систему |
| `hr.employee` | Сотрудник компании: должность, стоимость часа, отдел |

Для фрилансера-одиночки это один человек: пользователь Albert и сотрудник Albert, связанные полем `user_id` в карточке сотрудника.

## 4. Аналитический счёт проекта

Чтобы проект принимал записи времени, у него должен быть аналитический счёт (Analytic Account). В Odoo 18 и 19 это поле `account_id` модели `project.project`. Когда учёт времени включён, Odoo создаёт аналитический счёт для проекта автоматически.

Аналитический счёт — это «корзина», в которую собираются доходы и расходы проекта: время, расходы, строки счетов. По нему потом считается прибыльность.

### Сравнение с 1С

Аналитический счёт похож на субконто «Проекты» или статью затрат: он не является счётом бухгалтерского плана, а размечает операции для управленческого учёта.

## 5. Поля записи времени `account.analytic.line`

| Поле | Значение |
|---|---|
| `date` | Дата работы |
| `employee_id` | Сотрудник |
| `user_id` | Пользователь сотрудника |
| `project_id` | Проект |
| `task_id` | Задача |
| `name` | Описание работы |
| `unit_amount` | Количество часов |
| `amount` | Стоимость (отрицательная: это затраты) |

`amount` Odoo рассчитывает сама: часы × стоимость часа сотрудника со знаком минус. Это себестоимость времени, а не цена для клиента.

## 6. Создание записи времени через ORM

```python
employee = self.env['hr.employee'].search([
    ('user_id', '=', self.env.uid)
], limit=1)

timesheet = self.env['account.analytic.line'].create({
    'date': fields.Date.today(),
    'employee_id': employee.id,
    'project_id': project.id,
    'task_id': task.id,
    'name': 'Homepage layout',
    'unit_amount': 2.5,
})
```

В интерфейсе то же самое делается на вкладке Timesheets в форме задачи или в приложении Timesheets.

## 7. Часы задачи

| Поле `project.task` | Значение |
|---|---|
| `allocated_hours` | Запланированные часы |
| `effective_hours` | Фактически затраченные (сумма записей времени) |
| `remaining_hours` | Остаток: запланировано минус затрачено |
| `progress` | Процент выполнения |

```
Задача: Homepage layout
  Allocated:  10 h
  Effective:   7.5 h   (2.5 + 3 + 2)
  Remaining:   2.5 h
  Progress:   75 %
```

## 8. Часы проекта из записей времени

Теперь поле `hours` проекта можно не вводить вручную, а вычислять из записей времени (урок 7):

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    hours = fields.Float(
        string='Hours',
        compute='_compute_hours',
        store=True,
    )

    @api.depends('timesheet_ids.unit_amount')
    def _compute_hours(self):
        for project in self:
            project.hours = sum(project.timesheet_ids.mapped('unit_amount'))
```

- `@api.depends('timesheet_ids.unit_amount')` — зависимость через связь: при изменении часов в любой записи времени проекта Odoo пересчитает `hours`;
- `mapped('unit_amount')` — список часов (урок 5).

Цепочка из урока 7 продолжает работать: `hours` → `total_price` → `profit`.

Манифест:

```python
'depends': ['project', 'hr_timesheet'],
```

## 9. Записи времени в интерфейсе

Добавим stat button с часами проекта (урок 10):

```xml
<xpath expr="//div[@name='button_box']" position="inside">
    <button name="action_open_project_timesheets"
            type="object"
            class="oe_stat_button"
            icon="fa-clock-o">
        <field name="hours" widget="statinfo" string="Hours"/>
    </button>
</xpath>
```

```python
def action_open_project_timesheets(self):
    self.ensure_one()
    return {
        'type': 'ir.actions.act_window',
        'name': 'Timesheets',
        'res_model': 'account.analytic.line',
        'view_mode': 'list,form',
        'domain': [('project_id', '=', self.id)],
        'context': {'default_project_id': self.id},
    }
```

`default_project_id` в контексте — новая запись времени сразу получит текущий проект (урок 11).

## 10. Права доступа

`hr_timesheet` добавляет свои группы:

| Группа | Права |
|---|---|
| Timesheets / User: own timesheets | Свои записи времени |
| Timesheets / User: all timesheets | Все записи времени |
| Timesheets / Administrator | Настройка и управление |

Record Rules модуля ограничивают доступ к чужим записям (урок 12). Наш модуль должен учитывать эти группы, а не создавать собственные права на `account.analytic.line`.

## 11. Стоимость времени

Стоимость часа сотрудника (`hourly_cost`) задаётся в карточке сотрудника на вкладке HR Settings. Тогда:

```
2.5 h × 30 €/h = −75 €  (amount записи времени)
```

Различай две ставки:

| Ставка | Где хранится | Для чего |
|---|---|---|
| Стоимость часа | `hr.employee.hourly_cost` | Себестоимость, затраты |
| Цена часа для клиента | Наше `hourly_rate` или цена услуги в заказе (урок 21) | Выручка |

Прибыль проекта = выручка − затраты.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `hr_timesheet` | Модуль учёта времени |
| `account.analytic.line` | Запись времени |
| `unit_amount` | Часы |
| `amount` | Стоимость времени (затраты, со знаком минус) |
| `employee_id` | Время записывает сотрудник, не пользователь |
| `project.project.account_id` | Аналитический счёт проекта |
| `allow_timesheets` | Разрешить учёт времени в проекте |
| `allocated_hours`, `effective_hours`, `remaining_hours` | План, факт и остаток часов задачи |
| `@api.depends('timesheet_ids.unit_amount')` | Зависимость вычисления через связь |
