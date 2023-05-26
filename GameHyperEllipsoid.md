`GameHyperEllipsoid` - Класс, наследуемый от класса `GameObject`. Позволяет создавать гиперэллипсы

# Использование
Класс можно импортировать из `CoreModule` при помощи класса `Game` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Game)) следующим образом:

```Python
from CoreModule import Game
Game.get_hyper_ellipsoid_class()
```
## Параметры
`GameHyperEllipsoid` имеет следующие параметры:
*  `position` - Объект класса `Point` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point)) Обозначает позицию гиперэллипса.
*  `direction` - Объект класса `Vector` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector)) Обозначает направление гиперэллипса.
*  `cs` - Объект класса `CoordinateSystem` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `id` - Объект класса `Identifier` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Identifier))
*  `properties` - Словарь, хранящий в себе свойства гиперэллипса.

Пример инициализации гиперэллипса:
```Python
game = Game(cs, enlist)
game_hyper_ellipsoid = game.get_hyper_ellipsoid_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_hyper_ellipsoid(point, vec)
```

## Методы:
### Наследуемые
Являясь наследником класса `GameObject`, `GameHyperEllipsoid` имеет все методы `GameObject`. О классе `GameObject` и о его методах рассказывается [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameObject)

### Метод `planar_rotate`
На вход принимает список из двух целых чисел, задающих плоскость, и значение угла в виде вещественного числа. При вызове поворачивает гиперэллипс в заданной плоскости на заданный угол

Пример: 
```Python
game = Game(cs, enlist)
game_hyper_ellipsoid = game.get_hyper_ellipsoid_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_hyper_ellipsoid(point, vec)
indices = [1, 2]
angle = 45.0
a.planar_rotate(inds, angle)
```

### Метод `rotate_3d`
На вход принимает список из трёх вещественных чисел, обозначающих значения углов. При вызове поворачивает гиперэллипс на заданные углы.

Пример:
```Python
game = Game(cs, enlist)
game_hyper_ellipsoid = game.get_hyper_ellipsoid_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_hyper_ellipsoid(point, vec)
angle1 = 12.6
angle2 = 90.0
angle3 = 45.5
a.rotate_3d([angle1, angle2, angle3])
```

### Метод `intersection_distance`
На вход принимает объект класса `Ray` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Ray)). При вызове возвращает расстояние от начала луча до точки пересечения луча с гиперэллипсом.

Пример:
```Python
game = Game(cs, enlist)
game_hyper_ellipsoid = game.get_hyper_ellipsoid_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_hyper_ellipsoid(point, vec)
ray = Ray(coordinate_system, initpt, dir)
b = a.intersection_distance(ray)
```