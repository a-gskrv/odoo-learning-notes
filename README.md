# Odoo 19 Developer Notes: From 1C and Django to Odoo

[English version](README.en.md)

Конспекты по разработке модулей для Odoo 19 Community. Сквозной учебный пример — модуль Freelancer ERP: клиенты, проекты, учёт времени, расходы и счета на стандартных моделях Odoo.

## Уроки

| № | Тема |
|---|---|
| 1 | [Архитектура Odoo и структура модуля](lessons/lesson_01_architecture.md) |
| 2 | [Models и Fields — модели и поля](lessons/lesson_02_models_fields.md) |
| 3 | [Inheritance — наследование моделей](lessons/lesson_03_model_inheritance.md) |
| 4 | [Relations — связи между моделями](lessons/lesson_04_relations.md) |
| 5 | [ORM — окружение, наборы записей и поиск](lessons/lesson_05_orm_search.md) |
| 6 | [ORM — создание, изменение и удаление записей](lessons/lesson_06_orm_crud.md) |
| 7 | [Computed и Related Fields — вычисляемые и связанные поля](lessons/lesson_07_computed_related.md) |
| 8 | [Constraints и Validation — ограничения и проверка данных](lessons/lesson_08_constraints.md) |
| 9 | [Views и XML — представления и наследование представлений](lessons/lesson_09_views_xml.md) |
| 10 | [Actions, Menus и Buttons — действия, меню и кнопки](lessons/lesson_10_actions_menus_buttons.md) |
| 11 | [Wizards и TransientModel — мастера и временные модели](lessons/lesson_11_wizards.md) |
| 12 | [Security — безопасность, права доступа и правила записей](lessons/lesson_12_security.md) |
| 13 | [External ID и data-файлы](lessons/lesson_13_external_ids_data.md) |
| 14 | [Sequences — автоматическая нумерация](lessons/lesson_14_sequences.md) |
| 15 | [Kanban, Calendar, Pivot и Graph — расширенные представления](lessons/lesson_15_advanced_views.md) |
| 16 | [Chatter и активности — `mail.thread` и `mail.activity.mixin`](lessons/lesson_16_chatter_activities.md) |
| 17 | [Timesheets — учёт рабочего времени](lessons/lesson_17_timesheets.md) |
| 18 | [Expenses — расходы по проектам](lessons/lesson_18_expenses.md) |
| 19 | [Счета из кода — `account.move`](lessons/lesson_19_invoices.md) |
| 20 | [Платежи — `account.payment` и сверка](lessons/lesson_20_payments.md) |
| 21 | [Продажи и счета по табелям — `sale_timesheet`](lessons/lesson_21_sale_timesheet.md) |
| 22 | [Scheduled Actions — плановые действия `ir.cron`](lessons/lesson_22_scheduled_actions.md) |
| 23 | [QWeb-отчёты — PDF-документы](lessons/lesson_23_qweb_reports.md) |
| 24 | [Email-шаблоны — `mail.template`](lessons/lesson_24_mail_templates.md) |
| 25 | [Настройки модуля — `res.config.settings`](lessons/lesson_25_settings.md) |
| 26 | [Контроллеры и HTTP — `http.route`](lessons/lesson_26_controllers.md) |
| 27 | [Внешний API — интеграция с другими системами](lessons/lesson_27_external_api.md) |
| 28 | [Портал клиента](lessons/lesson_28_portal.md) |
| 29 | [Multi-company — несколько компаний в одной базе](lessons/lesson_29_multi_company.md) |
| 30 | [Переводы (i18n)](lessons/lesson_30_translations.md) |
| 31 | [Производительность ORM](lessons/lesson_31_performance.md) |
| 32 | [Тестирование модулей](lessons/lesson_32_testing.md) |
| 33 | [Frontend — основы OWL и виджеты полей](lessons/lesson_33_owl_frontend.md) |
| 34 | [Качество кода — стиль OCA, pre-commit и CI](lessons/lesson_34_code_quality_ci.md) |
| 35 | [Миграция модуля между версиями](lessons/lesson_35_migration.md) |

## Об уроках

Уроки подготовлены с помощью ИИ (ChatGPT и Claude), проверены и дополнены мной. Код в уроках учебный: перед использованием в реальном модуле его нужно проверять на своей версии Odoo.

## Лицензия

Материалы распространяются по лицензии [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). Полный текст — в файле [LICENSE](LICENSE). Часть материала основана на [официальной документации Odoo](https://www.odoo.com/documentation/19.0/), которая распространяется по той же лицензии.
