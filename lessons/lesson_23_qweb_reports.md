# Урок 23. QWeb-отчёты — PDF-документы

Фрилансеру нужно отправлять клиенту документы: отчёт о проделанной работе, сводку по проекту, акт. Счета в Odoo уже печатаются стандартным отчётом. Научимся делать собственные печатные формы — QWeb-отчёты.

## 1. Как устроен отчёт

```
Кнопка Print → «Project Summary»
      ▼
ir.actions.report — действие отчёта
      ▼
QWeb-шаблон — HTML-разметка с данными записи
      ▼
wkhtmltopdf — превращает HTML в PDF
      ▼
PDF-файл
```

**QWeb** — язык шаблонов Odoo на основе XML. Он используется в отчётах, письмах (урок 24), на портале (урок 28) и в веб-интерфейсе.

Для PDF на сервере должна быть установлена утилита `wkhtmltopdf` подходящей версии. Без неё Odoo покажет отчёт только в HTML.

### Сравнение с 1С

Это аналог печатной формы: макет плюс код заполнения. В Odoo макет и данные объединены в одном QWeb-шаблоне.

## 2. Действие отчёта `ir.actions.report`

`report/project_report.xml`:

```xml
<odoo>
    <record id="action_report_project_summary" model="ir.actions.report">
        <field name="name">Project Summary</field>
        <field name="model">project.project</field>
        <field name="report_type">qweb-pdf</field>
        <field name="report_name">freelancer_erp.report_project_summary</field>
        <field name="report_file">freelancer_erp.report_project_summary</field>
        <field name="print_report_name">'Project - %s' % object.name</field>
        <field name="binding_model_id" ref="project.model_project_project"/>
        <field name="binding_type">report</field>
    </record>
</odoo>
```

| Поле | Значение |
|---|---|
| `name` | Название в меню Print |
| `model` | Модель, для которой печатается отчёт |
| `report_type` | `qweb-pdf` — PDF, `qweb-html` — HTML |
| `report_name` | External ID QWeb-шаблона |
| `print_report_name` | Python-выражение для имени файла |
| `binding_model_id` | В какой модели показать отчёт в меню Print |
| `binding_type` | `report` — пункт меню Print |

## 3. QWeb-шаблон

```xml
<odoo>
    <template id="report_project_summary">
        <t t-call="web.html_container">
            <t t-foreach="docs" t-as="project">
                <t t-call="web.external_layout">
                    <div class="page">
                        <h2>Project: <span t-field="project.name"/></h2>

                        <p>
                            <strong>Customer:</strong>
                            <span t-field="project.partner_id"/>
                        </p>

                        <table class="table table-sm">
                            <thead>
                                <tr>
                                    <th>Date</th>
                                    <th>Description</th>
                                    <th class="text-end">Hours</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr t-foreach="project.timesheet_ids" t-as="line">
                                    <td><span t-field="line.date"/></td>
                                    <td><span t-field="line.name"/></td>
                                    <td class="text-end"><span t-field="line.unit_amount"/></td>
                                </tr>
                            </tbody>
                        </table>

                        <p class="text-end">
                            <strong>Total hours: </strong>
                            <span t-field="project.hours"/>
                        </p>
                        <p class="text-end">
                            <strong>Total: </strong>
                            <span t-field="project.total_price"
                                  t-options="{'widget': 'monetary', 'display_currency': project.currency_id}"/>
                        </p>
                    </div>
                </t>
            </t>
        </t>
    </template>
</odoo>
```

`<template id="...">` — сокращённая запись представления типа QWeb (урок 13).

### Обязательная структура

| Элемент | Назначение |
|---|---|
| `web.html_container` | HTML-обёртка документа |
| `docs` | Записи, для которых печатается отчёт |
| `t-foreach="docs"` | Отдельная страница для каждой записи |
| `web.external_layout` | Шапка и подвал компании: логотип, адрес, реквизиты |
| `<div class="page">` | Содержимое страницы |

Можно выбрать несколько проектов в списке и напечатать отчёт сразу для всех: `docs` будет содержать все выбранные записи.

## 4. Основные директивы QWeb

