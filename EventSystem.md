`EventSystem` - Класс, позволяющий задавать конфигурацию игры

# Использование
Класс можно импортировать из `EventsModule` следующим образом:

```Python
from lib.Engine.EventsModule import EventSystem
```
## Параметры
`EventSystem` имеет следующие параметры:
*  `events` - словарь событий. Ключами являются названия событий, значениями - списки с функциями, принимающими одно и тоже кол-во аргументов.

Пример инициализации системы событий:
```Python
evdict = dict()
a = EventSystem(evdict)
```

## Методы:
### Метод `add`
Принимает на вход название события. При вызове добавляет событие в `events` с пустым списком функций.

Пример:
```Python
evdict = dict()
a = EventSystem(evdict)
new = "Greet"
a.add(new)
```
### Метод `remove`
Принимает на вход название события. При вызове удаляет событие из `events`. Для вызова необходимо, чтобы событие существовало в `events`

Пример:
```Python
evdict = dict({"Greet": []})
a = EventSystem(evdict)
new = "Greet"
a.remove(new)
```
### Метод `handle`
Принимает на вход название события и функцию. При вызове добавляет заданную функцию в список функций заданного события. Для вызова необходимо, чтобы событие существовало в `events`

Пример:
```Python
evdict = dict()
a = EventSystem(evdict)
new = "Greet"
a.handle(new, Entity.get_property)
```
### Метод `remove_handled`
Принимает на вход название события и функцию. При вызове удаляет заданную функцию из списка функций заданного события. Для вызова необходимо, чтобы событие существовало в `events`

Пример:
```Python
evdict = dict({"Greet":Entity.get_property})
a = EventSystem(evdict)
new = "Greet"
a.remove_handled(new, Entity.get_property)
```
### Метод `trigger`
Принимает на вход название события и аргументы. При вызове запускает все функции заданного события с заданными аргументами. Для вызова необходимо, чтобы событие существовало в `events`

Пример:
```Python
evdict = dict({"Greet":Entity.get_property})
a = EventSystem(evdict)
prop = "Power Up"
a.trigger("Greet", prop)
```
### Метод `get_handled`
Принимает на вход название события. При вызове возвращает все функции заданного события. Для вызова необходимо, чтобы событие существовало в `events`

Пример:
```Python
evdict = dict({"Greet":Entity.get_property})
a = EventSystem(evdict)
a.get_handled("Greet")
```