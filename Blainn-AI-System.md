# Документация по AI системе движка Blainnflare

## Архитектура  
<img width="321" height="322" alt="AI system drawio" src="https://github.com/user-attachments/assets/a1979850-13c3-4781-9841-b23f0aac97d4" />


### Основные компоненты

* **AIController** - центральный контроллер AI, управляет принятием решений и выполнением поведения
* **Utility AI** - система оценки приоритетов для выбора активного поведения
* **Behavior Trees** - иерархические деревья задач для описания сложного поведения
* **Blackboard** - хранилище данных для обмена информацией между компонентами
* **Perception System** - система восприятия окружения (зрение, слух, касание, урон)
* **Navigation** - система поиска пути и движения  

---

## ⚠️ Важное упоминание
Следование в коде синтаксису системы критически важно. Если вы сделаете шаг влево, шаг вправо сразу расстрел (движок упадет). Это будет исправлено в ближайшее время добавлением кучи проверок всего и вся, но старайтесь не откланяться от вики.

## Быстрый старт
1. Создание AI скрипта  
Создайте ai.Lua файл (например, GuardAI.ai.lua) в папке scripts:
```lua
-- Начальные данные для Blackboard
Blackboard = {
    health = 100.0,
    alertLevel = 0.0,
    patrolSpeed = 2.0
}

-- Настройка восприятия
function ConfigurePerception(perception)
    perception:SetEnableSight(true)
    perception:SetSightRange(1500.0)
    perception:SetSightFOV(90.0)
    perception:AddPriorityTag("Enemy")
end

-- Настройка стимулов
function ConfigureStimulus(stimulus)
    stimulus:SetEnableSight(true)
    stimulus:SetStimulusTag("Guard")
end

-- Utility AI - выбор поведения
Utility = {
    normalize = true,
    hysteresis = 0.2,
    
    decisions = {
        {
            name = "Combat",
            bt = "CombatBT",
            score = function(bb)
                if HasEnemyInSight(bb) then
                    return 1.0
                end
                return 0.0
            end
        },
        {
            name = "Patrol",
            bt = "PatrolBT",
            score = function(bb)
                return 0.3
            end
        }
    }
}

-- Behavior Trees
BehaviourTrees = {
    {
        name = "PatrolBT",
        type = BTType.Action,
        fn = function(bb)
            -- Логика патрулирования
            return BTStatus.Running
        end,
        onReset = function()
            -- Очистка при прерывании
        end
    },
    
    {
        name = "CombatBT",
        type = BTType.Sequence,
        children = {
            {
                type = BTType.Action,
                fn = function(bb)
                    -- Логика боя
                    return BTStatus.Success
                end,
                onReset = function() end
            }
        }
    }
}
```
2. Создайте entity через плюсик сверху слева и назовите его
3. Добавьте справа компоненты **Transform**, **AIController**
4. В **AIController** добавьте в поле ScriptPath свой созданный скрипт

---

## Компоненты системы
### AIControllerComponent
Компонент, который хранит AI контроллер и его настройки.  
Поля:  
>     string scriptPath                // Путь к Lua скрипту
>     AIController aiController        // Сам контроллер
>     LuaScript aiScript               // Lua окружение
>     float MovementSpeed = 2.0        // Скорость движения
>     float StoppingDistance = 0.5     // Дистанция остановки

### Геттеры/Сеттеры в Lua:
```lua
-- Чтение
local speed = aiComp:GetMovementSpeed()
local stopDist = aiComp:GetStoppingDistance()

-- Установка
aiComp:SetMovementSpeed(5.0)
aiComp:SetStoppingDistance(1.0)
```

