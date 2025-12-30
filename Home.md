# Welcome to the BlainnflareEngine wiki!

Видео тут: [blainnflare_showcase.mp4](https://drive.google.com/file/d/1BbJASKPNuBct_w8ygHEzsawFQ1esSUP-/view?usp=drive_link)

Красный цвет типов и функций значит, что API будет убран из lua.

Желтый - тип необходимо проверить, возможно перенести в категорию красных.

## Input 

Подсистема Input позволяет подписываться на события клавиатуры и мыши из Lua-скриптов.
 Скрипт может добавлять и удалять слушатели (event listeners), которые вызываются движком при возникновении соответствующих событий ввода.

### Enum: InputEventType

Тип события ввода, на которое можно подписаться.

Значения
* InputEventType.MouseMoved
* InputEventType.MouseScrolled - Прокрутка колеса мыши.
* InputEventType.MouseButtonPressed
* InputEventType.MouseButtonReleased
* InputEventType.MouseButtonHeld
* InputEventType.KeyPressed
* InputEventType.KeyReleased
* InputEventType.KeyHeld

Пример использования
Input.AddEventListener(InputEventType.KeyPressed, function(event)
    if event.key == 32 then
        Log.Info("Space pressed")
    end
end)
Enum: MouseButton
Используется в событиях мыши.
Значения
MouseButton.Left
MouseButton.Right
MouseButton.Middle
MouseButton.X1
MouseButton.X2
Пример
Input.AddEventListener(InputEventType.MouseButtonPressed, function(event)
    if event.button == MouseButton.Left then
        Log.Info("Left mouse button pressed")
    end
end)
Таблица: Input
Глобальная таблица, содержащая функции для работы с вводом.
Функция: Input.AddEventListener
listenerHandle = Input.AddEventListener(eventType, callback)
Параметры
eventType (InputEventType) 
callback (function(event))
 Lua-функция, вызываемая при наступлении события.
Возвращаемое значение
listenerHandle (number)
 Уникальный идентификатор слушателя.
 Используется для последующего удаления слушателя через RemoveEventListener.
Описание
Регистрирует Lua-слушатель событий ввода.
 На стороне движка создаётся внутренний обработчик, который:
преобразует нативное событие ввода в Lua-таблицу;
вызывает переданную Lua-функцию;


автоматически логирует ошибки Lua, если callback завершился с ошибкой.


⚠️ Важно: слушатели не удаляются автоматически.
 Их необходимо явно удалять (обычно в OnDestroy), чтобы ИЗБЕЖАТЬ ПАДЕНИЯ ДВИЖКА.
Структура объекта event
В callback передаётся таблица event.
 Состав таблицы зависит от типа события:
Общие поля
event.type — числовое значение InputEventType
Клавиатура (KeyPressed, KeyReleased, KeyHeld)
event.key — код клавиши (см. KeyCodes, используется как число)


Input.AddEventListener(InputEventType.KeyHeld, function(event)
    if event.key == 87 then -- W
        -- движение вперёд
    end
end)

Мышь — кнопки (MouseButtonPressed, MouseButtonReleased, MouseButtonHeld)
event.button — значение из MouseButton
Мышь — движение (MouseMoved)
event.x — позиция курсора по X
event.y — позиция курсора по Y
Мышь — прокрутка (MouseScrolled)
event.xOffset — горизонтальная прокрутка
event.yOffset — вертикальная прокрутка



Функция: Input.RemoveEventListener
Input.RemoveEventListener(eventType, listenerHandle)
Параметры
eventType (InputEventType)
 Тип события, для которого был зарегистрирован слушатель.
listenerHandle (number)
 Идентификатор, полученный из AddEventListener.
Описание
Удаляет ранее зарегистрированный слушатель событий ввода.
 После вызова:
callback больше не будет вызываться;
связанные ресурсы на стороне движка освобождаются.
Пример
local handle = nil

function OnStart()
    handle = Input.AddEventListener(InputEventType.KeyPressed, function(event)
        Log.Info("Key pressed")
    end)
end

function OnDestroy()
    if handle ~= nil then
        Input.RemoveEventListener(InputEventType.KeyPressed, handle)
    end
end
Рекомендации по использованию
Всегда сохраняйте listenerHandle, возвращаемый AddEventListener.
Всегда удаляйте слушатели в OnDestroy.


Physics
Подсистема Physics предоставляет доступ к физическим компонентам сущностей, управлению телами, запросам состояния и событиям столкновений.
 Используется для:
добавления физики на Entity;
управления движением и силами;
обработки коллизий и триггеров;
простых физических запросов (ray cast).
Enum: PhysicsEventType
Тип физического события.
Значения
PhysicsEventType.CollisionStarted
 Начало столкновения двух физических тел.
PhysicsEventType.CollisionEnded
 Окончание столкновения.
Пример
Physics.AddEventListener(PhysicsEventType.CollisionStarted, function(event)
    Log.Info("Collision started between " .. event.entity1 .. " and " .. event.entity2)
end)


Enum: ComponentShapeType
Тип формы физического компонента.
Значения
ComponentShapeType.Sphere
ComponentShapeType.Box
ComponentShapeType.Capsule
ComponentShapeType.Cylinder
ComponentShapeType.Empty


Используется при создании физического компонента или формы тела.
Enum: PhysicsComponentMotionType
Тип движения физического тела.
Значения
PhysicsComponentMotionType.Static
 Неподвижное тело (стены, пол).


PhysicsComponentMotionType.Kinematic
 Управляется кодом, но участвует в коллизиях.


PhysicsComponentMotionType.Dynamic
 Полноценное физическое тело (гравитация, импульсы).


Enum: EActivation
Определяет, нужно ли активировать физическое тело при изменении параметров.
Значения
EActivation.DontActivate
EActivation.Activate
Обычно используется при изменении позиции, формы или типа движения.
Тип: ShapeCreationSettings
Настройки создания формы физического тела.
Конструктор
settings = ShapeCreationSettings(shapeType)
Поля
shapeType — ComponentShapeType
radius — радиус (для Sphere, Capsule, Cylinder)
halfExtents — половинные размеры (для Box)
halfCylinderHeight — половина высоты цилиндра


Используется при замене формы тела во время игры.
Тип: PhysicsComponentSettings
Расширенные настройки физического компонента.
Конструктор
settings = PhysicsComponentSettings(entity, shapeType)
Поля (основные)
entity — Entity
activate — EActivation
motionType — PhysicsComponentMotionType
layer — физический слой
isTrigger — boolean
gravityFactor — множитель гравитации
shapeSettings — ShapeCreationSettings
Используется для полного контроля при создании физического компонента.
Тип: ShapeRef
Ссылка на форму физического тела (read-only).
Методы
IsValid() → bool
Get() → внутренний указатель (для движка)
Таблица: Physics
Глобальная таблица для работы с физикой.
Функция: Physics.CreateAttachPhysicsComponent
Physics.CreateAttachPhysicsComponent(entity, shapeType)
или
Physics.CreateAttachPhysicsComponent(settings)
Описание
Создаёт и присоединяет физический компонент к Entity.
 Если используется settings, позволяет задать все параметры тела сразу.
Пример
Physics.CreateAttachPhysicsComponent(e, ComponentShapeType.Box)
Функция: Physics.HasPhysicsComponent
has = Physics.HasPhysicsComponent(entity)
Проверяет, есть ли у Entity физический компонент.
Функция: Physics.DestroyPhysicsComponent
Physics.DestroyPhysicsComponent(entity)
Удаляет физический компонент у Entity.
Управление активностью тела
Physics.IsBodyActive(entity)
Physics.ActivateBody(entity)
Physics.DeactivateBody(entity)
BodyGetter
getter = Physics.GetBodyGetter(entity)
Возвращает объект-доступ только для чтения, позволяющий получить текущее состояние физического тела.
Основные методы
GetPosition()
GetRotation()
GetVelocity()
GetAngularVelocity()
GetMotionType()
GetGravityFactor()
GetShape()
GetShapeType()
BodyUpdater
updater = Physics.GetBodyUpdater(entity)
Возвращает объект для изменения состояния физического тела.
Основные методы управления
SetPosition(position, activation)
SetRotation(rotation, activation)
SetVelocity(velocity)
AddVelocity(delta)
AddImpulse(impulse)
AddAngularImpulse(impulse)
AddForce(force)
SetMotionType(motionType, activation)
SetGravityFactor(value)
Управление формой
SetSphereShapeSettings(radius)
SetBoxShapeSettings(halfExtents)
SetCapsuleShapeSettings(halfHeight, radius)
SetCylinderShapeSettings(halfHeight, radius)
ReplaceBodyShape(shapeSettings, activation)
Функция: Physics.CastRay
result = Physics.CastRay(origin, direction)
Возвращает
?nil, если ничего не пересечено
RayCastResult, если есть попадание


Используется для:
проверки линии видимости;


стрельбы;


взаимодействия с миром.



Физические события
Функция: Physics.AddEventListener
listenerHandle = Physics.AddEventListener(eventType, callback)

Структура event
event.eventType — PhysicsEventType


event.entity1 — UUID первой Entity


event.entity2 — UUID второй Entity


Пример
Physics.AddEventListener(PhysicsEventType.CollisionStarted, function(event)
    local scene = Engine.GetActiveScene()
    local e1 = scene:GetEntityWithUUID(event.entity1)
    local e2 = scene:GetEntityWithUUID(event.entity2)
end)


Функция: Physics.RemoveEventListener
Physics.RemoveEventListener(eventType, listenerHandle)

Удаляет ранее добавленный слушатель физического события.
⚠️ Обязательно вызывать в OnDestroy.

Engine, Scene, Entity и компоненты (Lua API)
Этот раздел описывает базовые сущности движка, с которыми работает большинство Lua-скриптов:
доступ к движку и активной сцене;


работа с Entity;


добавление и управление компонентами.



Engine
Глобальная таблица Engine предоставляет доступ к состоянию движка и активной сцене.
Таблица: Engine

Функция: Engine.GetContentDirectory
path = Engine.GetContentDirectory()

Возвращает текущую директорию контента движка.

Функция: Engine.SetContentDirectory
Engine.SetContentDirectory(path)

Устанавливает директорию контента.

Функция: Engine.SetDefaultContentDirectory
Engine.SetDefaultContentDirectory()

Сбрасывает директорию контента к значению по умолчанию.

Функция: Engine.GetActiveScene
scene = Engine.GetActiveScene()

Возвращает активную сцену или nil, если сцена отсутствует.
⚠️ Большинство операций с Entity выполняется через активную сцену.

Функция: Engine.ClearActiveScene
Engine.ClearActiveScene()

Удаляет активную сцену.
Компоненты
Компоненты добавляют Entity данные и поведение.
 Entity может иметь несколько компонентов разных типов.

IDComponent (только чтение)
Содержит уникальный идентификатор Entity.
Поля
ID — UUID Entity (строка)



TagComponent
Используется для логической маркировки Entity (игрок, враг, триггер и т.д.).
Добавление
entity:AddTagComponent("PlayerEntity")

Методы
GetTagComponent()


HasTagComponent()


RemoveTagComponent()


Поле
Tag — строка


if entity:HasTagComponent() then
    if entity:GetTagComponent().Tag == "PlayerEntity" then
        -- логика игрока
    end
end


TransformComponent
Определяет положение, вращение и масштаб Entity.
Добавление
entity:AddTransformComponent()

Проверка и получение
entity:HasTransformComponent()
tc = entity:GetTransformComponent()

Основные методы
GetTranslation()


SetTranslation(vec3)


GetRotationEuler()


SetRotationEuler(vec3)


GetScale()


SetScale(vec3)


GetTransform()


SetTransform(matrix)


Используется для:
перемещения объектов;


визуального позиционирования;


синхронизации с физикой.



MeshComponent
Отвечает за визуальное представление Entity.
Проверка и удаление
entity:HasMeshComponent()
entity:RemoveMeshComponent()

Получение
mesh = entity:GetMeshComponent()

Методы
GetHandleIndex() — возвращает индекс меша в системе ресурсов


⚠️ Добавление MeshComponent обычно происходит через Scene, а не напрямую.

ScriptingComponent
Хранит Lua-скрипты, прикреплённые к Entity.
Добавление
entity:AddScriptingComponent()

Проверка и получение
entity:HasScriptingComponent()
sc = entity:GetScriptingComponent()

Методы
ListScripts() — возвращает список UUID прикреплённых скриптов


Используется для:
отладки;


динамического управления скриптами.



PhysicsComponent (ограниченно)
Получение
pc = entity:GetPhysicsComponent()

⚠️ Добавление PhysicsComponent напрямую через Entity не поддерживается.
 Используйте функции из таблицы Physics:
Physics.CreateAttachPhysicsComponent(entity, ComponentShapeType.Box)


Типичный шаблон работы с Entity
local scene = Engine.GetActiveScene()
local e = scene:GetEntityWithUUID(OwningEntity)

if not e:HasTransformComponent() then
    e:AddTransformComponent()
end

e:AddTagComponent("Interactable")

\Scene (Lua API)
Scene — это контейнер всех Entity в текущем уровне.
 Через сцену выполняются все основные операции с сущностями: создание, поиск, удаление и работа с иерархией.
Сцена обычно получается через Engine.GetActiveScene().

Получение активной сцены
scene = Engine.GetActiveScene()

Описание
Возвращает текущую активную сцену или nil, если сцена не загружена.
⚠️ Всегда проверяйте результат перед использованием.
local scene = Engine.GetActiveScene()
if not scene then return end


Создание Entity
Функция: Scene:CreateEntity
entity = scene:CreateEntity(name, withUUID)

Параметры
name (string)
 Имя Entity (для отладки и редактора).


withUUID (boolean)
 Если true, Entity получает стабильный UUID (используется в скриптах и сохранениях).


Возвращает
Entity — созданную сущность.


Пример
local enemy = scene:CreateEntity("Enemy", true)
enemy:AddTransformComponent()
enemy:AddTagComponent("Enemy")


Удаление Entity
Функция: Scene:DestroyEntity
scene:DestroyEntity(entity)

Описание
Полностью удаляет Entity из сцены:
уничтожаются все компоненты;


разрываются связи с детьми;


физические и скриптовые ресурсы освобождаются.


⚠️ После удаления Entity становится невалидной.

Поиск Entity по UUID
Функция: Scene:GetEntityWithUUID
entity = scene:GetEntityWithUUID(uuid)

Параметры
uuid (string) — UUID Entity.


Возвращает
Entity, если найдена


невалидную Entity, если не найдена


Пример
local e = scene:GetEntityWithUUID(OwningEntity)
if e:IsValid() then
    Log.Info("Owner entity found")
end


Проверка валидности Entity
if entity:IsValid() then
    -- можно работать
end

Используйте всегда при работе с:
событиями;


сохранёнными ссылками;


результатами поиска.



Иерархия Entity в сцене
Сцена поддерживает иерархию родитель–потомок.
Получение родителя
parentUUID = entity:GetParentUUID()

Возвращает UUID родительской Entity или пустую строку.

Установка родителя
entity:SetParent(parentEntity)

Entity становится дочерней по отношению к parentEntity.

Получение детей
children = entity:Children()

Возвращает
Lua-таблицу UUID всех дочерних Entity.
for i, childUUID in ipairs(entity:Children()) do
    local child = scene:GetEntityWithUUID(childUUID)
end


Проверки иерархии
entity:IsAncestorOf(otherEntity)


entity:IsDescendantOf(otherEntity)


Используются для логики, AI и UI.

Работа с компонентами через Scene
Сама Scene не управляет компонентами напрямую, но:
она гарантирует, что Entity существует;


через неё получаются Entity для дальнейшей работы с компонентами.


Пример типичного сценария:
local scene = Engine.GetActiveScene()
local e = scene:GetEntityWithUUID(OwningEntity)

if not e:HasTransformComponent() then
    e:AddTransformComponent()
end


Scene и скрипты
Все Lua-скрипты работают в контексте активной сцены.


OwningEntity — UUID Entity, к которой привязан скрипт.


При уничтожении сцены:


все Entity уничтожаются;


вызывается OnDestroy у скриптов.



Типовой шаблон работы со сценой
function OnStart()
    local scene = Engine.GetActiveScene()
    if not scene then return end

    local owner = scene:GetEntityWithUUID(OwningEntity)
    if not owner:IsValid() then return end

    if not owner:HasTransformComponent() then
        owner:AddTransformComponent()
    end
end


Рекомендации
Всегда проверяйте scene ~= nil


Не храните Entity между сценами


Проверяйте Entity:IsValid() в событиях


Удаляйте созданные Entity вручную (или в OnDestroy)


Используйте UUID для:


событий;


связей;


сохранений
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


Рекомендации
Используйте LengthSquared() вместо Length() в условиях.


Для вращений всегда используйте Quat, а не Vec3.


Матрицы создавайте через фабричные функции (CreateTranslation, CreateScale).


Normalize() изменяет объект — если нужна копия, используйте GetNormalized().


Для отладки и логики используйте Log, а не print.