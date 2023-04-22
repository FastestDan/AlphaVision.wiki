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
На вход принимает объект типа `Entity`. При вызове добавляет объект в список сущностей.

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
Entity4 = Entity(cs)
a.append(Entity4)
```
### Функция `remove`
На вход принимает объект типа `Entity`. При вызове удаляет объект из списка сущностей.

Пример:
```Python    
a = EntitiesList([Entity1, Entity2, Entity3, Entity4])
a.remove(Entity4)
```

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
На вход принимает функцию из класса `Entity`. При вызове выполняет заданную функцию.
### CONSTRUCTION IS IN PROGRESS...
