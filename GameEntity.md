`GameEntity` - Класс, наследуемый от класса `Entity`. Позволяет создавать различные сущности для игры

# Использование
Класс можно импортировать из `CoreModule` при помощи класса `Game` (Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Game)) следующим образом:

```Python
from CoreModule import Game
Game.get_entity_class()
```
## Параметры
`GameEntity` имеет следующие параметры:
*  `cs` - Объект класса `CoordinateSystem` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `id` - Объект класса `Identifier` (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Identifier))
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
