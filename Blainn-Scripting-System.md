WIP Обмен данных между скриптами
```lua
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
```