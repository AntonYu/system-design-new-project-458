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


### Прогон 2: "cancelWhileReserving": true, "cancelWinsLateReserve": true, "contract": "v1"

#### Опыт 1: освобождение приходит раньше резерва

В таком случае отмена резерва в платежном сервисе не сохраняется (`contract: v1`), поэтому воркер создает резерв в платежном сервисе, несмотря на то, что поездка уже отменена. Статус поездки при этом не изменится, она будет `cancelled` с `cancel_requested: true`, в этом помогает `cancelWinsLateReserve: true`.

Сверка покажет расхождение, потому что есть отмененная поездка с резервом.

#### Опыт 2: ответ резерва приходит после отмены

Платежный сервис сохранил резерв в `reserved`, отмена поездки перевела резерв в `released`, статус поездки `cancelled` с `cancel_requested: true`. Поздний ответ от платежного сервиса не переводит поездку в `confirmed` благодаря `cancelWinsLateReserve: true`.

Сверка не покажет расхождений.

### Прогон 3: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v2"

#### Опыт 1: освобождение приходит раньше резерва

В таком случае отмена резерва в платежном сервисе сохранится (`contract: v2`), будет статус `released`. `reserved` после восстановления платежного сервиса не будет. Поездка в таком случае останется в `cancelled` с `cancel_requested: true`, резерв будет `released`.

Сверка не покажет расхождений.

#### Опыт 2: ответ резерва приходит после отмены

Платежный сервис сохранил резерв в `reserved`, отмена поездки перевела резерв в `released`, статус поездки `cancelled` с `cancel_requested: true`. Поздний ответ от платежного сервиса переводит поездку в `confirmed` из-за `cancelWinsLateReserve: false`.

Сверка покажет расхождение, потому что есть подтвержденная поездка без резерва и с запрошенной отменой.

### Прогон 4: "cancelWhileReserving": true, "cancelWinsLateReserve": true, "contract": "v2"

#### Опыт 1: освобождение приходит раньше резерва

Отмена резерва сохранится, поездка в таком случае останется в `cancelled` с `cancel_requested: true`, резерв будет `released`. Сверка не покажет расхождений. По аналогии с прогоном 3, опыт 1 - благодаря контракту платежного сервиса (`contract: v2`) резерв будет в `released`.

#### Опыт 2: ответ резерва приходит после отмены

Отмена резерва сохранится, поездка в таком случае останется в `cancelled` с `cancel_requested: true`, резерв будет `released`. Сверка не покажет расхождений. По аналогии с прогоном 2, опыт 2 - благодаря `cancelWinsLateReserve: true` статус поездки останется `cancelled` с флагом отмены.

## Условия опыта

TODO. Команды, настройки и исходное состояние стенда.

### Прогон 1: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v1"

#### Опыт 1: освобождение приходит раньше резерва

В `config/system.json` выставить `booking.cancelWhileReserving : true`. Выполнить `make restart`. Сделать недоступным платежный сервис `make payments-fault ACTION=reserve MODE=unavailable`, создать поездку `make book CITY=2`, отменить ее `make cancel CITY=2 ID=<book id>`, затем вернуть в обычный режим платежный сервис `make payments-fault ACTION=reserve MODE=healthy`. Далее через несколько секунд `make show` и `make reconcile`.

#### Опыт 2: ответ резерва приходит после отмены

Настройки `config/system.json` с первого опыта. Делаем ответ платежного сервиса с задержкой `make payments-fault ACTION=reserve MODE=delay MS=1500`, создать поездку `make book CITY=1`, дождаться резерва в `make show CITY=1 ID=<book id>`, отменить ее `make cancel CITY=1 ID=<book id>`, затем вернуть в обычный режим платежный сервис `make payments-fault ACTION=reserve MODE=healthy`. Выполнить отложенную доставку инфо о резерве `make late-reserve CITY=1 ID=<book id>`. Далее через несколько секунд `make show` и `make reconcile`.

### Прогон 2: "cancelWhileReserving": true, "cancelWinsLateReserve": true, "contract": "v1"

В начале прогона `make restart`.

#### Опыт 1: освобождение приходит раньше резерва

В `config/system.json` выставить `booking.cancelWhileReserving : true`, `booking.cancelWinsLateReserve : true`, `contract: v1`. Все остальное как в прогоне 1, опыт 1.

