# Урок 16. Chatter и активности — `mail.thread` и `mail.activity.mixin`

Под формой проекта, счёта или контакта в Odoo есть Chatter (лента обсуждения): история изменений, сообщения, заметки, подписчики, вложения и запланированные активности. Это общий механизм для любой модели. В уроке 6 мы уже вызывали `message_post()` — теперь разберёмся, откуда он берётся.

## 1. Из чего состоит Chatter

| Элемент | Что это |
|---|---|
| Messages (сообщения) | Письма и сообщения, видимые подписчикам, в том числе клиенту |
| Log notes (заметки) | Внутренние заметки сотрудников |
| Tracking (отслеживание) | Автоматическая запись изменений важных полей |
| Followers (подписчики) | Кто получает уведомления о записи |
| Activities (активности) | Запланированные дела: позвонить, отправить счёт, проверить |
| Attachments (вложения) | Прикреплённые файлы |

## 2. Миксины: `mail.thread` и `mail.activity.mixin`

Mixin (миксин) — модель без собственной таблицы, которая добавляет другим моделям готовые поля и методы. Подключается через `_inherit`.

```python
from odoo import models, fields


class FreelancerContract(models.Model):
    _name = 'freelancer.contract'
    _description = 'Freelancer Contract'
    _inherit = ['mail.thread', 'mail.activity.mixin']

    name = fields.Char(required=True)
```

| Миксин | Что добавляет |
|---|---|
| `mail.thread` | Сообщения, заметки, подписчиков, отслеживание изменений |
| `mail.activity.mixin` | Активности и их статусы |

Модуль, который их использует, должен зависеть от `mail`.

Стандартные модели `project.project`, `project.task`, `res.partner`, `account.move`, `sale.order` уже наследуют эти миксины. Поэтому, расширяя их через `_inherit`, мы сразу получаем Chatter.

Обрати внимание: `_inherit` в виде списка с `_name` — это вариант «новая модель на основе других» (урок 3). Для миксинов так делают постоянно.

## 3. Chatter в форме

В Odoo 18 и 19 Chatter добавляется в форму одним элементом `<chatter/>` после `<sheet>`:

```xml
<form>
    <sheet>
        <group>
            <field name="name"/>
        </group>
    </sheet>
    <chatter/>
</form>
```

В старых версиях для этого использовался блок `<div class="oe_chatter">` с отдельными виджетами.

У стандартной формы проекта Chatter уже есть — добавлять его не нужно.

## 4. Tracking — отслеживание изменений полей

Чтобы изменения поля автоматически записывались в Chatter, добавим `tracking=True`:

```python
class ProjectProject(models.Model):
    _inherit = 'project.project'

    hourly_rate = fields.Monetary(
        string='Hourly Rate',
        currency_field='currency_id',
        tracking=True,
    )
    state = fields.Selection(
        [
            ('draft', 'Draft'),
            ('in_progress', 'In Progress'),
            ('done', 'Done'),
        ],
        default='draft',
        tracking=True,
    )
```

При изменении ставки в Chatter появится запись:

```
Albert — 10:15
  Hourly Rate: 60,00 € → 75,00 €
```

Это заменяет ручной `message_post()` из урока 6 для простых случаев: Odoo сама пишет, кто, когда и что изменил.

Отслеживать стоит только важные поля: каждое изменение создаёт запись в базе.

## 5. `message_post()` — сообщение или заметка

```python
project.message_post(
    body='Invoice was created for this project.',
    subtype_xmlid='mail.mt_note',
)
```

| `subtype_xmlid` | Что создаётся |
|---|---|
| `mail.mt_note` | Внутренняя заметка, подписчики не получают письмо |
| `mail.mt_comment` | Сообщение, подписчики получают уведомление |

Для сообщения клиенту:

```python
project.message_post(
    body='Your project has been completed.',
    subject='Project completed',
    message_type='comment',
    subtype_xmlid='mail.mt_comment',
    partner_ids=project.partner_id.ids,
)
```

