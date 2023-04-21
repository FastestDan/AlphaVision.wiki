`EntitiesList` - Класс, позволяющий создавать список сущностей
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
### Функция `append`
На вход принимает свойство типа `str` и любое значение. При вызове записывает свойство и его значение в `properties`

Пример:
```Python    
a = EntitiesList([Entity1, Entity2, Entity3])
id = Identifier()
point1 = Point([[0], [1], [0]])
vec1 = Vector([[5], [2], [9]])
vec2 = Vector([[9], [1], [6]])
vec3 = Vector([[13], [0], [10]])
vecspace = VectorSpace([vec1, vec2, vec3])
cs = CoordinateSystem(point1, vecspace)
Entity4 = Entity(cs, id)
a.append(Entity4)
```
### Функция `remove`
На вход принимает свойство типа `str`. Возвращает его значение из `properties`

Пример:
```Python    
a = EntitiesList([Entity1, Entity2, Entity3, Entity4])
a.remove(Entity4)
```

Также к элементам `properties` можно обратиться следующим образом:
```Python
prop = "PowerUp"
val = Entity[prop]
val1 = Entity.prop    # val == val1
```

### Функция `get`
На вход принимает свойство типа `str`. При вызове удаляет свойство и его значение из `properties`

Пример:
```Python
prop = "PowerUp"
Entity.remove_property(prop)
```

Также к элементам `properties` можно обратиться следующим образом:
```Python
prop = "PowerUp"
val = Entity[prop]
val1 = Entity.prop    # val == val1
```

### Функция `exec`
### CONSTRUCTION IS IN PROGRESS...
