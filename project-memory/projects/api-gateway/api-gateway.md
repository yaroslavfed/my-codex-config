---
type: service
---

# api-gateway

Внешний HTTP-вход для сценариев чата, ботов и статусов пользователей

## Архитектура

[[api-gateway.canvas|Схема API Gateway]]

## Темы

- Обзор использования Эльф Нова (#569002, `refs_569002`): `GET /elph/dashboards/statistics/v1/overview` собирает выбранные секции за период по домену. Для охвата пересекает активность из Chat и Meeting со списком включённых сотрудников из Profile `ListUsers`. Источник: `src/services/dashboards/statistics/register.ts`, `registerStatistics`, проверено 2026-12-11.
- [[api-gateway/chat-routes|Маршруты чата]] — отправка сообщений, inline-команды и получение обновлений
- [[api-gateway/avatars|Аватары]] — маршруты /elph_chat/avatar/*, прокси в file-service, кросс-доменные правила
- [[api-gateway/bot-auth|Боты и аутентификация]] — бот-токены, Bot API и маршруты управления
- [[api-gateway/user-status|Статусы пользователей]] — GraphQL-снимок и подписка

## Связи

- [[elph-chat-server]] — gRPC upstream для маршрутов чата
- [[elph-bot-service]] — gRPC upstream для Bot API и проверки бот-токенов
- [[elph-user-status]] — gRPC upstream для снимка статуса и источник событий подписки
