---
type: topic
---

# История прочтений (MessageReaders)

Коллекция `user_readed_messages_ranges` отвечает на вопрос «кто и когда прочитал сообщение» (список читателей, readmark в событиях, last read собеседника). Модель `src/database/models/raw/MessageReaders.ts`, запись только из `ActionReaderService` (`src/read-state/action/action-reader.service.ts`), чтение из `src/read-state/read-state.queries.ts` и `src/read-state/read-state-event-data.ts`.

## Формат записей

- Новые записи неизменяемые: `_id` = sha256(uid, rid, prid, ls), вставка через upsert с `$setOnInsert`, TTL 30 дней по `ts` (время действия readAt)
- Поле `age` (корзины по READED_USERS_AGE_DURATION, дефолт 5 мин) есть только у legacy-диапазонов; новым записям оно не нужно
- `aggregateUsers(rid, date)`: основной путь - документы с `ts >= date` и `ls >= date` (у новых записей ts=readAt >= ls всегда), fallback по корзинам `age in [age-1, age]` ловит только legacy-диапазоны с `ts < date`
- миграция `prepareMessageReaderQueries` (`src/startup/migrations/v377.ts`) проставляет `ls=ts` старым записям и меняет индексы; поведение и идемпотентность покрыты `tests/end-to-end/api/bugfix-message-readers-indexes.disruptive.spec.ts`

## Когда пишется запись (perf_fixes, c229b6c17d)

- Чтение с новыми чужими сообщениями (`needsReadReceipt`: lastReadMessage позже ls, unread > 0 или есть readAddedMessageIds) всегда добавляет запись с ls = новая граница
- Повторное чтение без новых сообщений запись НЕ добавляет: граница ls в подписке двигается, но накопления коллекции нет. Исключение: если у пользователя вообще нет записи по комнате (`missingRoomIds`), запись восстанавливается
- Чтение без изменений (unchanged) повторяет upsert с той же границей: так самовосстанавливается запись, удалённая из существующего диапазона
- Пропуск записи безопасен для истории читателей: отправитель исключён из списка читателей (`uid: { $ne: excludedUserId }` в `getMessageReadersHistory`), а граница без новых чужих сообщений не покрывает ничьих сообщений

## Побочный эффект пропуска записи

Отметка автора при отправке (`markAuthorRead` -> `markBefore` в `src/api/chat/chat.service.ts`) продвигает ls подписки, но при отсутствии новых чужих сообщений запись читателя НЕ добавляется. Из-за этого хвостовые собственные сообщения автора (после последней записи) для остальных участников выглядят не прочитанными автором: автор выпадает из списка прочитавших по `getMessageReadUsers`, а `unread`-флаг его сообщений в истории и рассылке остаётся true, пока автор не прочитает чужое сообщение. До ветки perf_fixes запись добавлялась при каждом чтении, и автор присутствовал в списке всегда. Проверено e2e 2026-11-27 на c229b6c17d

## Агрегация счётчиков папок

`roomAlertPipeline` (`src/read-state/read-state-aggregation.ts`) считает эффективный alert корня (PRIVATE_ROOM, SUPERGROUP, TOPIC) по дочерним подпискам через `$lookup` с `alert: true`, `deletedAt: { $exists: false }` и `$limit: 1`: нужен только факт непрочитанного ребёнка. Под него заведены частичные индексы `prid_1_u._id_1_alerted` и `topicId_1_u._id_1_alerted` (partialFilterExpression `{ alert: true }`) в `src/database/models/raw/Subscriptions.ts`; explain на mongo 6.0.28 подтверждает IXSCAN по обоим для `$or` из `$eq` в `$expr`

Источники: `src/database/models/raw/MessageReaders.ts`, `src/read-state/action/action-reader.service.ts`, `src/read-state/read-state-aggregation.ts`, `src/startup/migrations/v377.ts`, `tests/end-to-end/api/bugfix-message-readers-history.spec.ts`; проверено 2026-11-27 на ветке perf_fixes (коммит c229b6c17d)
