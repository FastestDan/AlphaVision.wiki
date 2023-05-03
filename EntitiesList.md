`EntitiesList` - Класс, позволяющий создавать список сущностей. Наследуется от стандартного метода `list`
# Использование
Класс можно импортировать из `CoreModule` следующим образом:
```Python    
from CoreModule import EntitiesList
```
## Параметры
`Entity` имеет следующие параметры:
*  `entities` - Список объектов класса `Entity` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Entity))

Пример создания списка сущностей:
```Python
a = EntitiesList([Entity1, Entity2, Entity3])
```

## Методы:
### Наследуемые функции
Являясь наследником `list`, `EntitiesList` имеет все методы `list`.

### Функция `get`
На вход принимает объект типа `Identifier`. Возвращает `Entity`, имеющий заданный `Identifier`

Пример:
```Python
Entity1 = Entity(cs1)  # identifier = 510
Entity2 = Entity(cs1)  # identifier = 42
a = EntitiesList([Entity1, Entity2])
id = 510
res = a.get(id) # res = Entity1
```
Также к элементам `entities` можно обратиться следующим образом:
```Python
Entity1 = Entity(cs1)  # identifier = 510
Entity2 = Entity(cs2)  # identifier = 42
a = EntitiesList([Entity1, Entity2])
id = 510
res = a[id] # res = Entity1
```

### Функция `exec`
На вход принимает функцию из класса `Entity` и два аргумента. При вызове применяет заданную функцию на все элементы `entities`
```Python
a = EntitiesList([Entity1, Entity2])
prop = "Power Up"
val = "Get"
a.exec(Entity.set_property, prop, val)
```
