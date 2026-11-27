# Урок 15. Kanban, Calendar, Pivot и Graph — расширенные представления

В уроке 9 мы создали List, Form и Search View. Для работы с проектами этого мало: менеджеру удобно видеть проекты карточками по статусам, сроки — в календаре, а выручку по клиентам — в сводной таблице и графике.

## 1. Какие представления разберём

| View | Для чего в Freelancer ERP |
|---|---|
| Kanban | Карточки проектов, сгруппированные по статусу |
| Calendar | Проекты на календаре по датам |
| Pivot | Сводная таблица: выручка и часы по клиентам |
| Graph | График выручки |

Все они подключаются к действию через `view_mode` (урок 10):

```xml
<field name="view_mode">kanban,list,form,calendar,pivot,graph</field>
```

Первое в списке открывается по умолчанию.

## 2. Kanban View — карточки

```xml
<record id="view_freelancer_project_kanban" model="ir.ui.view">
    <field name="name">project.project.kanban.freelancer</field>
    <field name="model">project.project</field>
    <field name="arch" type="xml">
        <kanban default_group_by="state">
            <templates>
                <t t-name="card">
                    <field name="name" class="fw-bold fs-5"/>
                    <field name="partner_id"/>
                    <div class="d-flex justify-content-between">
                        <span><field name="hours"/> h</span>
                        <field name="total_price" widget="monetary"/>
                    </div>
                </t>
            </templates>
        </kanban>
    </field>
</record>
```

| Элемент | Значение |
|---|---|
| `<kanban>` | Корневой элемент Kanban View |
| `default_group_by="state"` | Колонки по значению поля `state` |
| `<templates>` | Шаблоны карточек (QWeb) |
| `<t t-name="card">` | Шаблон одной карточки |
| `<field>` | Поле на карточке |
| `class` | CSS-классы Bootstrap для оформления |

Шаблон карточки называется `card` — так в Odoo 18 и 19. В старых материалах встречается `kanban-box` с другой разметкой.

```
  Draft            In Progress          Done
┌────────────┐   ┌────────────┐     ┌────────────┐
│ Logo Design│   │ Website    │     │ Online Shop│
│ XYZ GmbH   │   │ ABC GmbH   │     │ ABC GmbH   │
│ 10 h  600 €│   │ 40 h 2400 €│     │ 60 h 3600 €│
└────────────┘   └────────────┘     └────────────┘
```

Карточки можно перетаскивать между колонками: Odoo запишет в `state` новое значение.

Поля с вариантами показа задаются виджетами, например `widget="monetary"` для сумм.

## 3. Calendar View — календарь

```xml
<record id="view_freelancer_project_calendar" model="ir.ui.view">
    <field name="name">project.project.calendar.freelancer</field>
    <field name="model">project.project</field>
    <field name="arch" type="xml">
        <calendar
            date_start="date_start"
            date_stop="date"
            color="partner_id"
            mode="month"
            string="Projects">
            <field name="name"/>
            <field name="partner_id"/>
        </calendar>
    </field>
</record>
```

| Атрибут | Значение |
|---|---|
| `date_start` | Поле даты начала (обязательно) |
| `date_stop` | Поле даты окончания |
| `color` | Поле, по которому раскрашиваются записи |
| `mode` | Режим по умолчанию: `day`, `week`, `month`, `year` |

В `project.project` дата начала — `date_start`, дата окончания — `date` (урок 8).

## 4. Pivot View — сводная таблица

```xml
<record id="view_freelancer_project_pivot" model="ir.ui.view">
    <field name="name">project.project.pivot.freelancer</field>
    <field name="model">project.project</field>
    <field name="arch" type="xml">
        <pivot string="Project Analysis">
            <field name="partner_id" type="row"/>
            <field name="state" type="col"/>
            <field name="hours" type="measure"/>
            <field name="total_price" type="measure"/>
        </pivot>
    </field>
</record>
```

| `type` | Значение |
|---|---|
| `row` | Группировка по строкам |
| `col` | Группировка по колонкам |
| `measure` | Суммируемое числовое поле |

