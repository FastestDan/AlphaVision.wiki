`GameConsole` - Класс, наследуемый от `GameCanvas`. Отвечает за создание экрана.

# Использование
Класс можно импортировать из `VisualisationModule` следующим образом:

```Python
from lib.Engine.Visualisation import GameConsole
```
## Параметры
`Game` имеет следующие параметры:
*  `n` - Ширина экрана
*  `m` - Высота экрана
*  `distances` - Объект класса `Matrix` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Matrix)). Содержит в себе расстояния до объектов.
*  `out` - Объект класса `Matrix` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Matrix)) Содержит в себе символы, высчитанные при помощи `distances`.

Пример инициализации игры:
```Python
a = GameConsole(100, 20)
```

## Методы:
### Метод `draw`
Является скриптом отрисовки экрана. На вход принимает экран и ключ. При вызове выводит экран из `out`

Пример:
```Python
a = GameConsole(100, 20)
myscreen = curses.initscr()
a.draw(myscreen)
```
### Метод `update`
Является скриптом обновления программы. На входе принимает объект класса `GameCamera` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/GameCamera)) и объект класса `EntitiesList` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/EntitiesList)). При вызове обновляет расстояния в `distances`

Пример:
```Python
a = GameConsole(100, 20)
a.update(player = Game.get_camera_class()(Point([-100, -100, 1]), 80, 3000, Vector([1, 1, 0])), EntitiesList([])
```
