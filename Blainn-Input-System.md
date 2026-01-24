# Input 

Подсистема Input позволяет подписываться на события клавиатуры и мыши из Lua-скриптов.
 Скрипт может добавлять и удалять слушатели (event listeners), которые вызываются движком при возникновении соответствующих событий ввода.

## Enum: InputEventType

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
```lua
local handle = Input.AddEventListener(InputEventType.KeyPressed, function(event)
    if event.key == Key.Space then
        Log.Info("Space pressed")
    end
end)
```

## Enum: MouseButton
Используется в событиях мыши.

Значения
* MouseButton.Left
* MouseButton.Right
* MouseButton.Middle
* MouseButton.X1
* MouseButton.X2

Пример
```lua
local handle = Input.AddEventListener(InputEventType.MouseButtonPressed, function(event)
    if event.button == MouseButton.Left then
        Log.Info("Left mouse button pressed")
    end
end)
```

## Таблица: Input
Глобальная таблица, содержащая функции для работы с вводом.

### Функция: Input.AddEventListener

Регистрирует Lua-слушатель событий ввода.
 На стороне движка создаётся внутренний обработчик, который:
преобразует событие ввода в Lua-таблицу;
вызывает переданную Lua-функцию;

```lua
local listenerHandle = Input.AddEventListener(eventType, callback)
```

Параметры
  * eventType (InputEventType) 
  * callback (function(event))

Возвращаемое значение:

listenerHandle (number) - Уникальный идентификатор слушателя. Используется для последующего удаления слушателя через RemoveEventListener.

## ⚠️ Важно
Слушатели не удаляются автоматически.
 Их необходимо явно удалять (обычно в OnDestroy), чтобы ИЗБЕЖАТЬ ПАДЕНИЯ ДВИЖКА.

### Структура объекта event

В callback передаётся таблица event.
 Состав таблицы зависит от типа события.

Общие поля
* event.type — числовое значение InputEventType

Клавиатура (KeyPressed, KeyReleased, KeyHeld)
* event.key — код клавиши (см. KeyCodes, используется как число)

Мышь — кнопки (MouseButtonPressed, MouseButtonReleased, MouseButtonHeld)
* event.button — значение из MouseButton

Мышь — движение (MouseMoved)
* event.x — позиция курсора по X
* event.y — позиция курсора по Y

Мышь — прокрутка (MouseScrolled)
* event.xOffset — горизонтальная прокрутка
* event.yOffset — вертикальная прокрутка

```lua
local handle = Input.AddEventListener(InputEventType.KeyHeld, function(event)
    if event.key == Key.W then
        -- движение вперёд
    end
end)
```

### Функция: Input.RemoveEventListener
Input.RemoveEventListener(eventType, listenerHandle)
Параметры
* eventType (InputEventType) - Тип события, для которого был зарегистрирован слушатель.
* listenerHandle (number) - Идентификатор, полученный из AddEventListener.

Описание
Удаляет ранее зарегистрированный слушатель событий ввода.

Пример
```lua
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
```

ВСЕГДА сохраняйте listenerHandle, возвращаемый AddEventListener.
ВСЕГДА удаляйте слушатели.