```
               Draft   In Progress   Done    Total
ABC GmbH          0         2400     3600     6000
XYZ GmbH        600            0        0      600
Total           600         2400     3600     6600
```

Пользователь может менять группировки и показатели прямо в интерфейсе.

**Важно:** группировать и суммировать можно только поля, которые хранятся в базе. Вычисляемые поля для Pivot и Graph должны иметь `store=True` (урок 7).

### Сравнение с 1С

Pivot View похожа на отчёт СКД с группировками по строкам и колонкам, только пользователь настраивает её сам прямо в списке данных.

## 5. Graph View — график

```xml
<record id="view_freelancer_project_graph" model="ir.ui.view">
    <field name="name">project.project.graph.freelancer</field>
    <field name="model">project.project</field>
    <field name="arch" type="xml">
        <graph string="Revenue by Customer" type="bar">
            <field name="partner_id"/>
            <field name="total_price" type="measure"/>
        </graph>
    </field>
</record>
```

| Атрибут | Значение |
|---|---|
| `type` | `bar` (столбцы), `line` (линия), `pie` (круговая) |
| поле без `type` | Группировка по оси |
| `type="measure"` | Показатель |

## 6. Группировки и фильтры в Search View

Чтобы пользователю было удобно анализировать данные, добавим в Search View группировки:

```xml
<search>
    <field name="name"/>
    <field name="partner_id"/>
    <filter name="in_progress" string="In Progress"
            domain="[('state', '=', 'in_progress')]"/>
    <separator/>
    <filter name="group_partner" string="Customer"
            context="{'group_by': 'partner_id'}"/>
    <filter name="group_state" string="Status"
            context="{'group_by': 'state'}"/>
</search>
```

- фильтр с `domain` ограничивает записи;
- фильтр с `context="{'group_by': ...}"` группирует записи;
- `<separator/>` разделяет группы фильтров: фильтры внутри одной группы объединяются через OR, разных групп — через AND.

Фильтр можно включить по умолчанию через контекст действия:

```xml
<field name="context">{'search_default_in_progress': 1}</field>
```

`search_default_<имя фильтра>` — включить фильтр при открытии.

## 7. Действие со всеми представлениями

```xml
<record id="action_freelancer_projects" model="ir.actions.act_window">
    <field name="name">Projects</field>
    <field name="res_model">project.project</field>
    <field name="view_mode">kanban,list,form,calendar,pivot,graph</field>
    <field name="search_view_id" ref="view_freelancer_project_search"/>
    <field name="context">{'search_default_in_progress': 1}</field>
</record>
```

Если у модели несколько представлений одного типа, Odoo берёт представление с наименьшим `priority`. Наше представление для стандартной модели `project.project` может конкурировать со стандартными. Чтобы действие открывало именно наши представления, их указывают явно через `view_ids`:

```xml
<field name="view_ids" eval="[
    Command.clear(),
    Command.create({'view_mode': 'kanban', 'view_id': ref('view_freelancer_project_kanban')}),
    Command.create({'view_mode': 'list', 'view_id': ref('view_freelancer_project_list')}),
    Command.create({'view_mode': 'form', 'view_id': ref('view_freelancer_project_form')}),
]"/>
```

Здесь `view_ids` — One2many на модель `ir.actions.act_window.view`, а команды `Command` работают так же, как в уроке 4.

## Что нужно запомнить

| Представление | Ключевые элементы |
|---|---|
| Kanban | `<kanban>`, `default_group_by`, `<t t-name="card">` |
| Calendar | `date_start`, `date_stop`, `color`, `mode` |
| Pivot | `type="row"`, `type="col"`, `type="measure"` |
| Graph | `type="bar/line/pie"`, `type="measure"` |
| Search View | `group_by` в контексте фильтра, `<separator/>` |
| Действие | `view_mode`, `search_default_*`, `view_ids` |

Для Pivot и Graph группируемые и суммируемые поля должны храниться в базе.
