`VectorSpace` - Класс, позволяющий создавать векторные пространства

# Использование
Класс можно импортировать из `Alpha_Vision` следующим образом:
```Python
import Alpha_Vision.VectorSpace as VectorSpace
```
## Параметры
`VectorSpace` имеет следующие параметры:
*  `veclist` - Список объектов класса `Vector`. Все вектора в списке имеют одинаковую размерность

Пример создания векторного пространства:
```Python
vector1 = Vector([[1], [2], [3]])
vector2 = Vector([[4], [5], [6]])
a = VectorSpace([vector1, vector2])
```
## Методы:
### Функция `scalar_product`

На входе принимает два базиса класса `Vector`(Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Matrix)). Возвращает скалярное произведение в векторном пространстве по базису

Пример:
```Python
vector1 = Vector([[1], [2], [3]])
vector2 = Vector([[4], [5], [6]])
vector_space = VectorSpace([vector1, vector2])
vector3 = Vector([[7], [8], [9]])
vector4 = Vector([[10], [11], [12]])
scalmul = vector_space.scalar_product(vector3, vector4)
```
### Функция `vector_form`
На входе принимает объект класса `Point`(Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point)). Возвращает векторную форму пространства в заданной точке.

Пример:
```Python
vector1 = Vector([[1], [2], [3]])
vector2 = Vector([[4], [5], [6]])
vector_space = VectorSpace([vector1, vector2])
point = Point([[1], [1], [1]])
vecform = vector_space.vector_form(point)
```