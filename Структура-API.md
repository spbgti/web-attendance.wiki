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
| `/visits` | GET | --- | Все Visit в базе данных. |
|  |  |  | Пример: ``` {'id': 1,'date': 2017.01.01,'pair_num': 1, 'student_id': 1}``` и таких несколько|
| `/visits/student/<int:student_id>/date/<pair_date>` | GET | student_id: int, pair_date: str | *Успешный запрос* `200` ```{"status": "OK", "visit": "{'student': student_id, 'date': pair_date, 'pairs': pair_visits}", "student": "student_id"}```. |
|  |  |  | Пример: ```"status": "OK", "visits": { "date": "2017.01.01", "pairs": { "1": True, "2": True, "3": False, "4": False}, "student": 1}}``` |
| `/visits/student/<int:student_id>/week/<week_start>` | GET | student_id: int, week_start: str | *Успешный запрос* `200` ```{"status": "OK", "visit": "{'student': student_id, 'date': pair_date, 'pairs': pair_visits}"}``` выводится, как в предыдущем, но для 7 дней, включая заданный.| 
|  |  |  | *Не существующий студент* `404` ```{"status": "Student not found"}``` |
|  |  |  | *Неверный формат даты* `400` ```{"status": "Invalid date format, try YYYY.MM.DD"}``` |
| `/visits` | POST | Visit | *Успешный запрос* `201` ```{"status": "Created", "visit": "Visit"}```|
|  |  |  | *Неверно переданные данные* `400` ```{"status": "Invalid json"}``` |
|  |  |  | *Недостаточно данных или неверно названы поля* `400` ```{"status": "Requires student_id, date and pair_num values"}``` |
|  |  |  | *Неверный тип student_id* `400` ```{"status": "student_id must be int value"}``` |
|  |  |  | *Не существующий студент* `404` ```{"status": "Student not found"}``` |
|  |  |  | *Неверный формат даты* `400` ```{"status": "Invalid date format, try YYYY.MM.DD"}``` |
|  |  |  | *Неверный тип pair_num* `400` ```{"status": "pair_num must be int value"}``` |
|  |  |  | *Неверное значение pair_num* `400` ```{"status": "pair_num must be from 1 to 4"}``` |
|  |  |  | *Студент уже существует* `400` ```{"status": "Found the same visit"}``` |
| `/visits/<int:visit_id>` | PUT | visit_id: int, Visit | *Успешный запрос* `200` ```{"status": "Edited", "visit": "<Visit>"}``` |
|  |  |  | *Неверно переданные данные* `400` ```{"status": "Invalid json"}``` |
|  |  |  | *Недостаточно данных или неверно названы поля* `400` ```{"status": "Requires student_id, date and pair_num values"}``` |
|  |  |  | *Неверный тип student_id* `400` ```{"status": "student_id must be int value"}``` |
|  |  |  | *Несуществующий студент* `404` ```{"status": "Student not found"}``` |
|  |  |  | *Неверный формат даты* `400` ```{"status": "Invalid date format, try YYYY.MM.DD"}``` |
|  |  |  | *Неверный тип pair_num* `400` ```{"status": "pair_num must be int value"}``` |
|  |  |  | *Неверное значение pair_num* `400` ```{"status": "pair_num must be from 1 to 4"}``` |
|  |  |  | *Посещение уже существует* `400` ```{"status": "Found the same visit"}``` |
| `/visits/<int:visit_id>` | DELETE | visit_id: int | *Успешный запрос* `200` ```{"status": "Visit is deleted"}``` |
|  |  |  | *Несуществующие данные* `404` ```{"status": "Visit not found"}``` |
||
| `/students` | GET | --- | Все Student в базе данных |
|  |  |  | Пример: ``` {'id': 1,'name': Zakharova Olga,'group_number': 465}``` и таких несколько |
| `/students/<int:student_id>` | GET | student_id: int |*Успешный запрос* `200` ```{"status": "OK", "student": "<Student>"}``` |
|  |  |  | *Несуществующие данные* `404` ```{"status": "Student not found"}``` |
| `/students/group/<group_number>` | GET | group_number: str | *Успешный запрос* `200` ```{"status": "OK", "student": ["<Student>"]}``` | 
|  |  |  | *Несуществующая группа* `404` ```{"status": "Group not found"}``` |
| `/students` | POST | Student | *Успешный запрос* `201` ```{"status": "Created", "student": "<Student>"}``` |
|  |  |  | *Неверно переданные данные* `400` ```{"status": "Invalid json"}``` |
|  |  |  | *Недостаточно данных или неверно названы поля* `400` ```{"status": "Requires name and group_number values"}``` |  |  |  | *Неверный тип name* `400` ```{"status": "name must be str value"}``` |
|  |  |  | *Неверный тип group_nmber* `400` ```{"status": "group_number must be str value"}``` |
|  |  |  | *Студент уже существует* `400` ```{"status": "Found the same student"}``` |
|  |  |  | Пример:```{{'id': 1,'name': Zakharova Olga,'group_number': 465}}``` и таких несколько|
| `/students/<int:student_id>` | PUT | student_id: int, Student | *Успешный запрос* `200` ```{"status": "Edited", "student": "<Student>"}``` |
|  |  |  | *Неверно переданные данные* `400` ```{"status": "Invalid json"}``` |
|  |  |  | *Недостаточно данных или неверно названы поля* `400` ```{"status": "Requires name and group_number values"}``` ||  |  |  | *Неверный тип name* `400` ```{"status": "name must be str value"}``` |
|  |  |  | *Неверный тип group_nmber* `400` ```{"status": "group_number must be str value"}``` |
|  |  |  | *Студент уже существует* `400` ```{"status": "Found the same student"}``` |
| `/student/<int:student_id>` | DELETE | student_id: int | *Успешный запрос* `200` ```{"status": "Student is deleted"}``` |
|  |  |  | *Несуществующие данные* `404` ```{"status": "Student not found"}``` |