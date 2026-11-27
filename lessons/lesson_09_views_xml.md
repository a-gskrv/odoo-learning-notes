# Урок 9. Views и XML — представления и наследование представлений

Модель (Model) определяет, какие данные хранятся, а представление (View) — как эти данные отображаются пользователю. В этом уроке: виды представлений, XML, List, Form и Search View, а также расширение стандартных представлений через наследование. Как пользователь открывает представления через меню и действия — в уроке 10.

## 1. Что такое View (представление)

Для одной модели можно создать несколько представлений.

| View | Перевод | Назначение |
|---|---|---|
| List View | Список | Таблица со множеством записей |
| Form View | Форма | Просмотр и редактирование одной записи |
| Search View | Поиск | Поиск и фильтрация записей |
| Kanban View | Канбан | Карточки на доске |
| Calendar View | Календарь | Записи по датам |
| Graph View | График | Анализ данных в виде графиков |
| Pivot View | Сводная таблица | Аналитика и группировка |

## 2. Что такое XML

XML (Extensible Markup Language — расширяемый язык разметки) — формат описания структурированных данных.

```xml
<project>
    <name>Website Development</name>
    <hours>40</hours>
</project>
```

- `<project>` — корневой элемент;
- `<name>`, `<hours>` — вложенные элементы;
- у элементов есть открывающие и закрывающие теги.

В Odoo XML описывает представления, меню, действия, начальные данные и настройки интерфейса.

**XML не заменяет Python.** Python описывает модели и бизнес-логику, XML — структуру интерфейса и другие декларативные данные.

## 3. List View — список

| Project | Customer | Hours | Price |
|---|---|---|---|
| Website Development | ABC GmbH | 40 | 2 400 € |
| API Integration | XYZ GmbH | 20 | 1 200 € |
| Database Migration | Test GmbH | 15 | 900 € |

Разработчик определяет, какие столбцы отображаются:

```xml
<odoo>
    <record id="view_freelancer_project_list" model="ir.ui.view">
        <field name="name">project.project.list.freelancer</field>
        <field name="model">project.project</field>
        <field name="arch" type="xml">
            <list string="Projects">
                <field name="name"/>
                <field name="partner_id"/>
                <field name="hours"/>
                <field name="hourly_rate"/>
                <field name="total_price"/>
            </list>
        </field>
    </record>
</odoo>
```

| Элемент | Значение |
|---|---|
| `ir.ui.view` | Системная модель, которая хранит определения представлений |
| `record` | Запись, которую мы создаём в системе |
| `id` | XML ID (внешний идентификатор), уникальный внутри модуля |
| `model` | Модель, для которой создаётся представление |
| `arch` | Архитектура (XML-структура) представления |
| `list` | Описание списка |
| `field` | Поле, которое нужно показать |

В Odoo 19 для списка используется `<list>`. В старых материалах встречается `<tree>` — это прежнее название.

## 4. Form View — форма

```xml
<odoo>
    <record id="view_freelancer_project_form" model="ir.ui.view">
        <field name="name">project.project.form.freelancer</field>
        <field name="model">project.project</field>
        <field name="arch" type="xml">
            <form string="Project">
                <sheet>
                    <group>
                        <field name="name"/>
                        <field name="partner_id"/>
                    </group>
                    <group>
                        <field name="hours"/>
                        <field name="hourly_rate"/>
                        <field name="total_price" readonly="1"/>
                    </group>
                </sheet>
            </form>
        </field>
    </record>
</odoo>
```

- `form` — форма записи;
- `sheet` — основная область формы;
- `group` — группа полей;
- `readonly="1"` — поле только для чтения.

`total_price` рассчитывается автоматически, поэтому пользователь не должен менять его вручную. `readonly` в XML управляет интерфейсом и не заменяет серверную защиту и ограничения в Python.

## 5. Search View — поиск и фильтрация

Когда проектов 200, пользователю нужно быстро найти проекты клиента или проекты в работе:

```xml
<record id="view_freelancer_project_search" model="ir.ui.view">
    <field name="name">project.project.search.freelancer</field>
    <field name="model">project.project</field>
    <field name="arch" type="xml">
        <search>
            <field name="name"/>
            <field name="partner_id"/>
            <filter
                name="in_progress_projects"
                string="In Progress"
                domain="[('state', '=', 'in_progress')]"
            />
        </search>
    </field>
</record>
```

- поиск по названию проекта;
- поиск по клиенту;
- фильтр проектов в работе.

`domain` — условие поиска, такое же, как в ORM (урок 5).

## 6. View Inheritance — наследование представлений

Мы расширили `res.partner` и добавили поля `is_freelancer` и `hourly_rate` (урок 3). Но в интерфейсе их пока не видно — нужно расширить существующую форму контакта. Для этого используются `inherit_id` и XPath (язык адресации элементов XML).

```xml
<odoo>
    <record id="view_partner_form_freelancer" model="ir.ui.view">
        <field name="name">res.partner.form.freelancer</field>
        <field name="model">res.partner</field>
        <field name="inherit_id" ref="base.view_partner_form"/>
        <field name="arch" type="xml">
            <xpath expr="//field[@name='email']" position="after">
                <field name="is_freelancer"/>
                <field name="hourly_rate" invisible="not is_freelancer"/>
            </xpath>
        </field>
    </record>
</odoo>
```

**`inherit_id`** — ссылка на представление, которое расширяем. Здесь `base.view_partner_form` — стандартная форма контакта.

**`xpath`** — где именно внести изменения. `//field[@name='email']` с `position="after"`: найти поле `email` и добавить наши элементы после него.

**`invisible="not is_freelancer"`** — ставка видна, только если контакт отмечен как фрилансер.

### Позиции `position`

| Position | Перевод | Назначение |
|---|---|---|
| `inside` | Внутри | Добавить внутрь найденного элемента |
| `after` | После | Добавить после элемента |
| `before` | Перед | Добавить перед элементом |
| `replace` | Заменить | Заменить найденный элемент |
| `attributes` | Атрибуты | Изменить атрибуты элемента |

Добавить поле после имени:

```xml
<xpath expr="//field[@name='name']" position="after">
    <field name="is_freelancer"/>
</xpath>
```

Изменить атрибут существующего поля:

```xml
<xpath expr="//field[@name='phone']" position="attributes">
    <attribute name="readonly">True</attribute>
</xpath>
```

Теперь телефон в этом представлении доступен только для чтения.

XPath должен находить подходящий элемент в исходном представлении. Если элемент не найден, при загрузке или обновлении модуля возникнет ошибка.

## 7. Файлы и подключение в манифесте

```
freelancer_erp/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   ├── partner.py
│   └── project.py
└── views/
    ├── partner_views.xml
    └── project_views.xml
```

- `models/partner.py` — расширение модели;
- `views/partner_views.xml` — расширение интерфейса.

XML-файлы подключаются в `data` манифеста:

```python
'depends': ['base', 'project'],
'data': [
    'views/partner_views.xml',
    'views/project_views.xml',
],
```

Сначала должны загружаться зависимости, затем файлы, на которые ссылаются другие файлы.

## Что нужно запомнить

- Python — модели, поля, вычисления и бизнес-логика; XML — представления, меню и действия.
- View — способ отображения данных; `ir.ui.view` хранит представления.
- `<list>` — список (в Odoo 19), `<form>` — форма, `<search>` — поиск и фильтры.
- `readonly` в XML — только интерфейс, не защита.
- `inherit_id` — какое представление расширяем.
- `xpath` + `position` — где и как изменяем.
