# Common Types
Раздел Common Types содержит базовые математические и вспомогательные типы, доступные во всех Lua-скриптах движка.
 Эти типы используются практически во всех подсистемах: Transform, Physics, Rendering, Camera, Input, AI и т.д.
Сюда входят:
* векторы (Vec2, Vec3, Vec4);
* кватернионы (Quat);
* матрицы (Mat4);
* система логирования (Log).

## Vec2
Двумерный вектор.
Создание

```lua
local v = Vec2:new(x, y)
```

Поля
* x
* y

Операторы
* a + b
* a - b
* -a
* a * scalar
* a / scalar
* a == b

### Методы
* Length() → float Длина вектора.
* LengthSquared() → float Квадрат длины.
* Normalize() Нормализует вектор inplace.
* Dot(other) → float Скалярное произведение.
* Distance(a, b) → float Расстояние между двумя векторами.
* Clamp(min, max) Ограничивает компоненты в диапазоне.
* Lerp(a, b, float t) → Vec2 Линейная интерполяция.

## Vec3
Трёхмерный вектор.
Создание

```lua
v = Vec3:new(x, y, z)
```

Поля
* x
* y
* z

Операторы
* a + b
* a - b
* -a
* a * scalar
* a / scalar
* a == b


### Методы
* Length() → float
* LengthSquared() → float
* Normalize()
* Dot(other) → float
* Cross(other) → Vec3
* Distance(a, b) → float (static)
* Clamp(min, max)
* Lerp(a, b, float t) → Vec3 (static)

## Vec4
Четырёхмерный вектор.

Создание
```lua
v = Vec4:new(x, y, z, w)
```

Поля
* x
* y
* z
* w

Операторы
* a + b
* a - b
* -a
* a * scalar
* a / scalar
* a == b

### Методы
* Length()
* LengthSquared()
* Normalize()
* Dot(other)
* Distance(a, b) 
* Lerp(a, b, t) 

## Quat (Quaternion)
Кватернион, используется для представления вращений.

Создание
```lua
q = Quat:new(x, y, z, w)
```

Поля
* x
* y
* z
* w

Операторы
* a * b — композиция вращений
* a == b

### Методы
* Normalize() Нормализует кватернион inplace.
* GetNormalized() → Quat Возвращает нормализованную копию.
* Dot(other) → float
* Conjugate() → Quat
* Inverse() → Quat

## Mat4 (Matrix 4×4) - не тестировано
Матрица 4×4, используется для трансформаций.

Создание
```lua
m = Mat4:new()
```
Операторы
* a * b — умножение матриц


Фабричные функции
* Mat4:CreateTranslation(vec3)
* Mat4:CreateScale(x, y, z)
* Mat4:CreateScaleVec(vec3)
* Mat4:CreateScaleUniform(s)
* Mat4:CreateRotationX(rad)
* Mat4:CreateRotationY(rad)
* Mat4:CreateRotationZ(rad)
* Mat4:CreateFromQuaternion(quat)

### Методы
* Transpose() → Mat4
* Invert() → Mat4
* ToEuler() → Vec3

Константы
Mat4:Mat4Identity Глобально доступная единичная матрица.

Log
Глобальная таблица для логирования.
Функции

* Log.Trace(message)
* Log.Debug(message)
* Log.Info(message)
* Log.Warn(message)
* Log.Error(message)
* Log.Fatal(message)

Пример
```lua
Log.Info("Player spawned")
Log.Warn("Low health")
Log.Error("Failed to load resource")
```