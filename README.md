# Secure Notes API

Учебный REST API для лабораторной работы № 1 по информационной безопасности. Пользователь входит в систему и работает только со своими заметками. Данные хранятся в SQLite.

## Запуск

Нужен Python 3.11 или новее. В каталоге проекта:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:JWT_SECRET = .\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_hex(32))"
.\.venv\Scripts\python.exe create_user.py
.\.venv\Scripts\python.exe app.py
```

## API

| Метод | Путь | Назначение |
| --- | --- | --- |
| POST | `/auth/login` | Принимает JSON `{"username":"alice","password":"..."}` и возвращает JWT |
| GET | `/api/data` | Возвращает заметки текущего пользователя; нужен `Authorization: Bearer <token>` |
| POST | `/api/data` | Создаёт заметку из JSON `{"title":"...","body":"..."}`; нужен токен |

Пример запросов после создания пользователя:

```powershell
$login = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/auth/login -ContentType 'application/json' -Body '{"username":"alice","password":"ваш_пароль"}'
$headers = @{ Authorization = "Bearer $($login.access_token)" }
Invoke-RestMethod -Uri http://127.0.0.1:5000/api/data -Headers $headers
$noteJson = @{title='Первая заметка'; body='Учебный текст'} | ConvertTo-Json -Compress
$noteBytes = [System.Text.Encoding]::UTF8.GetBytes($noteJson)
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/api/data -Headers $headers -ContentType 'application/json; charset=utf-8' -Body $noteBytes
```

Без токена защищённые методы отвечают `401`. Для ошибочного логина или токена также возвращается `401`. Размер запроса ограничен 16 КБ, длина заголовка заметки — 200 символами, текста - 2000 символами.

## Меры защиты

- **SQL-инъекции:** все значения в запросах SQLite передаются через параметры `?`; текст пользователя не подставляется в SQL.
- **XSS:** пользовательские поля заметок экранируются через `html.escape` перед отправкой в JSON. Ответы имеют тип `application/json` и заголовок `X-Content-Type-Options: nosniff`.
- **Аутентификация:** пароли в базе хранятся только как хэши scrypt с солью. После успешного входа выдаётся JWT с `sub`, `iat`, `exp` и `iss`, действительный 30 минут. Декоратор проверяет подпись, срок действия, издателя и существование пользователя для каждого защищённого метода. Секрет берётся из переменной окружения и не хранится в репозитории.
- **Разграничение доступа:** выборка заметок фильтруется по `user_id` из проверенного токена.

Для реального публичного сервиса дополнительно потребуются HTTPS, ограничение частоты попыток входа, управление секретами и резервное копирование БД. Этот проект рассчитан на локальную учебную демонстрацию.

## Проверки

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
.\.venv\Scripts\bandit.exe -r app.py create_user.py -ll
```

GitHub Actions при каждом push и pull request запускает 4 теста API, SAST-анализ Bandit и SCA-анализ OWASP Dependency-Check. Сканер зависимостей читает `requirements.txt`, формирует HTML-отчёт и завершает job с ошибкой при найденной уязвимости с CVSS 7 и выше. Отчёт сохраняется как артефакт в разделе **Actions**.

Единственное исключение в [`dependency-check-suppressions.xml`](dependency-check-suppressions.xml) документирует ложное совпадение CVE-2025-45770: оно относится к другому пакету `jwt`, а не к `PyJWT`. Остальные находки продолжают проверяться. [Успешный запуск #8](https://github.com/darb0ga/secure-notes-api-lab1/actions/runs/47836518630) и [его HTML-отчёт](https://github.com/darb0ga/secure-notes-api-lab1/actions/runs/47836518630/artifacts/16068010675) показывают 2 проверенные прямые зависимости, 0 активных уязвимостей и 1 документированное исключение.

Проверка API через `curl.exe` на временной базе: запрос `GET /api/data` без токена вернул `401`, вход `POST /auth/login` — `200`, создание заметки `POST /api/data` с токеном — `201`, чтение заметок с токеном — `200`.


## Доказательства проверок

[Security checks #8](https://github.com/darb0ga/secure-notes-api-lab1/actions/runs/47836518630) — успешный запуск после упрощения pipeline. HTML-отчёт OWASP Dependency-Check доступен в артефакте этого запуска по ссылке выше.

Скриншоты раннего запуска показывают тесты и Bandit. Тогда для проверки зависимостей использовался `pip-audit`; в текущем pipeline его заменил OWASP Dependency-Check.

![Тесты и Bandit в раннем запуске GitHub Actions](evidence/actions-summary.jpg)

![Вывод Bandit в раннем запуске GitHub Actions](evidence/actions-scanners.jpg)
