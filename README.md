# Сделал: Крылов М А ЭФМО-02-26   
Запуск  
setx DB_DSN "postgres://postgres:pass@localhost:5432/pr9?sslmode=disable"

go run .\cmd\server  
# Практическое занятие №9
Реализация регистрации и входа пользователей. Хэширование паролей с bcrypt
# Примеры curl: 
curl -i -X POST http://localhost:8080/auth/register -H "Content-Type: application/json" -d "{\"email\":\"user@example.com\",\"password\":\"Secret123!\"}"

HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Date: Wed, 23 Dec 2026 07:59:01 GMT
Content-Length: 59

{"status":"ok","user":{"email":"user@example.com","id":1}}

curl -i -X POST http://localhost:8080/auth/register -H "Content-Type: application/json" -d "{\"email\":\"user@example.com\",\"password\":\"AnotherPass\"}"

HTTP/1.1 409 Conflict
Content-Type: application/json; charset=utf-8
Date: Wed, 23 Dec 2026 07:59:05 GMT
Content-Length: 24

{"error":"email_taken"}

curl -i -X POST http://localhost:8080/auth/login -H "Content-Type: application/json" -d "{\"email\":\"user@example.com\",\"password\":\"Secret123!\"}"

HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: Wed, 23 Dec 2026 07:59:15 GMT
Content-Length: 59

{"status":"ok","user":{"email":"user@example.com","id":1}}

curl -i -X POST http://localhost:8080/auth/login -H "Content-Type: application/json" -d "{\"email\":\"user@example.com\",\"password\":\"wrong\"}"

HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8
Date: Wed, 23 Dec 2026 07:59:19 GMT
Content-Length: 32

{"error":"invalid_credentials"}
