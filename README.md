# API Yatube

REST API для публикаций, групп и комментариев. Публикации и комментарии
создаёт авторизованный пользователь. Изменять и удалять их может автор.
Группы доступны через API для чтения.

## Запуск на Windows

Требуется Python 3.12. Из корня репозитория выполните команды в PowerShell.

```powershell
py -3.12 -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe yatube_api/manage.py migrate
.\venv\Scripts\python.exe yatube_api/manage.py createsuperuser
.\venv\Scripts\python.exe yatube_api/manage.py runserver
```

Для проверки выполните `python -m pytest` в активированном окружении.
В приложенной версии зависимости обновлены для Python 3.12.

## Запросы

Получите токен POST-запросом к `/api/v1/api-token-auth/`.

```json
{"username": "writer", "password": "your-password"}
```

Передавайте полученный токен в заголовке `Authorization: Token <token>`.
Автор определяется из токена автоматически.

| Адрес | Методы |
| --- | --- |
| /api/v1/posts/ | GET, POST |
| /api/v1/posts/{id}/ | GET, PUT, PATCH, DELETE |
| /api/v1/groups/ | GET |
| /api/v1/groups/{id}/ | GET |
| /api/v1/posts/{post_id}/comments/ | GET, POST |
| /api/v1/posts/{post_id}/comments/{id}/ | GET, PUT, PATCH, DELETE |

Пример тела POST-запроса к `/api/v1/posts/`.

```json
{"text": "Первая публикация"}
```

Пример тела POST-запроса к `/api/v1/posts/1/comments/`.

```json
{"text": "Комментарий"}
```

Группы и пользователей можно создать через `/admin/`.
Инструкции для коллекции Postman находятся в `postman_collection/README.md`.
