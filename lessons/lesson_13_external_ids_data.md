# Урок 13. External ID и data-файлы

В уроках 9–12 мы уже писали XML-записи: представления, действия, меню, группы, правила. Теперь разберём, как Odoo хранит и находит эти записи, что такое External ID (внешний идентификатор) и как модуль загружает начальные и демонстрационные данные.

## 1. Что такое External ID

У каждой записи в базе есть числовой `id`. Но в разных базах одна и та же запись (например, группа «Freelancer Manager») получит разные числовые ID. Поэтому модули ссылаются на записи не по числу, а по External ID — текстовому имени вида:

```
модуль.имя_записи
```

Примеры:

| External ID | Что это |
|---|---|
| `base.group_user` | Группа внутренних пользователей |
| `base.view_partner_form` | Стандартная форма контакта |
| `project.model_project_project` | Описание модели `project.project` |
| `freelancer_erp.group_freelancer_manager` | Наша группа менеджеров |

Внутри своего модуля префикс можно не писать: `group_freelancer_manager` означает `freelancer_erp.group_freelancer_manager`.

## 2. Где хранятся External ID: `ir.model.data`

Odoo хранит соответствие «External ID → запись» в системной модели `ir.model.data`:

| module | name | model | res_id |
|---|---|---|---|
| `freelancer_erp` | `group_freelancer_manager` | `res.groups` | 42 |
| `base` | `view_partner_form` | `ir.ui.view` | 125 |

Когда модуль загружает XML-запись с `id="group_freelancer_manager"`, Odoo:

1. Ищет в `ir.model.data` запись с таким модулем и именем.
2. Если не нашёл — создаёт запись в модели и строку в `ir.model.data`.
3. Если нашёл — обновляет существующую запись.

Поэтому при обновлении модуля записи не дублируются, а обновляются.

В режиме разработчика External ID любой записи можно увидеть через меню отладки (иконка жука) → View Metadata.

### Сравнение с 1С

В 1С предопределённые элементы справочников имеют имя в конфигурации и не зависят от ссылки в конкретной базе. External ID в Odoo решает ту же задачу: стабильное имя записи, независимое от числового ID.

## 3. Получение записи по External ID в Python: `env.ref()`

```python
group = self.env.ref('freelancer_erp.group_freelancer_manager')
print(group.name)  # Freelancer Manager

view = self.env.ref('base.view_partner_form')
```

`env.ref()` возвращает Recordset записи. Если External ID не существует, возникает ошибка. Чтобы получить пустой результат вместо ошибки:

```python
template = self.env.ref('freelancer_erp.mail_template_invoice', raise_if_not_found=False)
if template:
    ...
```

В уроке 10 мы уже использовали внешние ID в XML: `ref="project.edit_project"`, `action="action_freelancer_projects"`, `%(action_freelancer_projects)d`.

## 4. Структура XML data-файла

```xml
<odoo>
    <record id="tag_urgent" model="project.tags">
        <field name="name">Urgent</field>
        <field name="color">1</field>
    </record>
</odoo>
```

| Элемент | Значение |
|---|---|
| `<odoo>` | Корневой элемент файла данных |
| `<record>` | Создать или обновить запись |
| `id` | External ID записи |
| `model` | Модель, в которой создаётся запись |
| `<field name="...">` | Значение поля |

### Способы задать значение поля

**Текстом:**

```xml
<field name="name">Urgent</field>
```

**Ссылкой на другую запись (Many2one):**

```xml
<field name="partner_id" ref="base.main_partner"/>
```

**Python-выражением через `eval`:**

```xml
<field name="color" eval="1"/>
<field name="active" eval="True"/>
<field name="date_start" eval="(DateTime.today()).strftime('%Y-%m-%d')"/>
```

**Many2many через команды (урок 4):**

```xml
<field name="tag_ids" eval="[Command.set([ref('tag_urgent')])]"/>
```

Внутри `eval` доступны `ref()`, `Command`, `DateTime`, `time` и другие помощники. Числовая форма команд `(4, id)` и `(6, 0, ids)` встречается в старом коде и тоже работает.

## 5. `noupdate` — данные, которые не перезаписываются

Обычно при каждом обновлении модуля Odoo перезаписывает записи из XML значениями из файла. Для представлений и действий это правильно: изменения кода должны попадать в базу.

Но есть данные, которые пользователь может менять в интерфейсе: последовательности, шаблоны писем, плановые действия, правила записей. Если их перезаписывать, правки пользователя пропадут. Для этого есть `noupdate`:

