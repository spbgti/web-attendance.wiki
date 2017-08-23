| Объект | Поле | Тип данных | Примечание |
| ------------- | ------------- | ------------- | ------------- |
| **Student**  | id | int | _(ключ)_ |
|  | name | str |  |
|  | group_number | str |  |
| **Visit**  | id | int | _(ключ)_ |
|  | date | date |  |
|  | pair_num | int |  |
|  | student_id | int | связано со Student.id |