#### Опыт 2: ответ резерва приходит после отмены

В `config/system.json` выставить `booking.cancelWhileReserving : true`, `booking.cancelWinsLateReserve : true`, `contract: v1`. Все остальное как в прогоне 1, опыт 2.

### Прогон 3: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v2"

В начале прогона `make restart`.

#### Опыт 1: освобождение приходит раньше резерва

В `config/system.json` выставить `booking.cancelWhileReserving : true`, `booking.cancelWinsLateReserve : false`, `contract: v2`. Все остальное как в прогоне 1, опыт 1.

#### Опыт 2: ответ резерва приходит после отмены

В `config/system.json` выставить `booking.cancelWhileReserving : true`, `booking.cancelWinsLateReserve : false`, `contract: v2`. Все остальное как в прогоне 1, опыт 2.

### Прогон 4: "cancelWhileReserving": true, "cancelWinsLateReserve": true, "contract": "v2"

В начале прогона `make restart`.

#### Опыт 1: освобождение приходит раньше резерва

В `config/system.json` выставить `booking.cancelWhileReserving : true`, `booking.cancelWinsLateReserve : true`, `contract: v2`. Все остальное как в прогоне 1, опыт 1.

#### Опыт 2: ответ резерва приходит после отмены

В `config/system.json` выставить `booking.cancelWhileReserving : true`, `booking.cancelWinsLateReserve : true`, `contract: v2`. Все остальное как в прогоне 1, опыт 2.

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


### Прогон 2: "cancelWhileReserving": true, "cancelWinsLateReserve": true, "contract": "v1"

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
  "id": "7da3c0b0-9625-4f94-a8d5-ef20f3e127f5",
  "driver": 3,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:50:24.719Z"
}

❯ make cancel CITY=2 ID=7da3c0b0-9625-4f94-a8d5-ef20f3e127f5
docker compose exec -T app node src/tools/booking.ts cancel 2 7da3c0b0-9625-4f94-a8d5-ef20f3e127f5
200 {
  "city": 2,
  "id": "7da3c0b0-9625-4f94-a8d5-ef20f3e127f5",
  "driver": 3,
  "amount": 900,
  "state": "compensating",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:50:24.719Z"
}

❯ make payments-fault ACTION=reserve MODE=healthy
docker compose exec -T app node src/tools/booking.ts fault reserve healthy 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": false
}

❯ make show CITY=2 ID=7da3c0b0-9625-4f94-a8d5-ef20f3e127f5
docker compose exec -T app node src/tools/booking.ts show 2 7da3c0b0-9625-4f94-a8d5-ef20f3e127f5
200 {
  "city": 2,
  "id": "7da3c0b0-9625-4f94-a8d5-ef20f3e127f5",
  "driver": 3,
  "amount": 900,
  "state": "cancelled",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:50:24.719Z"
}
200 {
  "id": "2-7da3c0b0-9625-4f94-a8d5-ef20f3e127f5",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-22T16:50:42.223Z"
}

❯ make reconcile
docker compose exec -T app node src/tools/reconcile.ts
город 2, поездка 7da3c0b0-9625-4f94-a8d5-ef20f3e127f5: cancelled, отмена запрошена, резерв reserved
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
  "id": "1780a8a7-05ae-4763-84fc-5065d6ba440c",
  "driver": 2,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:52:04.724Z"
}

❯ make show CITY=1 ID=1780a8a7-05ae-4763-84fc-5065d6ba440c
docker compose exec -T app node src/tools/booking.ts show 1 1780a8a7-05ae-4763-84fc-5065d6ba440c
200 {
  "city": 1,
  "id": "1780a8a7-05ae-4763-84fc-5065d6ba440c",
  "driver": 2,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:52:04.724Z"
}
200 {
  "id": "1-1780a8a7-05ae-4763-84fc-5065d6ba440c",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-22T16:52:04.792Z"
}

❯ make cancel CITY=1 ID=1780a8a7-05ae-4763-84fc-5065d6ba440c
docker compose exec -T app node src/tools/booking.ts cancel 1 1780a8a7-05ae-4763-84fc-5065d6ba440c
200 {
  "city": 1,
  "id": "1780a8a7-05ae-4763-84fc-5065d6ba440c",
  "driver": 2,
  "amount": 900,
  "state": "compensating",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:52:04.724Z"
}

