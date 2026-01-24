# Компоненты

## IDComponent
Содержит уникальный идентификатор uuid Entity.
Поля
* ID — UUID Entity (строка)

## TagComponent
Используется для логической маркировки Entity (игрок, враг, триггер и т.д.). По умолчанию создается при создании Entity.

Добавление
entity:AddTagComponent("PlayerEntity")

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
* GetRotationEuler()
* SetRotationEuler(vec3)
* GetScale()
* SetScale(vec3)
* GetTransform()
* SetTransform(matrix)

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

Методы
* AddScriptingComponent()
* HasScriptingComponent()
* GetScriptingComponent()

## PhysicsComponent 
Получение
```lua
pc = entity:GetPhysicsComponent()
```

## AIControllerComponent - TODO

⚠️ Добавление PhysicsComponent напрямую через Entity не поддерживается.

 Используйте функции из таблицы Physics:
```lua
Physics.CreateAttachPhysicsComponent(entity, ComponentShapeType.Box)
```
