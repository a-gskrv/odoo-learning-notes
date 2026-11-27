# Урок 34. Качество кода — стиль OCA, pre-commit и CI

Работающий модуль — это ещё не модуль для портфолио. Работодатель или клиент смотрит, как он написан: структура, стиль, тесты, документация. В мире Odoo стандарт качества задаёт OCA (Odoo Community Association) — сообщество, которое поддерживает сотни открытых модулей.

## 1. Что такое OCA

OCA — некоммерческое сообщество разработчиков и компаний-партнёров Odoo. Оно поддерживает репозитории модулей на GitHub (например, `OCA/project`, `OCA/timesheet`, `OCA/account-invoicing`) и общие правила разработки.

Зачем это нам:

- перед разработкой своего модуля стоит проверить, нет ли готового модуля OCA;
- правила OCA — общепринятый стандарт, по которому оценивают качество кода;
- код модулей OCA — хороший учебный материал.

## 2. Основные правила OCA

### Структура модуля

```
freelancer_erp/
├── __init__.py
├── __manifest__.py
├── README.rst
├── readme/
│   ├── DESCRIPTION.md
│   ├── USAGE.md
│   └── CONTRIBUTORS.md
├── data/
├── demo/
├── i18n/
├── models/
│   ├── __init__.py
│   ├── project_project.py
│   ├── res_partner.py
│   └── account_move.py
├── report/
├── security/
├── static/
│   └── description/
│       └── icon.png
├── tests/
├── views/
│   ├── project_project_views.xml
│   └── res_partner_views.xml
└── wizard/
```

- один файл Python — одна модель, имя файла по имени модели: `project.project` → `project_project.py`;
- XML-представления — в файлах `<модель>_views.xml`;
- описание модуля — в папке `readme/`, из неё генерируется `README.rst`.

### Манифест

```python
{
    'name': 'Freelancer ERP',
    'summary': 'Project, time and invoice management for freelancers',
    'version': '19.0.1.0.0',
    'category': 'Services/Project',
    'website': 'https://github.com/<account>/<repository>',
    'author': 'Albert, Odoo Community Association (OCA)',
    'license': 'AGPL-3',
    'depends': ['sale_timesheet', 'hr_expense'],
    'data': [...],
    'installable': True,
}
```

Версия `19.0.1.0.0`: первые две цифры — версия Odoo, затем `major.minor.patch` модуля. Для модулей OCA обычно используется лицензия AGPL-3 или LGPL-3, и в авторах указывается OCA. Для собственного репозитория указывается свой автор и выбранная лицензия.

### Код

| Правило | Пример |
|---|---|
| Стиль Python — PEP 8 | Проверяется автоматически |
| Имена методов по назначению | `_compute_*`, `_check_*`, `_onchange_*`, `action_*`, `_cron_*` |
| Порядок в классе | Атрибуты `_name`/`_inherit` → поля → compute/onchange/constrains → CRUD → действия → прочие методы |
| Строки для пользователя переводимые | `self.env._(...)` (урок 30) |
| Без `print()` | Используется `logging` |
| Без `cr.commit()` | Транзакциями управляет Odoo (урок 6) |
| Без лишнего `sudo()` | Урок 5 |

Логирование вместо `print`:

```python
import logging

_logger = logging.getLogger(__name__)

_logger.info('Created %s overdue activities', count)
```

## 3. pre-commit — проверки перед каждым коммитом

pre-commit — инструмент, который перед каждым `git commit` запускает набор проверок и автоматических исправлений. Если проверка не прошла, коммит не создаётся.

Что проверяется в репозиториях OCA:

| Инструмент | Что делает |
|---|---|
| `ruff` | Проверка и форматирование Python |
| `pylint-odoo` | Правила, специфичные для Odoo: манифест, переводы, SQL-инъекции, устаревшие API |
| `prettier` | Форматирование XML, JS, YAML |
| `eslint` | Проверка JavaScript |
| `oca-gen-addon-readme` | Генерация `README.rst` из папки `readme/` |
| проверки XML | Синтаксис и дубли External ID |

### Шаблон репозитория OCA

