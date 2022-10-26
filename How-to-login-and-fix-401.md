Если открыть наш сваггер, можно увидеть что над каким-то endpoint есть замок, а где-то его нет
<img width="694" alt="image" src="https://user-images.githubusercontent.com/115648018/198117143-1c66e2b6-3425-4c39-8565-aca593ebc235.png">
Это значит, что для этого запроса тебе нужно авторизоваться и без авторизации тебе нельзя к нему обратится.

Что стоит сделать:
1. Зарегистрировать пользователя
<img width="809" alt="image" src="https://user-images.githubusercontent.com/115648018/198117486-809e255f-303c-4199-bb9b-4f3e42cb94d3.png">
Примерные данные:

{
  "country": "Belarus",
  "email": "fvantop@gmail.com",
  "firstName": "Anton",
  "lastName": "Kupreychik",
  "password": "!5Mcpbk90",
  "roleId": 1,
  "salaryCurrency": "USD",
  "salaryPerHour": 0,
  "telegramNickname": "nickname",
  "username": "anton_mentor"
}

И в результате ваш пользователь уже будет в базе данных, но это еще не все
<img width="547" alt="image" src="https://user-images.githubusercontent.com/115648018/198119429-03a63db4-a45f-41fd-a498-9d2578720479.png">

2. Идем в почту, которую указывали при регистрации
Там будет вот такое письмо, где надо подтвердить ваш аккаунт
<img width="654" alt="image" src="https://user-images.githubusercontent.com/115648018/198119819-12722d97-2d40-447b-9483-6e3c4bc5608b.png">


3. Идем снова в сваггер и ищем метод для логина
<img width="819" alt="image" src="https://user-images.githubusercontent.com/115648018/198120117-48b14976-29b5-4458-a7ef-16a3801598f6.png">
Отправим свой логин и пароль и получим
<img width="1458" alt="image" src="https://user-images.githubusercontent.com/115648018/198120458-59a8d77a-a1cc-42a2-83ec-2e950faad2c5.png">
И отсюда мне надо accessToken который можно уже использовать

4. Берем любой запрос с авторизацией и делаем так:

<img width="828" alt="image" src="https://user-images.githubusercontent.com/115648018/198120747-4e41df56-a38c-4918-aeb7-b3f2afe612c7.png">


После вставляем туда свой токен и нажимаем 
<img width="772" alt="image" src="https://user-images.githubusercontent.com/115648018/198120855-c6ff31ca-8b71-4c83-b80b-895f38b018f6.png">

Теперь идем к запросу и смотрим на результат:
<img width="1164" alt="image" src="https://user-images.githubusercontent.com/115648018/198121044-9fcffe6c-c3e7-45f9-923a-4df71c17364b.png">


А так было раньше:
<img width="1171" alt="image" src="https://user-images.githubusercontent.com/115648018/198121137-e5d36f03-7bd6-42fc-bc88-9334fecf301b.png">


