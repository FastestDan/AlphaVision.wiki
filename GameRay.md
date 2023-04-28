`GameRay` - Класс, наследуемый от класса `Ray`. Позволяет создавать различные объекты для игры
# Использование
Класс можно импортировать из `CoreModule` при помощи класса `Game` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Game)) следующим образом:

```Python
from CoreModule import Game
Game.get_ray_class()
```
## Параметры
`GameRay` имеет следующие параметры:
*  `cs` - `CoordinateSystem` Список списков вещественных чисел (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `initpt` - `Identifier` Количество строк в матрице (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `dir` - Словарь, хранящий в себе свойства объекта

Пример инициализации игровой сущности:
```Python
game = Game(cs, enlist)
game_ray = game.get_ray_class()
initpt = Point([[1], [2], [3]])
dir = Vector([[4], [5], [6]])
a = game_entity(initpt, dir)
```
