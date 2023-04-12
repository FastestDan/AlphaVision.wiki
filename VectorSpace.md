`VectorSpace` - Класс, позволяющий создавать векторные пространства

# Использование
Класс можно импортировать из `Alpha_Vision` следующим образом:
    
    import Alpha_Vision.VectorSpace as VectorSpace
## Параметры
`VectorSpace` имеет следующие параметры:
*  `veclist` - Список объектов класса `Vector`. Все вектора в списке имеют одинаковую размерность

Пример создания векторного пространства:
```Python
vector1 = Vector([[a1], [a2], [a3]])
vector2 = Vector([[b1], [b2], [b3]])
a = VectorSpace([vector1, vector2])
```
## Методы:
### Функция `scalar_product`

На входе принимает два базиса класса `Vector`(Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Matrix)). Возвращает скалярное произведение в векторном пространстве по базису

Пример:

    vector1 = Vector([[a1], [a2], [a3]])
    vector2 = Vector([[b1], [b2], [b3]])
    vector_space = VectorSpace([vector1, vector2])
    vector3 = Vector([[c1], [c2], [c3]])
    vector4 = Vector([[d1], [d2], [d3]])
    scalmul = vector_space.scalar_product(vector3, vector4)

### Функция `vector_form`
На входе принимает объект класса `Point`(Подробнее о классе [здесь](https://github.com/FastestDan/AlphaVision/wiki/Point)). Возвращает векторную форму пространства в заданной точке.

Пример:

    vector1 = Vector([[a1], [a2], [a3]])
    vector2 = Vector([[b1], [b2], [b3]])
    vector_space = VectorSpace([vector1, vector2])
    point = Point([[c1], [c2], [c3]])
    vecform = vector_space.vector_form(point)