### PerceptionComponent
Компонент восприятия - определяет, что может "чувствовать" AI.
Настройка зрения:
```lua
perception:SetEnableSight(true)         -- Включить зрение
perception:SetSightRange(2000.0)        -- Дальность зрения
perception:SetSightFOV(120.0)           -- Угол обзора (градусы)
perception:SetSightForgetTime(5.0)      -- Время забывания
perception:SetSightRequireLOS(true)     -- Требовать прямую видимость
perception:SetSightLOSCheckInterval(0.1) -- Интервал проверки видимости
```
Настройка слуха:  
```lua
perception:SetEnableSound(true)         -- Включить слух
perception:SetSoundRange(1500.0)        -- Дальность слуха
perception:SetSoundForgetTime(3.0)      -- Время забывания звука
perception:SetSoundMinStrength(0.1)     -- Минимальная громкость
```
Настройка касания:
```lua
perception:SetEnableTouch(true)         -- Включить касание
perception:SetTouchForgetTime(1.0)      -- Время забывания
```
Настройка урона:
```lua
perception:SetEnableDamage(true)        -- Включить восприятие урона
perception:SetDamageForgetTime(2.0)     -- Время забывания
```
Теги:
```lua
-- Игнорировать определенные теги
perception:AddIgnoreTag("Friendly")
perception:AddIgnoreTag("Neutral")

-- Приоритетные теги (враги)
perception:AddPriorityTag("Enemy")
perception:AddPriorityTag("Threat")

-- Очистка тегов
perception:ClearIgnoreTags()
perception:ClearPriorityTags()

-- Установка массива тегов
perception:SetIgnoreTags({"Friendly", "Neutral"})
perception:SetPriorityTags({"Enemy", "Boss"})
```
### StimulusComponent
Компонент стимула - определяет, как сущность воспринимается другими.  
Настройка:  
```lua
stimulus:SetEnableSight(true)           -- Видим ли объект
stimulus:SetSightRadius(500.0)          -- Радиус видимости (0 = использовать дефолт)

stimulus:SetEnableSound(true)           -- Издает ли звук
stimulus:SetSoundRadius(300.0)          -- Радиус звука

stimulus:SetEnableTouch(true)           -- Можно ли потрогать
stimulus:SetEnableDamage(true)          -- Может ли наносить урон

stimulus:SetStimulusTag("Enemy")        -- Тег стимула
stimulus:SetEnabled(true)               -- Включен ли компонент
```
---

## Blackboard
Blackboard - это хранилище данных, доступное всем компонентам AI.  
Инициализация в Lua  
```lua
Blackboard = {
    health = 100.0,              -- float
    ammo = 30,                   -- int
    isAggressive = false,        -- bool
    targetName = "Player",       -- string
    alertLevel = 0.5            -- double
}
```
Работа с Blackboard в Lua  
Установка значений:  
```lua
function MyAction(bb)
    bb:Set("health", 75.0)
    bb:Set("ammo", 20)
    bb:Set("isAggressive", true)
    bb:Set("state", "Combat")
end
```
Получение значений:  
```lua
function MyCondition(bb)
    local health = bb:GetFloat("health")
    local ammo = bb:GetInt("ammo")
    local aggressive = bb:GetBool("isAggressive")
    local state = bb:GetString("state")
    
    return health > 50.0 and ammo > 0
end
```
Проверка наличия:  
```lua
if bb:Has("customData") then
    local data = bb:GetFloat("customData")
end
```
Специальные ключи  
Система автоматически добавляет некоторые ключи:  
```lua
-- UUID сущности, владеющей AI
local selfId = bb:Get("selfEntity")  -- uuid

-- Указатель на PerceptionComponent
local perception = bb:Get("_perception")  -- PerceptionComponent*
```
Поддерживаемые типы  
* `int` - целые числа
* `float` - числа с плавающей точкой (32-бит)
* `double` - числа с плавающей точкой (64-бит)
* `bool` - булевы значения
* `string` - строки

---

## Behavior Trees
Behavior Trees (деревья поведения) - иерархическая структура для описания логики AI.  
### Типы узлов
1. Sequence (Последовательность)  
Выполняет дочерние узлы по порядку. Возвращает:  
* **Success** - если все дети вернули Success
* **Failure** - если любой ребенок вернул Failure
* **Running** - если текущий ребенок вернул Running  
```lua
{
    name = "AttackSequence",
    type = BTType.Sequence,
    children = {
        -- Шаг 1: Проверить дистанцию
        {
            type = BTType.Condition,
            fn = function(bb)
                return CheckDistance(bb) < 5.0
            end,
            children = { ... }
        },
        -- Шаг 2: Нанести урон
        {
            type = BTType.Action,
            fn = function(bb)
                DealDamage()
                return BTStatus.Success
            end,
            onReset = function() end
        }
    }
}
```
2. Selector (Селектор)  
Выполняет дочерние узлы до первого успеха.  
Возвращает:  
* **Success** - если любой ребенок вернул Success
* **Failure** - если все дети вернули Failure
* **Running** - если текущий ребенок вернул Running

