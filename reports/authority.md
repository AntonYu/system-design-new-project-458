# Поздняя команда контроллера

## Прогноз

TODO. Записать до опыта.

### Опыт с остановкой контроллера после заморозки города

Старый контроллер сможет послать свою команду, ее примет узел, на который переносили город. Новые поездки, созданные после активации нового контроллера, будут перетерты снимком старого контроллера (`make show` не найдет поездку).

### Опыт с проверкой поколения контроллера узлом-получателем

При включенной проверке поколения контроллера узлом-получателем должна уйти проблема, при которой узел принимал команды от старого контроллера, после того как контроллер с более новым поколением уже отработал. После переноса города поездка, созданная на новом узле, останется на том же узле и не будет перетерта, даже если старый контроллер оживет и будет досылать старые данные поверх новых данных.

## Условия опыта

TODO. Команды, настройки и исходное состояние стенда.

### Опыт с остановкой контроллера после заморозки города

Нужно выбрать город и узел на который его переносим. После прошлых опытов город 3 остался на узле `node-b`, поэтому для этого опыта переносим этот город на узел `node-a`.

Команды опыта: `make transfer CITY=3 TARGET=node-a STOP_AFTER=frozen LEASE_MS=3000` для старта переноса города. `make resume ID=<transfer id>` для возобновления переноса новым контроллером. Создаем поездку в перенесенном городе `make book CITY=3`, проверяем что статус `confirmed` - `make show CITY=3 ID=<book id>`. Далее пытаемся дослать перенос со старого контроллера `make replay-install ID=<transfer id> GENERATION=<old controller generation>` и проверяем информацию о созданной поездке еще раз `make show CITY=3 ID=<book id>`.

### Опыт с проверкой поколения контроллера узлом-получателем

В `config/system.json` ставим настройку `"receiver": { "checkGeneration": true }`. Далее `make restart` и все команды как в предыдущем опыте, только переносим обратно на узел `node-b`.

## Итоги прогона

TODO. Измерения и наблюдения.

### Опыт с остановкой контроллера после заморозки города

```
❯ make transfer CITY=3 TARGET=node-a STOP_AFTER=frozen LEASE_MS=3000
docker compose exec -T -e STOP_AFTER=frozen -e LEASE_MS=3000 app node src/transfer.ts start 3 node-a
controller generation 2
transfer 791fd3d4-c7ed-4450-9475-f420250a597d
controller stopped after frozen; resume 791fd3d4-c7ed-4450-9475-f420250a597d
make: *** [transfer] Error 1

❯ make resume ID=791fd3d4-c7ed-4450-9475-f420250a597d
docker compose exec -T  app node src/transfer.ts resume 791fd3d4-c7ed-4450-9475-f420250a597d
controller generation 3
transfer 791fd3d4-c7ed-4450-9475-f420250a597d
{
  "id": "791fd3d4-c7ed-4450-9475-f420250a597d",
  "city": 3,
  "source": "node-b",
  "target": "node-a",
  "stage": "done",
  "bookings": 3009,
  "frozen_ms": 142890
}

❯ make book CITY=3
docker compose exec -T app node src/tools/booking.ts book 3
200 {
  "city": 3,
  "id": "689d1997-2594-4c19-a95f-8d3a68f6e9e2",
  "driver": 1,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-21T17:24:02.180Z"
}

❯ make show CITY=3 ID=689d1997-2594-4c19-a95f-8d3a68f6e9e2
docker compose exec -T app node src/tools/booking.ts show 3 689d1997-2594-4c19-a95f-8d3a68f6e9e2
200 {
  "city": 3,
  "id": "689d1997-2594-4c19-a95f-8d3a68f6e9e2",
  "driver": 1,
  "amount": 900,
  "state": "confirmed",
  "cancel_requested": false,
  "created_at": "2026-12-21T17:24:02.180Z"
}
200 {
  "id": "3-689d1997-2594-4c19-a95f-8d3a68f6e9e2",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-21T17:24:02.214Z"
}

❯ make replay-install ID=791fd3d4-c7ed-4450-9475-f420250a597d GENERATION=2
docker compose exec -T app node src/transfer.ts replay-install 791fd3d4-c7ed-4450-9475-f420250a597d 2
200 {"hash":"e1c399072f16499fa158b95cee380a283adda6a86abf855db35045b235ea604a"}

❯ make show CITY=3 ID=689d1997-2594-4c19-a95f-8d3a68f6e9e2
docker compose exec -T app node src/tools/booking.ts show 3 689d1997-2594-4c19-a95f-8d3a68f6e9e2
404 {
  "error": "booking not found"
}
200 {
  "id": "3-689d1997-2594-4c19-a95f-8d3a68f6e9e2",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-21T17:24:02.214Z"
}
```

Признак, по которому узел может различать контроллеры - `generation`, который присваивается контроллеру при переносе. У первого контроллера было поколение 2, у второго - 3.
По последнему вызову `make show` видно, что старый контроллер смог перенести старый образ поверх нового и наша созданная поездка больше не находится.


