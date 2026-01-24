Common Types (Lua API)
Раздел Common Types содержит базовые математические и вспомогательные типы, доступные во всех Lua-скриптах движка.
 Эти типы используются практически во всех подсистемах: Transform, Physics, Rendering, Camera, Input, AI и т.д.
Сюда входят:
векторы (Vec2, Vec3, Vec4);


кватернионы (Quat);


матрицы (Mat4);


геометрические примитивы (Plane, Rect, Ray);


служебные структуры (Viewport, Color);


система логирования (Log).



Vec2
Двумерный вектор.
Создание
v = Vec2()
v = Vec2(x, y)
v = Vec2(x, y)        -- через вызов

Поля
x


y


Операторы
a + b


a - b


-a


a * scalar


a / scalar


a == b


Методы
Length() → float
 Длина вектора.


LengthSquared() → float
 Квадрат длины (быстрее, без sqrt).


Normalize()
 Нормализует вектор на месте.


Dot(other) → float
 Скалярное произведение.


Distance(a, b) → float (static)
 Расстояние между двумя векторами.


Clamp(min, max)
 Ограничивает компоненты в диапазоне.


Lerp(a, b, t) → Vec2 (static)
 Линейная интерполяция.



Vec3
Трёхмерный вектор.
Создание
v = Vec3()
v = Vec3(x, y, z)

Также может автоматически создаваться из Lua-таблицы:
v = { x = 1, y = 2, z = 3 }

Поля
x


y


z


Операторы
a + b


a - b


-a


a * scalar


a / scalar


a == b


Методы
Length() → float


LengthSquared() → float


Normalize()


Dot(other) → float


Cross(other) → Vec3


Distance(a, b) → float (static)


Clamp(min, max)


Lerp(a, b, t) → Vec3 (static)



Vec4
Четырёхмерный вектор.
Создание
v = Vec4()
v = Vec4(x, y, z, w)

Поля
x


y


z


w


Операторы
a + b


a - b


-a


a * scalar


a / scalar


a == b


Методы
Length()


LengthSquared()


Normalize()


Dot(other)


Distance(a, b) (static)


Lerp(a, b, t) (static)



Quat (Quaternion)
Кватернион, используется для представления вращений.
Создание
q = Quat()
q = Quat(x, y, z, w)

Также может быть создан из таблицы:
q = { x = 0, y = 0, z = 0, w = 1 }

Поля
x


y


z


w


Операторы
a * b — композиция вращений


a == b


Методы
Normalize()
 Нормализует кватернион на месте.


GetNormalized() → Quat
 Возвращает нормализованную копию.


Dot(other) → float


Conjugate() → Quat


Inverse() → Quat



Mat4 (Matrix 4×4)
Матрица 4×4, используется для трансформаций.
Создание
m = Mat4()

Операторы
a * b — умножение матриц


Фабричные функции
Mat4.CreateTranslation(vec3)


Mat4.CreateScale(x, y, z)


Mat4.CreateScaleVec(vec3)


Mat4.CreateScaleUniform(s)


Mat4.CreateRotationX(angle)


Mat4.CreateRotationY(angle)


Mat4.CreateRotationZ(angle)


Mat4.CreateFromQuaternion(quat)


Методы
Transpose() → Mat4


Invert() → Mat4


ToEuler() → Vec3


Константы
Mat4Identity
 Глобально доступная единичная матрица.



Plane
Математическая плоскость.
Создание
p = Plane()

Методы / Свойства
Normal() → Vec3


SetNormal(vec3)


D() → float


SetD(value)


Операторы
a == b



Rect
Прямоугольник (2D).
Создание
r = Rect()
r = Rect(x, y, width, height)

Поля
x


y


width


height


Операторы
a == b



Ray
Луч в 3D-пространстве.
Создание
ray = Ray()
ray = Ray(position, direction)

Поля
position — Vec3


direction — Vec3


Операторы
a == b


Используется, например, в raycast-запросах.

Viewport
Описание области экрана.
Создание
vp = Viewport()
vp = Viewport(x, y, width, height)

Поля
x


y


width


height


minDepth


maxDepth


Операторы
a == b



Color
Цвет в формате RGBA.
Создание
c = Color()
c = Color(r, g, b, a)

Свойства
R


G


B


A


Методы
ToVector3() → Vec3


ToVector4() → Vec4


Операторы
a == b



Log
Глобальная таблица для логирования.
Функции
Log.Trace(message)


Log.Debug(message)


Log.Info(message)


Log.Warn(message)


Log.Error(message)


Log.Fatal(message)


Пример
Log.Info("Player spawned")
Log.Warn("Low health")
Log.Error("Failed to load resource")
