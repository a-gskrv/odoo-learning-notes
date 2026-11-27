# Урок 32. Тестирование модулей

Мы написали много логики: вычисление стоимости и прибыли, проверки часов, запрет удаления, создание счетов. Каждое изменение может незаметно сломать что-то из этого. Автоматические тесты проверяют поведение модуля за минуты и показывают, что сломалось. Для портфолио Odoo-разработчика тесты обязательны.

## 1. Виды тестов в Odoo

| Класс | Что тестирует | Скорость |
|---|---|---|
| `TransactionCase` | Модели и бизнес-логику через ORM | Быстро |
| `Form` (помощник) | Поведение формы: onchange, значения по умолчанию | Быстро |
| `HttpCase` | Контроллеры и интерфейс в браузере (tours) | Медленно |

Основная масса тестов модуля — `TransactionCase`.

### Сравнение с Django

| Django | Odoo |
|---|---|
| `django.test.TestCase` | `odoo.tests.TransactionCase` |
| Тестовая база создаётся и удаляется | Тесты идут в существующей базе, изменения откатываются |
| `manage.py test app` | `odoo-bin ... --test-tags /freelancer_erp` |

## 2. Структура тестов

```
freelancer_erp/
├── tests/
│   ├── __init__.py
│   ├── test_project.py
│   └── test_invoice.py
└── ...
```

`tests/__init__.py`:

```python
from . import test_project
from . import test_invoice
```

Папку `tests` не нужно импортировать в корневом `__init__.py` и не нужно указывать в манифесте: Odoo находит её сама.

Имена файлов начинаются с `test_`, методы тестов — тоже с `test_`.

## 3. Первый тест

`tests/test_project.py`:

```python
from odoo.exceptions import ValidationError
from odoo.tests import TransactionCase, tagged


@tagged('post_install', '-at_install')
class TestFreelancerProject(TransactionCase):

    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.partner = cls.env['res.partner'].create({
            'name': 'ABC GmbH',
        })
        cls.project = cls.env['project.project'].create({
            'name': 'Website Development',
            'partner_id': cls.partner.id,
            'hourly_rate': 60,
        })

    def test_total_price(self):
        self.project.write({'hours': 40})
        self.assertEqual(self.project.total_price, 2400)

    def test_profit(self):
        self.project.write({'hours': 40, 'expenses': 350})
        self.assertEqual(self.project.profit, 2050)

    def test_negative_hours_forbidden(self):
        with self.assertRaises(ValidationError):
            self.project.write({'hours': -10})
```

| Элемент | Значение |
|---|---|
| `TransactionCase` | Каждый тест выполняется в транзакции, которая откатывается |
| `setUpClass` | Общие данные для всех тестов класса, создаются один раз |
| `cls.env` | Окружение тестов, от имени администратора |
| `assertEqual` | Проверка равенства |
| `assertRaises` | Проверка, что код выбрасывает исключение |
| `@tagged` | Когда запускать тест |

Тесты в одном классе не влияют друг на друга: после каждого теста изменения откатываются.

В примере `hours` и `expenses` записываются напрямую, как в модели урока 7. Если в модуле они вычисляются из записей времени и расходов (уроки 17 и 18), тест создаёт записи `account.analytic.line` и `hr.expense`, а не пишет значения в поля.

## 4. Теги: когда запускать тест

| Тег | Значение |
|---|---|
| `at_install` | Сразу после установки модуля (по умолчанию) |
| `post_install` | После установки всех модулей |
| `-at_install` | Убрать тег по умолчанию |
| свой тег, например `freelancer` | Для выборочного запуска |

`@tagged('post_install', '-at_install')` — стандартная практика: тест запускается, когда установлены все модули и их данные, в том числе бухгалтерия.

## 5. Запуск тестов

```
./odoo-bin -c odoo.conf -d test_freelancer -i freelancer_erp \
    --test-tags /freelancer_erp --stop-after-init
```

| Параметр | Значение |
|---|---|
| `-d test_freelancer` | Отдельная база для тестов |
| `-i freelancer_erp` | Установить модуль (для уже установленного — `-u`) |
| `--test-tags /freelancer_erp` | Запустить тесты только нашего модуля |
| `--stop-after-init` | Остановить сервер после тестов |

Выборочный запуск:

```
--test-tags /freelancer_erp:TestFreelancerProject
--test-tags /freelancer_erp:TestFreelancerProject.test_profit
```

Результат — в логе: `Ran 3 tests ... OK` или подробности ошибки (`FAIL` / `ERROR`).

