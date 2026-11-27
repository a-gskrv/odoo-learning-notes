# Урок 25. Настройки модуля — `res.config.settings`

В нашем модуле есть значения, которые разумно не зашивать в код: ставка часа по умолчанию, через сколько дней напоминать об оплате, нужно ли автоматически создавать активность при завершении проекта. Их должен настраивать администратор в стандартном разделе Settings.

## 1. Где хранятся настройки

| Способ | Где хранится | Пример |
|---|---|---|
| `config_parameter` | Системный параметр `ir.config_parameter` (ключ — значение) | Ставка по умолчанию |
| `related` на компанию | Поле модели `res.company` | Настройка, разная для каждой компании |
| `group_*` | Членство в группе | Включить функцию для всех пользователей |
| `module_*` | Установка модуля | Галочка «Timesheets» ставит модуль |

Сама модель `res.config.settings` — временная (TransientModel, урок 11): форма настроек открывается, значения записываются в постоянное хранилище, а запись настроек удаляется.

### Сравнение с 1С

Похоже на константы и форму «Настройки» подсистемы: значения задаются в одном месте и используются по всей программе.

## 2. Добавление настроек

```python
from odoo import models, fields


class ResConfigSettings(models.TransientModel):
    _inherit = 'res.config.settings'

    freelancer_default_hourly_rate = fields.Float(
        string='Default Hourly Rate',
        config_parameter='freelancer_erp.default_hourly_rate',
        default=60.0,
    )
    freelancer_reminder_days = fields.Integer(
        string='Payment Reminder After (days)',
        config_parameter='freelancer_erp.reminder_days',
        default=3,
    )
    freelancer_auto_activity = fields.Boolean(
        string='Create Activity When Project Is Done',
        config_parameter='freelancer_erp.auto_activity',
    )
```

- `_inherit = 'res.config.settings'` — расширяем стандартную форму настроек (урок 3);
- `config_parameter` — ключ в `ir.config_parameter`, по соглашению с префиксом имени модуля.

### Настройка компании

Если значение должно отличаться для каждой компании, добавляем поле в `res.company` и связываем его:

```python
class ResCompany(models.Model):
    _inherit = 'res.company'

    freelancer_invoice_note = fields.Text(string='Invoice Note')


class ResConfigSettings(models.TransientModel):
    _inherit = 'res.config.settings'

    freelancer_invoice_note = fields.Text(
        related='company_id.freelancer_invoice_note',
        readonly=False,
    )
```

`readonly=False` обязателен: Related Field по умолчанию только для чтения (урок 7), а настройку нужно менять.

## 3. Представление настроек

В Odoo 17–19 форма настроек использует элементы `app`, `block` и `setting`:

```xml
<odoo>
    <record id="res_config_settings_view_form_freelancer" model="ir.ui.view">
        <field name="name">res.config.settings.view.form.freelancer</field>
        <field name="model">res.config.settings</field>
        <field name="inherit_id" ref="base.res_config_settings_view_form"/>
        <field name="arch" type="xml">
            <xpath expr="//form" position="inside">
                <app string="Freelancer ERP" name="freelancer_erp">
                    <block title="Projects">
                        <setting string="Default Hourly Rate"
                                 help="Rate used for new projects">
                            <field name="freelancer_default_hourly_rate"/>
                        </setting>
                        <setting help="Create a 'Final invoice' activity when a project is done">
                            <field name="freelancer_auto_activity"/>
                        </setting>
                    </block>
                    <block title="Invoicing">
                        <setting string="Payment Reminder">
                            <field name="freelancer_reminder_days"/>
                        </setting>
                        <setting string="Invoice Note">
                            <field name="freelancer_invoice_note"/>
                        </setting>
                    </block>
                </app>
            </xpath>
        </field>
    </record>
</odoo>
```

| Элемент | Назначение |
|---|---|
| `<app>` | Раздел приложения в левой колонке настроек |
| `<block>` | Группа настроек с заголовком |
| `<setting>` | Одна настройка с подписью и подсказкой |

Для Boolean-поля `<setting>` отображается с галочкой слева.

## 4. Действие и меню настроек

Чтобы настройки открывались из меню нашего приложения:

```xml
<record id="action_freelancer_config_settings" model="ir.actions.act_window">
    <field name="name">Settings</field>
    <field name="res_model">res.config.settings</field>
    <field name="view_mode">form</field>
    <field name="target">inline</field>
    <field name="context">{'module': 'freelancer_erp'}</field>
</record>

<menuitem id="menu_freelancer_config"
          name="Configuration"
          parent="menu_freelancer_root"
          sequence="100"/>

<menuitem id="menu_freelancer_settings"
          name="Settings"
          parent="menu_freelancer_config"
          action="action_freelancer_config_settings"
          sequence="10"/>
```

- `target = inline` — форма настроек открывается на весь экран;
- `{'module': 'freelancer_erp'}` — сразу открыть раздел нашего модуля.

Меню настроек обычно доступно только администраторам — добавь `groups="base.group_system"` в `menuitem`.

## 5. Чтение настроек в коде

```python
def _get_default_hourly_rate(self):
    value = self.env['ir.config_parameter'].sudo().get_param(
        'freelancer_erp.default_hourly_rate',
        default='60.0',
    )
    return float(value)
```

- `ir.config_parameter` хранит значения строками, поэтому нужно приводить тип;
- `sudo()` нужен, потому что у обычных пользователей нет доступа к системным параметрам (урок 5). Здесь это оправдано: мы только читаем одно известное значение.

Использование как значения по умолчанию:

```python
class ProjectProject(models.Model):
    _inherit = 'project.project'

    hourly_rate = fields.Monetary(
        string='Hourly Rate',
        currency_field='currency_id',
        default=lambda self: self._get_default_hourly_rate(),
    )
```

Логический параметр:

```python
auto_activity = self.env['ir.config_parameter'].sudo().get_param(
    'freelancer_erp.auto_activity'
)
if auto_activity:
    ...
```

Значение компании читается напрямую:

```python
note = self.env.company.freelancer_invoice_note
```

## 6. Системные параметры в интерфейсе

В режиме разработчика: Settings → Technical → Parameters → System Parameters. Там видны все ключи `ir.config_parameter`, в том числе наши. Менять их там можно, но для пользователя правильный путь — форма Settings.

## 7. Значения по умолчанию через data-файл

Начальное значение параметра можно задать при установке модуля:

```xml
<odoo>
    <data noupdate="1">
        <record id="config_default_hourly_rate" model="ir.config_parameter">
            <field name="key">freelancer_erp.default_hourly_rate</field>
            <field name="value">60.0</field>
        </record>
    </data>
</odoo>
```

`noupdate="1"` — значение, изменённое администратором, не перезапишется при обновлении модуля (урок 13).

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `res.config.settings` | Временная модель формы настроек |
| `config_parameter=` | Хранить значение в `ir.config_parameter` |
| `related='company_id.…'`, `readonly=False` | Настройка компании |
| `base.res_config_settings_view_form` | Представление, которое расширяем |
| `<app>`, `<block>`, `<setting>` | Структура формы настроек |
| `get_param()` | Чтение параметра, значение — строка |
| `sudo()` | Нужен для чтения системных параметров |
| `target=inline`, `{'module': ...}` | Открыть раздел настроек модуля |
