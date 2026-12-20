# Discovery Server

Сервер Service Discovery на базе Spring Cloud Netflix Eureka. Микросервисы регистрируются в нём, а API Gateway находит их адреса по имени зарегистрированного сервиса.

## Возможности

- Eureka Server для регистрации и обнаружения микросервисов.
- Веб-интерфейс Eureka Dashboard для просмотра зарегистрированных приложений.
- Регистрация `config-server`, `user-service`, `notification-service` и `api-gateway`.

## Используемые технологии

- **Java 21** - язык программирования.
- **Maven** - сборка проекта и управление зависимостями.
- **Spring Boot 4.2.0** - основной фреймворк.
- **Spring Cloud 2026.0.0** - интеграция с микросервисной инфраструктурой.
- **Spring Cloud Netflix Eureka Server** - реализация Service Discovery.
- **JUnit 5** - тестирование.

## Порты и адреса

| Компонент | Адрес |
|---|---|
| Discovery Server | `http://localhost:8761` |
| Eureka Dashboard | `http://localhost:8761/` |
| Eureka REST API | `http://localhost:8761/eureka/apps` |
| Config Server | `http://localhost:8888` |
| API Gateway | `http://localhost:8082` |

## Настройка

Основные параметры находятся в `src/main/resources/application.yml`:

```yaml
server:
  port: 8761

spring:
  application:
    name: discovery-server

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

Discovery Server не регистрирует сам себя в реестре и не запрашивает реестр у других узлов.

Переменные окружения для запуска не требуются.

## Порядок запуска

Discovery Server запускается первым, до остальных сервисов:

1. Запустить `discovery-server`.
2. Запустить `config-server`.
3. Запустить `user-service`, `notification-service` и `api-gateway`.

Для запуска из корневой папки проекта:

```powershell
.\mvnw.cmd spring-boot:run
```

Или запустить класс `DiscoveryServerApplication` через IntelliJ IDEA.

После запуска откройте Eureka Dashboard:

`http://localhost:8761/`

В разделе **Instances currently registered with Eureka** должны появиться зарегистрированные сервисы: `CONFIG-SERVER`, `USER-SERVICE`, `NOTIFICATION-SERVICE`, `API-GATEWAY`.

## Запуск тестов

```powershell
.\mvnw.cmd test
```

Тесты проверяют загрузку контекста, доступность Eureka Dashboard и endpoint `/eureka/apps`.

## Структура проекта

```text
discovery-server/
├── src/
│   ├── main/
│   │   ├── java/com/example/discoveryserver/
│   │   │   └── DiscoveryServerApplication.java
│   │   └── resources/
│   │       └── application.yml
│   └── test/
│       └── java/com/example/discoveryserver/
│           └── DiscoveryServerApplicationTests.java
├── pom.xml
├── README.md
└── .gitignore
```

## Связанные проекты

- **config-server** - внешняя конфигурация сервисов.
- **api-gateway** - маршрутизация запросов через Service Discovery.
- **user-service** - REST API для управления пользователями.
- **notification-service** - обработка событий из Kafka и отправка email.
