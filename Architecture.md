# Scheme
![](https://i.imgur.com/f3j82AR.jpg)

# Routes
| Route     | Description                                         |
| --------- | --------------------------------------------------- |
| /index    | Основная страница                                   |
| /hex_view | Страница для отображения кода клиента в HEX-формате |
| /compile  | Роут для компиляции кода клиента                    |
| /run_code | Роут для запуска кода клиента                       |
| /debug    | Роут для отладки кода клиента                       |
| /check    | Роут для проверки выполнения кода клиента           |

# DB models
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
  parameters: Object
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
    LTI_data: Object
}
```