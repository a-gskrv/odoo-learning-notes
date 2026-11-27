# Урок 33. Frontend — основы OWL и виджеты полей

Всё, что мы делали до сих пор, — серверная часть: Python, XML, QWeb. Веб-интерфейс Odoo работает в браузере и написан на JavaScript с фреймворком OWL (Odoo Web Library). Большинство задач решается без JavaScript, но иногда нужен свой виджет поля или своя кнопка с особым поведением. Разберём основы.

## 1. Когда нужен JavaScript

| Задача | Без JS | Нужен JS |
|---|---|---|
| Новое поле в форме | Python + XML (урок 9) | — |
| Скрыть поле по условию | `invisible="..."` | — |
| Отформатировать сумму | `widget="monetary"` | — |
| Цветная плашка по особому правилу | — | Свой виджет |
| Интерактивный элемент, которого нет в Odoo | — | Свой компонент |

Сначала ищи готовый виджет или атрибут. Свой JavaScript — последний вариант.

## 2. Что такое OWL

OWL — фреймворк компонентов Odoo, похожий на React и Vue:

| Понятие | Значение |
|---|---|
| Component (компонент) | Класс JavaScript + шаблон |
| Template (шаблон) | XML-разметка в синтаксисе QWeb |
| Props | Входные параметры компонента |
| State | Реактивное состояние: изменение перерисовывает компонент |
| Registry (реестр) | Список, где Odoo ищет виджеты, представления, сервисы |

### Сравнение с React

| React | OWL |
|---|---|
| `class extends React.Component` / функция | `class extends Component` |
| JSX | QWeb-шаблон в XML |
| `props` | `props` |
| `useState` | `useState` |
| `useEffect` | `onMounted`, `onWillUpdateProps` и другие хуки |

## 3. Файлы и подключение: assets

JavaScript, шаблоны и стили лежат в папке `static`:

```
freelancer_erp/
└── static/
    └── src/
        └── components/
            ├── hours_badge_field.js
            ├── hours_badge_field.xml
            └── hours_badge_field.scss
```

Подключаются они в манифесте через `assets`:

```python
'assets': {
    'web.assets_backend': [
        'freelancer_erp/static/src/components/**/*',
    ],
},
```

`web.assets_backend` — набор файлов (bundle) веб-интерфейса для сотрудников. Есть и другие: `web.assets_frontend` для сайта и портала, `web.report_assets_common` для отчётов.

После изменения JavaScript достаточно обновить страницу в браузере. В режиме разработчика с параметром `?debug=assets` файлы подключаются без сжатия — так удобнее отлаживать в инструментах разработчика браузера.

## 4. Свой виджет поля

Задача: показывать часы проекта цветной плашкой — зелёной до 40 часов, красной свыше 40.

### JavaScript-компонент

`hours_badge_field.js`:

```javascript
import { Component } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { standardFieldProps } from "@web/views/fields/standard_field_props";

export class HoursBadgeField extends Component {
    static template = "freelancer_erp.HoursBadgeField";
    static props = { ...standardFieldProps };

    get value() {
        return this.props.record.data[this.props.name] || 0;
    }

    get badgeClass() {
        return this.value > 40 ? "text-bg-danger" : "text-bg-success";
    }
}

registry.category("fields").add("hours_badge", {
    component: HoursBadgeField,
    supportedTypes: ["float"],
});
```

| Элемент | Назначение |
|---|---|
| `import ... from "@odoo/owl"` | OWL |
| `import ... from "@web/..."` | Модули веб-клиента Odoo |
| `static template` | Имя шаблона |
| `standardFieldProps` | Стандартные входные параметры виджета поля |
| `this.props.record` | Запись, к которой относится поле |
| `this.props.name` | Имя поля |
| `registry.category("fields").add(...)` | Регистрация виджета под именем `hours_badge` |
| `supportedTypes` | Для каких типов полей подходит виджет |

Файлы в `static/src` являются ES-модулями: в них используются `import` и `export`.

