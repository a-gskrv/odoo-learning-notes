# Урок 26. Контроллеры и HTTP — `http.route`

До сих пор пользователь работал с данными только через стандартный интерфейс Odoo. Иногда нужен собственный адрес (URL): страница для клиента, приём данных от внешнего сервиса (webhook), скачивание файла, обработчик для JavaScript-кода. Для этого в Odoo есть Controllers (контроллеры).

## 1. Что такое контроллер

Контроллер — Python-класс, методы которого обрабатывают HTTP-запросы по определённым адресам.

```
Браузер / внешний сервис
      ▼  GET /freelancer/projects
Odoo HTTP-сервер
      ▼
Controller: метод с @http.route('/freelancer/projects')
      ▼
request.env — ORM с правами пользователя
      ▼
HTML, JSON или файл в ответе
```

### Сравнение с Django

| Django | Odoo |
|---|---|
| `urls.py` + view-функция | Метод контроллера с `@http.route` |
| `request.user` | `request.env.user` |
| `render(request, template, context)` | `request.render(template, values)` |
| `JsonResponse` | `request.make_json_response()` |
| `@login_required` | `auth='user'` |

## 2. Структура файлов

```
freelancer_erp/
├── __init__.py
├── controllers/
│   ├── __init__.py
│   └── main.py
└── ...
```

Корневой `__init__.py`:

```python
from . import controllers
from . import models
```

`controllers/__init__.py`:

```python
from . import main
```

## 3. Простой контроллер

`controllers/main.py`:

```python
from odoo import http
from odoo.http import request


class FreelancerController(http.Controller):

    @http.route('/freelancer/hello', type='http', auth='public')
    def hello(self):
        return 'Hello from Freelancer ERP'
```

| Элемент | Значение |
|---|---|
| `http.Controller` | Базовый класс контроллера |
| `@http.route('/freelancer/hello')` | Адрес |
| `type='http'` | Обычный HTTP-запрос |
| `auth='public'` | Доступен без входа в систему |
| `request` | Текущий запрос |

После установки или обновления модуля адрес `https://<сервер>/freelancer/hello` вернёт текст. Изменения в контроллерах требуют перезапуска сервера.

## 4. Параметр `auth`

| `auth` | Кто может вызвать | `request.env.user` |
|---|---|---|
| `user` | Только вошедший пользователь, иначе перенаправление на вход | Текущий пользователь |
| `public` | Любой, в том числе анонимный посетитель | Пользователь Public, если не вошёл |
| `none` | Любой; окружение базы может быть недоступно | Нет пользователя |
| `bearer` | Внешние системы по API-ключу (урок 27) | Владелец ключа |

Для данных клиента почти всегда нужен `auth='user'`.

## 5. Параметр `type`

| `type` | Назначение |
|---|---|
| `http` | Обычные запросы: HTML-страницы, файлы, формы, webhook |
| `jsonrpc` | Запросы в формате JSON-RPC, в первую очередь из JavaScript веб-клиента Odoo |

В Odoo 19 тип JSON-маршрутов называется `jsonrpc`. Старое название `type='json'` ещё работает как устаревший синоним, но в новом коде используется `jsonrpc`.

## 6. Параметры запроса

Параметры из адреса и формы передаются в метод как аргументы:

```python
@http.route('/freelancer/project/<int:project_id>', type='http', auth='user')
def project_page(self, project_id, **kwargs):
    project = request.env['project.project'].browse(project_id).exists()
    if not project:
        return request.not_found()
    return f'Project: {project.name}'
```

- `<int:project_id>` — часть адреса, приводится к целому числу;
- `**kwargs` — остальные параметры запроса (`?tab=hours`);
- `request.not_found()` — ответ 404.

Права проверяются как обычно: `request.env` работает с правами текущего пользователя, и Record Rules (урок 12) действуют. Если пользователь не имеет доступа к проекту, при чтении полей возникнет ошибка доступа.

## 7. HTML-страница через QWeb

```python
@http.route('/freelancer/projects', type='http', auth='user')
def project_list(self, **kwargs):
    projects = request.env['project.project'].search([
        ('user_id', '=', request.env.uid),
    ])
    return request.render('freelancer_erp.project_list_page', {
        'projects': projects,
    })
```

Шаблон `views/templates.xml`:

```xml
<odoo>
    <template id="project_list_page">
        <t t-call="web.layout">
            <div class="container mt-4">
                <h1>My Projects</h1>
                <ul>
                    <li t-foreach="projects" t-as="project">
                        <t t-out="project.name"/> —
                        <t t-out="project.hours"/> h
                    </li>
                </ul>
            </div>
        </t>
    </template>
</odoo>
```

`request.render()` рендерит QWeb-шаблон (урок 23) со словарём значений.

## 8. JSON-ответ для внешней системы

```python
@http.route('/freelancer/api/projects', type='http', auth='user', methods=['GET'])
def api_projects(self, **kwargs):
    projects = request.env['project.project'].search_read(
        [('active', '=', True)],
        ['name', 'internal_code', 'hours'],
    )
    return request.make_json_response(projects)
```

- `methods=['GET']` — принимать только GET-запросы;
- `search_read()` — список словарей (урок 5), который легко превратить в JSON.

## 9. Приём данных: POST и CSRF

Для POST-запросов с `type='http'` Odoo проверяет CSRF-токен — защиту от поддельных запросов с чужих сайтов. Формы на страницах Odoo добавляют токен так:

```xml
<form action="/freelancer/feedback" method="post">
    <input type="hidden" name="csrf_token" t-att-value="request.csrf_token()"/>
    <textarea name="message"/>
    <button type="submit">Send</button>
</form>
```

```python
@http.route('/freelancer/feedback', type='http', auth='user', methods=['POST'])
def feedback(self, message=None, **kwargs):
    request.env.user.partner_id.message_post(body=message or '')
    return request.redirect('/freelancer/projects')
```

Для webhook от внешнего сервиса, который не может передать CSRF-токен, используют `csrf=False`. Тогда обязательно проверяют подлинность запроса другим способом: секретный ключ или подпись в заголовке.

## 10. JSON-RPC для JavaScript

```python
@http.route('/freelancer/project_stats', type='jsonrpc', auth='user')
def project_stats(self, project_id):
    project = request.env['project.project'].browse(project_id)
    return {
        'hours': project.hours,
        'total': project.total_price,
    }
```

Метод возвращает словарь — Odoo сама упакует его в JSON-RPC-ответ. Вызывается такой маршрут из JavaScript-кода веб-клиента (урок 33).

## 11. Безопасность контроллеров

| Правило | Почему |
|---|---|
| По умолчанию `auth='user'` | Данные компании не должны быть доступны анонимно |
| Не использовать `sudo()` без необходимости | Иначе посетитель получит чужие данные |
| Проверять входные параметры | ID, суммы, тексты приходят от пользователя |
| `csrf=False` только с другой проверкой подлинности | Защита от поддельных запросов |
| Выводить данные через `t-out` | Экранирование HTML (урок 23) |

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| `http.Controller` | Класс контроллера |
| `@http.route()` | Адрес и параметры маршрута |
| `type='http'` / `'jsonrpc'` | Обычный запрос / JSON-RPC (`json` устарел в Odoo 19) |
| `auth='user'/'public'/'none'/'bearer'` | Кто может вызвать |
| `request.env` | ORM с правами текущего пользователя |
| `request.render()` | HTML через QWeb |
| `request.make_json_response()` | JSON-ответ |
| `<int:id>` | Параметр в адресе |
| `csrf_token` | Защита POST-форм |

Изменения в контроллерах требуют перезапуска сервера.
