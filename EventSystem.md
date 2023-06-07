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


Пример:
```Python
evdict = dict()
a = EventSystem(evdict)
new = "Greet"
a.add(new)
```
### Метод `remove`


Пример:
```Python
evdict = dict({"Greet": []})
a = EventSystem(evdict)
new = "Greet"
a.remove(new)
```
### Метод `handle`


Пример:
```Python
evdict = dict()
a = EventSystem(evdict)
new = "Greet"
a.handle(new, Entity.get_property)
```
### Метод `remove_handled`


Пример:
```Python
evdict = dict({"Greet":Entity.get_property})
a = EventSystem(evdict)
new = "Greet"
a.remove_handled(new, Entity.get_property)
```
### Метод `trigger`


Пример:
```Python
evdict = dict({"Greet":Entity.get_property})
a = EventSystem(evdict)
prop = "Power Up"
a.trigger("Greet", prop)
```
### Метод `get_handled`

Пример:
```Python
evdict = dict({"Greet":Entity.get_property})
a = EventSystem(evdict)
a.get_handled("Greet")
```