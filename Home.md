Welcome to the generate_game wiki!

# Роуты
```
POST /api/v1/login
POST /api/v1/register
```
Игра
```
GET /api/v1/game - Список игр
GET /api/v1/game/int:id_game - Информация о игре
PUT /api/v1/game/int:id_game/register/ - Регистрация на игру
GET /api/v1/game/int:id_game/rating/ - Рейтинг игры
GET /api/v1/game/int:id_game/question/ - Получить вопрос
POST /api/v1/game/int:id_game/question/ - Ответить на вопрос

POST /api/v1/game - создание игры
PUT /api/v1/game/int:id_game - Изменение данных о игре
```