`EntitiesList` - Класс, позволяющий создавать список сущностей. Наследуется от стандартного метода `list`
# Использование
Класс можно импортировать из `CoreModule` следующим образом:
```Python    
from CoreModule import EntitiesList
```

Пример создания списка сущностей:
```Python
a = EntitiesList()
```

## Методы:
### Наследуемые функции
Являясь наследником `list`, `EntitiesList` имеет все методы `list`.

### Функция `get`
На вход принимает объект класса `Identifier` (Подробнее про `Identifier` [здесь](https://github.com/FastestDan/AlphaVision/wiki/Identifier)). Возвращает `Entity`, имеющий заданный `Identifier` (Подробнее про `Entity` [здесь](https://github.com/FastestDan/AlphaVision/wiki/Entity))

Пример:
```Python
entity1 = Entity(cs1)  # identifier = 0
entity2 = Entity(cs1)  # identifier = 1
a = EntitiesList()
a.append(entity1)
a.append(entity2)
id = 0
res = a.get(Identifier(id)) # res = Entity1
```
Также к элементам `entities` можно обратиться следующим образом:
```Python
entity1 = Entity(cs1)  # identifier = 0
entity2 = Entity(cs1)  # identifier = 1
a = EntitiesList()
a.append(entity1)
a.append(entity2)
id = 0
res = a[Identifier(id)] # res = Entity1
```

### Функция `exec`
На вход принимает функцию из класса `Entity` и два аргумента. При вызове применяет заданную функцию на все элементы `entities`
```Python
a = EntitiesList()
a.append(entity1)
a.append(entity2)
prop = "Power Up"
val = "Get"
a.exec(Entity.set_property, prop, val)
```