```lua
{
    name = "ChooseBehavior",
    type = BTType.Selector,
    children = {
        -- Попытка 1: Атаковать
        {
            type = BTType.Action,
            fn = function(bb)
                if CanAttack(bb) then
                    Attack()
                    return BTStatus.Success
                end
                return BTStatus.Failure
            end,
            onReset = function() end
        },
        -- Попытка 2: Убежать
        {
            type = BTType.Action,
            fn = function(bb)
                Flee()
                return BTStatus.Success
            end,
            onReset = function() end
        }
    }
}
```

3. Action (Действие)  
Листовой узел, выполняющий конкретное действие.  
```lua
{
    type = BTType.Action,
    fn = function(bb)
        -- Логика действия
        
        -- Проверка на прерывание
        if bb.btAbortRequested then
            return BTStatus.Aborted
        end
        
        -- Возврат статуса
        return BTStatus.Success  -- или Failure, Running, Aborted
    end,
    onReset = function()
        -- Вызывается при аварийном прерывании
        -- Очистка ресурсов, остановка анимаций и т.д.
    end
}
```
Статусы Behavior Tree
```lua
BTStatus.Success  -- Узел успешно завершился
BTStatus.Failure  -- Узел провалился
BTStatus.Running  -- Узел продолжает выполняться
BTStatus.Aborted  -- Узел был прерван
BTStatus.Error    -- Произошла ошибка
```
Возможные возвращаемые значения (то, что надо писать в return в узле Action):  
```lua
-- Cтроками:
return "success"
return "failure"
return "running"
return "aborted"

-- Или числами:
return 1  -- Success
return 0  -- Failure
return 2  -- Running
return 3  -- Aborted
```

4. Condition (Условие)  
Декоратор, который выполняет ребенка только если условие истинно.  
```lua
{
    type = BTType.Condition,
    fn = function(bb)
        -- Вернуть true для выполнения ребенка
        return bb:GetFloat("health") > 30.0
    end,
    children = {
        {
            type = BTType.Action,
            fn = function(bb)
                -- Выполнится только если health > 30
                return "success"
            end,
            onReset = function() end
        }
    }
}
```
Важно: Condition должен иметь ровно одного ребенка!  
5. Negate (Инверсия)  
Декоратор, который инвертирует результат ребенка.  
```lua
{
    type = BTType.Negate,
    children = {
        {
            type = BTType.Action,
            fn = function(bb)
                -- Если вернет Success, Negate превратит в Failure
                -- Если вернет Failure, Negate превратит в Success
                return "success"
            end,
            onReset = function() end
        }
    }
}
```
Важно: Negate должен иметь ровно одного ребенка!

### Жизненный цикл дерева

1. **Запуск** - дерево начинает выполнение с корня
2. **Выполнение** - узлы выполняются согласно логике
3. **Завершение** - дерево возвращает Success/Failure
    * Вызывается `ClearState()` - обнуляет индексы, НЕ вызывает `onReset`
    * Дерево готово к повторному запуску
4. **Прерывание** - если Utility AI выбрал другое дерево
    * Вызывается `Reset()` - вызывает `onReset` у всех Action узлов
    * Запускается новое дерево

