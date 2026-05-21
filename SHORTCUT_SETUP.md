# Шорткат «Рукописные заметки → Напоминания»

Один шорткат, который принимает изображение из Share Sheet (например, из приложения Blackboard), отправляет его в Claude Vision, получает список задач и добавляет их в стандартное приложение «Напоминания».

---

## 0. Подготовка (5 минут)

### 0.1. API-ключ Anthropic
1. Зайди на <https://console.anthropic.com/>
2. Settings → API Keys → **Create Key**
3. Скопируй ключ (`sk-ant-...`) — он показывается **один раз**
4. Пополни баланс на $5 (хватит на тысячи запросов)

### 0.2. Список «Напоминаний»
Создай в приложении «Напоминания» список **«Blackboard»** (или используй существующий — главное запомнить имя).

---

## 1. Создаём шорткат

Открой приложение **Команды** → вкладка «Мои команды» → **+** в правом верхнем углу.

Назови шорткат: **«Заметки → Напоминания»** (имя/иконка/цвет — на вкус).

---

## 2. Настройка приёма из Share Sheet

Сверху на экране редактирования жми **(i)** → включи:
- **Показывать в Share Sheet** — ON
- **Типы получаемых данных** — оставь только **Images**, всё остальное (Apps, Text, URLs и т.д.) выключи
- **If there's no input** — *Ask For: Images* (чтобы при ручном запуске спрашивал картинку)

---

## 3. Действия шортката

Всего понадобится **7 действий**. Добавляй по очереди через поиск внизу.

> **Важно:** действие `Get Images from Input` **не используем** — оно ломает цепочку с некоторых источников шеринга (включая Photos и Blackboard), возвращая пустоту. Подаём `Shortcut Input` напрямую в Base64.

### Действие 1 — Base64 Encode
Поиск: `Base64 Encode`
- Encode/Decode: **Encode** (выбирается через тап на синюю пилюлю Encode)
- Input: магическая переменная **Shortcut Input** (вставь через панель переменных над клавиатурой)
- Раскрой стрелку **▾** → **Line Breaks: None** (важно — иначе API вернёт `invalid base64`)

### Действие 2 — Get Contents of URL
Поиск: `Get Contents of URL`
- **URL:** `https://api.anthropic.com/v1/messages`
- Раскрой стрелку **▾**
- **Method:** POST

#### 3.1. Headers (три заголовка)
Add new header трижды:
| Key | Text |
|---|---|
| `x-api-key` | твой ключ `sk-ant-...` |
| `anthropic-version` | `2023-06-01` |
| `content-type` | `application/json` |

#### 3.2. Request Body: JSON
Нажми Request Body → выбери **JSON**. Появится редактор словаря — собирай в нём всю структуру.

**Корень словаря (3 элемента):**

| Тип | Key | Значение |
|---|---|---|
| Text | `model` | `claude-sonnet-4-6` |
| Number | `max_tokens` | `1024` |
| Array | `messages` | (тапни на «item» / стрелочку, войди внутрь) |

**Внутри `messages` (Array)** → Add new item → **Dictionary**, тапни внутрь:

| Тип | Key | Значение |
|---|---|---|
| Text | `role` | `user` |
| Array | `content` | (тапни внутрь) |

**Внутри `content` (Array)** добавляй **два** элемента типа Dictionary.

**Часть 1 — картинка** (Add new item → Dictionary, тапни внутрь):

| Тип | Key | Значение |
|---|---|---|
| Text | `type` | `image` |
| Dictionary | `source` | (тапни внутрь) |

Внутри `source`:

| Тип | Key | Значение |
|---|---|---|
| Text | `type` | `base64` |
| Text | `media_type` | `image/jpeg` |
| Text | `data` | магическая переменная `Base64 Encoded` (вставь через панель переменных над клавиатурой) |

> Если Blackboard экспортирует PNG — поставь `image/png`. Самые частые форматы: `image/jpeg`, `image/png`.

Стрелкой назад вверху выйди из `source`, потом ещё раз — из «Часть 1». Окажешься обратно в массиве `content` рядом с уже готовой первой частью.

**Часть 2 — текст промпта** (Add new item → Dictionary, тапни внутрь):

| Тип | Key | Значение |
|---|---|---|
| Text | `type` | `text` |
| Text | `text` | (см. промпт ниже) |

**Промпт:**

```
На изображении — рукописный список задач на русском и/или английском. Извлеки КАЖДУЮ задачу отдельным элементом массива. Правила: не объединяй разные пункты в один; не добавляй нумерацию, маркеры, тире — только сам текст задачи; сохраняй язык оригинала; если пункт зачёркнут (горизонтальная линия проходит ПО САМОМУ ТЕКСТУ задачи) — пропусти его, не включай в массив; если пункт подчёркнут (горизонтальная линия проходит ПОД текстом задачи) — добавь в конце текста этой задачи ровно «(!!!)» (три восклицательных знака в круглых скобках, через пробел от текста); если ничего не распознано — верни пустой массив. Верни СТРОГО валидный JSON без markdown, без пояснений, без обёрток: {"tasks": ["обычная задача", "важная задача (!!!)"]}
```

