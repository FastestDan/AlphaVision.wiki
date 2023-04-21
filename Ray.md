`Ray` - Класс, позволяющий создавать лучи

# Использование
Класс можно импортировать из `CoreModule` следующим образом:
```Python
from CoreModule import Ray
```
## Параметры
`Ray` имеет следующие параметры:
*  `cs` - Объект класса `CoordinateSystem`. (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/CoordinateSystem))
*  `initpt` - Объект класса `Point`. (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point))
*  `dir` - Объект класса `Vector`. (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector))

Пример создания точки:
```Python
point1 = Point([[0], [1], [0]])
vec1 = Vector([[5], [2], [9]])
vec2 = Vector([[9], [1], [6]])
vec3 = Vector([[13], [0], [10]])
vecspace = VectorSpace([vec1, vec2, vec3])
coordinate_system = CoordinateSystem(point1, vecspace)
initpt = Point([[1], [2], [3]])
dir = Vector([[4], [5], [6]])
ray = Ray(coordinate_system, initpt, dir)
```