# Отмена и резерв

## Прогноз

TODO. Записать до опыта.

### Прогон 1: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v1"

#### Опыт 1: освобождение приходит раньше резерва

Команда отмены приходит в платежный сервис раньше резерва. При `MODE=unavailable` платежный сервис отвечает отказом воркеру. 
После запроса отмены поездка перейдет из состояния `reserving` в `compensating`, в платежный сервис воркер пошлет это событие и получит ответ `absent`, платежный сервис никакой информации не сохранит, поездка перейдет в состояние `cancelled`. Из-за того что мы делаем `MODE=healthy` спустя несколько секунд после создания поездки, она не успевает получить статус `blocked` и воркер создает резерв в платежном сервисе (состояние `reserved`), после чего поездка перейдет в состояние `confirmed` с `cancel_requested: true`, то есть прошлое состояние `cancelled` затрется и возврата средств из резерва не будет.

Сверка покажет расхождение, потому что есть подтвержденная поездка с запрошенной отменой и резерв для нее.

#### Опыт 2: ответ резерва приходит после отмены

При `MODE=delay MS=1500` отправитель события резерва не дожидается ответа от платежного сервиса. До отмены поездка в состоянии `reserving`, платежный сервис создал резерв, а узел об этом не знает, потому что ответ потерялся. Поэтому после отмены поездка перейдет из `compensating` в `cancelled`, потому что платежный сервис хранит резерв по этой поездке. Состояние резерва перейдет из `reserved` в `released`. Когда дойдет поздний ответ от платежного сервиса, поездка перейдет в состояние `confirmed` с `cancel_requested: true`, то есть прошлое состояние `cancelled` затрется и в платежном сервисе резерв будет `released` и возврат средств будет.

Сверка покажет расхождение, потому что есть подтвержденная поездка без резерва. Расхождение по 2-м причинам: подтверждена без резерва и подтверждена с запрошенной отменой.

## Условия опыта

TODO. Команды, настройки и исходное состояние стенда.

### Прогон 1: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v1"

#### Опыт 1: освобождение приходит раньше резерва

В `config/system.json` выставить `booking.cancelWhileReserving : true`. Выполнить `make restart`. Сделать недоступным платежный сервис `make payments-fault ACTION=reserve MODE=unavailable`, создать поездку `make book CITY=2`, отменить ее `make cancel CITY=2 ID=<book id>`, затем вернуть в обычный режим платежный сервис `make payments-fault ACTION=reserve MODE=healthy`. Далее через несколько секунд `make show` и `make reconcile`.

#### Опыт 2: ответ резерва приходит после отмены

Настройки `config/system.json` с первого опыта. Делаем ответ платежного сервиса с задержкой `make payments-fault ACTION=reserve MODE=delay MS=1500`, создать поездку `make book CITY=1`, дождаться резерва в `make show CITY=1 ID=<book id>`, отменить ее `make cancel CITY=1 ID=<book id>`, затем вернуть в обычный режим платежный сервис `make payments-fault ACTION=reserve MODE=healthy`. Выполнить отложенную доставку инфо о резерве `make late-reserve CITY=1 ID=<book id>`. Далее через несколько секунд `make show` и `make reconcile`.

## Итоги прогона

TODO. Измерения и наблюдения.

### Прогон 1: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v1"

#### Опыт 1: освобождение приходит раньше резерва

```
❯ make payments-fault ACTION=reserve MODE=unavailable
docker compose exec -T app node src/tools/booking.ts fault reserve unavailable 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": true
}

❯ make book CITY=2
docker compose exec -T app node src/tools/booking.ts book 2
200 {
  "city": 2,
  "id": "e695d360-47b4-4990-81b3-2c486e623eb4",
  "driver": 2,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:01:13.238Z"
}

❯ make cancel CITY=2 ID=e695d360-47b4-4990-81b3-2c486e623eb4
docker compose exec -T app node src/tools/booking.ts cancel 2 e695d360-47b4-4990-81b3-2c486e623eb4
200 {
  "city": 2,
  "id": "e695d360-47b4-4990-81b3-2c486e623eb4",
  "driver": 2,
  "amount": 900,
  "state": "compensating",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:01:13.238Z"
}

❯ make payments-fault ACTION=reserve MODE=healthy
docker compose exec -T app node src/tools/booking.ts fault reserve healthy 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": false
}

❯ make show CITY=2 ID=e695d360-47b4-4990-81b3-2c486e623eb4
docker compose exec -T app node src/tools/booking.ts show 2 e695d360-47b4-4990-81b3-2c486e623eb4
200 {
  "city": 2,
  "id": "e695d360-47b4-4990-81b3-2c486e623eb4",
  "driver": 2,
  "amount": 900,
  "state": "confirmed",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:01:13.238Z"
}
200 {
  "id": "2-e695d360-47b4-4990-81b3-2c486e623eb4",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-22T16:01:38.333Z"
}

❯ make reconcile
docker compose exec -T app node src/tools/reconcile.ts
город 2, поездка e695d360-47b4-4990-81b3-2c486e623eb4: confirmed, отмена запрошена, резерв reserved
Расхождений: 1
```

