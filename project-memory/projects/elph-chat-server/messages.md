---
type: module
---

# Сообщения

## Текущее поведение

- `ChatService` и модель `Messages` реализуют правила и выборки сообщений
- `ChatGrpcController.sendMessage` проверяет право отправки, вызывает `ChatService.sendMessage` и нормализует ответ для клиентов
- gRPC `ChatService.SendMessage` — отправка сообщения. Внешняя HTTP-ручка в [[api-gateway/chat-routes|api-gateway]]: `POST /v1/chat.sendMessage`
- `ChatService.getUpdatedMessages` проверяет доступ к комнате, читает обновлённые сообщения и нормализует их для пользователя
- gRPC `ChatService.UpdatedMessages` — дельта обновлений. Внешняя HTTP-ручка: `GET /v1/chat.updatedMessages`
- `MessageEventGenerator` формирует события сообщений для брокера и ботов
- В ветке `refs_564450` от `develop/3.10.0` постановка реакции читает необязательную настройку комнаты `blockedReactionEmojis`. Для обычной группы и её скрытого основного топика список блокирует запись, снятие, сброс кэша и рассылку, возвращая успешный ответ. Список хранит shortname-строки, Unicode и алиасы приводятся к каноническому shortname при сравнении. Блокировка не действует в тредах группы (клиент шлёт rid тред-комнаты, а `isReactionEmojiBlocked` разрешает только `p` и дефолтный топик), в супергруппах и для тональных вариантов эмодзи (`:point_right_tone2:` и т.п. — отдельные канонические shortname)

## Особенности и риски

- Подтверждённый по коду риск: `Messages.findUpdatedInRoomTree` не фильтрует `_hidden`, а `ChatService.getUpdatedMessages` передаёт найденные сообщения в `normalizeForUser`. Требование скрывать такие записи на этом пути нельзя считать выполненным без исправления и проверки полного пути

## Источники

- `src/grpc/chat.grpc.controller.ts`, `sendMessage`, `updatedMessages`, проверено в локальной ветке `develop/3.9.0` 2026-11-09
- `src/api/chat/chat.service.ts`, `getUpdatedMessages`, проверено в локальной ветке `develop/3.9.0` 2026-11-09
- `src/database/models/raw/Messages.ts`, `findUpdatedInRoomTree`, проверено в локальной ветке `develop/3.9.0` 2026-11-09
- `src/lib/event-generators/message-event-generator.ts`, `MessageEventGenerator`, проверено в локальной ветке `develop/3.9.0` 2026-11-09
- `src/api/chat/chat-reactions.service.ts`, `ChatReactionsService.executeSetReaction`; `src/database/models/abstract/Rooms/RoomSettings.ts`, `RoomSettings.getBlockedReactionEmojis`; проверено в локальной ветке `refs_564450` 2026-11-25
