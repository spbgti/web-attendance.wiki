| URL  | Метод | Input | Output |
| ------------- | ------------- |------------- |------------- |
| /visits/<int:visit_id>  | GET  | visit_id: int | если объект найден, возвращает его json-представление, если не найден - возвращает ошибку |
| /visits | GET | --- | возвращает массив json-представлений каждого объекта |
| /visits/student/<int:student_id>/date/<pair_date> | GET | student_id: int, pair_date: str | если объект найден, возвращает его json-представление с данными о посещении 4 пар, если не найден - возвращает ошибку |
| /visits/student/<int:student_id>/week/<week_start> | GET | student_id: int, week_start: str | если объект найден, возвращает json-представление с данными о посещении в 7 дней, начиная с переданного включительно, если не найден - возвращает ошибку |
| /visits | POST | json-данные | если успешно, возвращает json-представление созданного Visit,  иначе - ошибку |
| /visits/<int:visit_id> | PUT | visit_id: int, json-данные | если успешно, возвращает json-представление измененного Visit,  иначе - ошибку |
| /visits/<int:visit_id> | DELETE | visit_id: int | если объект найден, сообщает о его удалении, иначе возвращает ошибку |
||
| /students | GET | --- | возвращает массив json-представлений каждого объекта |
| /students/<int:student_id> | GET | student_id: int | если объект найден, возвращает его json-представление, если не найден - возвращает ошибку |
| /students/group/<group_number> | GET | group_number: str | если группа найдена возвращает массив из json-представлений о студентах, иначе - ошибку |
| /students | POST | json-данные | если успешно, возвращает json-представление созданного Student,  иначе - ошибку |
| /students/<int:student_id> | PUT | student_id: int, json-данные | если успешно, возвращает json-представление измененного Student,  иначе - ошибку |
| /student/<int:student_id> | DELETE | student_id: int | если объект найден, сообщает о его удалении, иначе возвращает ошибку |