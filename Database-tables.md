# user_to_group

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| user_id - primary key | Уникальный идентификатор ментора | bigint | 1 |
| group_id - primary key | Уникальный идентификатор группы | integer | 2 |



# user

| Column Name | Description | Type | Example |
| --- | --- | --- | --- |
| id - primary key | Уникальный идентификатор пользователя | integer | 2 |
| first_name | Имя | varchar(100) | Anton |
| last_name | Фамилия | varchar(100) | Kupreychik |
| country | Страна проживания | varchar(20) | Belarus |
| registered_at | Время регистрации | timestamptz | 2022-09-16 02:19:33.605458 |
| telegram_id | Уникальный идентификатор в телеграмме | integer | 309420394 |
| telegram_nickname | Никнейм в телеграмме | varchar(200) | a.kupreychik |
| salary_per_hour | Зарплата в час | integer | 100 |
| salary_currency | Валюта зарплаты | varchar(20) | USD |
| secret_phrase | Секретная фраза для регистрации | varchar(50) | jhfk-sdjfk-skjdf |
| role_id - foreign key | Роль пользователя | integer | 3 |
|  |  |  |  |




# timetable_to_lection_result

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| timetable_id | Уникальный идентификатор ментора | integer | 3 |
| lection_result_id | Номер дня недели | integer | 4 |



# timetable

| Column  | Description | Type | Example |
| --- | --- | --- | --- |
| id - primary key | Уникальный идентификатор расписания | integer |  |
| group_id - foreign key | Уникальный идентификатор группы | integer |  |
| lection_id - foreign key | Уникальный идентификатор лекции | integer |  |
| start_datetime | Дата и время начала лекции | timespamtz |  |
| finish_datetime | Дата и время финиша лекции | timespamtz |  |



# role_to_permission

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| role_id | Уникальный идентификатор роли | integer | 1 |
| permission | Enum - возможности роли | varchar(200) | DELETE_MENTOR |



# role

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| id - primary key | Уникальный идентификатор роли | integer | 1 |
| name | Наименование группы | integer | 2 |



# module

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| id | Уникальный идентификатор ментора | integer | 1 |
| module_number | Номер модуля | integer | 2 |
| lection_count | Количетсво лекций | integer | 20 |
| name | Имя модуля | varchar(200) | ООП. Начало |
| description | Описание | varchar(2000) | Модуль “Java Core”
 — для тех студентов… |
| link_to_site | Ссылка на сайт | varchar(500) | https://javarush.ru/quests/QUEST_JAVA_CORE |



# lection_result

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| id | Уникальный идентификатор результатов лекции | integer | 1 |
| lection_id | Уникальный идентификатор группы | integer | 2 |
| user_id | Уникальный идентификатор ментора | integer | 3 |
| hours_in_lection | Кол-во часов которая была лекция | integer | 2 |
| is_user_leading | Вел ли эту лекцию этот пользователь | boolean | true |
| was_at_lection | Был ли на лекции ментор | boolean | true |
| other_user_was_on_lection | Был ли второй ментор на лекции | boolean | true |
| other_user_hours_on_lection | Кол-во часов которое был второй ментор | integer | 2 |
| comment | Комментарии | text | В презентации не хватает … |




# lection

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| id | Уникальный идентификатор лекции | integer | 56 |
| module_id - foreign key | Номер модуля | varchar(500) | 3 |
| name | Тема лекции | varchar(500) | Apache Commons |
| description | Описание занятия | varchar(5000) | Работа с библиотекой Apache Commons и проверка компонентов внутри |
| link_to_presentation | Ссылка на презентацию | varchar(500) | Ссылка на презентацию |
| link_to_lesson | Ссылка на урок на сайте | varchar(500) | Ссылка на урок |
| locale | Язык проведения лекции | varchar(20) | RU |




# group_to_weekend

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| group_id - primary key | Уникальный идентификатор группы | integer | 3 |
| number_of_day | Номер дня недели | integer | 4 |

Пример таблицы

| group_id  | number_of_day |
| --- | --- |
| 1 | 1 //monday |
| 1 | 5 //friday |





# group

| Column Name | Description | Type | Example |
| --- | --- | --- | --- |
| id - primary key | Уникальный идентификатор группы | integer | 2 |
| name | Имя | varchar(100) | Echo/Delta/etc |
| date_created | Дата создания группы | timestamptz | 2021-09-16 02:19:33.605458 |
| date_started | Дата начало курса | timestamptz | 2021-09-20 02:19:33.605458 |
| date_finished | Дата окончания курса | timestamptz | 2022-09-16 02:19:33.605458 |
| slack_url | Ссылка на группу в слаке | varchar(200) | https://slack.com/echo |
| students_count_on_start | Кол-во студентов при старте | integer | 30 |
| students_count_on_end | Кол-во студентов в конце | integer | 20 |
| hours_per_lecture | Кол-во часов на одну лекцию | integer | 2 |




# bot_enter_history

Таблица для сохранения информации о попытках входа пользователей, которые не имеют доступ. 

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| id | Уникальный идентификатор  | integer | 1 |
| attemp_datetime | Время, в которое неизвестный пользователь пытался войти | timestamptz | ‣  |
| telegram_id |  | varchar(255) | 42765283495872 |
| tegelram_nickname |  | varchar(255) | akupreychik |
| telegram_firstname |  | varchar(255) | Anton |
| telegram_secondname |  | varchar(255) | Kupreychik |
| command | Комманда, которую прислал пользователя | varchar(255) | /start |


# notification

| Column name | Description | Type | Example |
| --- | --- | --- | --- |
| id - primary key | Уникальный идентификатор | bigint | 1 |
| telegram_id - foreign_key | Кому напомнить  | integer | 2234927349 |
| text | какое сообщение  | text | Привет! Ты классный |
| time_to_send | время отправки сообщения  | timestampts | 2022-10-09 18:00:00 |


