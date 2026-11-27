# Урок 24. Email-шаблоны — `mail.template`

Документы нужно не только печатать, но и отправлять клиенту: сводку по проекту, напоминание об оплате, уведомление о завершении работ. Писать текст каждый раз вручную неудобно. В Odoo для этого есть шаблоны писем — модель `mail.template`.

## 1. Как работает отправка по шаблону

```
mail.template — шаблон: тема, текст, получатель, вложение
      ▼  рендеринг для конкретной записи
Письмо с данными проекта
      ▼
mail.mail — очередь исходящих писем
      ▼  плановое действие отправки
SMTP-сервер → клиент
```

Письмо также попадает в Chatter записи (урок 16): видно, что и когда отправлено клиенту.

## 2. Шаблон письма в XML

`data/mail_template.xml`:

```xml
<odoo>
    <data noupdate="1">
        <record id="mail_template_project_summary" model="mail.template">
            <field name="name">Freelancer: Project Summary</field>
            <field name="model_id" ref="project.model_project_project"/>
            <field name="subject">Project {{ object.name }} — summary</field>
            <field name="email_from">{{ (object.company_id.email_formatted or user.email_formatted) }}</field>
            <field name="partner_to">{{ object.partner_id.id }}</field>
            <field name="lang">{{ object.partner_id.lang }}</field>
            <field name="body_html" type="html">
                <div>
                    <p>Dear <t t-out="object.partner_id.name"/>,</p>
                    <p>
                        please find attached the summary of the project
                        <strong t-out="object.name"/>.
                    </p>
                    <p>
                        Total hours: <t t-out="object.hours"/><br/>
                        Total: <t t-out="format_amount(object.total_price, object.currency_id)"/>
                    </p>
                    <p>Best regards,<br/><t t-out="user.name"/></p>
                </div>
            </field>
            <field name="report_template_ids"
                   eval="[Command.link(ref('freelancer_erp.action_report_project_summary'))]"/>
            <field name="auto_delete" eval="True"/>
        </record>
    </data>
</odoo>
```

| Поле | Значение |
|---|---|
| `name` | Название шаблона |
| `model_id` | Модель записи, для которой пишется письмо |
| `subject` | Тема |
| `email_from` | Отправитель |
| `partner_to` | ID контактов-получателей |
| `email_to` | Адреса получателей (если получатель не контакт) |
| `lang` | Язык письма |
| `body_html` | Текст письма |
| `report_template_ids` | Отчёты, прикрепляемые как PDF (урок 23) |
| `auto_delete` | Удалить письмо из очереди после отправки |

`noupdate="1"` — пользователь может поправить текст шаблона в интерфейсе, и обновление модуля не перезапишет правки (урок 13).

## 3. Два синтаксиса подстановки

| Где | Синтаксис | Пример |
|---|---|---|
| `subject`, `email_from`, `partner_to`, `lang` | Inline-шаблон `{{ ... }}` | `{{ object.name }}` |
| `body_html` | QWeb (урок 23) | `<t t-out="object.name"/>` |

В шаблоне доступны переменные:

| Переменная | Значение |
|---|---|
| `object` | Запись, для которой отправляется письмо |
| `user` | Текущий пользователь |
| `ctx` | Контекст |
| `format_amount()` | Форматирование суммы с валютой |
| `format_date()` | Форматирование даты |

## 4. Отправка письма из кода

### Сразу отправить

```python
template = self.env.ref('freelancer_erp.mail_template_project_summary')
template.send_mail(project.id, force_send=True)
```

- `send_mail(res_id)` — создать письмо по шаблону для записи;
- `force_send=True` — отправить сразу, а не ждать планового действия очереди.

### Отправить и записать в Chatter

```python
project.message_post_with_source(
    template,
    subtype_xmlid='mail.mt_comment',
)
```

Письмо отправляется подписчикам записи и сохраняется в Chatter.

## 5. Отправка через окно редактирования

Пользователю обычно удобнее сначала посмотреть и поправить письмо. Для этого открывается стандартный Wizard `mail.compose.message` с шаблоном:

```python
def action_send_summary(self):
    self.ensure_one()
    template = self.env.ref('freelancer_erp.mail_template_project_summary')
    return {
        'type': 'ir.actions.act_window',
        'res_model': 'mail.compose.message',
        'view_mode': 'form',
        'target': 'new',
        'context': {
            'default_model': 'project.project',
            'default_res_ids': self.ids,
            'default_template_id': template.id,
            'default_composition_mode': 'comment',
        },
    }
```

Это тот же механизм Wizard и `default_` из урока 11. Так работает кнопка Send у стандартных счетов и заказов.

Кнопка в форме проекта:

```xml
<button name="action_send_summary"
        type="object"
        string="Send Summary"
        class="btn-primary"/>
```

## 6. Шаблон для напоминания об оплате

Шаблон можно сделать и для стандартной модели счёта:

```xml
<record id="mail_template_payment_reminder" model="mail.template">
    <field name="name">Freelancer: Payment Reminder</field>
    <field name="model_id" ref="account.model_account_move"/>
    <field name="subject">Payment reminder: {{ object.name }}</field>
    <field name="partner_to">{{ object.partner_id.id }}</field>
    <field name="body_html" type="html">
        <div>
            <p>Dear <t t-out="object.partner_id.name"/>,</p>
            <p>
                the invoice <strong t-out="object.name"/> of
                <t t-out="format_date(object.invoice_date)"/>
                is overdue. Amount due:
                <strong t-out="format_amount(object.amount_residual, object.currency_id)"/>.
            </p>
        </div>
    </field>
</record>
```

Вместе с плановым действием (урок 22) это даёт автоматические напоминания: cron находит просроченные счета и отправляет каждому письмо по шаблону.

## 7. Исходящая почта

Письма отправляются, если настроен исходящий почтовый сервер: Settings → Technical → Email → Outgoing Mail Servers. Без него письма остаются в очереди `mail.mail` со статусом ошибки.

При разработке письма лучше не отправлять настоящим клиентам. Для этого используют тестовый SMTP-сервер (например, MailHog или Mailpit в Docker), который перехватывает письма и показывает их в браузере.

Очередь писем: Settings → Technical → Email → Emails. Там видны статус и ошибки отправки.

## 8. Перевод шаблонов

Если `lang` задан как язык клиента, Odoo отрендерит письмо на этом языке, если у шаблона есть перевод. Перевод текстов шаблона выполняется так же, как перевод интерфейса (урок 30).

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `mail.template` | Шаблон письма |
| `{{ ... }}` | Подстановка в теме и адресах |
| QWeb в `body_html` | Текст письма |
| `object`, `user` | Запись и текущий пользователь в шаблоне |
| `report_template_ids` | PDF-вложения из отчётов |
| `send_mail()` | Отправка по шаблону |
| `message_post_with_source()` | Отправка с записью в Chatter |
| `mail.compose.message` | Окно редактирования письма перед отправкой |
| `mail.mail` | Очередь исходящих писем |
| Outgoing Mail Server | Настройка SMTP |
