# Урок 12. Security — безопасность, права доступа и правила записей

В Freelancer ERP работают несколько пользователей:

- Administrator (администратор) — полный доступ;
- Manager (менеджер) — управляет клиентами и проектами;
- Employee (сотрудник) — видит только свои проекты и регистрирует часы;
- Accountant (бухгалтер) — работает с финансовыми данными.

Возникают вопросы: как запретить сотруднику удалять проекты, как разрешить бухгалтеру работать с финансами, как сделать так, чтобы сотрудник видел только свои проекты, как ограничить доступ к моделям и полям. Для этого в Odoo есть система безопасности.

## 1. Как устроена безопасность Odoo

```
User (пользователь)
      ▼
Groups (группы)          — к какой роли относится пользователь?
      ▼
Access Rights            — какие операции разрешены над моделью?
      ▼
Record Rules             — с какими конкретными записями можно работать?
      ▼
Доступ к данным          — разрешённые операции над разрешёнными записями
```

| Механизм | Перевод | Что контролирует |
|---|---|---|
| Access Rights | Права доступа | Какие операции разрешены с моделью целиком |
| Record Rules | Правила доступа к записям | С какими конкретно записями можно работать |

- Access Rights отвечают на вопрос: «Можно ли работать с этой моделью?»
- Record Rules — «С какими именно записями этой модели можно работать?»

Например, менеджеру и сотруднику разрешено читать модель `project.project` (Access Rights). Но менеджер видит все проекты, а сотрудник — только свои (Record Rules).

## 2. Groups — группы пользователей

Group (группа) объединяет пользователей по ролям.

| Группа | Назначение |
|---|---|
| Freelancer / User | Обычный пользователь |
| Freelancer / Manager | Менеджер |
| Freelancer / Accountant | Бухгалтер |

Пользователь может состоять в нескольких группах одновременно. В интерфейсе группы находятся в Settings → Users & Companies → Groups; программно их создают через XML.

Файл `security/security.xml`:

```xml
<odoo>
    <record id="group_freelancer_user" model="res.groups">
        <field name="name">Freelancer User</field>
    </record>

    <record id="group_freelancer_manager" model="res.groups">
        <field name="name">Freelancer Manager</field>
        <field name="implied_ids" eval="[(4, ref('group_freelancer_user'))]"/>
    </record>
</odoo>
```

- `res.groups` — стандартная модель групп пользователей;
- `name` — название группы в интерфейсе;
- `implied_ids` — группы, которые автоматически включаются в эту группу: менеджер получает права Freelancer User, и базовые права не нужно назначать повторно;
- `ref()` — ссылка на другую запись по XML ID;
- `(4, ID)` — команда ORM «добавить существующую запись в Many2many-связь» (то же, что `Command.link`).

Стандартные группы Odoo:

- `base.group_user` — внутренние пользователи;
- `base.group_system` — системные администраторы.

Для менеджера лучше создать собственную группу, а не давать ему права системного администратора.

## 3. Access Rights — права доступа

| Право | Параметр | Значение |
|---|---|---|
| Create (создание) | `perm_create` | Создавать записи |
| Read (чтение) | `perm_read` | Просматривать записи |
| Write (изменение) | `perm_write` | Изменять записи |
| Unlink (удаление) | `perm_unlink` | Удалять записи |

Access Rights применяются к модели целиком, а не к отдельным записям.

## 4. Файл `ir.model.access.csv`

Используется практически в каждом модуле.

```
freelancer_erp/
├── __init__.py
├── __manifest__.py
├── models/
│   └── project.py
├── wizard/
│   └── freelancer_invoice_wizard.py
├── security/
│   ├── security.xml
│   └── ir.model.access.csv
└── views/
    └── project_views.xml
```

Содержимое:

```
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_project_freelancer_user,project.freelancer.user,project.model_project_project,group_freelancer_user,1,1,1,0
access_project_freelancer_manager,project.freelancer.manager,project.model_project_project,group_freelancer_manager,1,1,1,1
access_invoice_wizard_user,freelancer.invoice.wizard.user,model_freelancer_invoice_wizard,group_freelancer_user,1,1,1,1
```

