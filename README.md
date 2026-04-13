![Go](https://img.shields.io/badge/Golang-%2300ADD8.svg?logo=go&logoColor=white&style=for-the-badge&logoSize=auto)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23316192.svg?logo=postgresql&logoColor=white&style=for-the-badge&logoSize=auto)
![JSON](https://img.shields.io/badge/JSON-000?logo=json&logoColor=fff&style=for-the-badge&logoSize=auto)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge&logoSize=auto)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white&style=for-the-badge&logoSize=auto)  
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge&logoSize=auto)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white&style=for-the-badge&logoSize=auto)
![C#](https://custom-icon-badges.demolab.com/badge/C%23-%239d03fc.svg?logo=cshrp&logoColor=white&style=for-the-badge&logoSize=auto)
![Unity](https://img.shields.io/badge/Unity-%23000000.svg?logo=unity&logoColor=white&style=for-the-badge&logoSize=auto)

# 👋 Привет! Меня зовут Кадетов Григорий

Go backend developer • студент Московского Политеха  
Сейчас основной фокус — **backend на Go**, микросервисы, архитектура и качество кода.  
Активно ищу работу :)

---

# ⚙️ Backend GO

**Опыт:** ~6 месяцев интенсивной backend-разработки в рамках курса и pet-проектов  

## Стек
- **Язык:** Go  
- **Backend:** go-chi, REST, HTTP, gRPC  
- **Базы данных:** PostgreSQL, SQL, миграции goose 
- **Инфраструктура:** Docker, Linux, Kafka
- **CI/CD:** GitHub Actions (lint, tests, PR-checks)  
- **Observability:** Prometheus, Grafana, pprof  
- **Принципы:** SOLID, KISS, DRY  
- **ИТД:** cleanenv, jwt, golangci-lint, testcontainers-go  

## 🧩 Проекты

### Service Courier — микросервис курьеров
Учебный микросервис, разработанный в рамках курса **«Avito: Разработка микросервисов на Go»**

**Что делал:**
- Реализовал CRUD REST API с PostgreSQL  
- Работал с SQL-запросами и миграциями (Goose)  
- Интегрировал внешние сервисы через **HTTP, gRPC и Kafka**  
- Реализовал **graceful shutdown**  
- Добавил middleware: rate-limit, retry, логирование, метрики  
- Настроил observability: Prometheus, pprof, структурированные логи  
- Написал unit и интеграционные тесты  
- Настроил CI/CD: GitHub Actions + golangci-lint  

[🔗 Репозиторий](https://github.com/Grisha1Kadetov/service-courier)

### Room Slot Booking Service — сервис бронирования переговорок
Backend-сервис для бронирования переговорных комнат с ролевой моделью **admin / user**.

**Что реализовано:**
- регистрация и логин пользователей;
- создание переговорок и расписания
- просмотр доступных слотов по комнате и дате
- создание и отмена бронирований
- слоты формируются по гибридной схеме:
  - предгенерация на ближайший диапазон дат
  - ленивая генерация при запросе, если слоты на день ещё не созданы
- проект построен по слоям: `handler` / `service` / `repository` / `middleware` / `model`
- реализованы unit-тесты и E2E сценарий: создание переговорки → создание расписания → создание брони → отмена брони

[🔗 Репозиторий](https://github.com/Grisha1Kadetov/slotbooking/tree/main)

### BeautyLogs — кастомный линтер для Go
Линтер, совместимый с **golangci-lint**, написанный с использованием `go/analysis`.

**Что делает:**
- Проверяет строковые литералы в логировании  
- Следит за соблюдением правил хорошего кода  
- Поддерживает гибкую настройку через конфиг  
- Улучшает читаемость логов  
- Помогает поддерживать единый стиль логирования  

[🔗 Репозиторий](https://github.com/Grisha1Kadetov/BeautyLogs)

---

## 🎮 Game-dev
Также у меня есть навыки в game-dev, но сейчас концентрируюсь на backend разработке.  
**Опыт:** ~2 года 

**Стек:**
- **Основное:** C#, Unity  
- **DI:** Zenject, VContainer  
- **Unity:** Addressables, Scriptable Objects  
- **Платформы:** WebGL, Яндекс Игры

**Задачи:**  
Архитектура проектов, Реализация игровых механик, Интеграция SDK, Оптимизация и поддержка проектов.

---

## 🏆 Достижения
- Финалист НТО РКИ 2023/24 *Победитель номинации «Лучшая полезная игра»*  
- Финалист конкурса «Начни игру» 2024  
- Финалист хакатона Taskills 2020  

---

## 🎓 Образование
**Московский Политехнический Университет**  
Направление: *Информатика и вычислительная техника*  
2 курс

---

## 💬 Как со мной связаться

Я всегда готов к сотрудничеству, пообщаться или помочь.  
Мои ники: golodnenkiy, голодненький, Григорий Кад.  
Кнопки: 
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?logo=telegram&logoColor=white)](https://t.me/golodnenkiy)
[![Github](https://img.shields.io/badge/Github-black?logo=github&logoColor=white)](https://github.com/Grisha1Kadetov)
[![Email](https://img.shields.io/badge/Email-blue?logo=maildotru&logoColor=white)](mailto:Gr_kad@mail.ru)

---

⭐ Открыт к стажировкам и backend-позициям  
⭐ Готов работать **40 часов в неделю**  
⭐ Быстро обучаюсь и люблю разбираться в системах глубоко  
![macOS](https://img.shields.io/badge/-000000?logo=apple&logoColor=F0F0F0&style=square) *Слуйчаный факт — люблю технику apple, в особенности **Macbook-и*** 
