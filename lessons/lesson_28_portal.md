# Урок 28. Портал клиента

Клиенту удобно самому смотреть, как идёт его проект, какие задачи выполнены и какие счета не оплачены, — без писем «пришлите, пожалуйста, статус». Для этого в Odoo есть Portal (портал): личный кабинет внешнего пользователя по адресу `/my`.

## 1. Что такое портальный пользователь

| Тип пользователя | Группа | Доступ |
|---|---|---|
| Internal User (сотрудник) | `base.group_user` | Веб-интерфейс Odoo |
| Portal User (клиент) | `base.group_portal` | Только портал `/my` |
| Public User (аноним) | `base.group_public` | Только публичные страницы |

Портальный пользователь связан с контактом клиента (`res.partner`). В Odoo Community портальные пользователи не требуют платной лицензии.

Клиенту доступ выдаётся из карточки контакта: Action → Grant portal access. Клиент получает письмо с приглашением и задаёт пароль.

## 2. Что уже есть в стандартном портале

| Модуль | Раздел портала |
|---|---|
| `portal` | Главная `/my`, профиль, документы |
| `project` | Проекты и задачи `/my/projects`, `/my/tasks` |
| `account` | Счета `/my/invoices` |
| `sale` | Предложения и заказы `/my/quotes`, `/my/orders` |
| `hr_timesheet` | Время в задачах портала |

Клиент видит только свои записи: стандартные Record Rules портала ограничивают доступ документами его компании или документами, к которым ему открыт доступ.

Проект можно открыть клиенту через Share: клиент становится подписчиком проекта (урок 16) и видит его на портале.

**Вывод:** для Freelancer ERP базовый портал не нужно писать — его нужно включить и настроить. Свой код нужен только для того, чего в стандарте нет.

## 3. Как устроен портал технически

```
/my — controller portal.CustomerPortal
      ▼
_prepare_home_portal_values() — счётчики документов
      ▼
шаблон portal.portal_my_home — плитки разделов
      ▼
/my/projects и др. — controllers модулей
      ▼
QWeb-шаблоны страниц (урок 23)
```

Портал — это контроллеры (урок 26) и QWeb-шаблоны. Расширяются они наследованием.

## 4. Расширение: свой раздел на главной портала

Допустим, мы хотим показать клиенту плитку «Project Summaries» со ссылкой на страницу сводок.

### Контроллер

```python
from odoo import http
from odoo.http import request
from odoo.addons.portal.controllers.portal import CustomerPortal


class FreelancerPortal(CustomerPortal):

    def _prepare_home_portal_values(self, counters):
        values = super()._prepare_home_portal_values(counters)
        if 'freelancer_project_count' in counters:
            partner = request.env.user.partner_id
            values['freelancer_project_count'] = request.env['project.project'].search_count([
                ('partner_id', 'child_of', partner.commercial_partner_id.id),
            ])
        return values

    @http.route('/my/freelancer/projects', type='http', auth='user', website=True)
    def portal_freelancer_projects(self, **kwargs):
        partner = request.env.user.partner_id
        projects = request.env['project.project'].search([
            ('partner_id', 'child_of', partner.commercial_partner_id.id),
        ])
        return request.render('freelancer_erp.portal_freelancer_projects', {
            'projects': projects,
            'page_name': 'freelancer_projects',
        })
```

1. Наследуем стандартный контроллер `CustomerPortal` и вызываем `super()` (урок 3).
2. `_prepare_home_portal_values()` добавляет наш счётчик. `counters` — список счётчиков, которые запрашивает страница.
3. `child_of` — оператор домена: контакт клиента и все контакты его компании.
4. `commercial_partner_id` — компания контакта: сотрудник клиента видит проекты своей компании.
5. Наш маршрут показывает список проектов.

### Плитка на главной портала

