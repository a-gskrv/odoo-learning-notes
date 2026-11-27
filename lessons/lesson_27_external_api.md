# Урок 27. Внешний API — интеграция с другими системами

Odoo часто работает не одна: данные нужно передавать в BI-систему, получать заказы из интернет-магазина, синхронизировать клиентов с другим CRM, запускать скрипты. Для этого у Odoo есть внешний API: другая программа обращается к моделям Odoo по сети так же, как наш код обращается к ORM.

## 1. Какие API есть в Odoo 19

| API | Адрес | Статус в Odoo 19 |
|---|---|---|
| JSON-2 | `/json/2/<model>/<method>` | Новый, рекомендуемый |
| XML-RPC | `/xmlrpc/2/...` | Устарел (deprecated) |
| JSON-RPC | `/jsonrpc` | Устарел (deprecated) |

XML-RPC и JSON-RPC появились ещё в OpenERP и встречаются почти во всех старых интеграциях и материалах. В Odoo 19 они объявлены устаревшими и при вызове пишут предупреждение в лог. По текущим планам Odoo они продолжат работать ещё несколько версий, но новые интеграции нужно делать на JSON-2.

## 2. Принцип внешнего API

Внешний API вызывает обычные методы моделей ORM: `search_read`, `create`, `write`, `unlink` и публичные методы наших моделей.

```
Внешняя программа
      ▼  POST /json/2/res.partner/search_read
Odoo: проверка API-ключа → пользователь
      ▼
ORM с правами этого пользователя
      ▼
JSON-ответ
```

Все права доступа и Record Rules (урок 12) действуют. Внешняя программа видит и может изменять ровно то, что разрешено пользователю, которому принадлежит ключ.

Методы, имя которых начинается с подчёркивания (`_cron_...`, `_compute_...`), через внешний API вызвать нельзя — они приватные.

## 3. API-ключ

Внешняя программа авторизуется не паролем, а API-ключом.

Создание ключа: аватар пользователя → My Preferences (Preferences) → Account Security → New API Key. Ключ показывается один раз — его нужно сразу сохранить.

Правила работы с ключами:

- для интеграции создают отдельного пользователя с минимально нужными правами;
- ключ хранят в переменных окружения или менеджере секретов, а не в коде и не в Git;
- у ключа можно задать срок действия;
- скомпрометированный ключ сразу удаляют.

## 4. Запрос JSON-2

Запрос — POST на адрес `/json/2/<модель>/<метод>` с JSON-телом.

| Заголовок | Значение |
|---|---|
| `Authorization` | `bearer <API-ключ>` |
| `Content-Type` | `application/json` |
| `X-Odoo-Database` | Имя базы, если на сервере несколько баз |

Тело — JSON-объект с именованными аргументами метода. Для методов, работающих с записями, ID передаются в `ids`.

### Чтение: `search_read`

```python
import os
import requests

BASE_URL = 'https://odoo.example.com'
API_KEY = os.environ['ODOO_API_KEY']

headers = {
    'Authorization': f'bearer {API_KEY}',
    'X-Odoo-Database': 'freelancer',
}

response = requests.post(
    f'{BASE_URL}/json/2/res.partner/search_read',
    headers=headers,
    json={
        'domain': [['is_company', '=', True]],
        'fields': ['name', 'email', 'city'],
        'limit': 5,
    },
    timeout=30,
)
response.raise_for_status()
partners = response.json()
```

Результат — список словарей, как у `search_read()` в ORM (урок 5). Домен передаётся в формате JSON: списки вместо кортежей.

### Создание: `create`

```python
response = requests.post(
    f'{BASE_URL}/json/2/res.partner/create',
    headers=headers,
    json={
        'vals_list': [
            {'name': 'Müller Consulting', 'email': 'mueller@example.de'},
        ],
    },
    timeout=30,
)
new_ids = response.json()
```

`create` принимает `vals_list` — список словарей, как в `@api.model_create_multi` (урок 6), и возвращает список ID.

### Изменение: `write`

```python
requests.post(
    f'{BASE_URL}/json/2/res.partner/write',
    headers=headers,
    json={
        'ids': [42],
        'vals': {'city': 'Dresden'},
    },
    timeout=30,
)
```

### Вызов метода нашей модели

```python
requests.post(
    f'{BASE_URL}/json/2/project.project/action_create_invoice',
    headers=headers,
    json={'ids': [7]},
    timeout=30,
)
```

Через API можно вызвать публичный метод модели — например, создание счёта по проекту из урока 19.

## 5. Транзакции и ошибки

- Каждый запрос выполняется в отдельной транзакции: если метод выбросил исключение, все его изменения откатываются.
- Несколько запросов не объединяются в одну транзакцию. Если нужно выполнить несколько связанных действий атомарно, их объединяют в одном методе модели и вызывают его одним запросом.
- При ошибке сервер возвращает HTTP-статус ошибки и JSON с описанием: например, ошибка доступа или `ValidationError` из `@api.constrains` (урок 8).

## 6. Старый XML-RPC — чтобы узнавать в чужом коде

```python
import xmlrpc.client

url, db = 'https://odoo.example.com', 'freelancer'
username, api_key = 'integration@example.com', '...'

common = xmlrpc.client.ServerProxy(f'{url}/xmlrpc/2/common')
uid = common.authenticate(db, username, api_key, {})

models = xmlrpc.client.ServerProxy(f'{url}/xmlrpc/2/object')
partners = models.execute_kw(
    db, uid, api_key,
    'res.partner', 'search_read',
    [[['is_company', '=', True]]],
    {'fields': ['name', 'email'], 'limit': 5},
)
```

Узнаваемые признаки: `xmlrpc/2/common`, `authenticate`, `execute_kw`, позиционные аргументы в списках. При внедрении Odoo 19 такие интеграции стоит переводить на JSON-2.

## 7. Собственный API: контроллер или JSON-2?

| Задача | Подход |
|---|---|
| Внешней системе нужны стандартные CRUD-операции | JSON-2 |
| Нужно вызвать метод нашей модели | JSON-2 |
| Внешний сервис присылает webhook в своём формате | Контроллер `type='http'` (урок 26) |
| Нужен публичный адрес без пользователя Odoo | Контроллер с собственной проверкой подлинности |

Для контроллеров с API-ключом в Odoo 19 есть `auth='bearer'`: запрос авторизуется так же, как JSON-2.

## 8. Пример интеграции Freelancer ERP

Задача: ночной скрипт выгружает отработанные часы по проектам в таблицу для бухгалтера.

```python
response = requests.post(
    f'{BASE_URL}/json/2/account.analytic.line/search_read',
    headers=headers,
    json={
        'domain': [
            ['project_id', '!=', False],
            ['date', '>=', '2026-11-01'],
        ],
        'fields': ['date', 'project_id', 'task_id', 'unit_amount', 'name'],
    },
    timeout=60,
)
timesheets = response.json()
```

Many2one-поля приходят парой `[id, "название"]`, например `"project_id": [7, "Website Development"]`.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| JSON-2 `/json/2/<model>/<method>` | Новый внешний API Odoo 19 |
| `Authorization: bearer <ключ>` | Авторизация по API-ключу |
| `X-Odoo-Database` | Выбор базы |
| `ids` + именованные аргументы | Тело запроса |
| XML-RPC / JSON-RPC | Устаревшие API, встречаются в старых интеграциях |
| Права пользователя ключа | Действуют Access Rights и Record Rules |
| Один запрос — одна транзакция | Связанные действия объединять в одном методе |
| Приватные методы `_...` | Через API недоступны |
