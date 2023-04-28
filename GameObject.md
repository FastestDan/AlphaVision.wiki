`GameObject` - Класс, наследуемый от класса `GameEntity`. Позволяет создавать различные объекты для игры

# Использование
Класс можно импортировать из `CoreModule` при помощи класса `Game` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Game)) следующим образом:

```Python
from CoreModule import Game
Game.get_entity_class()
```
## Параметры
`GameEntity` имеет следующие параметры:
*  `cs` - `CoordinateSystem` Список списков вещественных чисел (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `id` - `Identifier` Количество строк в матрице (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `properties` - Словарь, хранящий в себе свойства объекта

Пример инициализации игровой сущности:
```Python
game = Game(cs, enlist)
game_entity = game.get_entity_class()
a = game_entity()
```

При инициализации `GameEntity`, объект этого класса добавляется в список сущностей `entities` класса `Game`

## Методы:
### Наследуемые
Являясь наследником класса `Entity`, `GameEntity` имеет все методы `Entity`. О классе `Entity` и о его методах рассказывается [здесь](https://github.com/FastestDan/AlphaVision/wiki/Entity)


### CONSTRUCTION IS IN PROGRESS...