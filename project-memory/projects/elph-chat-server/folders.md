---
type: topic
---

# Папки и чтение «Новые»

## folders.read

Публичный вход: gRPC `FoldersService.Read` (folders.proto), вызывает `FoldersService.read` (`src/api/folders/folders.service.ts`).

Поведение зависит от типа папки:

- пользовательские и системные папки членства (кроме «Новых») читают комнаты полным `ChatService.readRoom`, который снимает и счётчики, и ручную пометку `markedUnread`
- «Все» (ALL) читать запрещено (403)
- «Новые» (UNREAD) виртуальные: членства в `subscription.folders` у них нет, область считается как подписки папок «Все» ∪ «Встречи» с `alert: true`, `open: true`, без топиков и тредов (`findUnreadFolderAlertSubs`, `src/api/folders/unread-folder-scope.ts`)
- для «Новых» комната читается через `ChatService.readMessagesBefore` с границей `max(room.lm, sub.ls)` на момент выборки (`snapshotRoomReadBoundaries`), треды отдельно через `markAllChildRoomsAsRead`
- осечка на одной комнате логируется и не срывает остальные, события `folder.updated` уходят по целевой и соседним папкам даже при пустой выборке

## Граница чтения и ручная пометка

- `ActionReaderService.readLeaf` (`src/read-state/action/action-reader.service.ts`) отбрасывает чтение с границей `before < current.ls` как устаревшее: изменений и событий нет. Поэтому границу папки «Новые» нельзя считать только по `lm`: после `subscriptions.read` значение `ls` новее `lm`, и чтение папки по голому `lm` молча игнорировалось (дефект #564272, ветка refs_564272)
- ручная пометка (`SubscriptionsService.MarkUnread` -> `markUnread`) ставит только `markedUnread: true`, `ls` не трогает и разрешена лишь когда непрочитанного нет (проецируемые `alert/unread/tunread` нулевые)
- `alert` вычисляется через `alertOf` (`src/read-state/action/action-read-state.types.ts`): unread, tunread, упоминания или `markedUnread`
- для корневых комнат (группа, супергруппа, топик) хранимый `alert` не используется: `ReadStateProjector` и агрегации `src/read-state/read-state-aggregation.ts` считают эффективный `alert` из дочерних подписок

## E2E-контур

- запуск: `yarn test:e2e` или `jest --config ./jest.config.e2e.js <спека>`, спеки в `tests/end-to-end/api`, инфраструктура поднимается testcontainers в `tests/end-to-end/global-setup.ts` (mongo, redis, rabbitmq, postgres, manticore, file-service, deeplink, profile-service из registry elph.registry.eltex.loc), сервер стартует на хосте из `dist/main.js`
- требуется Node >= 24.13 (engines в package.json, .nvmrc устарел и указывает 18): на Node 18 сервер падает в undici на `createZstdDecompress`
- порты зафиксированы: сервер 3100, redis 6479; при падении globalSetup контейнеры и сеть остаются и мешают повторному запуску, их нужно удалить вручную
- события клиентов проверяются подпиской на Redis-каналы `events:user:<uid>` / `events:room:<rid>` (`tests/data/helpers/events.helper.ts`), аналог DDP-потоков subscriptions-changed и folders-changed

Источники: `src/api/folders/folders.service.ts`, `src/api/folders/unread-folder-scope.ts`, `src/read-state/action/action-reader.service.ts`, `src/read-state/action/action-read-state.types.ts`, `tests/end-to-end/global-setup.ts`; проверено 2026-11-27 на ветке refs_564272 (коммит b8d21866b6)