```xml
<template id="portal_my_home_freelancer"
          inherit_id="portal.portal_my_home"
          name="Freelancer Projects">
    <xpath expr="//div[hasclass('o_portal_docs')]" position="inside">
        <t t-call="portal.portal_docs_entry">
            <t t-set="title">Project Summaries</t>
            <t t-set="url" t-value="'/my/freelancer/projects'"/>
            <t t-set="placeholder_count" t-value="'freelancer_project_count'"/>
        </t>
    </xpath>
</template>
```

`portal.portal_docs_entry` — стандартный шаблон плитки. `placeholder_count` — имя счётчика из `_prepare_home_portal_values()`.

### Страница списка

```xml
<template id="portal_freelancer_projects">
    <t t-call="portal.portal_layout">
        <t t-call="portal.portal_table">
            <thead>
                <tr>
                    <th>Project</th>
                    <th class="text-end">Hours</th>
                    <th class="text-end">Amount Due</th>
                </tr>
            </thead>
            <tbody>
                <tr t-foreach="projects" t-as="project">
                    <td t-out="project.name"/>
                    <td class="text-end" t-out="project.hours"/>
                    <td class="text-end">
                        <span t-field="project.amount_due"
                              t-options="{'widget': 'monetary', 'display_currency': project.currency_id}"/>
                    </td>
                </tr>
            </tbody>
        </t>
    </t>
</template>
```

`portal.portal_layout` и `portal.portal_table` — стандартное оформление страниц портала.

## 5. Безопасность портала

Это главное в портальной разработке: клиент — внешний человек, и ошибка в доступе означает утечку данных другим клиентам.

**Правило 1. Данные ищутся с правами портального пользователя.** `request.env` работает с правами клиента, и стандартные Record Rules портала действуют. Если для наших полей или моделей нужны дополнительные права, их выдают группе `base.group_portal` явно.

**Правило 2. `sudo()` только после проверки доступа.** Иногда портальному пользователю не хватает прав на чтение связанных данных. Тогда сначала проверяют, что запись принадлежит клиенту, и только затем читают её с `sudo()`:

```python
project = request.env['project.project'].browse(project_id)
project.check_access('read')
project_sudo = project.sudo()
```

`check_access('read')` (Odoo 18+) проверяет и Access Rights, и Record Rules и выбрасывает ошибку доступа, если доступа нет.

**Правило 3. Не доверять ID из адреса.** Клиент может подставить в адрес `/my/freelancer/project/15` чужой ID. Проверка доступа обязательна для каждой записи.

**Правило 4. Показывать только то, что нужно клиенту.** Внутренние поля — себестоимость, прибыль, заметки — на портал не выводятся.

## 6. Доступ к документу по ссылке

У многих документов (счета, заказы) есть `portal.mixin`: он даёт ссылку с токеном доступа (`access_token`). Клиент может открыть документ по ссылке из письма даже без входа в систему. Именно так работают ссылки «View Invoice» в стандартных письмах (урок 24).

## 7. Зависимости

```python
'depends': ['portal', 'project', 'account'],
'data': [
    'views/portal_templates.xml',
],
```

`website=True` в маршруте и полноценное оформление портала требуют модуля `website`, если он установлен; без него портал работает в базовом оформлении.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `base.group_portal` | Портальные пользователи (клиенты) |
| `/my` | Главная портала |
| `CustomerPortal` | Стандартный контроллер портала |
| `_prepare_home_portal_values()` | Счётчики плиток |
| `portal.portal_my_home` | Шаблон главной |
| `portal.portal_docs_entry` | Плитка раздела |
| `portal.portal_layout`, `portal.portal_table` | Оформление страниц |
| `child_of` + `commercial_partner_id` | Записи компании клиента |
| `check_access()` перед `sudo()` | Безопасный доступ к чужим для прав данным |
| `portal.mixin`, `access_token` | Документ по ссылке |

Стандартный портал проектов и счетов сначала настраиваем, а свой код пишем только для недостающего.