```xml
<odoo>
    <data noupdate="1">
        <record id="tag_urgent" model="project.tags">
            <field name="name">Urgent</field>
        </record>
    </data>
</odoo>
```

| `noupdate` | Поведение |
|---|---|
| не указан (`0`) | Запись создаётся и обновляется при каждом обновлении модуля |
| `1` | Запись создаётся при установке и больше не перезаписывается |

Если запись с `noupdate="1"` удалили вручную, при обновлении модуля Odoo её не восстановит.

## 6. Другие элементы data-файлов

**`<delete>` — удалить запись:**

```xml
<delete model="project.tags" id="tag_urgent"/>
```

**`<function>` — вызвать метод модели при загрузке:**

```xml
<function model="project.project" name="_init_freelancer_codes"/>
```

Используется редко, например для одноразовой инициализации данных.

**`<menuitem>` и `<template>`** — сокращённые формы записей `ir.ui.menu` и QWeb-шаблонов (уроки 10 и 23).

## 7. CSV data-файлы

Кроме XML, данные можно загружать из CSV. Имя файла должно совпадать с именем модели. Мы уже использовали `ir.model.access.csv`. Так же можно загрузить, например, теги:

`data/project.tags.csv`:

```
id,name,color
tag_urgent,Urgent,1
tag_fixed_price,Fixed Price,4
```

- первая колонка `id` — External ID;
- остальные колонки — поля модели;
- для Many2one используется колонка с суффиксом `:id`, например `partner_id:id`.

CSV удобен для однотипных записей в большом количестве.

## 8. Подключение данных в манифесте: `data` и `demo`

```python
{
    'name': 'Freelancer ERP',
    'version': '19.0.1.0.0',
    'depends': ['base', 'project'],
    'data': [
        'security/security.xml',
        'security/ir.model.access.csv',
        'data/project_tags.xml',
        'views/project_views.xml',
    ],
    'demo': [
        'demo/freelancer_demo.xml',
    ],
}
```

| Ключ | Что загружается |
|---|---|
| `data` | Рабочие данные, всегда при установке и обновлении |
| `demo` | Демонстрационные данные, только если база создана с демо-данными |

Демо-данные нужны для тестов, презентаций и разработки: тестовые клиенты, проекты, задачи. В рабочую базу клиента они не должны попадать.

В Odoo 19 демо-данные по умолчанию не загружаются. Чтобы создать базу с демо-данными, это нужно указать явно при создании базы (в менеджере баз данных или параметром командной строки `--with-demo`).

### Пример демо-данных Freelancer ERP

`demo/freelancer_demo.xml`:

```xml
<odoo>
    <record id="demo_partner_abc" model="res.partner">
        <field name="name">ABC GmbH</field>
        <field name="is_company" eval="True"/>
        <field name="city">Dresden</field>
    </record>

    <record id="demo_project_website" model="project.project">
        <field name="name">Website Development</field>
        <field name="partner_id" ref="demo_partner_abc"/>
        <field name="hours">40</field>
        <field name="hourly_rate">60</field>
    </record>
</odoo>
```

Проект ссылается на клиента через `ref`, поэтому клиент объявлен выше.

## 9. Именование External ID

Принятые в Odoo соглашения:

| Тип записи | Шаблон | Пример |
|---|---|---|
| Представление | `view_<модель>_<тип>` | `view_freelancer_project_form` |
| Действие | `action_<что>` | `action_freelancer_projects` |
| Меню | `menu_<что>` | `menu_freelancer_root` |
| Группа | `group_<роль>` | `group_freelancer_manager` |
| Правило записей | `rule_<что>` | `rule_freelancer_user_projects` |
| Демо-запись | `demo_<что>` | `demo_project_website` |

Понятные имена упрощают поддержку модуля и наследование.

## Что нужно запомнить

| Понятие | Назначение |
|---|---|
| External ID | Стабильное имя записи `модуль.имя` |
| `ir.model.data` | Хранит соответствие External ID и записей |
| `env.ref()` | Получить запись по External ID в Python |
| `ref="..."` | Ссылка на запись в XML |
| `eval="..."` | Python-выражение в XML |
| `noupdate="1"` | Не перезаписывать запись при обновлении модуля |
| `<delete>`, `<function>` | Удалить запись, вызвать метод |
| CSV-файлы | Массовая загрузка данных, имя файла = модель |
| `data` | Рабочие данные |
| `demo` | Демо-данные, в Odoo 19 включаются явно |
