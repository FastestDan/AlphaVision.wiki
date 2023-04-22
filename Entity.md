`Entity` - Класс, позволяющий создавать различные сущности

# Использование
Класс можно импортировать из `CoreModule` следующим образом:
```Python    
from CoreModule import Entity
```
## Параметры
`Entity` имеет следующие параметры:
*  `cs` - `CoordinateSystem` Список списков вещественных чисел (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `id` - `Identifier` Количество строк в матрице (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `properties` - Словарь, хранящий в себе свойства объекта

Пример создания сущности:
```Python
id = Identifier()
point1 = Point([[0], [1], [0]])
vec1 = Vector([[5], [2], [9]])
vec2 = Vector([[9], [1], [6]])
vec3 = Vector([[13], [0], [10]])
vecspace = VectorSpace([vec1, vec2, vec3])
cs = CoordinateSystem(point1, vecspace)
a = Entity(cs)
```

## Методы:
### Функция `set_property`
На вход принимает свойство типа `str` и любое значение. При вызове записывает свойство и его значение в `properties`

Пример:
```Python
a = Entity(cs)    
prop = "PowerUp"
val = "Get"
a.set_property(prop, val)
```
### Функция `get_property`
На вход принимает свойство типа `str`. Возвращает его значение из `properties`

Пример:
```Python
a = Entity(cs)             # properties = {"PowerUp": "Get"}
prop = "PowerUp"
val = a.get_property(prop) # val = "Get"
```

Также к элементам `properties` можно обратиться следующим образом:
```Python
a = Entity(cs)   # properties = {"PowerUp": "Get"}
prop = "PowerUp"
val = a[prop]    # val = "Get"
val1 = a.prop    # val1 = val = "Get"
```

### Функция `remove_property`
На вход принимает свойство типа `str`. При вызове удаляет свойство и его значение из `properties`

Пример:
```Python
a = Entity(cs)             # properties = {"PowerUp": "Get"}
prop = "PowerUp"
a.remove_property(prop)
```