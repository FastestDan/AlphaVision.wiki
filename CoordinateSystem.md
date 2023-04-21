`CoordinateSystem` - Класс, позволяющий создавать системы координат

# Использование
Класс можно импортировать из `DimensionModule` следующим образом:
```Python
from DimensionModule import CoordinateSystem
```
## Параметры
`CoordinateSystem` имеет следующие параметры:
*  `point` - Объект класса `Point`. (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point))
*  `vecspace` - Объект класса `VectorSpace`. (Подробнее [здесь](https://github.com/FastestDan/AlphaVision/wiki/VectorSpace))

Пример создания точки:
```Python
point1 = Point([[0], [1], [0]])
vec1 = Vector([[5], [2], [9]])
vec2 = Vector([[9], [1], [6]])
vec3 = Vector([[13], [0], [10]])
vecspace = VectorSpace([vec1, vec2, vec3])
coordinate_system = CoordinateSystem(point1, vecspace)
```