#### Опыт 2: ответ резерва приходит после отмены

```
❯ make payments-fault ACTION=reserve MODE=delay MS=1500
docker compose exec -T app node src/tools/booking.ts fault reserve delay 1500
200 {
  "action": "reserve",
  "delay_ms": 1500,
  "unavailable": false
}

❯ make book CITY=1
docker compose exec -T app node src/tools/booking.ts book 1
200 {
  "city": 1,
  "id": "2d5bffda-928a-47a3-adac-ba64734ed739",
  "driver": 1,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:17:24.046Z"
}

❯ make show CITY=1 ID=2d5bffda-928a-47a3-adac-ba64734ed739
docker compose exec -T app node src/tools/booking.ts show 1 2d5bffda-928a-47a3-adac-ba64734ed739
200 {
  "city": 1,
  "id": "2d5bffda-928a-47a3-adac-ba64734ed739",
  "driver": 1,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:17:24.046Z"
}
200 {
  "id": "1-2d5bffda-928a-47a3-adac-ba64734ed739",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-22T16:17:24.079Z"
}

❯ make cancel CITY=1 ID=2d5bffda-928a-47a3-adac-ba64734ed739
docker compose exec -T app node src/tools/booking.ts cancel 1 2d5bffda-928a-47a3-adac-ba64734ed739
200 {
  "city": 1,
  "id": "2d5bffda-928a-47a3-adac-ba64734ed739",
  "driver": 1,
  "amount": 900,
  "state": "compensating",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:17:24.046Z"
}

❯ make payments-fault ACTION=reserve MODE=healthy
docker compose exec -T app node src/tools/booking.ts fault reserve healthy 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": false
}

❯ make late-reserve CITY=1 ID=2d5bffda-928a-47a3-adac-ba64734ed739
docker compose exec -T app node src/tools/booking.ts late-reserve 1 2d5bffda-928a-47a3-adac-ba64734ed739
200 {
  "city": 1,
  "id": "2d5bffda-928a-47a3-adac-ba64734ed739",
  "driver": 1,
  "amount": 900,
  "state": "confirmed",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:17:24.046Z"
}

❯ make show CITY=1 ID=2d5bffda-928a-47a3-adac-ba64734ed739
docker compose exec -T app node src/tools/booking.ts show 1 2d5bffda-928a-47a3-adac-ba64734ed739
200 {
  "city": 1,
  "id": "2d5bffda-928a-47a3-adac-ba64734ed739",
  "driver": 1,
  "amount": 900,
  "state": "confirmed",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:17:24.046Z"
}
200 {
  "id": "1-2d5bffda-928a-47a3-adac-ba64734ed739",
  "amount": 900,
  "state": "released",
  "updated_at": "2026-12-22T16:17:55.249Z"
}

❯ make reconcile
docker compose exec -T app node src/tools/reconcile.ts
город 1, поездка 2d5bffda-928a-47a3-adac-ba64734ed739: confirmed, отмена запрошена, резерв released
город 2, поездка e695d360-47b4-4990-81b3-2c486e623eb4: confirmed, отмена запрошена, резерв reserved
Расхождений: 2
```

## Вывод

TODO. Сопоставить с прогнозом и назвать пределы вывода.

### Прогон 1: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v1"

#### Опыт 1: освобождение приходит раньше резерва

Результат опыта совпал с прогнозом. После возврата платежного сервиса он сохранил резерв уже отмененной поездки и переписал ее актуальный статус на `confirmed`. Промежуточное состояние `cancelled` из прогноза в опыте не наблюдали.


#### Опыт 2: ответ резерва приходит после отмены

Результат опыта совпал с прогнозом. После отмены поездки резерв принял статус `released`. Поздний ответ от платежного сервиса переписал актуальный статус поездки на `confirmed`. `make reconcile` показал 2 расхождения с учетом первого опыта. Промежуточное состояние `cancelled` из прогноза в опыте не наблюдали, между `compensating` и `late-reserve` состояние поездки не смотрели.
