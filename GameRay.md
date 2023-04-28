`GameRay` - Класс, наследуемый от класса `Ray`. Позволяет создавать различные лучи для игры
# Использование
Класс можно импортировать из `CoreModule` при помощи класса `Game` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Game)) следующим образом:

```Python
from CoreModule import Game
Game.get_ray_class()
```
## Параметры
`GameRay` имеет следующие параметры:
*  `cs` - Объект класса `CoordinateSystem`. (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `initpt` - Объект класса `Point`. (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point))
*  `dir` - Объект класса `Vector`. (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector))

Пример инициализации игрового луча:
```Python
game = Game(cs, enlist)
game_ray = game.get_ray_class()
initpt = Point([[1], [2], [3]])
dir = Vector([[4], [5], [6]])
a = game_ray(initpt, dir)
```
