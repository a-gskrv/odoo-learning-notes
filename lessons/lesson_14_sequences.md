# Урок 14. Sequences — автоматическая нумерация

В уроке 6 при создании проекта мы записывали во внутренний код одинаковое значение `FR-NEW`. В реальной системе каждый документ получает уникальный номер: `FR-00001`, `FR-00002`. Так нумеруются счета, заказы, платежи. В Odoo для этого есть Sequences (последовательности) — модель `ir.sequence`.

## 1. Что такое Sequence

Sequence — счётчик с правилами форматирования номера: префикс, длина числовой части, суффикс, шаг, сброс по годам.

| Документ | Пример номера |
|---|---|
| Заказ на продажу | `S00042` |
| Счёт клиенту | `INV/2026/00017` |
| Наш проект | `FR-00001` |

### Сравнение с 1С

В 1С у документов и справочников есть автоматическая нумерация с префиксом и периодичностью. `ir.sequence` решает ту же задачу, но это отдельная запись, которую можно настраивать и использовать в любой модели.

## 2. Создание последовательности в XML

`data/sequence.xml`:

```xml
<odoo>
    <data noupdate="1">
        <record id="seq_freelancer_project" model="ir.sequence">
            <field name="name">Freelancer Project</field>
            <field name="code">freelancer.project</field>
            <field name="prefix">FR-</field>
            <field name="padding">5</field>
            <field name="number_next">1</field>
            <field name="number_increment">1</field>
            <field name="company_id" eval="False"/>
        </record>
    </data>
</odoo>
```

| Поле | Назначение |
|---|---|
| `name` | Название последовательности |
| `code` | Код, по которому её вызывают из Python |
| `prefix` | Префикс номера |
| `suffix` | Суффикс номера |
| `padding` | Длина числовой части с ведущими нулями |
| `number_next` | Следующее число |
| `number_increment` | Шаг |
| `company_id` | Компания; `False` — общая для всех компаний |

`noupdate="1"` здесь обязателен: счётчик меняется при каждом новом номере, и перезаписывать его при обновлении модуля нельзя (урок 13).

С `padding=5` номера будут `FR-00001`, `FR-00002` и так далее.

## 3. Получение следующего номера: `next_by_code()`

```python
code = self.env['ir.sequence'].next_by_code('freelancer.project')
# 'FR-00001'
```

Каждый вызов увеличивает счётчик. Номер выдаётся сразу, даже если запись потом не сохранится: тогда в нумерации появится пропуск.

## 4. Нумерация проектов при создании

Заменим `FR-NEW` из урока 6 на последовательность:

```python
from odoo import models, fields, api


class ProjectProject(models.Model):
    _inherit = 'project.project'

    internal_code = fields.Char(
        string='Internal Code',
        copy=False,
        readonly=True,
        default='New',
    )

    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            if vals.get('internal_code', 'New') == 'New':
                vals['internal_code'] = (
                    self.env['ir.sequence'].next_by_code('freelancer.project')
                    or 'New'
                )
        return super().create(vals_list)
```

1. `default='New'` — до сохранения пользователь видит «New».
2. При создании, если код не задан, берём следующий номер.
3. `or 'New'` — защита на случай, если последовательность не найдена: `next_by_code()` тогда вернёт `False`.
4. `copy=False` — при дублировании проекта номер не копируется, новый проект получит свой номер.

Не забудь подключить файл в манифесте:

```python
'data': [
    'data/sequence.xml',
    ...
],
```

## 5. Номер с годом

Префикс может содержать переменные даты:

```xml
<field name="prefix">FR/%(year)s/</field>
<field name="padding">4</field>
```

Номера: `FR/2026/0001`, `FR/2026/0002`.

| Переменная | Значение |
|---|---|
| `%(year)s` | Год, 4 цифры |
| `%(y)s` | Год, 2 цифры |
| `%(month)s` | Месяц |
| `%(day)s` | День |

Чтобы с началом нового года нумерация начиналась заново, используется флажок `use_date_range` (Use subsequences per date_range): Odoo заводит отдельный счётчик на каждый период.

```xml
<field name="use_date_range" eval="True"/>
```

## 6. Нумерация без пропусков: `implementation`

| `implementation` | Поведение |
|---|---|
| `standard` (по умолчанию) | Быстро, использует механизм PostgreSQL. Возможны пропуски номеров |
| `no_gap` | Без пропусков, но медленнее: блокирует запись последовательности до конца транзакции |

```xml
<field name="implementation">no_gap</field>
```

Для внутренних кодов проектов пропуски не страшны — подходит `standard`. Сплошная нумерация нужна, например, для бухгалтерских документов, но для счетов Odoo использует собственный механизм нумерации журнала, а не наш `ir.sequence`.

## 7. Где увидеть последовательности

В режиме разработчика: Settings → Technical → Sequences & Identifiers → Sequences. Там можно изменить префикс, следующий номер и другие параметры без изменения кода — именно поэтому запись создаётся с `noupdate="1"`.

## 8. Отображение номера в интерфейсе

Добавим номер в форму и список проектов через наследование представления (урок 9):

```xml
<record id="view_project_form_internal_code" model="ir.ui.view">
    <field name="name">project.project.form.internal.code</field>
    <field name="model">project.project</field>
    <field name="inherit_id" ref="project.edit_project"/>
    <field name="arch" type="xml">
        <xpath expr="//field[@name='name']" position="before">
            <field name="internal_code" readonly="1"/>
        </xpath>
    </field>
</record>
```

Чтобы номер участвовал в поиске, добавим его в Search View:

```xml
<field name="internal_code"/>
```

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `ir.sequence` | Модель последовательностей |
| `code` | Код вызова из Python |
| `prefix`, `suffix`, `padding` | Формат номера |
| `%(year)s` и другие | Переменные даты в префиксе |
| `use_date_range` | Отдельный счётчик на период |
| `implementation` | `standard` или `no_gap` |
| `next_by_code()` | Получить следующий номер |
| `noupdate="1"` | Не сбрасывать счётчик при обновлении модуля |
| `copy=False` | Не копировать номер при дублировании |