`partner_ids` — кому дополнительно отправить уведомление.

## 6. Followers — подписчики

```python
project.message_subscribe(partner_ids=project.partner_id.ids)
project.message_unsubscribe(partner_ids=[partner.id])
```

Подписчики получают уведомления о сообщениях по записи. Пользователь, создавший запись, обычно подписывается автоматически.

## 7. Activities — активности

Activity (активность) — запланированное дело по записи с ответственным и сроком. Активности видны в Chatter, в меню активностей пользователя и в Activity View.

### Типы активностей

Стандартные типы из модуля `mail`:

| External ID | Тип |
|---|---|
| `mail.mail_activity_data_todo` | To-Do (задача) |
| `mail.mail_activity_data_call` | Call (звонок) |
| `mail.mail_activity_data_email` | Email (письмо) |
| `mail.mail_activity_data_meeting` | Meeting (встреча) |

### Создание активности: `activity_schedule()`

```python
from datetime import timedelta
from odoo import fields

project.activity_schedule(
    'mail.mail_activity_data_todo',
    date_deadline=fields.Date.today() + timedelta(days=3),
    summary='Send invoice to customer',
    user_id=project.user_id.id,
)
```

| Параметр | Значение |
|---|---|
| первый аргумент | External ID типа активности |
| `date_deadline` | Срок |
| `summary` | Краткое описание |
| `note` | Подробное описание |
| `user_id` | Ответственный, по умолчанию текущий пользователь |

### Выполнение активности: `activity_feedback()`

```python
project.activity_feedback(
    ['mail.mail_activity_data_todo'],
    feedback='Invoice sent.',
)
```

Активность закрывается, а в Chatter появляется отметка о выполнении.

### Пример: напоминание при завершении проекта

```python
def write(self, vals):
    result = super().write(vals)
    if vals.get('state') == 'done':
        for project in self:
            project.activity_schedule(
                'mail.mail_activity_data_todo',
                summary='Create final invoice',
                user_id=project.user_id.id or self.env.uid,
            )
    return result
```

Когда проект переводят в статус Done, ответственному создаётся задача «Create final invoice».

## 8. Поля активностей в представлениях

`mail.activity.mixin` добавляет поля, которые можно использовать в списках и канбане:

| Поле | Значение |
|---|---|
| `activity_ids` | Активности записи |
| `activity_state` | `overdue`, `today`, `planned` |
| `activity_date_deadline` | Ближайший срок |
| `activity_user_id` | Ответственный за ближайшую активность |

В списке:

```xml
<field name="activity_ids" widget="list_activity"/>
```

В канбане:

```xml
<field name="activity_ids" widget="kanban_activity"/>
```

Фильтр просроченных активностей:

```xml
<filter name="activities_overdue" string="Late Activities"
        domain="[('activity_date_deadline', '&lt;', context_today().strftime('%Y-%m-%d'))]"/>
```

В XML символ `<` записывается как `&lt;`.

## 9. Сравнение с 1С

В 1С история изменений объекта и задачи пользователей — разные подсистемы (версионирование, бизнес-процессы, взаимодействия). В Odoo всё это даёт один механизм: подключил миксин — получил историю, обсуждение, подписчиков и задачи на любой записи.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `mail.thread` | Сообщения, заметки, подписчики, tracking |
| `mail.activity.mixin` | Активности |
| `<chatter/>` | Chatter в форме (Odoo 18+) |
| `tracking=True` | Записывать изменения поля |
| `message_post()` | Сообщение или заметка |
| `mail.mt_note` / `mail.mt_comment` | Заметка / сообщение подписчикам |
| `message_subscribe()` | Добавить подписчиков |
| `activity_schedule()` | Запланировать активность |
| `activity_feedback()` | Закрыть активность |

Стандартные модели Odoo уже содержат эти миксины.
