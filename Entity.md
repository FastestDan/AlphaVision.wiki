`Entity` - Класс, позволяющий создавать различные сущности

# Использование
Класс можно импортировать из `CoreModule` следующим образом:
```Python    
from CoreModule import Entity
```
## Параметры
`Entity` имеет следующие параметры:
*  `cs` - Объект класса `CoordinateSystem` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `id` - Объект класса `Identifier` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Identifier))
*  `properties` - Словарь, хранящий в себе свойства объекта

Пример создания сущности:
```Python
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
val = "QuadShot"
a.set_property(prop, val)
```

Также присваивание свойств можно производит следующим образом:

```Python
a = Entity(cs1)
b = Entity(cs2)
prop = "Lives"
val = 5
a.prop = val
b[prop] = val
```

### Функция `get_property`
На вход принимает свойство типа `str`. Возвращает его значение из `properties`

Пример:
```Python
a = Entity(cs)             # properties = {"PowerUp": "MegaMush"}
prop = "PowerUp"
val = a.get_property(prop) # val = "MegaMush"
```

Также к элементам `properties` можно обратиться следующим образом:
```Python
a = Entity(cs)   # properties = {"PowerUp": "MegaMush"}
prop = "PowerUp"
val = a[prop]    # val = "MegaMush"
val1 = a.prop    # val1 = val = "MegaMush"
```

### Функция `remove_property`
На вход принимает свойство типа `str`. При вызове удаляет свойство и его значение из `properties`

Пример:
```Python
a = Entity(cs)             # properties = {"PowerUp": "That Damn 4th Chaos Emerald"}
prop = "PowerUp"
a.remove_property(prop)
```

### Функция `is_property_exist`
На вход принимает свойство типа `str`. При вызове возвращает `True`, если такое свойство существует у сущности, и `False`, если свойство не существует.

Пример:
```Python
a = Entity(cs)
prop = "MonsterType"
a.is_property_exist(prop)
```