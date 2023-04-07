`BilinearForm` - Метод, позволяющий найти билинейную форму матрицы
# Использование
Метод можно импортировать из `Alpha_Vision` следующим образом:

    from Alpha_Vision import BilinearForm

# Параметры и применение:
`BilinearForm` принимает следующие параметры:
* `mat` - Объект класса `Matrix` (Подробнее об этом классе можно прочитать [здесь](https://github.com/FastestDan/AlphaVision/wiki/Matrix))
* `vec1` - Объект класса `Vector` (Подробнее об этом классе можно прочитать [здесь](https://github.com/FastestDan/AlphaVision/wiki/Vector))
* `vec2` - Объект класса `Vector`

Пример использования:

    mat = Matrix([[a11, a12, a13], [a21, a22, a23], [a31, a32, a33]])
    vec1 = Vector([[b1], [b2], [b3]])
    vec2 = Vector([[c1], [c2], [c3]])
    bilform = BilinearForm(mat, vec1, vec2)