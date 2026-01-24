# Physics
Подсистема Physics предоставляет доступ к физическим компонентам сущностей, управлению телами, запросам состояния и событиям столкновений.

 Используется для:
* добавления физики на Entity;
* управления движением и силами;
* обработки коллизий и триггеров;
* простых физических запросов (ray cast).

## Enum: PhysicsEventType
Тип физического события.

Значения
* PhysicsEventType.CollisionStarted - Начало столкновения двух физических тел.
* PhysicsEventType.CollisionEnded - Окончание столкновения.

## Enum: ComponentShapeType
Тип формы физического компонента. Используется при создании физического компонента или формы тела.

Значения
* ComponentShapeType.Sphere
* ComponentShapeType.Box
* ComponentShapeType.Capsule
* ComponentShapeType.Cylinder
* ComponentShapeType.Empty

## Enum: PhysicsComponentMotionType
Тип движения физического тела.
Значения
* PhysicsComponentMotionType.Static - Неподвижное тело (стены, пол).
* PhysicsComponentMotionType.Kinematic - Управляется кодом.
* PhysicsComponentMotionType.Dynamic - Полноценное физическое тело (гравитация, импульсы).

## Enum: EActivation
Определяет, нужно ли активировать физическое тело при изменении параметров. Обычно используется при изменении позиции, формы или типа движения.

Значения
* EActivation.DontActivate
* EActivation.Activate

## Тип: ShapeCreationSettings
Настройки создания формы физического тела. Используется при замене формы тела во время игры.

Конструктор
settings = ShapeCreationSettings(shapeType)

Поля
* shapeType — ComponentShapeType
* radius — радиус (для Sphere, Capsule, Cylinder)
* halfExtents — половинные размеры (для Box)
* halfCylinderHeight — половина высоты цилиндра(Capsule, Cylinder)

## Тип: PhysicsComponentSettings
Расширенные настройки физического компонента. Используется для полного контроля при создании физического компонента.

Конструктор
settings = PhysicsComponentSettings(entity, shapeType)

Поля (основные)
* entity — Entity
* activate — EActivation
* motionType — PhysicsComponentMotionType
* layer — физический слой
* isTrigger — boolean
* gravityFactor — множитель гравитации
* shapeSettings — ShapeCreationSettings

## Тип: ShapeRef
Ссылка на форму физического тела (read-only).

Методы
* IsValid() → bool
* Get() → внутренний указатель (для движка)

## Таблица: Physics
Глобальная таблица для работы с физикой.

### Функция: Physics.CreateAttachPhysicsComponent
Создаёт и присоединяет физический компонент к Entity.
Если используется settings, позволяет задать все параметры тела сразу.

Physics.CreateAttachPhysicsComponent(entity, shapeType)

Physics.CreateAttachPhysicsComponent(settings)

Пример
```lua
Physics.CreateAttachPhysicsComponent(e, ComponentShapeType.Box)
```

### Функция: Physics.HasPhysicsComponent
Проверяет, есть ли у Entity физический компонент.
```lua
local has = Physics.HasPhysicsComponent(entity)
```

### Функция: Physics.DestroyPhysicsComponent
Удаляет физический компонент у Entity.
```lua
Physics.DestroyPhysicsComponent(entity)
```

### Функции управления активностью тела
* Physics.IsBodyActive(entity)
* Physics.ActivateBody(entity)
* Physics.DeactivateBody(entity)

### BodyGetter
Возвращает объект-доступ только для чтения, позволяющий получить текущее состояние физического тела.
```lua
getter = Physics.GetBodyGetter(entity)
```

Основные методы
* GetPosition()
* GetRotation()
* GetVelocity()
* GetAngularVelocity()
* GetMotionType()
* GetGravityFactor()
* GetShape()
* GetShapeType()

### BodyUpdater
Возвращает объект для изменения состояния физического тела.
```lua
updater = Physics.GetBodyUpdater(entity)
```

Основные методы управления
* SetPosition(position, activation)
* SetRotation(rotation, activation)
* SetVelocity(velocity)
* AddVelocity(delta)
* AddImpulse(impulse)
* AddAngularImpulse(impulse)
* AddForce(force)
* SetMotionType(motionType, activation)
* SetGravityFactor(value)
* Управление формой
* SetSphereShapeSettings(radius)
* SetBoxShapeSettings(halfExtents)
* SetCapsuleShapeSettings(halfHeight, radius)
* SetCylinderShapeSettings(halfHeight, radius)
* ReplaceBodyShape(shapeSettings, activation)

### Функция: Physics.CastRay
```lua
local result = Physics.CastRay(origin, direction)
```

Возвращает
* nil, если ничего не пересечено (наверно)
* RayCastResult, если есть попадание


## Структура PhysicsEvent
* event.eventType — PhysicsEventType
* event.entity1 — UUID первой Entity
* event.entity2 — UUID второй Entity

Пример
```lua
function OnCollisionStarted(event)
    local scene = Engine.GetActiveScene()
    local e1uuid = event.entity1
    local e2uuid = event.entity2
    local e1 = scene:GetEntityWithUUID(e1uuid)
    local e2 = scene:GetEntityWithUUID(e2uuid)
end

function OnCollisionEnded(event)
    local scene = Engine.GetActiveScene()
    local e1uuid = event.entity1
    local e2uuid = event.entity2
    local e1 = scene:GetEntityWithUUID(e1uuid)
    local e2 = scene:GetEntityWithUUID(e2uuid)
end
```