### Примеры деревьев
Простое патрулирование:  
```lua
{
    name = "Patrol",
    type = BTType.Action,
    fn = function(bb)
        -- Патрулирование
        return "running"
    end,
    onReset = function()
        Log.Info("Patrol interrupted")
    end
}
```
Сложное поведение атаки:  
```lua
{
    name = "ComplexAttack",
    type = BTType.Sequence,
    children = {
        -- 1. Проверка: есть ли враг
        {
            type = BTType.Condition,
            fn = function(bb)
                return HasEnemyInSight(bb)
            end,
            children = {
                -- 2. Подойти к врагу
                {
                    type = BTType.Action,
                    fn = function(bb)
                        local enemy = GetNearestEnemy(bb)
                        if not enemy then
                            return "failure"
                        end
                        
                        local selfId = bb:GetString("selfEntity")
                        local distance = GetDistanceBetween(selfId, enemy:GetSourceEntity())
                        
                        if distance < 3.0 then
                            return "success"
                        end
                        
                        -- MoveTo вернет направление движения
                        return "running"
                    end,
                    onReset = function()
                        -- Остановить движение
                    end
                },
                -- 3. Атаковать
                {
                    type = BTType.Action,
                    fn = function(bb)
                        -- Анимация атаки
                        -- Нанесение урона
                        return "success"
                    end,
                    onReset = function()
                        -- Прервать анимацию атаки
                    end
                }
            }
        }
    }
}
```
Выбор между поведениями:  
```lua
{
    name = "CombatChoice",
    type = "selector",
    children = {
        -- Попытка 1: Атаковать в ближнем бою
        {
            type = BTType.Condition,
            fn = function(bb)
                local enemy = GetNearestEnemy(bb)
                if not enemy then return false end
                
                local selfId = bb:GetString("selfEntity")
                local dist = GetDistanceBetween(selfId, enemy:GetSourceEntity())
                return dist < 5.0
            end,
            children = {
                {
                    type = BTType.Action,
                    fn = function(bb)
                        -- Ближняя атака
                        return "success"
                    end,
                    onReset = function() end
                }
            }
        },
        -- Попытка 2: Стрелять издалека
        {
            type = BTType.Action,
            fn = function(bb)
                -- Дальняя атака
                return "success"
            end,
            onReset = function() end
        }
    }
}
```
---

## Utility AI
Utility AI - система оценки и выбора наиболее подходящего поведения.  
### Структура Utility
```lua
Utility = {
    normalize = true,      -- Нормализовать оценки (сумма = 1.0)
    hysteresis = 0.2,      -- Гистерезис для предотвращения дребезга
    
    decisions = {
        -- Список решений
    }
}
```
### Решения (Decisions)
```lua
{
    name = "Combat",          -- Имя решения
    bt = "CombatBT",          -- Имя Behavior Tree
    cooldown = 2.0,           -- Кулдаун после активации (опционально)
    
    score = function(bb)      -- Функция оценки
        -- Вернуть значение 0.0 - 1.0
        if HasEnemyInSight(bb) then
            local health = bb:GetFloat("health")
            return health / 100.0  -- Чем больше здоровья, тем выше приоритет атаки
        end
        return 0.0
    end
}
```

### Как работает выбор

1. Каждый кадр вызываются все функции `score`
2. Оценки собираются и (опционально) нормализуются
3. Выбирается решение с наивысшей оценкой
4. Если текущее решение не поменялось - продолжается выполнение
5. Если решение изменилось:
   - Применяется **hysteresis** - новое решение должно быть значительно лучше
   - Текущее дерево прерывается (`Reset`)
   - Активируется новое дерево

### Нормализация

Если `normalize = true`:
```
score1 = 0.8, score2 = 0.6, score3 = 0.4
sum = 1.8

normalized1 = 0.8 / 1.8 = 0.44
normalized2 = 0.6 / 1.8 = 0.33
normalized3 = 0.4 / 1.8 = 0.22
```
### Гистерезис (Hysteresis)
Предотвращает частое переключение между решениями:
```lua
hysteresis = 0.2

-- Текущее: Combat (score = 0.7)
-- Новое: Patrol (score = 0.75)

-- 0.7 + 0.2 = 0.9
-- 0.75 < 0.9 → остаемся в Combat

-- Новое: Flee (score = 0.95)
-- 0.95 > 0.9 → переключаемся на Flee
```
### Кулдаун
```lua
{
    name = "SpecialAttack",
    bt = "SpecialAttackBT",
    cooldown = 5.0,  -- Нельзя использовать 5 секунд после активации
    
    score = function(bb)
        return 0.9
    end
}
```
### Пример **Utility AI**
```lua
Utility = {
    normalize = true,
    hysteresis = 0.15,
    
    decisions = {
        -- Высший приоритет: Бегство при низком здоровье
        {
            name = "Flee",
            bt = "FleeBT",
            cooldown = 10.0,
            score = function(bb)
                local health = bb:GetFloat("health")
                if health < 30.0 and HasEnemyInSight(bb) then
                    return 1.0
                end
                return 0.0
            end
        },
        
        -- Средний приоритет: Бой
        {
            name = "Combat",
            bt = "CombatBT",
            score = function(bb)
                if HasEnemyInSight(bb) then
                    local health = bb:GetFloat("health")
                    -- Чем больше здоровья, тем выше желание сражаться
                    return 0.5 + (health / 200.0)
                end
                return 0.0
            end
        },
        
        -- Средний приоритет: Исследование звука
        {
            name = "Investigate",
            bt = "InvestigateBT",
            score = function(bb)
                if HasStimulusOfType(bb, StimulusType.Sound) then
                    return 0.6
                end
                return 0.0
            end
        },
        
        -- Низший приоритет: Патрулирование
        {
            name = "Patrol",
            bt = "PatrolBT",
            score = function(bb)
                return 0.3  -- Всегда есть базовая оценка
            end
        }
    }
}
```
---

