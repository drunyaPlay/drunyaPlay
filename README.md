<div align="center">

<img src="./profile-terminal.png" width="100%" alt="Андрей Куницын · Системный аналитик · Требования, API и интеграции" />

<br />

[![Репозитории](https://img.shields.io/badge/Репозитории-172331?style=for-the-badge&logo=github&logoColor=white)](https://github.com/drunyaPlay?tab=repositories)
[![Telegram](https://img.shields.io/badge/Telegram-172331?style=for-the-badge&logo=telegram&logoColor=62D6C5)](https://t.me/andryycq)

</div>

## Привет, я Андрей Куницын

Системный аналитик с опытом в FinTech и продуктовой разработке. Декомпозирую бизнес-требования, проектирую API и модели данных, согласовываю решения с разработчиками и проверяю реализацию по критериям приёмки.

## Чем занимаюсь

<table>
<tr>
<td width="50%" valign="top">

**Требования и моделирование**

- BRD, SRS, NFR, функциональные спецификации
- Use Case, User Story и критерии приёмки
- Бизнес-процессы и взаимодействие систем в BPMN и UML

</td>
<td width="50%" valign="top">

**API, интеграции и данные**

- REST / OpenAPI, gRPC / Protobuf, WCF / SOAP
- Kafka и RabbitMQ, повторная обработка и DLQ
- ERD, SQL, PostgreSQL и Microsoft SQL Server

</td>
</tr>
</table>

## Кейсы из опыта

| Кейс | Мой вклад |
| --- | --- |
| **Обработка чеков в банковском приложении** | Проектировал REST- и gRPC-контракты, асинхронный обмен через Kafka и RabbitMQ, модели данных в PostgreSQL и интеграцию с MinIO. |
| **Внутренняя система учёта заказов** | Описывал бизнес-правила и сценарии в UML и BPMN, проектировал REST API в OpenAPI, готовил отчётность на SQL и Python. |
| **Десктопное приложение** | Готовил функциональные спецификации, документировал интеграции по WCF / SOAP и участвовал в проектировании структуры данных в SQL Server. |

## Как я прорабатываю интеграцию

Упрощённая схема кейса с обработкой чеков по мотивам опыта из резюме.

```mermaid
flowchart LR
    Client["Банковское приложение"] -->|REST| API["Сервис приёма чеков"]
    API -->|Файл чека| Storage["MinIO"]
    API -->|Событие о загрузке| Queue["Брокер сообщений"]
    Queue --> Worker["Обработчик чеков"]
    Worker -->|Результат обработки| DB["PostgreSQL"]
    Worker -.->|После исчерпания попыток| DLQ["DLQ"]
```

В контракте отдельно описываю, что происходит при повторной загрузке, какие ошибки допускают повторную попытку и куда попадает сообщение после исчерпания попыток.

## Стек и инструменты

<p>
<img src="https://img.shields.io/badge/OpenAPI-172331?style=flat-square&logo=openapiinitiative&logoColor=62D6C5" alt="OpenAPI" />
<img src="https://img.shields.io/badge/gRPC%20%2F%20Protobuf-172331?style=flat-square" alt="gRPC / Protobuf" />
<img src="https://img.shields.io/badge/Apache%20Kafka-172331?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
<img src="https://img.shields.io/badge/RabbitMQ-172331?style=flat-square&logo=rabbitmq&logoColor=FF6600" alt="RabbitMQ" />
<img src="https://img.shields.io/badge/PostgreSQL-172331?style=flat-square&logo=postgresql&logoColor=8BBDE8" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/SQL%20Server-172331?style=flat-square" alt="SQL Server" />
<img src="https://img.shields.io/badge/MinIO%20%2F%20S3-172331?style=flat-square" alt="MinIO / S3" />
<img src="https://img.shields.io/badge/Python-172331?style=flat-square&logo=python&logoColor=FFD343" alt="Python" />
<img src="https://img.shields.io/badge/Postman-172331?style=flat-square&logo=postman&logoColor=FF6C37" alt="Postman" />
<img src="https://img.shields.io/badge/Git-172331?style=flat-square&logo=git&logoColor=F05032" alt="Git" />
</p>

**Спецификации и схемы** · OpenAPI / Swagger, JSON Schema, XML / XSD, UML, BPMN, ERD  
**Документация и задачи** · Confluence, Jira  
**Десктопный стек проекта** · C# / .NET, Avalonia UI, WCF / SOAP
