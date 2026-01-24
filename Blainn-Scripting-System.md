# Scripting

Подсистема Scripting предоставляет доступ к Lua-скриптам, привязанным к сущностям, управлению их жизненным циклом и обмену данными между C++ и Lua.

Используется для:

* добавления Lua-скриптов на Entity;
* загрузки и выгрузки скриптов;
* обмена значений между скриптами;
* организации логики поведения сущностей;

## OwningEntity
В каждом скрипте определена переменная OwningEntity, которая является строкой uuid entity, на которой висит этот скрипт. С помощью него можно получить сам entity через active scene движка (см. Scene)

## Таблица Scripting

Все функции доступны через глобальную таблицу Scripting.

### Функция: CreateAttachScriptingComponent

Создаёт и прикрепляет ScriptingComponent к сущности.

```lua
Scripting.CreateAttachScriptingComponent(entity)
```

Параметры:

entity — Entity

### Функция: DestroyScriptingComponent

Удаляет ScriptingComponent у сущности и выгружает все связанные скрипты.

```lua
Scripting.DestroyScriptingComponent(entity)
```

Параметры:

entity — Entity

### Функция: LoadScript

Загружает Lua-скрипт и привязывает его к сущности.

scriptId = Scripting.LoadScript(entity, path, callOnStart)


Параметры:

entity — Entity

path — string, путь к Lua-файлу

callOnStart — boolean, вызывать ли OnStart сразу после загрузки

Возвращает:

scriptId — string (UUID скрипта), либо nil при ошибке

Примечания:

Каждый скрипт имеет собственное Lua-окружение (environment).

Один Entity может иметь несколько скриптов.

Функция: UnloadScript

Выгружает ранее загруженный скрипт.

Scripting.UnloadScript(scriptId)


Параметры:

scriptId — string (UUID скрипта)

Примечания:

Перед выгрузкой вызывается OnDestroy, если он существует.

Функция: ListScripts

Возвращает список идентификаторов всех скриптов, прикреплённых к сущности.

scripts = Scripting.ListScripts(entity)


Параметры:

entity — Entity

Возвращает:

scripts — table (массив строк UUID)

Пример:

for i, id in ipairs(Scripting.ListScripts(entity)) do
    print(id)
end

Функция: GetValueFromScript

Получает значение из окружения скрипта.

value = Scripting.GetValueFromScript(scriptId, valueName)


Параметры:

scriptId — string (UUID скрипта)

valueName — string, имя глобальной переменной в скрипте

Возвращает:

Lua-значение любого типа (number, boolean, string, table, function) или nil

Примечания:

Возвращаемое значение — это sol::object, напрямую связанный с Lua.

Для таблиц возвращается table, без копирования данных.

Функция: SetValueInScript

Устанавливает значение в окружении скрипта.

Scripting.SetValueInScript(scriptId, valueName, value)


Параметры:

scriptId — string (UUID скрипта)

valueName — string

value — Lua-значение любого поддерживаемого типа

Примечания:

Значение становится доступно в Lua-скрипте как глобальная переменная.

Тип: LuaScript

Пользовательский тип, представляющий загруженный Lua-скрипт.
Используется преимущественно внутри движка, но доступен и из Lua.

Методы
Load

Загружает Lua-скрипт.

success = script:Load(path, owningEntity)


Параметры:

path — string

owningEntity — Entity

Возвращает:

success — boolean

IsLoaded

Проверяет, загружен ли скрипт.

loaded = script:IsLoaded()


Возвращает:

loaded — boolean

GetScriptPath

Возвращает путь к скрипту.

path = script:GetScriptPath()


Возвращает:

path — string

GetId

Возвращает уникальный идентификатор скрипта.

id = script:GetId()


Возвращает:

id — string (UUID)

HasFunction

Проверяет наличие функции в скрипте.

exists = script:HasFunction(functionName)


Параметры:

functionName — string

Возвращает:

exists — boolean

OnStartCall

Вызывает функцию OnStart, если она существует.

script:OnStartCall()

OnUpdateCall

Вызывает функцию OnUpdate, если она существует.

script:OnUpdateCall()

OnDestroyCall

Вызывает функцию OnDestroy, если она существует.

script:OnDestroyCall()

Жизненный цикл Lua-скрипта

Типичный Lua-скрипт может определять следующие функции:

function OnStart()
end

function OnUpdate(dt)
end

function OnDestroy()
end


OnStart — вызывается при загрузке скрипта (если callOnStart = true)

OnUpdate — вызывается каждый кадр

OnDestroy — вызывается при выгрузке скрипта или удалении сущности

Примечания по безопасности и времени жизни

Все значения, полученные через GetValueFromScript, живут пока существует Lua-окружение скрипта.

Нельзя кэшировать table или function между перезагрузками скрипта.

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