## Perception System
Система восприятия позволяет AI "чувствовать" окружение.  
### Типы стимулов  
```lua
StimulusType.Sight   -- Зрение
StimulusType.Sound   -- Слух
StimulusType.Touch   -- Касание
StimulusType.Damage  -- Урон
StimulusType.Custom  -- Кастомный
```
### Воспринятые стимулы (**PerceivedStimulus**)
```lua
-- Получение стимула
local enemy = GetNearestEnemy(bb)

-- Чтение данных
local sourceId = enemy:GetSourceEntity()    -- uuid источника
local type = enemy:GetType()                -- StimulusType
local location = enemy:GetLocation()        -- Vec3 позиция
local age = enemy:GetAge()                  -- float секунды с обнаружения
local strength = enemy:GetStrength()        -- float 0.0-1.0
local tag = enemy:GetStimulusTag()          -- string тег
local sensed = enemy:GetSuccessfullySensed() -- bool успешно воспринят

-- Изменение данных
enemy:SetAge(0.0)
enemy:SetStrength(0.5)
enemy:SetStimulusTag("NewTag")
```
### Функции работы со стимулами  
**HasEnemyInSight**  
Проверяет, виден ли враг (то есть priority tag).  
```lua
if HasEnemyInSight(bb) then
    Log.Info("Enemy spotted!")
end
```
**GetNearestEnemy**  
Возвращает ближайшего врага (с priority tag).  
```lua
local enemy = GetNearestEnemy(bb)
if enemy then
    local pos = enemy:GetLocation()
    local age = enemy:GetAge()
    
    if age < 2.0 then
        Log.Info("Fresh sighting!")
    end
end
```
**GetLastHeardSound**  
Возвращает самый свежий звук.  
```lua
local sound = GetLastHeardSound(bb)
if sound then
    local soundPos = sound:GetLocation()
    local age = sound:GetAge()
    
    if age < 3.0 then
        -- Исследовать источник звука
    end
end
```
**GetStimuliByType**  
Возвращает все стимулы определенного типа.  
```lua
local sounds = GetStimuliByType(bb, StimulusType.Sound)

for i = 1, #sounds do
    local sound = sounds[i]
    Log.Info("Sound at:", sound:GetLocation())
end
```
**GetStimuliByTag**  
Возвращает все стимулы с определенным тегом.  
```lua
local friendlies = GetStimuliByTag(bb, "Friendly")

for i = 1, #friendlies do
    local friendly = friendlies[i]
    Log.Info("Friendly entity:", friendly:GetSourceEntity())
end
```
**GetClosestStimulus**  
Возвращает ближайший стимул определенного типа.  
```lua
local closestEnemy = GetClosestStimulus(bb, StimulusType.Sight)
if closestEnemy then
    local selfId = bb:GetString("selfEntity")
    local distance = GetDistanceBetween(selfId, closestEnemy:GetSourceEntity())
    
    Log.Info("Closest enemy distance:", distance)
end
```
**GetStimulusInRadius**  
Возвращает все стимулы в радиусе.  
```lua
local nearbyEnemies = GetStimulusInRadius(bb, StimulusType.Sight, 500.0)

Log.Info("Enemies within 500 units:", #nearbyEnemies)

for i = 1, #nearbyEnemies do
    local enemy = nearbyEnemies[i]
    -- Обработать врага
end
```
**HasStimulusOfType**  
Проверяет наличие стимула определенного типа.  
```lua
if HasStimulusOfType(bb, StimulusType.Damage) then
    Log.Info("We've been damaged!")
    bb:Set("alertLevel", 1.0)
end
```
**ClearStimuliByType**  
Очищает все стимулы определенного типа.  
```lua
-- Забыть все звуки
ClearStimuliByType(bb, StimulusType.Sound)
```
**WasDamaged**  
Проверяет, получал ли AI урон недавно.  
```lua
if WasDamaged(bb, 5.0) then  -- В последние 5 секунд
    Log.Info("We were damaged recently!")
end
```
**WasTouched**  
Проверяет, касались ли AI недавно.  
```lua
if WasTouched(bb, 2.0) then  -- В последние 2 секунды
    Log.Info("Something touched us!")
end
```
**GetPerceptionsCount**  
Возвращает общее количество воспринятых стимулов.  
```lua
local count = GetPerceptionsCount(bb)
Log.Info("Total perceptions:", count)
```
### Регистрация временных стимулов
Временные стимулы живут один кадр (0.1 секунды).  
```lua
-- Зарегистрировать звук
RegisterSoundStimulus(
    entityUuid,           -- uuid источника
    Vec3(100, 0, 50),     -- позиция
    500.0,                -- радиус
    "Gunshot"             -- тег
)

-- Зарегистрировать урон
RegisterDamageStimulus(
    entityUuid,
    Vec3(100, 0, 50),
    "Explosion"
)

-- Зарегистрировать касание
RegisterTouchStimulus(
    entityUuid,
    Vec3(100, 0, 50),
    "PlayerTouch"
)
```