Конфигурацию не пишут с нуля. OCA поддерживает шаблон репозитория `oca-addons-repo-template`, который разворачивается инструментом `copier`:

```
pip install copier
copier copy gh:OCA/oca-addons-repo-template freelancer-erp
```

Шаблон спрашивает версию Odoo, название репозитория и лицензию и создаёт:

- `.pre-commit-config.yaml` — список проверок;
- настройки `ruff`, `pylint-odoo`, `prettier`, `eslint`;
- `.github/workflows/` — CI для GitHub Actions;
- служебные файлы репозитория.

### Работа с pre-commit

```
pip install pre-commit
pre-commit install          # подключить к git
pre-commit run --all-files  # проверить весь репозиторий
```

После `pre-commit install` проверки запускаются автоматически при каждом коммите. Многие ошибки форматирования исправляются сами: нужно только заново добавить файлы в коммит.

## 4. CI — автоматическая проверка в GitHub Actions

CI (Continuous Integration — непрерывная интеграция) — автоматический запуск проверок и тестов на сервере при каждом push и pull request.

Шаблон OCA создаёт два workflow:

| Workflow | Что делает |
|---|---|
| `pre-commit.yml` | Запускает все проверки pre-commit |
| `test.yml` | Поднимает PostgreSQL и Odoo нужной версии, устанавливает модули и запускает их тесты (урок 32) |

Результат виден в pull request: зелёная галочка — проверки прошли, красный крестик — что-то сломано, и по ссылке открывается лог.

Упрощённая структура workflow проверок:

```yaml
name: pre-commit

on:
  pull_request:
  push:

jobs:
  pre-commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install pre-commit
      - run: pre-commit run --all-files --show-diff-on-failure
```

Workflow тестов сложнее: ему нужен сервис PostgreSQL и исходники Odoo. Его лучше взять из шаблона OCA, чем писать вручную.

## 5. Git: ветки и коммиты

| Правило | Пример |
|---|---|
| Ветка на версию Odoo | `19.0`, позже `20.0` |
| Ветки задач от основной | `19.0-add-invoice-wizard` |
| Сообщение коммита OCA | `[ADD] freelancer_erp: invoice wizard` |

Префиксы сообщений коммитов OCA:

| Префикс | Значение |
|---|---|
| `[ADD]` | Новый модуль |
| `[IMP]` | Улучшение |
| `[FIX]` | Исправление ошибки |
| `[REF]` | Рефакторинг |
| `[MIG]` | Миграция на новую версию (урок 35) |
| `[I18N]` | Переводы |

## 6. README для портфолио

README — первое, что видят на GitHub. В папке `readme/`:

| Файл | Содержание |
|---|---|
| `DESCRIPTION.md` | Что делает модуль и зачем |
| `CONFIGURE.md` | Что настроить после установки |
| `USAGE.md` | Как пользоваться, со скриншотами |
| `CONTRIBUTORS.md` | Авторы |

Для портфолио стоит добавить в README репозитория: схему процесса (клиент → проект → время → счёт), список зависимостей и способ запуска тестов.

## 7. Чек-лист качества модуля

| Проверка | Урок |
|---|---|
| Стандартные модели расширяются, а не дублируются | 3, 21 |
| Права доступа описаны для всех своих моделей | 12 |
| Проверки данных на сервере, а не только в интерфейсе | 8 |
| Нет запросов в цикле | 31 |
| Строки переводимы | 30 |
| Тесты на свою логику | 32 |
| pre-commit проходит без ошибок | 34 |
| CI зелёный | 34 |
| README описывает модуль | 34 |

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| OCA | Сообщество и стандарт качества модулей Odoo |
| Версия `19.0.x.y.z` | Версия Odoo + версия модуля |
| Один файл — одна модель | Структура `models/` |
| `oca-addons-repo-template` + `copier` | Готовая конфигурация репозитория |
| `pre-commit` | Проверки перед каждым коммитом |
| `ruff`, `pylint-odoo`, `prettier` | Инструменты проверок |
| GitHub Actions | CI: проверки и тесты на сервере |
| `[ADD]`, `[IMP]`, `[FIX]`, `[MIG]` | Префиксы коммитов |
| `readme/` | Описание модуля |