| Колонка | Назначение |
|---|---|
| `id` | Уникальный XML ID правила |
| `name` | Название |
| `model_id:id` | Модель, к которой относится правило |
| `group_id:id` | Группа пользователей |
| `perm_read` | Чтение |
| `perm_write` | Изменение |
| `perm_create` | Создание |
| `perm_unlink` | Удаление |

В CSV используются значения `1` (разрешено) и `0` (не разрешено).

В примере:

- Freelancer User — чтение, изменение и создание проектов, без удаления;
- Freelancer Manager — все четыре операции;
- Wizard создания счёта доступен группе Freelancer User.

### XML ID модели

Odoo автоматически создаёт внешний идентификатор для каждой модели по шаблону `model_` + имя модели с заменой точек подчёркиваниями:

| Модель | XML ID |
|---|---|
| `project.project` | `project.model_project_project` |
| `project.task` | `project.model_project_task` |
| `freelancer.invoice.wizard` | `model_freelancer_invoice_wizard` |

Для модели из другого модуля указывается префикс этого модуля (`project.`), для модели нашего модуля префикс не нужен.

Для стандартной модели `project.project` модуль `project` уже определяет собственные права. Наши строки их дополняют: права разных групп складываются.

### Подключение в манифесте

```python
{
    'name': 'Freelancer ERP',
    'version': '19.0.1.0.0',
    'depends': ['base', 'project'],
    'data': [
        'security/security.xml',
        'security/ir.model.access.csv',
    ],
    'installable': True,
}
```

Группы из `security.xml` должны загружаться раньше CSV-файла, который на них ссылается.

## 5. Record Rules — правила записей

Иван и Пётр имеют право читать `project.project`. Но каждый должен видеть только свои проекты. Access Rights сами по себе эту задачу не решают — для неё есть Record Rules.

Record Rule — ограничение доступа к конкретным записям модели по условию:

```python
[('user_id', '=', user.id)]
```

- `user_id` — поле записи с ответственным пользователем (в `project.project` это руководитель проекта);
- `user.id` — ID текущего пользователя.

Пользователь может работать только с записями, где `user_id` совпадает с его ID.

| Проект | Ответственный |
|---|---|
| Website A | Иван |
| Website B | Пётр |
| Mobile App | Иван |
| Online Shop | Пётр |

```
Иван видит:  Website A, Mobile App
Пётр видит:  Website B, Online Shop
```

Access Rights одинаковые, доступные записи разные — благодаря Record Rules.

### Создание Record Rule

Файл `security/security.xml`:

```xml
<odoo>
    <record id="rule_freelancer_user_projects" model="ir.rule">
        <field name="name">User: Own Projects Only</field>
        <field name="model_id" ref="project.model_project_project"/>
        <field name="groups" eval="[(4, ref('group_freelancer_user'))]"/>
        <field name="domain_force">[('user_id', '=', user.id)]</field>
        <field name="perm_read" eval="True"/>
        <field name="perm_write" eval="True"/>
        <field name="perm_create" eval="True"/>
        <field name="perm_unlink" eval="False"/>
    </record>
</odoo>
```

| Элемент | Значение |
|---|---|
| `ir.rule` | Стандартная модель правил записей |
| `model_id` | К какой модели относится правило |
| `groups` | Для каких групп действует правило |
| `domain_force` | Домен, по которому фильтруются доступные записи |
| `perm_*` | Для каких операций применяется правило |

**Важная особенность:** в Record Rule `False` у `perm_*` означает, что правило **не применяется** к этой операции, а не запрет операции. `perm_unlink = False` — правило не участвует в проверке удаления; само право удаления контролируется через Access Rights и другие правила.

## 6. Global Rules и Group Rules

**Global Rules (глобальные правила)** не привязаны к группе и применяются ко всем пользователям:

```xml
<record id="rule_active_projects" model="ir.rule">
    <field name="name">Only Active Projects</field>
    <field name="model_id" ref="project.model_project_project"/>
    <field name="domain_force">[('active', '=', True)]</field>
</record>
```

**Group Rules (правила групп)** применяются к участникам указанных групп:

```xml
<field name="groups" eval="[(4, ref('group_freelancer_user'))]"/>
```