| Директива | Назначение | Пример |
|---|---|---|
| `t-field` | Вывести поле записи с форматированием по типу | `<span t-field="project.date_start"/>` |
| `t-out` | Вывести значение выражения | `<span t-out="len(project.task_ids)"/>` |
| `t-foreach` / `t-as` | Цикл | `<tr t-foreach="lines" t-as="line">` |
| `t-if` / `t-elif` / `t-else` | Условие | `<p t-if="project.state == 'done'">Done</p>` |
| `t-set` / `t-value` | Переменная | `<t t-set="total" t-value="0"/>` |
| `t-call` | Вставить другой шаблон | `<t t-call="web.external_layout">` |
| `t-att-<атрибут>` | Динамический атрибут | `<td t-att-class="'text-danger' if x &lt; 0 else ''"/>` |
| `t-options` | Параметры форматирования | `{'widget': 'monetary', ...}` |

`t-field` знает тип поля: даты выводятся в формате пользователя, суммы — с валютой, Many2one — именем записи. Для простых значений — `t-out`. Устаревшая директива `t-esc` в новом коде не используется.

`t-out` экранирует HTML: текст клиента не сможет «сломать» разметку или внедрить скрипт.

## 5. Шаблон и действие в одном модуле

```
freelancer_erp/
├── report/
│   ├── project_report.xml          ← ir.actions.report
│   └── project_report_templates.xml ← QWeb-шаблон
└── __manifest__.py
```

```python
'depends': ['project', 'hr_timesheet', 'web'],
'data': [
    'report/project_report_templates.xml',
    'report/project_report.xml',
],
```

## 6. Печать из кода

Кнопка в форме, которая печатает отчёт:

```python
def action_print_summary(self):
    return self.env.ref(
        'freelancer_erp.action_report_project_summary'
    ).report_action(self)
```

Получить PDF как данные (например, чтобы прикрепить к письму):

```python
pdf_content, content_type = self.env['ir.actions.report']._render_qweb_pdf(
    'freelancer_erp.action_report_project_summary',
    res_ids=project.ids,
)
```

В уроке 24 отчёт прикрепляется к письму автоматически через шаблон письма.

## 7. Дополнительные данные: модель отчёта

Если в шаблоне нужны данные, которых нет в полях записи, создаётся абстрактная модель отчёта с методом `_get_report_values`:

```python
from odoo import models, api


class ReportProjectSummary(models.AbstractModel):
    _name = 'report.freelancer_erp.report_project_summary'
    _description = 'Project Summary Report'

    @api.model
    def _get_report_values(self, docids, data=None):
        projects = self.env['project.project'].browse(docids)
        return {
            'docs': projects,
            'hours_by_task': {
                project.id: {
                    task.name: sum(task.timesheet_ids.mapped('unit_amount'))
                    for task in project.task_ids
                }
                for project in projects
            },
        }
```

- `_name` должен быть `report.` + `report_name` отчёта;
- `models.AbstractModel` — модель без таблицы в базе;
- возвращаемый словарь становится переменными шаблона.

В шаблоне:

```xml
<t t-foreach="hours_by_task[project.id].items()" t-as="item">
    <p><t t-out="item[0]"/>: <t t-out="item[1]"/> h</p>
</t>
```

## 8. Наследование отчётов

Стандартные отчёты расширяются так же, как представления (урок 9). Например, добавим номер проекта в печатную форму счёта:

```xml
<template id="report_invoice_document_freelancer"
          inherit_id="account.report_invoice_document">
    <xpath expr="//div[@id='informations']" position="inside">
        <div t-if="o.freelancer_project_id" class="col">
            <strong>Project:</strong>
            <p t-field="o.freelancer_project_id.internal_code"/>
        </div>
    </xpath>
</template>
```

Перед изменением стандартного шаблона найди нужный элемент в его исходном коде: XPath должен точно указывать на существующий узел.

## 9. Отладка отчётов

- Временно поставь `report_type = qweb-html`: отчёт откроется в браузере, и разметку легко проверить.
- В режиме разработчика шаблоны видны в Settings → Technical → User Interface → Views.
- Если PDF не формируется, проверь установку и версию `wkhtmltopdf` и лог сервера.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| QWeb | Язык шаблонов Odoo |
| `ir.actions.report` | Действие отчёта |
| `qweb-pdf` / `qweb-html` | Тип вывода |
| `binding_model_id` | Показ в меню Print |
| `web.html_container`, `web.external_layout` | Обёртка и фирменная шапка |
| `docs` | Печатаемые записи |
| `t-field`, `t-out`, `t-foreach`, `t-if`, `t-set`, `t-call` | Основные директивы |
| `report_action()` | Печать из кода |
| `report.<report_name>` | Модель отчёта с дополнительными данными |
| `wkhtmltopdf` | Конвертер HTML в PDF на сервере |