❯ make payments-fault ACTION=reserve MODE=healthy
docker compose exec -T app node src/tools/booking.ts fault reserve healthy 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": false
}

❯ make late-reserve CITY=1 ID=1780a8a7-05ae-4763-84fc-5065d6ba440c
docker compose exec -T app node src/tools/booking.ts late-reserve 1 1780a8a7-05ae-4763-84fc-5065d6ba440c
200 {
  "city": 1,
  "id": "1780a8a7-05ae-4763-84fc-5065d6ba440c",
  "driver": 2,
  "amount": 900,
  "state": "cancelled",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:52:04.724Z"
}

❯ make reconcile
docker compose exec -T app node src/tools/reconcile.ts
город 2, поездка 7da3c0b0-9625-4f94-a8d5-ef20f3e127f5: cancelled, отмена запрошена, резерв reserved
Расхождений: 1
```

Состояние проверено после прогона (стенд поднят заново после `make down`, данные сохранились, состояние после опыта никто не менял):

```
❯ make show CITY=1 ID=1780a8a7-05ae-4763-84fc-5065d6ba440c
200 {
  "city": 1,
  "id": "1780a8a7-05ae-4763-84fc-5065d6ba440c",
  "driver": 2,
  "amount": 900,
  "state": "cancelled",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:52:04.724Z"
}
200 {
  "id": "1-1780a8a7-05ae-4763-84fc-5065d6ba440c",
  "amount": 900,
  "state": "released",
  "updated_at": "2026-12-22T16:52:29.150Z"
}
```

### Прогон 3: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v2"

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
  "id": "b5556ada-3029-4062-aa6a-a0eca767a403",
  "driver": 3,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:54:16.078Z"
}

❯ make cancel CITY=2 ID=b5556ada-3029-4062-aa6a-a0eca767a403
docker compose exec -T app node src/tools/booking.ts cancel 2 b5556ada-3029-4062-aa6a-a0eca767a403
200 {
  "city": 2,
  "id": "b5556ada-3029-4062-aa6a-a0eca767a403",
  "driver": 3,
  "amount": 900,
  "state": "compensating",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:54:16.078Z"
}

❯ make payments-fault ACTION=reserve MODE=healthy
docker compose exec -T app node src/tools/booking.ts fault reserve healthy 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": false
}

❯ make show CITY=2 ID=b5556ada-3029-4062-aa6a-a0eca767a403
docker compose exec -T app node src/tools/booking.ts show 2 b5556ada-3029-4062-aa6a-a0eca767a403
200 {
  "city": 2,
  "id": "b5556ada-3029-4062-aa6a-a0eca767a403",
  "driver": 3,
  "amount": 900,
  "state": "cancelled",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:54:16.078Z"
}
200 {
  "id": "2-b5556ada-3029-4062-aa6a-a0eca767a403",
  "amount": 900,
  "state": "released",
  "updated_at": "2026-12-22T16:54:26.254Z"
}

❯ make reconcile
docker compose exec -T app node src/tools/reconcile.ts
Расхождений: 0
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
  "id": "ed159d6f-2df7-42be-8206-a62ee7b5ce4b",
  "driver": 2,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:55:34.825Z"
}

❯ make show CITY=1 ID=ed159d6f-2df7-42be-8206-a62ee7b5ce4b
docker compose exec -T app node src/tools/booking.ts show 1 ed159d6f-2df7-42be-8206-a62ee7b5ce4b
200 {
  "city": 1,
  "id": "ed159d6f-2df7-42be-8206-a62ee7b5ce4b",
  "driver": 2,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T16:55:34.825Z"
}
200 {
  "id": "1-ed159d6f-2df7-42be-8206-a62ee7b5ce4b",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-22T16:55:34.836Z"
}

❯ make cancel CITY=1 ID=ed159d6f-2df7-42be-8206-a62ee7b5ce4b
docker compose exec -T app node src/tools/booking.ts cancel 1 ed159d6f-2df7-42be-8206-a62ee7b5ce4b
200 {
  "city": 1,
  "id": "ed159d6f-2df7-42be-8206-a62ee7b5ce4b",
  "driver": 2,
  "amount": 900,
  "state": "compensating",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:55:34.825Z"
}

❯ make payments-fault ACTION=reserve MODE=healthy
docker compose exec -T app node src/tools/booking.ts fault reserve healthy 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": false
}

❯ make late-reserve CITY=1 ID=ed159d6f-2df7-42be-8206-a62ee7b5ce4b
docker compose exec -T app node src/tools/booking.ts late-reserve 1 ed159d6f-2df7-42be-8206-a62ee7b5ce4b
200 {
  "city": 1,
  "id": "ed159d6f-2df7-42be-8206-a62ee7b5ce4b",
  "driver": 2,
  "amount": 900,
  "state": "confirmed",
  "cancel_requested": true,
  "created_at": "2026-12-22T16:55:34.825Z"
}

❯ make reconcile
docker compose exec -T app node src/tools/reconcile.ts
город 1, поездка ed159d6f-2df7-42be-8206-a62ee7b5ce4b: confirmed, отмена запрошена, резерв released
Расхождений: 1
```


