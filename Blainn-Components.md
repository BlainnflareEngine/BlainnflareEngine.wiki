# Компоненты

## IDComponent
Содержит уникальный идентификатор uuid Entity.
Поля
* ID — UUID Entity (строка)

## TagComponent
Используется для логической маркировки Entity (игрок, враг, триггер и т.д.). По умолчанию создается при создании Entity.

Добавление
```lua
entity:AddTagComponent("PlayerEntity")
```

Методы
* GetTagComponent()
* HasTagComponent()
* RemoveTagComponent()

```lua
if entity:HasTagComponent() then
    if entity:GetTagComponent().Tag == "PlayerEntity" then
        -- логика игрока
    end
end
```

## TransformComponent
Определяет положение, вращение и масштаб Entity.

Методы
* AddTransformComponent()
* HasTransformComponent()
* GetTransformComponent()

Основные методы TransformComponent
* GetTranslation()
* SetTranslation(vec3)
* GetRotationEuler() -> Vec3
* SetRotationEuler(vec3)
* GetRotation() -> Quat
* SetRotation(Quat)
* GetScale()
* SetScale(vec3)
* GetTransform() -> Mat4
* SetTransform(matrix)
* Rotate(Vec3 YawPitchRoll)
* GetForwardVector()
* GetUpVector()
* GetRightVector()

## MeshComponent
Отвечает за визуальное представление Entity.

Методы
* Добавление через сцену
* HasMeshComponent()
* RemoveMeshComponent()
* GetMeshComponent()

Методы MeshComponent
* GetHandleIndex() — возвращает индекс меша в системе ресурсов

## ScriptingComponent
Хранит Lua-скрипты, прикреплённые к Entity.

Создание описано в Scripting System

## PhysicsComponent 
Компонент физики

⚠️ Добавление PhysicsComponent напрямую через Entity не поддерживается.

 Используйте функции из таблицы Physics:
```lua
Physics.CreateAttachPhysicsComponent(entity, ComponentShapeType.Box)
```
Получение
```lua
pc = entity:GetPhysicsComponent()
```

## AIControllerComponent - TODO
## CameraComponent - TODO
## еще там есть разные всякие

