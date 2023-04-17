`BilinearForm` - Метод, позволяющий найти билинейную форму матрицы
# Использование
Метод можно импортировать из `DimensionModule` следующим образом:
```Python
from DimensionModule import BilinearForm
```
## Параметры
`BilinearForm` принимает следующие параметры:
* `mat` - Объект класса `Matrix` (Подробнее об этом классе можно прочитать [здесь](https://github.com/FastestDan/AlphaVision/wiki/Matrix))
* `vec1` - Объект класса `Vector` (Подробнее об этом классе можно прочитать [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector))
* `vec2` - Объект класса `Vector`

Пример использования:
```Python
mat = Matrix([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
vec1 = Vector([[10], [11], [12]])
vec2 = Vector([[13], [14], [15]])
bilform = BilinearForm(mat, vec1, vec2)
```