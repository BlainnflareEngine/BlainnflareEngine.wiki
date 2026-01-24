# Welcome to the BlainnflareEngine wiki!

Видео тут: [blainnflare_showcase.mp4](https://drive.google.com/file/d/1BbJASKPNuBct_w8ygHEzsawFQ1esSUP-/view?usp=drive_link)

# Engine
Глобальная таблица Engine предоставляет доступ к состоянию движка и активной сцене.

## Таблица: Engine
### Функция: Engine.GetContentDirectory
Возвращает текущую директорию контента движка.
```lua
local path = Engine.GetContentDirectory()
```

### Функция: Engine.GetActiveScene
Возвращает активную сцену.⚠️ Большинство операций с Entity выполняется через активную сцену.
```lua
scene = Engine.GetActiveScene()
```

Типичный шаблон работы с Entity
```lua
local scene = Engine.GetActiveScene()
local e = scene:GetEntityWithUUID(OwningEntity)

if not e:HasTransformComponent() then
    e:AddTransformComponent()
end
```

Из редактора можно скопировать UUID сущности и сохранить эту строку в качестве переменной в Lua скрипте. После чего её можно найти:
```lua
local customID = "5e1bb2cd-3ea3-46aa-97f8-340c8f95b52f"
local scene = Engine.GetActiveScene()
local e = scene:GetEntityWithUUID(customID)
```
Это замена привычной сериализации из Unity или Unreal Engine

#Scene
Scene — это контейнер всех Entity в текущем уровне.
 Через сцену выполняются все основные операции с сущностями: создание, поиск, работа с иерархией.

Получение активной сцены
```lua
scene = Engine.GetActiveScene()
```

Создание Entity
Функция: Scene:CreateEntity

entity = scene:CreateEntity(name, bool onSceneChanged)
```lua
local enemy = scene:CreateEntity("Enemy", true)
```

Удаление Entity
Функция: Scene:DestroyEntity
```lua
scene:DestroyEntity(entity)
```

Полностью удаляет Entity из сцены:
уничтожаются все компоненты;
⚠️ После удаления Entity становится невалидной.

Поиск Entity по UUID
Функция: Scene:GetEntityWithUUID
entity = scene:GetEntityWithUUID(uuid)

Пример
```lua
local e = scene:GetEntityWithUUID(OwningEntity)
if e:IsValid() then
    Log.Info("Owner entity found")
end
```

## Иерархия Entity в сцене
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





