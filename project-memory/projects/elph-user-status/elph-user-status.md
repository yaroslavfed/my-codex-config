---
type: service
---

# elph-user-status

Сервис хранит состояния пользователей Elph, ведёт presence и отдаёт их API gateway по gRPC

## Архитектура

[[elph-user-status.canvas|Схема elph-user-status]]

## Темы

- [[elph-user-status/presence|Presence]] — текущие состояния и доставка изменений
- [[elph-user-status/urv-work-statuses|Рабочие статусы УРВ]] — приём, хранение, TTL и выдача

## Связи

- [[api-gateway]] — текущий gRPC-клиент и внешний GraphQL-вход
- [[elph-bot-jarvis]] — издатель полных снимков УРВ через Redis Pub/Sub
- [[platform-contracts]] — источник gRPC и Redis-контрактов статуса