Стрелками назад выйди до самого верха.

### Действие 3 — Get Dictionary Value (content)
Поиск: `Get Dictionary Value`
- Get: **Value**
- Key: `content`
- Dictionary: магическая переменная `Contents of URL` (результат шага 2)

### Действие 4 — Get Item from List
Поиск: `Get Item from List`
- Get: **First Item**
- List: `Dictionary Value` (результат шага 3)

### Действие 5 — Get Dictionary Value (text)
Поиск: `Get Dictionary Value`
- Get: **Value**
- Key: `text`
- Dictionary: `Item from List` (результат шага 4)

### Действие 6 — Get Dictionary Value (tasks)
Поиск: `Get Dictionary Value`
- Get: **Value**
- Key: `tasks`
- Dictionary: `Dictionary Value` (результат шага 5 — текст с JSON)

> Shortcuts автоматически распарсит этот текст как JSON, потому что мы запрашиваем у него ключ.

### Действие 7 — Repeat with Each + Add New Reminder
Поиск: `Repeat with Each`
- Input: `Dictionary Value` (результат шага 6 — массив задач)

**Внутри цикла** (между Repeat with Each и End Repeat) добавь:

Поиск: `Add New Reminder`
- Title: **Repeat Item** (магическая переменная — обязательно вставить, иначе напоминания будут безымянные и iOS их молча отбросит)
- List: **Blackboard**
- Срок: пусто

### (Опционально) Действие 8 — Show Notification
После End Repeat:
Поиск: `Show Notification`
- Title: `Готово`
- Body: `Добавлено задач`

---

## 4. Тест

1. В Blackboard напиши пару задач, экспортируй как изображение
2. **Поделиться** → выбери свой шорткат
3. Первый запуск спросит:
   - Доступ к **Reminders** — Allow
   - Доступ к `api.anthropic.com` — Always Allow
4. Через 1–3 секунды задачи появятся в списке

---

## 5. Если что-то пошло не так

| Симптом | Причина | Решение |
|---|---|---|
| `401 Unauthorized` | Ключ опечатан/отозван | Проверь `x-api-key` в заголовках |
| `400 invalid base64` | Line Breaks ≠ None или MIME неверный | Шаг 2 → Line Breaks: None; проверь `media_type` |
| `400 invalid request` | Структура JSON собрана криво | Проверь вложенность по таблицам выше |
| Задачи слиплись в одну | Модель решила объединить | Усиль в промпте: «один пункт = одна строка, никогда не объединяй» |
| Напоминания не создаются | Доступ не выдан | Settings → Privacy → Reminders → включи Shortcuts |
| Ничего не распознаёт | Слабый контраст | В Blackboard выкрути контраст |
| Дорого | Sonnet тоже не самый дешёвый | Замени на `claude-haiku-4-5-20251001` (~3× дешевле) |
| Хочется лучшего качества | Сложный почерк | Замени на `claude-opus-4-7` (~5× дороже Sonnet) |

---

## 6. Усиления (на потом)

- **Дедлайны:** научить промпт извлекать дату/время → ожидать `[{title, due}]` → передавать в Add New Reminder
- **Дедупликация:** перед добавлением сравнивать с существующими (`Find Reminders` по названию)
- **Несколько изображений:** обернуть шаги 2–7 в `Repeat with Each` по `Images`
- **Безопасность:** API-ключ в шорткате открытым текстом — заведи отдельный ключ только для этого шортката, чтобы при компрометации можно было отозвать

---

## 7. Сводный список действий

```
[Share Sheet: Images, If no input: Ask for Images]
1. Base64 Encode  (Input: Shortcut Input, Encode, Line Breaks: None)
2. Get Contents of URL  (POST)
     URL: https://api.anthropic.com/v1/messages
     Headers: x-api-key, anthropic-version=2023-06-01, content-type=application/json
     Body: JSON ─ собран внутри:
       model: claude-sonnet-4-6
       max_tokens: 1024
       messages: [
         { role: user, content: [
             { type: image, source: { type: base64, media_type: image/jpeg, data: <Base64 Encoded> } },
             { type: text, text: <промпт> }
         ]}
       ]
3. Get Dictionary Value: content       ← Contents of URL
4. Get Item from List: First Item      ← результат 3
5. Get Dictionary Value: text          ← результат 4
6. Get Dictionary Value: tasks         ← результат 5 (Shortcuts парсит JSON-текст)
7. Repeat with Each: результат 6
   ↳ Add New Reminder: Title=Repeat Item, List=Blackboard
   End Repeat
8. (опц.) Show Notification: «Готово»
```

> **Подводный камень:** не используй `Get Images from Input` — на некоторых iOS-версиях / источниках Share Sheet оно возвращает пустоту. Подавай `Shortcut Input` сразу в Base64 Encode.

Готово. Дальше — только использование.
