# Odoo 19 Developer Notes: From 1C and Django to Odoo

[Русская версия](README.md)

Study notes on Odoo 19 Community module development. **The lessons are written in Russian.** This page describes the content in English so you can decide whether the notes are useful to you, and fork and translate them into your own language if you like.

## What is inside

35 lessons that take you from the basics of the Odoo framework to accounting integration, testing and migration. All examples are built around one learning project, **Freelancer ERP**: a module for a freelancer that manages customers, projects, tasks, timesheets, expenses, invoices and payments.

Principles followed in the lessons:

- **Odoo 19 Community.** Syntax and APIs of version 19; where older versions differ (`<tree>` vs `<list>`, `_sql_constraints` vs `models.Constraint`, XML-RPC vs JSON-2), the lessons say so.
- **Standard models first.** The examples extend `res.partner`, `project.project`, `project.task`, `account.analytic.line`, `hr.expense` and `account.move` via `_inherit` instead of duplicating them with custom models.
- **Comparisons with Django and 1C.** The notes were written while moving to Odoo from Django and 1C:Enterprise, so many concepts are explained through analogies with these platforms.

## Lessons

| # | Topic |
|---|---|
| 1 | [Odoo architecture and module structure](lessons/lesson_01_architecture.md) |
| 2 | [Models and fields](lessons/lesson_02_models_fields.md) |
| 3 | [Model inheritance](lessons/lesson_03_model_inheritance.md) |
| 4 | [Relations between models](lessons/lesson_04_relations.md) |
| 5 | [ORM: environment, recordsets and search](lessons/lesson_05_orm_search.md) |
| 6 | [ORM: create, write and unlink](lessons/lesson_06_orm_crud.md) |
| 7 | [Computed and related fields](lessons/lesson_07_computed_related.md) |
| 8 | [Constraints and validation](lessons/lesson_08_constraints.md) |
| 9 | [Views and XML, view inheritance](lessons/lesson_09_views_xml.md) |
| 10 | [Actions, menus and buttons](lessons/lesson_10_actions_menus_buttons.md) |
| 11 | [Wizards and TransientModel](lessons/lesson_11_wizards.md) |
| 12 | [Security: access rights and record rules](lessons/lesson_12_security.md) |
| 13 | [External IDs and data files](lessons/lesson_13_external_ids_data.md) |
| 14 | [Sequences](lessons/lesson_14_sequences.md) |
| 15 | [Kanban, calendar, pivot and graph views](lessons/lesson_15_advanced_views.md) |
| 16 | [Chatter and activities](lessons/lesson_16_chatter_activities.md) |
| 17 | [Timesheets](lessons/lesson_17_timesheets.md) |
| 18 | [Expenses](lessons/lesson_18_expenses.md) |
| 19 | [Invoices from code (account.move)](lessons/lesson_19_invoices.md) |
| 20 | [Payments and reconciliation](lessons/lesson_20_payments.md) |
| 21 | [Sales and invoicing by timesheets (sale_timesheet)](lessons/lesson_21_sale_timesheet.md) |
| 22 | [Scheduled actions (ir.cron)](lessons/lesson_22_scheduled_actions.md) |
| 23 | [QWeb reports](lessons/lesson_23_qweb_reports.md) |
| 24 | [Email templates](lessons/lesson_24_mail_templates.md) |
| 25 | [Module settings (res.config.settings)](lessons/lesson_25_settings.md) |
| 26 | [Controllers and HTTP](lessons/lesson_26_controllers.md) |
| 27 | [External API (JSON-2)](lessons/lesson_27_external_api.md) |
| 28 | [Customer portal](lessons/lesson_28_portal.md) |
| 29 | [Multi-company](lessons/lesson_29_multi_company.md) |
| 30 | [Translations (i18n)](lessons/lesson_30_translations.md) |
| 31 | [ORM performance](lessons/lesson_31_performance.md) |
| 32 | [Testing](lessons/lesson_32_testing.md) |
| 33 | [Frontend: OWL and field widgets](lessons/lesson_33_owl_frontend.md) |
| 34 | [Code quality: OCA, pre-commit, CI](lessons/lesson_34_code_quality_ci.md) |
| 35 | [Module migration between versions](lessons/lesson_35_migration.md) |

## Lesson format

Each lesson is a single Markdown file: theory, code examples in Python and XML, comparison tables and a "What to remember" summary at the end. There are no quizzes.

## Translating

1. Fork the repository.
2. Translate the files in `lessons/` and this README into your language. Keep the code blocks unchanged: identifiers, field names and XML must stay as they are.
3. Keep the license notice and the attribution (see below).

Pull requests with improvements or corrections to the original lessons are welcome.

## About the lessons

The lessons were prepared with the help of AI (ChatGPT and Claude), then reviewed and extended by the author. The code is educational: check it against your Odoo version before using it in a real module.

## License

The content is licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/); the full text is in [LICENSE](LICENSE). You may copy, translate and adapt the material, including for commercial use, provided you give attribution and distribute your version under the same license. Parts of the material are based on the [official Odoo documentation](https://www.odoo.com/documentation/19.0/), which is distributed under the same license.
