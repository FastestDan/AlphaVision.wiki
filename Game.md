`Game` - Класс, который отвечает за работу программы.

# Использование
Класс можно импортировать из `CoreModule` следующим образом:

```Python
from CoreModule import Game
```
## Параметры
`Game` имеет следующие параметры:
*  `cs` - Объект класса `CoordinateSystem` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `entities` - Объект класса `EntitiesList` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/EntitiesList))

Пример инициализации игры:
```Python
point1 = Point([[0], [1], [0]])
vec1 = Vector([[5], [2], [9]])
vec2 = Vector([[9], [1], [6]])
vec3 = Vector([[13], [0], [10]])
vecspace = VectorSpace([vec1, vec2, vec3])
cs = CoordinateSystem(point1, vecspace)
entity = Entity(cs)
enlist = EntitiesList([entity])
point2 = Point([[2], [9], [1])
cs2 = CoordinateSystem(point2, vecspace)
a = Game(cs2, enlist)
```

## Методы:
### Метод `run`
Является скриптом запуска программы.

Пример:
```Python
a = Game(cs, enlist)
a.run()
```
### Метод `update`
Является скриптом обновления программы.

Пример:
```Python
a = Game(cs, enlist)
a.update()
```
### Метод `exit`
Является скриптом закрытия программы.

Пример:
```Python
a = Game(cs, enlist)
a.exit()
```
### Метод `get_entity_class`
При вызове возвращает класс `GameEntity` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameEntity))

Пример:
```Python
a = Game(cs, enlist)
b = a.get_entity_class()
```

### Метод `get_ray_class`
При вызове возвращает класс `GameRay` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameRay))

Пример:
```Python
a = Game(cs, enlist)
b = a.get_ray_class()
```

### Метод `get_object_class`
При вызове возвращает класс `GameObject` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameObject))

Пример:
```Python
a = Game(cs, enlist)
b = a.get_object_class()
```

### Метод `get_camera_class`
При вызове возвращает класс `GameCamera` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameCamera))

Пример:
```Python
a = Game(cs, enlist)
b = a.get_camera_class()
```

### Метод `get_hyper_plane_class`
При вызове возвращает класс `GameHyperPlane` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameHyperPlane))

Пример:
```Python
a = Game(cs, enlist)
b = a.get_hyper_plane_class()
```

### Метод `get_hyper_ellipsoid_class`
При вызове возвращает класс `GameHyperEllipsoid` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameHyperEllipsoid))

Пример:
```Python
a = Game(cs, enlist)
b = a.get_hyper_ellipsoid_class()
```