### Прогон 4: "cancelWhileReserving": true, "cancelWinsLateReserve": true, "contract": "v2"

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
  "id": "e9423933-7e9a-4d18-a22e-f22d329373d2",
  "driver": 3,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T17:51:16.417Z"
}

❯ make cancel CITY=2 ID=e9423933-7e9a-4d18-a22e-f22d329373d2
docker compose exec -T app node src/tools/booking.ts cancel 2 e9423933-7e9a-4d18-a22e-f22d329373d2
200 {
  "city": 2,
  "id": "e9423933-7e9a-4d18-a22e-f22d329373d2",
  "driver": 3,
  "amount": 900,
  "state": "compensating",
  "cancel_requested": true,
  "created_at": "2026-12-22T17:51:16.417Z"
}

❯ make payments-fault ACTION=reserve MODE=healthy
docker compose exec -T app node src/tools/booking.ts fault reserve healthy 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": false
}

❯ make show CITY=2 ID=e9423933-7e9a-4d18-a22e-f22d329373d2
docker compose exec -T app node src/tools/booking.ts show 2 e9423933-7e9a-4d18-a22e-f22d329373d2
200 {
  "city": 2,
  "id": "e9423933-7e9a-4d18-a22e-f22d329373d2",
  "driver": 3,
  "amount": 900,
  "state": "cancelled",
  "cancel_requested": true,
  "created_at": "2026-12-22T17:51:16.417Z"
}
200 {
  "id": "2-e9423933-7e9a-4d18-a22e-f22d329373d2",
  "amount": 900,
  "state": "released",
  "updated_at": "2026-12-22T17:51:25.797Z"
}

❯ make reconcile
docker compose exec -T app node src/tools/reconcile.ts
Расхождений: 0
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
  "id": "6cfa78aa-d614-431c-a6f7-576bf2e6f81a",
  "driver": 3,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T17:53:56.465Z"
}

❯ make show CITY=1 ID=6cfa78aa-d614-431c-a6f7-576bf2e6f81a
docker compose exec -T app node src/tools/booking.ts show 1 6cfa78aa-d614-431c-a6f7-576bf2e6f81a
200 {
  "city": 1,
  "id": "6cfa78aa-d614-431c-a6f7-576bf2e6f81a",
  "driver": 3,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-22T17:53:56.465Z"
}
200 {
  "id": "1-6cfa78aa-d614-431c-a6f7-576bf2e6f81a",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-22T17:53:56.572Z"
}

❯ make cancel CITY=1 ID=6cfa78aa-d614-431c-a6f7-576bf2e6f81a
docker compose exec -T app node src/tools/booking.ts cancel 1 6cfa78aa-d614-431c-a6f7-576bf2e6f81a
200 {
  "city": 1,
  "id": "6cfa78aa-d614-431c-a6f7-576bf2e6f81a",
  "driver": 3,
  "amount": 900,
  "state": "compensating",
  "cancel_requested": true,
  "created_at": "2026-12-22T17:53:56.465Z"
}

❯ make payments-fault ACTION=reserve MODE=healthy
docker compose exec -T app node src/tools/booking.ts fault reserve healthy 1500
200 {
  "action": "reserve",
  "delay_ms": 0,
  "unavailable": false
}

