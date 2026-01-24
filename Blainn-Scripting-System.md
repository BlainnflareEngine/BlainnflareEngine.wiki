
## OwningEntity
В каждом скрипте определена переменная OwningEntity, которая является строкой uuid entity, на которой висит этот скрипт. С помощью него можно получить сам entity через active scene движка (см. Scene)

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