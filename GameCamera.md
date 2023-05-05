`GameCamera` - Класс, наследуемый от класса `GameObject`

# Использование
Класс можно импортировать из `CoreModule` при помощи класса `Game` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Game)) следующим образом:

```Python
from CoreModule import Game
Game.get_camera_class()
```
## Параметры
`GameCamera` имеет следующие параметры:
*  `pos` - Объект класса `Point` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point))
*  `fov` - Вещественное число
*  `drawdist` - Вещественное число
*  `look_at` - Объект класса `Point`. Обозначает точку обзора камеры.
*  `direction` - Объект класса `Vector` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector)). Обозначает направление обзора камеры.

При инициализации класса `GameCamera` можно задать либо позицию камеры, либо направление её обзора. 

Пример инициализации игровой камеры с направлением обзора:
```Python
game = Game(cs, enlist)
game_camera = game.get_camera_class()
point = Point([0, 0, 0])
fov = 120.0
drawdist = 50.0
vec = Vector([1, 2, 3])
a = game_camera(point, fov, drawdist, vec)
```

Пример инициализации игровой камеры с точкой обзора:
```Python
game = Game(cs, enlist)
game_camera = game.get_camera_class()
point = Point([0, 0, 0])
fov = 120.0
drawdist = 50.0
position = Point([0, 2, 4])
a = game_camera(point, fov, drawdist, position)
```

## Методы:
### Наследуемые
Являясь наследником класса `GameObject`, `GameCamera` имеет все методы `GameObject`. О классе `GameObject` и о его методах рассказывается [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameObject)