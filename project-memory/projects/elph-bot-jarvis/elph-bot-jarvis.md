---
type: service
---

# elph-bot-jarvis

Бот Jarvis обрабатывает сообщения пользователя и взаимодействует с внешними сервисами

## Архитектура

[[elph-bot-jarvis.canvas|Схема elph-bot-jarvis]]

## Темы

- [[elph-bot-jarvis/ai-requests|Запросы к ИИ]] — потоковый gRPC-контракт и доставка ответа
- [[elph-bot-jarvis/urv-work-statuses|Рабочие статусы УРВ]] — опрос УРВ и публикация полных снимков

## Связи

- [[elph-user-status]] — получает готовые рабочие статусы УРВ через Redis Pub/Sub
