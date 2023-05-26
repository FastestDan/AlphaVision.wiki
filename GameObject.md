`GameObject` - Класс, наследуемый от класса `GameEntity`. Позволяет создавать различные объекты для игры

# Использование
Класс можно импортировать из `CoreModule` при помощи класса `Game` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Game)) следующим образом:

```Python
from CoreModule import Game
Game.get_object_class()
```
## Параметры
`GameObject` имеет следующие параметры:
*  `pos` - Объект класса `Point` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point)) Обозначает позицию объекта.
*  `direction` - Объект класса `Vector` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector)) Обозначает направление объекта.
*  `cs` - Объект класса `CoordinateSystem` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `id` - Объект класса `Identifier` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Identifier))
*  `properties` - Словарь, хранящий в себе свойства объекта

Пример инициализации игрового объекта:
```Python
game = Game(cs, enlist)
game_object = game.get_object_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_object(point, vec)
```

## Методы:
### Наследуемые
Являясь наследником класса `GameEntity`, `GameObject` имеет все методы `GameEntity`. О классе `GameEntity` и о его методах рассказывается [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameEntity)

### Метод `move`
На вход принимает объект класса `Vector`. При вызове перемещает объект по направлению заданного вектора.

Пример:
```Python
game = Game(cs, enlist)
game_object = game.get_object_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_object(point, vec)
vec1 = Vector([3, 3, 3])
a.move(vec1)
```
### Метод `planar_rotate`
На вход принимает список из двух целых чисел, задающих плоскость, и значение угла в виде вещественного числа. При вызове поворачивает объект в заданной плоскости на заданный угол

Пример: 
```Python
game = Game(cs, enlist)
game_object = game.get_object_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_object(point, vec)
indices = [1, 2]
angle = 45.0
a.planar_rotate(inds, angle)
```

### Метод `rotate_3d`
На вход принимает список из трёх вещественных чисел, обозначающих значения углов. При вызове поворачивает объект на заданные углы.

Пример:
```Python
game = Game(cs, enlist)
game_object = game.get_object_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_object(point, vec)
angle1 = 12.6
angle2 = 90.0
angle3 = 45.5
a.rotate_3d([angle1, angle2, angle3])
```

### Метод `set_position`
На вход принимает объект класса `Point`. При вызове устанавливает положение объекта в пространстве.

Пример:
```Python
game = Game(cs, enlist)
game_object = game.get_object_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_object(point, vec)
point2 = Point([1, 0, 1])
a.set_position(point2)
```

### Метод `set_direction`
На вход принимает объект класса `Vector`. При вызове устанавливает направление объекта.

Пример:
```Python
game = Game(cs, enlist)
game_object = game.get_object_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_object(point, vec)
vec2 = Vector([1, 0, 1])
a.set_direction(point2)
```

### Метод `intersection_distance`
На вход принимает объект класса `Ray` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Ray)). При вызове возвращает расстояние от начала луча до точки пересечения луча с объектом. В данном классе возвращает `0`.

Пример:
```Python
game = Game(cs, enlist)
game_object = game.get_object_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_object(point, vec)
ray = Ray(coordinate_system, initpt, dir)
b = a.intersection_distance(ray)
```