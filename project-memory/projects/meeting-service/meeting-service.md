---
type: service
---

# meeting-service

Сервис встреч, звонков и конференций на LiveKit (WebRTC и SIP)

## Темы

- Статистика использования (#569001, ветка `refs_569001`): gRPC `CallUsageService` и `MeetingUsageService` (`elph.statistics.v1`, только блок `ACTIVITY`) в `src/modules/statistics/`. Реализация - один SQL в `StatisticsService.activity`: объединяет `participants` (только client_type `webrtc`, joined_at NOT NULL) с архивом `meeting_previous_intervals`, день считает `to_char(action_at AT TIME ZONE zone)`. Для звонков отдельно добавляет день `meetings.created_at` инициатору при `call_source = 'elph'`. Интервалы делятся по `converted_at`: до конвертации звонок, после - конференция. Домен и источник вызова хранятся на записи встречи (`statistics_domain`, `call_source`), домен подставляется при создании и добивается при входе организатора. Часовой пояс и срок хранения через env `STATISTICS_TIME_ZONE` и `STATISTICS_INTERVAL_RETENTION_MONTHS` (минимум 3 месяца, меньший срок только предупреждение в лог при очистке)
- Архив интервалов участия: таблица `meeting_previous_intervals` (PK `participant_id + joined_at`), пишется `archivePreviousInterval` (`src/modules/participants/services/previous-interval.ts`) только для WEBRTC-строк с `joined_at` и `left_at` перед потерей интервала: повторный вход с той же identity (`MeetingsService.reconnectParticipant`), смена устройства и повторная доставка вебхуков LiveKit (сверка `livekit_sid` в `WebRtcWebhookHandlerService`), удаление вошедших гостей (`ParticipantPresenceService.removeWithHistory` с фиксацией `left_at`). Очистка cron ежедневно: только завершённые встречи, граница по локальному дню отчётной зоны

- Блок `OVERVIEW` (#569002, `refs_569002`): `GetCallUsage` считает начало и подтверждённый приём в Nova, `GetMeetingUsage` считает конференции по пересечению интервалов трёх разных участников. Архив WebRTC дополняет текущие интервалы. В `FixedRoomConfig` при повторном входе по SIP сохраняется только последний интервал, поэтому смешанная сессия может классифицироваться как звонок. Источники: `src/modules/statistics/overview.sql.ts`, `src/modules/sip/services/sip-participant-manager.service.ts`, проверено 2026-12-11.

## Связи

- [[api-gateway]] - вызывает `GetCallUsage` и `GetMeetingUsage` для маршрутов `/elph/dashboards/statistics/v1` (ветка `refs_569001`)
- [[platform-contracts]] - контракты `elph/statistics/v1/call_usage.proto`, `meeting_usage.proto`, `common.proto`

## Источники

- `src/modules/statistics/statistics.service.ts`, `src/modules/participants/services/previous-interval.ts`, `src/modules/livekit-webhook/services/webrtc-webhook-handler.service.ts`, проверено по ветке `refs_569001` 2026-12-09
