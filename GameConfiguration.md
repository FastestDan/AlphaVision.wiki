`GameConfiguration` - Класс, позволяющий задавать конфигурацию игры

# Использование
Класс можно импортировать из `ConfigurationModule` следующим образом:

```Python
from lib.Engine.ConfigurationModule import GameConfiguration
```
## Параметры
`GameConfiguration` имеет следующие параметры:
*  `filepath` - строка, содержащая путь к файлу с конфигурацией.
*  `configuration` - словарь, содержащий параметры конфигурации.

Если при инициализации класса параметр `filepath` пустой, параметры будут загружены из файла, заданного по умолчанию.

Пример инициализации конфигурации по умолчанию:
```Python
a = GameConfiguration()
```

Пример инициализации конфигурации из файла:
```Python
a = GameConfiguration("config/TEST.txt")
```

## Методы:
### Метод `set_variable`
Принимает на себя имя параметра и его значение. При вызове добавляет параметр и его значение в `configuration`. Значение параметра можно не задавать, тогда его значение будет равно `None`.

Пример:
```Python
a = GameConfiguration()
item = "Name"
var = "Resetti"
a.set_variable(item, var)
```
### Метод `get_variable`
Принимает на себя имя параметра. При вызове возвращает значение параметра.

Пример:
```Python
a = GameConfiguration()
item = "Name"
a.get_variable(item)
```
### Метод `execute_file`
На вход принимает строку с адресом файла. При вызове загружает в `configuration` параметры из заданного файла.

Пример:
```Python
a = GameConfiguration()
a.execute_file("config/TEST.txt")
```
### Метод `save`
На вход принимает строку с адресом файла. При вызове сохраняет текущую конфигурацию в заданный файл. Если на входе ничего не передано, сохранение производится в файл из `filepath`, при условии, что он был задан при инициализации.

Пример:
```Python
a = GameConfiguration()
a.save("config/TEST.txt")
```