❯ make late-reserve CITY=1 ID=6cfa78aa-d614-431c-a6f7-576bf2e6f81a
docker compose exec -T app node src/tools/booking.ts late-reserve 1 6cfa78aa-d614-431c-a6f7-576bf2e6f81a
200 {
  "city": 1,
  "id": "6cfa78aa-d614-431c-a6f7-576bf2e6f81a",
  "driver": 3,
  "amount": 900,
  "state": "cancelled",
  "cancel_requested": true,
  "created_at": "2026-12-22T17:53:56.465Z"
}

❯ make reconcile
docker compose exec -T app node src/tools/reconcile.ts
Расхождений: 0
```

Состояние проверено после прогона (стенд поднят заново после `make down`, данные сохранились, состояние после опыта никто не менял):

```
❯ make show CITY=1 ID=6cfa78aa-d614-431c-a6f7-576bf2e6f81a
200 {
  "city": 1,
  "id": "6cfa78aa-d614-431c-a6f7-576bf2e6f81a",
  "driver": 3,
  "amount": 900,
  "state": "cancelled",
  "cancel_requested": true,
  "created_at": "2026-12-22T17:53:56.465Z"
}
200 {
  "id": "1-6cfa78aa-d614-431c-a6f7-576bf2e6f81a",
  "amount": 900,
  "state": "released",
  "updated_at": "2026-12-22T17:54:18.288Z"
}
```


## Вывод

TODO. Сопоставить с прогнозом и назвать пределы вывода.

### Прогон 1: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v1"

#### Опыт 1: освобождение приходит раньше резерва

Результат опыта совпал с прогнозом. После возврата платежного сервиса он сохранил резерв уже отмененной поездки и переписал ее актуальный статус на `confirmed`. Промежуточное состояние `cancelled` из прогноза в опыте не наблюдали.

#### Опыт 2: ответ резерва приходит после отмены

Результат опыта совпал с прогнозом. После отмены поездки резерв принял статус `released`. Поздний ответ от платежного сервиса переписал актуальный статус поездки на `confirmed`. `make reconcile` показал 2 расхождения с учетом первого опыта. Промежуточное состояние `cancelled` из прогноза в опыте не наблюдали, между `compensating` и `late-reserve` состояние поездки не смотрели.


### Прогон 2: "cancelWhileReserving": true, "cancelWinsLateReserve": true, "contract": "v1"

#### Опыт 1: освобождение приходит раньше резерва

Результат опыта совпал с прогнозом. Резерв сохранился (`reserved`), несмотря на то что поездка `cancelled`. Сверка показала 1 расхождение.

#### Опыт 2: ответ резерва приходит после отмены

Результат опыта совпал с прогнозом. Новых расхождений нет, в сверке осталась только поездка `7da3c0b0` из опыта 1. Для этого конкретного опыта `cancelWinsLateReserve : true` помогает, несмотря на то, что контракт платежного сервиса без сохранения отмены (`v1`).


### Прогон 3: "cancelWhileReserving": true, "cancelWinsLateReserve": false, "contract": "v2"

#### Опыт 1: освобождение приходит раньше резерва

Результат опыта совпал с прогнозом. Сверка не показала расхождений. От запоздалого резерва на стороне платежного сервиса помогает сохранение отмены резерва (версия контракта `v2`).

#### Опыт 2: ответ резерва приходит после отмены

Результат опыта совпал с прогнозом. Сверка показала 1 расхождение, потому что поздний ответ от платежного сервиса перезаписал статус поездки с `cancelled` на `confirmed`.


### Прогон 4: "cancelWhileReserving": true, "cancelWinsLateReserve": true, "contract": "v2"

#### Опыт 1: освобождение приходит раньше резерва

Результат совпал с прогнозом. Сверка не показала расхождений. От запоздалого резерва на стороне платежного сервиса помогает сохранение отмены резерва (версия контракта `v2`).

#### Опыт 2: ответ резерва приходит после отмены

Результат опыта совпал с прогнозом. Сверка не показала расхождений. Для этого конкретного опыта `cancelWinsLateReserve : true` помогает. Состояние резерва проверено `make show` после прогона: поездка `cancelled`, резерв `released`.

Общий вывод: гонку освобождение раньше резерва закрывает `v2` у платёжной команды, гонку позднего ответ резерва после отмены закрывает `cancelWinsLateReserve` у владельца поездки. Каждая настройка закрывает только свой порядок, поэтому нужны обе.

Пределы вывода: каждый опыт ставили только 1 раз, на локальном стенде, порядок событий задавался вручную оператором стенда.
