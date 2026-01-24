# Scripting

Подсистема Scripting предоставляет доступ к Lua-скриптам, привязанным к сущностям, управлению их жизненным циклом и обмену данными между C++ и Lua.

Используется для:

* добавления Lua-скриптов на Entity;
* загрузки и выгрузки скриптов;
* обмена значений между скриптами;
* организации логики поведения сущностей;

## OwningEntity
В каждом скрипте определена переменная OwningEntity, которая является строкой uuid entity, на которой висит этот скрипт. С помощью него можно получить сам entity через active scene движка (см. Scene)

## Структура Lua-скрипта

Типичный Lua-скрипт может определять следующие функции:

```lua
function OnStart()
end

function OnUpdate(dt)
end

function OnDestroy()
end

function OnCollisionStarted(event)
end

function OnCollisionEnded(event)
end
```
* OnStart — вызывается при загрузке скрипта (если callOnStart = true)
* OnUpdate — вызывается каждый кадр
* OnDestroy — вызывается при выгрузке скрипта или удалении сущности
* OnCollisionStarted и OnCollisionEnded — вызываются при получении ивентов столкновений

Примечания по безопасности и времени жизни

Все значения, полученные через GetValueFromScript, живут пока существует Lua-окружение скрипта.

Каждый скрипт изолирован собственным environment.

## Обмен данных между скриптами

Пример

```lua
function OnUpdate(deltaTime)
    savedDeltaTime = deltaTime

    local scene = Engine.GetActiveScene()

    local e = scene:TryGetEntityWithTag("knopka")
    if not e:IsValid() then
        return
    end

    local scriptUuid = Scripting.ListScripts(e)[1]
    local val = Scripting.GetValueFromScript(scriptUuid, "abobus")
    if val == nil then
        Log.Warn("abobus is nil for script " .. tostring(scriptUuid))
    else
        Log.Warn(tostring(val))
    end
    Scripting.SetValueInScript(scriptUuid,"abobus", "sobaka")
end

```

## Таблица Scripting

Все функции доступны через глобальную таблицу Scripting.

### Функция: CreateAttachScriptingComponent

Создаёт и прикрепляет ScriptingComponent к сущности.

```lua
Scripting.CreateAttachScriptingComponent(entity)
```

Параметры:

* entity — Entity

### Функция: DestroyScriptingComponent

Удаляет ScriptingComponent у сущности и выгружает все связанные скрипты.

```lua
Scripting.DestroyScriptingComponent(entity)
```

Параметры:

* entity — Entity

### Функция: LoadScript

Загружает Lua-скрипт и привязывает его к сущности.
```lua
scriptId = Scripting.LoadScript(entity, path, callOnStart)
```

Параметры:

* entity — Entity
* path — string, путь к Lua-файлу
* callOnStart — boolean, вызывать ли OnStart сразу после загрузки

Возвращает:

* scriptId — string (UUID скрипта), либо nil при ошибке

Примечания:

Каждый скрипт имеет собственное Lua-окружение (environment).

Один Entity может иметь несколько скриптов.

### Функция: UnloadScript

Выгружает ранее загруженный скрипт.

```lua
Scripting.UnloadScript(scriptId)
```

Параметры:

* scriptId — string (UUID скрипта)

### Функция: ListScripts

Возвращает список идентификаторов всех скриптов, прикреплённых к сущности.
```lua
local scripts = Scripting.ListScripts(entity)
```

Параметры:

* entity — Entity

Возвращает:

scripts — table (массив строк UUID)

Пример:
```lua
for id in Scripting.ListScripts(entity) do
    Log.Info(id)
end
```

### Функция: GetValueFromScript

Получает значение из окружения скрипта.

```lua
local value = Scripting.GetValueFromScript(scriptId, valueName)
```

Параметры:

* scriptId — string (UUID скрипта)
* valueName — string, имя глобальной переменной в скрипте

Возвращает:

Lua-значение любого типа (number, boolean, string, table, function) или nil

### Функция: SetValueInScript

Устанавливает значение в окружении скрипта.

```lua
Scripting.SetValueInScript(scriptId, valueName, value)
```

Параметры:

* scriptId — string (UUID скрипта)
* valueName — string
* value — Lua-значение любого поддерживаемого типа

Примечания:

Значение становится доступно в Lua-скрипте как глобальная переменная.

## Тип: LuaScript

Пользовательский тип, представляющий загруженный Lua-скрипт.
Используется преимущественно внутри движка, но доступен и из Lua.

Методы

### Load

Загружает Lua-скрипт.
```lua
success = script:Load(path, owningEntity)
```

Параметры:

* path — string
* owningEntity — Entity

Возвращает:

success — boolean

GetScriptPath

Возвращает путь к скрипту.
```lua
path = script:GetScriptPath()
```

Возвращает:

path — string

### GetId

Возвращает уникальный идентификатор скрипта.

```lua
local id = script:GetId()
```

Возвращает:

id — string (UUID)

