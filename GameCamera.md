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

При инициализации `GameCamera` принимает объект либо класса `Point`, символизирующий позицию камеры, либо класса `Vector` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector)), символизирующий направление обзора камеры

Пример инициализации игровой камеры:
```Python
game = Game(cs, enlist)
game_camera = game.get_camera_class()
point = Point([0, 0, 0])
fov = 120.0
drawdist = 50.0
vec = Vector([1, 2, 3])
a = game_camera(point, fov, drawdist, vec)
```

## Методы:
### Наследуемые
Являясь наследником класса `GameObject`, `GameCamera` имеет все методы `GameObject`. О классе `GameObject` и о его методах рассказывается [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameObject)