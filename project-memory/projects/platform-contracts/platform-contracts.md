---
type: contract
---

# platform-contracts

## Назначение

Содержит gRPC-контракты сервисов и общие типы платформы.

## Архитектура

[[platform-contracts.canvas|Схема platform-contracts]]

## Контракты и сценарии

- В ветке `refs_569002` методы `GetChatUsage`, `GetCallUsage` и `GetMeetingUsage` получили блок `OVERVIEW` и поле `overview` в ответах. `ACTIVITY` сохранил прежние номера полей. Источники: `proto/elph/statistics/v1/{chat,call,meeting}_usage.proto`, проверено 2026-12-11.
- `elph.chat.v1.ChatBotService` в `internal.proto` сохраняет прежние токенные RPC; в ветке `refs_550675` добавлен `ListBotTokens` для разовой выгрузки токенов с последним `operation_id`
- `elph.chat.v1.BotsService` сохраняет контракты создания, правки бота и перевыпуска токена; прямые клиентские маршруты gateway в ветке `refs_550675` удалены
- `elph.bot.v1.BotService` описывает Bot API и регистрацию подписки; в ветке `refs_550675` добавлен `VerifyBotToken` с полями личности, совместимыми с прежним ответом чата
- В ветке `refs_556140` в `elph.userstatus.v1.UserPresence` добавлен необязательный `work_status`, а в `UserStatusChangedEvent` — необязательный `workStatus` для рабочего статуса УРВ

## Связи

- [[elph-chat-server/bot-tokens|elph-chat-server]] — реализует `ChatBotService` и `BotsService`
- [[elph-bot-service/bot-tokens|elph-bot-service]] — реализует `elph.bot.v1.BotService` и вызывает `ChatBotService.ListBotTokens` при первом запуске с новой схемой
- [[api-gateway/bot-auth|api-gateway]] — вызывает `BotService.VerifyBotToken` для проверки бот-токенов

## Источники

- `proto/elph/chat/v1/internal.proto`, `ChatBotService`; `proto/elph/chat/v1/bots.proto`, `BotsService`; `proto/elph/bot/v1/bot.proto`, `BotService`, проверено по `origin/develop/3.9.0` 2026-11-09
- `proto/elph/chat/v1/internal.proto`, `ListBotTokens`; `proto/elph/bot/v1/bot.proto`, `VerifyBotToken`, проверено по `refs_550675` 2026-11-12
- `proto/elph/userstatus/v1/userstatus.proto`, `UserPresence`, `WorkStatus`; `src/userstatus/events.ts`, `UserStatusChangedEvent`, проверено по `refs_556140` 2026-11-19
