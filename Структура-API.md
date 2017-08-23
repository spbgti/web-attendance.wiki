### Student

| Поле | Тип данных | Описание |
| ------------- | ------------- | ------------- |
| id | int | Уникальный идентификатор объекта (генерируется сервером) |
| name | str | Имя |
| group_number | str | Группа |

### Visit

| Поле | Тип данных | Описание |
| ------------- | ------------- | ------------- |
| id | int | Уникальный идентификатор объекта (генерируется сервером) |
| date | str | Дата посещения в формате 'YYYY.MM.DD' |
| pair_num | int | Номер пары от 1 до 4 |
| student_id | int | идентификатор связанный с id объекта Student |


| URL  | Метод | Input | Output |
| --- | --- | --- | --- |
| `/visits/<int:visit_id>`| GET  | visit_id: int | *Успешный запрос* `200` ```{"status": "OK", "visit": "<Visit>"}```|
|  |  |  | *Данные отсутствуют в базе* `404` ```{"status": "Visit not found"}``` |
| `/visits` | GET | --- | все Visit в базе данных |
| `/visits/student/<int:student_id>/date/<pair_date>` | GET | student_id: int, pair_date: str | *Успешный запрос* `200` ```{"status": "OK", "visit": ["<Visit>"]}``` |
| `/visits/student/<int:student_id>/week/<week_start>` | GET | student_id: int, week_start: str | *Успешный запрос* `200` ```{"status": "OK", "visit": "{'student': student_id, 'date': pair_date.strftime('%Y.%m.%d'), 'pairs': pair_visits}"}```|
|  |  |  | *Не существующий студент* `404` ```{"status": "Student not found"}``` |
|  |  |  | *Неверный формат даты* `400` ```{"status": "Invalid date format, try YYYY.MM.DD"}``` |
| `/visits` | POST | Visit | Если успешно, возвращает Visit, иначе - ошибку |
| `/visits/<int:visit_id>` | PUT | visit_id: int, Visit | Если успешно, возвращает новый Visit, иначе - ошибку |
| `/visits/<int:visit_id>` | DELETE | visit_id: int | Сообщает о удалении или возвращает ошибку |
||
| `/students` | GET | --- | Все Student в базе данных |
| `/students/<int:student_id>` | GET | student_id: int | Student или ошибка |
| `/students/group/<group_number>` | GET | group_number: str | Массив из Student |
| `/students` | POST | Student | Eсли успешно, возвращает  Student,  иначе - ошибку |
| `/students/<int:student_id>` | PUT | student_id: int, Student | если успешно, возвращает новый Student,  иначе - ошибку |
| `/student/<int:student_id>` | DELETE | student_id: int | Сообщает об удалении или возвращает ошибку |