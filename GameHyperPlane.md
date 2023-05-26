`GameHyperPlane` - Класс, наследуемый от класса `GameObject`. Позволяет создавать гиперплоскости

# Использование
Класс можно импортировать из `CoreModule` при помощи класса `Game` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Game)) следующим образом:

```Python
from CoreModule import Game
Game.get_hyper_plane_class()
```
## Параметры
`GameHyperPlane` имеет следующие параметры:
*  `position` - Объект класса `Point` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point)) Обозначает позицию гиперплоскости.
*  `normal` - Объект класса `Vector` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector)) Обозначает нормаль гиперплоскости.
*  `cs` - Объект класса `CoordinateSystem` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `id` - Объект класса `Identifier` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Identifier))
*  `properties` - Словарь, хранящий в себе свойства гиперплоскости

Пример инициализации гиперплоскости:
```Python
game = Game(cs, enlist)
game_hyper_plane = game.get_hyper_plane_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_hyper_plane(point, vec)
```

## Методы:
### Наследуемые
Являясь наследником класса `GameObject`, `GameHyperPlane` имеет все методы `GameObject`. О классе `GameObject` и о его методах рассказывается [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameObject)

### Метод `intersection_distance`
На вход принимает объект класса `Ray` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Ray)). При вызове возвращает расстояние от начала луча до точки пересечения луча с гиперплоскостью.

Пример:
```Python
game = Game(cs, enlist)
game_hyper_plane = game.get_hyper_plane_class()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = game_hyper_plane(point, vec)
ray = Ray(coordinate_system, initpt, dir)
b = a.intersection_distance(ray)
```