Тесты никогда не запускают на рабочей базе клиента.

## 6. Тесты прав доступа

Права проверяются от имени конкретного пользователя через `with_user()`:

```python
from odoo.exceptions import AccessError
from odoo.tests import TransactionCase, tagged, new_test_user


@tagged('post_install', '-at_install')
class TestFreelancerSecurity(TransactionCase):

    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.user = new_test_user(
            cls.env,
            login='freelancer_user',
            groups='base.group_user,freelancer_erp.group_freelancer_user',
        )
        cls.other_user = new_test_user(
            cls.env,
            login='other_user',
            groups='base.group_user,freelancer_erp.group_freelancer_user',
        )
        cls.project = cls.env['project.project'].create({
            'name': 'Other Project',
            'user_id': cls.other_user.id,
        })

    def test_user_cannot_delete_project(self):
        with self.assertRaises(AccessError):
            self.project.with_user(self.user).unlink()

    def test_user_does_not_see_foreign_project(self):
        projects = self.env['project.project'].with_user(self.user).search([
            ('id', '=', self.project.id),
        ])
        self.assertFalse(projects)
```

- `new_test_user()` — помощник для создания тестового пользователя с группами;
- `with_user()` — выполнить операцию от имени пользователя;
- проверяем Access Rights (удаление запрещено) и Record Rules (чужой проект не виден) из урока 12.

## 7. Тест формы: `Form`

`onchange` (урок 7) срабатывает только в интерфейсе. Чтобы проверить его, используется помощник `Form`, который имитирует работу формы:

```python
from odoo.tests import Form


def test_expense_onchange_project(self):
    with Form(self.env['hr.expense']) as expense_form:
        expense_form.name = 'Train ticket'
        expense_form.product_id = self.travel_product
        expense_form.freelancer_project_id = self.project
        expense_form.total_amount_currency = 89
    expense = expense_form.save()
    self.assertEqual(
        expense.analytic_distribution,
        {str(self.project.account_id.id): 100},
    )
```

`Form` вызывает onchange так же, как браузер, и проверяет обязательные поля и видимость.

## 8. Тест создания счёта

```python
def test_create_invoice(self):
    self.project.write({'hours': 10})
    action = self.project.action_create_invoice()
    invoice = self.env['account.move'].browse(action['res_id'])

    self.assertEqual(invoice.move_type, 'out_invoice')
    self.assertEqual(invoice.partner_id, self.partner)
    self.assertEqual(invoice.amount_untaxed, 600)
    self.assertEqual(invoice.freelancer_project_id, self.project)
```

Для тестов, связанных с бухгалтерией, в базе должна быть настроенная компания с планом счетов. В модуле `account` есть базовый класс `AccountTestInvoicingCommon` (`odoo.addons.account.tests.common`), который готовит компанию, журналы и налоги для тестов.

## 9. Что тестировать

| Тестировать | Пример |
|---|---|
| Вычисляемые поля | `total_price`, `profit`, `hours` |
| Ограничения | Отрицательные часы, даты |
| Переопределённые ORM-методы | Нумерация при `create()`, запрет `unlink()` |
| Методы кнопок | `action_create_invoice()` |
| Права доступа | Видимость чужих проектов, запрет удаления |
| Плановые действия | `_cron_remind_overdue_invoices()` создаёт активности без дублей |

Стандартную логику Odoo (что счёт считает налог) тестировать не нужно — она уже протестирована. Тестируется наш код.

## 10. Хороший тест

- Проверяет одно поведение, и имя об этом говорит: `test_negative_hours_forbidden`.
- Не зависит от других тестов и порядка запуска.
- Не зависит от демо-данных: всё нужное создаёт сам (в Odoo 19 демо-данные по умолчанию не загружаются, урок 13).
- Падает, если поведение сломать.

Тесты запускаются автоматически при каждом изменении кода в CI (урок 34).

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `TransactionCase` | Тесты моделей с откатом транзакции |
| `setUpClass` | Общие тестовые данные |
| `@tagged('post_install', '-at_install')` | Запуск после установки всех модулей |
| `assertEqual`, `assertRaises` | Проверки |
| `new_test_user()`, `with_user()` | Тесты прав доступа |
| `Form` | Тест поведения формы и onchange |
| `--test-tags /freelancer_erp` | Запуск тестов модуля |
| `--stop-after-init` | Остановка сервера после тестов |
| `HttpCase` | Тесты в браузере |
