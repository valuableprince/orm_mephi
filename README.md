# УЧЕБНАЯ ПЛАТФОРМА 

Платформа для дистанционного обучения на Spring Boot

## Технические предпосылки
- Java Development Kit версии 17 или выше
- Система сборки Maven 3.9+
- Система управления базами данных PostgreSQL (локальная установка) либо Docker (для контейнеризованных тестов Testcontainers)

## Начало работы
1. Настройте параметры подключения через переменные среды либо отредактируйте конфигурационный файл `src/main/resources/application.yml`:
   - `SPRING_DATASOURCE_URL` (по умолчанию `jdbc:postgresql://localhost:5432/lms`)
   - `SPRING_DATASOURCE_USERNAME` (по умолчанию `postgres`)
   - `SPRING_DATASOURCE_PASSWORD` (по умолчанию `postgres`)
2. Запуск приложения:
```bash
mvn spring-boot:run
```

После запуска Swagger UI доступен по адресу:
`http://localhost:8080/swagger-ui/index.html`

# Основные API-эндпоинты
## Управление пользователями
- `Получение списка: GET /api/users`
- `Создание: POST /api/users`
- `Получение по идентификатору: GET /api/users/{id}`
- `Обновление: PUT /api/users/{id}`
- `Удаление: DELETE /api/users/{id}`

## Управление учебными курсами
- `Получение списка: GET /api/courses`
- `Создание: POST /api/courses`
- `Получение деталей: GET /api/courses/{id}`
- `Модификация: PUT /api/courses/{id}`
- `Удаление: DELETE /api/courses/{id}`


## Тестирование
- В проекте используется Testcontainers для изолированного тестирования с PostgreSQL в контейнерах. 
Запуск тестового набора:
```bash
mvn -Dtest=*Test test
```

## Используемые технологии
- Фреймворк Spring Boot 3, модули Spring Data JPA и Hibernate
- Реляционная СУБД PostgreSQL
- Testcontainers для интеграционного тестирования

## Система безопасности и ролевая модель
- Реализована аутентификация через HTTP Basic с использованием Spring Security. Предустановленные пользователи в памяти приложения:
1. Администратор
- Логин/пароль: admin/admin
- Роль: ROLE_ADMIN

2. Преподаватель:
- Логин/пароль: teacher/teacher
- Роль: ROLE_TEACHER

3. Студент:
- Логин/пароль: student/student
- Роль: ROLE_STUDENT

