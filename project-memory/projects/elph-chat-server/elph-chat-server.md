---
type: service
---

# elph-chat-server

Сервис хранения и обработки чата

## Архитектура

[[elph-chat-server.canvas|Схема elph-chat-server]]

## Темы

- Статистика переписки (#569002, `refs_569002`): `GetChatUsage` в блоке `OVERVIEW` считает уникальных авторов неудалённых сообщений и читателей из `chat_usage_daily`. Существующие учётки домена для обзора проверяет через Profile `GetUsers`. Источники: `src/services/chat-usage/chat-usage.service.ts`, `src/services/user-directory/user-directory.service.ts`, проверено 2026-12-11.
- [[elph-chat-server/messages|Сообщения]] — отправка, дельта обновлений и нормализация
- [[elph-chat-server/room-avatars|Аватары комнат]] — GetAvatar, правила доступа к директам и звонкам
- [[elph-chat-server/inline-commands|Inline-команды]] — исполнение команд и порядок событий
- [[elph-chat-server/bot-tokens|Бот-токены]] — выдача, проверка и выгрузка токенов
- [[elph-chat-server/folders|Папки и чтение «Новые»]]: folders.read, граница readMessagesBefore, e2e-контур
- [[elph-chat-server/message-readers|История прочтений]]: неизменяемые записи MessageReaders, условия записи, агрегация счётчиков папок

## Связи

- [[api-gateway]] — публичные HTTP-маршруты преобразуются в gRPC-вызовы этого сервиса
- [[elph-bot-service]] — получает события сообщений и выгружает ранее выданные токены