### Шаблон

`hours_badge_field.xml`:

```xml
<templates xml:space="preserve">
    <t t-name="freelancer_erp.HoursBadgeField">
        <span t-attf-class="badge {{ badgeClass }}">
            <t t-out="value"/> h
        </span>
    </t>
</templates>
```

Синтаксис шаблонов — тот же QWeb (урок 23). `t-attf-class` — атрибут с подстановкой `{{ ... }}`.

### Использование в представлении

```xml
<field name="hours" widget="hours_badge"/>
```

Виджет работает в форме, списке и канбане.

## 5. Состояние и события

Компонент с состоянием:

```javascript
import { Component, useState } from "@odoo/owl";

export class Counter extends Component {
    static template = "freelancer_erp.Counter";
    static props = {};

    setup() {
        this.state = useState({ count: 0 });
    }

    increment() {
        this.state.count++;
    }
}
```

```xml
<t t-name="freelancer_erp.Counter">
    <button class="btn btn-primary" t-on-click="increment">
        Clicked <t t-out="state.count"/> times
    </button>
</t>
```

- `setup()` — инициализация компонента (вместо конструктора);
- `useState` — реактивное состояние: при изменении `count` кнопка перерисуется;
- `t-on-click` — обработчик события.

## 6. Вызов сервера из JavaScript

Компоненты получают данные с сервера через сервис ORM:

```javascript
import { useService } from "@web/core/utils/hooks";

setup() {
    this.orm = useService("orm");
}

async loadProjects() {
    const projects = await this.orm.searchRead(
        "project.project",
        [["state", "=", "in_progress"]],
        ["name", "hours"],
    );
}
```

Методы сервиса `orm` повторяют ORM Python: `searchRead`, `read`, `create`, `write`, `call` (вызов метода модели). Права доступа пользователя действуют так же, как на сервере.

Для собственных маршрутов `type='jsonrpc'` (урок 26) используется функция `rpc` из `@web/core/network/rpc`.

## 7. Расширение существующих компонентов: `patch`

Иногда нужно изменить поведение стандартного компонента, не копируя его. Для этого есть `patch`:

```javascript
import { patch } from "@web/core/utils/patch";
import { FormController } from "@web/views/form/form_controller";

patch(FormController.prototype, {
    setup() {
        super.setup(...arguments);
        // дополнительная логика
    },
});
```

Это аналог `_inherit` и `super()` в Python (урок 3) для JavaScript. Пользоваться `patch` нужно осторожно: изменение затрагивает все формы.

## 8. Отладка

| Инструмент | Для чего |
|---|---|
| `?debug=assets` | Несжатые JS-файлы |
| Инструменты разработчика браузера (F12) | Ошибки в консоли, точки останова |
| OWL devtools (расширение браузера) | Дерево компонентов и их состояние |
| Ошибки в интерфейсе Odoo | Окно с трассировкой JavaScript |

Если виджет не появился, проверь: файлы подключены в `assets`, модуль обновлён, имя шаблона в JS совпадает с `t-name`, виджет зарегистрирован в `registry`.

## Что нужно запомнить

| Элемент | Назначение |
|---|---|
| OWL | Фреймворк компонентов интерфейса Odoo |
| `static/src` | JavaScript, шаблоны, стили |
| `assets` / `web.assets_backend` | Подключение файлов к интерфейсу |
| `Component`, `static template`, `static props` | Компонент |
| `standardFieldProps`, `props.record`, `props.name` | Виджет поля |
| `registry.category("fields").add()` | Регистрация виджета |
| `widget="..."` | Использование виджета в XML |
| `useState`, `t-on-click` | Состояние и события |
| `useService("orm")` | Обращение к серверу |
| `patch` | Расширение стандартных компонентов |
| `?debug=assets` | Отладка JavaScript |

Свой JavaScript пишем только тогда, когда задачу не решают стандартные виджеты и атрибуты XML.