| Global Rules | Group Rules |
|---|---|
| Применяются ко всем пользователям | Применяются к определённым группам |
| Без привязки к группе | Содержат `groups` |
| Объединяются через AND — ограничивают | Объединяются через OR — могут расширять доступ |

Например, два Group Rules:

```python
[('user_id', '=', user.id)]
[('manager_id', '=', user.id)]
```

Доступ есть, если выполняется хотя бы одно условие. Но если действует Global Rule `[('active', '=', True)]`, запись всё равно должна быть активной.

## 7. Как Access Rights и Record Rules работают вместе

Пользователь Иван. Access Rights: Create, Read, Write — да, Unlink — нет. Record Rule: `[('user_id', '=', user.id)]`.

| Действие | Результат |
|---|---|
| Просматривать собственные проекты | Разрешено |
| Просматривать чужие проекты | Запрещено |
| Создавать проекты | Разрешено |
| Изменять собственные проекты | Разрешено |
| Изменять чужие проекты | Запрещено |
| Удалять проекты | Запрещено |

Удаление запрещено из-за Access Rights, изменение чужих проектов — из-за Record Rule.

**Access Rights разрешают операцию над моделью, а Record Rules дополнительно ограничивают доступ к конкретным записям.**

## 8. Роли Freelancer ERP

| Группа | Права |
|---|---|
| Freelancer User | Создание, чтение, изменение |
| Freelancer Manager | Все операции |
| Freelancer Accountant | Чтение и изменение финансовых записей |

- **User** — Record Rule `[('user_id', '=', user.id)]`: видит только свои проекты.
- **Manager** — без ограничивающего Group Rule: видит все проекты при наличии Access Rights.
- **Accountant** — для счетов `account.move` можно ограничить записи, где он указан ответственным: `[('invoice_user_id', '=', user.id)]`.

Так можно отдельно управлять доступом к проектам и счетам.

## 9. Field-level Access Control — доступ к полям

Ограничить можно и отдельное поле:

```python
profit = fields.Monetary(
    string='Profit',
    currency_field='currency_id',
    groups='freelancer_erp.group_freelancer_manager',
)
```

Поле `profit` доступно только менеджерам. Это полезно, когда разные пользователи работают с одной моделью, но не должны видеть одинаковый набор данных.

## 10. Проверка прав в Python

```python
from odoo.exceptions import AccessError

if not self.env.user.has_group('freelancer_erp.group_freelancer_manager'):
    raise AccessError('Only managers can perform this operation.')
```

- `self.env.user` — текущий пользователь;
- `has_group()` — проверяет членство в группе;
- `AccessError` — исключение при отказе в доступе.

Такая проверка не заменяет Access Rights и Record Rules: она нужна для дополнительных ограничений бизнес-логики.

## 11. Важные особенности

1. **Нет Access Rights — нет доступа.** Отсутствие разрешения не означает автоматического предоставления доступа.
2. **Access Rights складываются.** Если одна группа разрешает чтение, а другая удаление, пользователь получает оба права. Другая группа сама по себе разрешение не отменяет.
3. **Group Rules могут расширять доступ** — они объединяют разрешённые области записей.
4. **Global Rules ограничивают доступ** — даже если Group Rule разрешает запись, Global Rule может её запретить.
5. **Скрытие кнопки — не безопасность.** Если убрать кнопку Delete из формы, пользователь всё ещё может удалить запись через API. Настоящая защита — на сервере, через механизмы безопасности Odoo.

При проектировании безопасности учитывай все группы пользователя, а не одну выбранную роль.

## Что нужно запомнить

| Термин | Назначение |
|---|---|
| Groups (`res.groups`) | Группы пользователей |
| `implied_ids` | Автоматическое включение других групп |
| Access Rights | Права на операции с моделью |
| `ir.model.access.csv` | Файл прав доступа |
| `perm_read/write/create/unlink` | Чтение, изменение, создание, удаление |
| Record Rules (`ir.rule`) | Правила доступа к записям |
| `domain_force` | Условие ограничения записей |
| Global Rules | Для всех, через AND |
| Group Rules | Для групп, через OR |
| `groups=` у поля | Ограничение доступа к полю |
| `has_group()` | Проверка группы в Python |

- Access Rights — что пользователь может делать?
- Record Rules — с какими записями?
- Groups — к какой категории пользователей он относится?