### Пример использования Perception
```lua
function CombatBehavior(bb)
    -- Проверяем, есть ли враги
    if not HasEnemyInSight(bb) then
        -- Проверяем звуки
        local sound = GetLastHeardSound(bb)
        if sound and sound:GetAge() < 3.0 then
            -- Идем исследовать звук
            local soundPos = sound:GetLocation()
            -- MoveTo(soundPos)
            return "running"
        end
        
        return "failure"
    end
    
    -- Находим ближайшего врага
    local enemy = GetClosestStimulus(bb, StimulusType.Sight)
    if not enemy then
        return "failure"
    end
    
    -- Получаем информацию о враге
    local enemyPos = enemy:GetLocation()
    local enemyAge = enemy:GetAge()
    local enemyStrength = enemy:GetStrength()
    
    -- Свежее обнаружение?
    if enemyAge < 1.0 then
        bb:Set("lastKnownEnemyPos", enemyPos)
        bb:Set("enemyConfidence", enemyStrength)
        
        -- Атакуем
        return "success"
    end
    
    -- Старое обнаружение - идем к последней позиции
    return "running"
end
```

---

## Навигация и движение

### Настройка компонента
```lua
-- В ConfigurePerception или в Blackboard
aiComp:SetMovementSpeed(5.0)        -- Скорость движения
aiComp:SetStoppingDistance(1.0)     -- Дистанция остановки
```

### Чтение настроек
```lua
local speed = aiComp:GetMovementSpeed()
local stopDist = aiComp:GetStoppingDistance()
```

### Движение к цели

Движение реализуется через интеграцию с Navigation Subsystem:

### Пример использования в Action
```lua
{
    type = BTType.Action,
    fn = function(bb)
        local enemy = GetNearestEnemy(bb)
        if not enemy then
            return "failure"
        end
        
        local targetPos = enemy:GetLocation()
        local selfId = bb:GetString("selfEntity")
        
        -- требуется экспозиция GetAIController в Lua (или нет)
        MoveTo(...) -- будет доделано

        -- Проверить дистанцию
        local distance = GetDistanceBetween(selfId, enemy:GetSourceEntity())
        
        if distance < 3.0 then
            return "success"  -- Достигли цели
        end
        
        -- Продолжаем движение
        return "running"
    end,
    onReset = function()
        -- Остановить движение при прерывании
    end
}
```