### Опыт с проверкой поколения контроллера узлом-получателем

```
❯ make transfer CITY=3 TARGET=node-b STOP_AFTER=frozen LEASE_MS=3000
docker compose exec -T -e STOP_AFTER=frozen -e LEASE_MS=3000 app node src/transfer.ts start 3 node-b
controller generation 4
transfer 65ca411c-9e37-48bf-a368-a704c695e4b8
controller stopped after frozen; resume 65ca411c-9e37-48bf-a368-a704c695e4b8
make: *** [transfer] Error 1

❯ make resume ID=65ca411c-9e37-48bf-a368-a704c695e4b8
docker compose exec -T  app node src/transfer.ts resume 65ca411c-9e37-48bf-a368-a704c695e4b8
controller generation 5
transfer 65ca411c-9e37-48bf-a368-a704c695e4b8
{
  "id": "65ca411c-9e37-48bf-a368-a704c695e4b8",
  "city": 3,
  "source": "node-a",
  "target": "node-b",
  "stage": "done",
  "bookings": 3009,
  "frozen_ms": 23996
}

❯ make book CITY=3
docker compose exec -T app node src/tools/booking.ts book 3
200 {
  "city": 3,
  "id": "8c68879d-0223-4ded-9dea-7d484af398f6",
  "driver": 1,
  "amount": 900,
  "state": "reserving",
  "cancel_requested": false,
  "created_at": "2026-12-21T17:44:41.888Z"
}

❯ make replay-install ID=65ca411c-9e37-48bf-a368-a704c695e4b8 GENERATION=4
docker compose exec -T app node src/transfer.ts replay-install 65ca411c-9e37-48bf-a368-a704c695e4b8 4
409 stale controller: generation 4, active 5

❯ make show CITY=3 ID=8c68879d-0223-4ded-9dea-7d484af398f6
docker compose exec -T app node src/tools/booking.ts show 3 8c68879d-0223-4ded-9dea-7d484af398f6
200 {
  "city": 3,
  "id": "8c68879d-0223-4ded-9dea-7d484af398f6",
  "driver": 1,
  "amount": 900,
  "state": "confirmed",
  "cancel_requested": false,
  "created_at": "2026-12-21T17:44:41.888Z"
}
200 {
  "id": "3-8c68879d-0223-4ded-9dea-7d484af398f6",
  "amount": 900,
  "state": "reserved",
  "updated_at": "2026-12-21T17:44:41.966Z"
}
```

При возобновлении старого контроллера произошла ошибка `409 stale controller: generation 4, active 5`. Узел корректно не принял от него устаревшие данные от контроллера поколения 4. Созданная поездка в городе 3 осталась на месте после возобновления работы первого контроллера.

## Вывод

TODO. Сопоставить с прогнозом и назвать пределы вывода.

### Опыт с остановкой контроллера после заморозки города

Результат опыта совпал с прогнозом. Первый контроллер смог записать старый дамп города 3, хотя второй контроллер уже успешно отработал и успешно созданная поездка в городе 3 на `node-a` потерялась. Такое произошло, потому что после возвращения первый контроллер не знал, что истекла его аренда, а принимающая сторона не проверила его поколение. 

Чтобы такого не происходило, узел-получатель должен проверять поколение команды: запоминать наибольшее поколение (`fencing token`), которое уже видел, и отклонять команды с меньшим.


### Опыт с проверкой поколения контроллера узлом-получателем

Результат опыта совпал с прогнозом. Настройка проверки поколения контроллера в `config/system.json` (`"checkGeneration": true`) позволила избежать ошибки принятия устаревших данных на узле-получателе.

Без проверки поколения контроллера узел принял старые данные и переписал новую поездку, оставив платежный резерв без возврата. Включенная проверка поколения позволила избежать этой проблемы, отклонив попытку досылки данных от старого контроллера после возобновления его работы.

В обоих опытах время заморозки переноса превысило допустимое время простоя города 2 сек - (`"frozen_ms": 142890` и `"frozen_ms": 23996`). Это объясняется тем, что требование простоя внесено для планового перехода, а у нас было восстановление контроллера после аварии. Также в это время входит время аренды первого контроллера (`controller.leaseMs`) - раньше этого времени нельзя было сделать `resume`, а также время между вводами команд в тесте. 

Новый контроллер может подхватить перенос только после истечения `controller.leaseMs` - в настройках стенда это 30 сек. Значит, в ообщем затратится времени `leaseMs`+время переноса города. На тестовом стенде перенос занимает доли секунды, общий перенос укладывается в требование подхвата после сбоя в пределах 1 минуты. `controller.leaseMs` нельзя ставить значением меньше, чем занимает сам перенос. Иначе может запуститься новый контроллер, пока старый доделывает свою работу в обычном порядке. В таком случае контроллеры вообще могут никогда не закончить и будет шторм из попыток переноса.
