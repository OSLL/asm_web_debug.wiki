# Scheme
![](https://i.imgur.com/Var2f9T.jpg)

# Pages
| Pages        | Description                                         |
| ------------ | --------------------------------------------------- |
| /index       | Основная страница                                   |
| /hex_view    | Страница для отображения кода клиента в HEX-формате |
| /solutions   | Страница с таблицей решений                         |
| /solution/id | Страница конкретного решения                        |
| /admin_tasks | Страница с задачи в системе (для админов)           |
| /admin_view  | Страница с информацией о системе (процессы/нагрузка)|

# Routes
| Route     | Description                                         |
| --------- | --------------------------------------------------- |
| /compile  | Роут для компиляции кода клиента                    |
| /run_code | Роут для запуска кода клиента                       |
| /debug    | Роут для отладки кода клиента                       |
| /check    | Роут для проверки выполнения кода клиента           |
| /index    | Основная страница                                   |
| /hex_view | Страница для отображения кода клиента в HEX-формате |

# DB models

## For implementing
- Codes - коллекция для хранения (и восстановления) пользовательского кода
```json5
{
    _id: String,                   // uuid из url `/<uid>`
    created: Datetime,             // время создания документа
    last_update:  Datetime,        // время последнего обновления (сохранения кода)
    code: String,                  // текст пользовательского кода
    breakpoints: List(Int),        // список точек останова 
    lti_user: DBRef(LTI_sessions)  // на будущее для закрепления за конкретным пользователем
}
```
## Not started
- Коллекция processes
```
{
    _id: ObjectID,
    datetime: Datetime,
    process_info: Object,    
    user_info: Object

}
```
-------
- Коллекция tasks
```
{
  _id: ObjectID,
  course: String, 
  condition: String, 
  created: Datetime,
  changed: Datetime
  parameters: Map(parameters)
}
```
-------
- Словарь parameters
```
{
  output: String,
  regitstry: registry
}
```
-------
- Коллекция registry
```
{
  eax: String,
  ebx: String,
  ecx: String,
  edx: String,
  ebx: String,
  esi: String,
  edi: String,
  edlags: String,
  eip: String,
  cs: String,
  ds: String,
  es: String,
  fs: String,
  gs: String,
  ss: String
}
```
-------
- Коллекция solutions
```
{
    _id: ObjectID,
    datetime: Datetime,
    feedback: String,
    task: DbRef(tasks),
    LTI_session: DbRef(LTI_sessions)
}
```
------
- Коллекция LTI_sessions
```
{
  _id: String,
  datetime: Datetime,
  tasks: Object,
  role: Enum
}
```


# Managers
## Класс для управления компиляцией/запуском/отладкой
![](https://i.imgur.com/NSYswa0.jpg)