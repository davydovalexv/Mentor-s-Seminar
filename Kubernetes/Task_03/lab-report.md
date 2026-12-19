# Отчёт по лабораторной работе № 3
## «Надёжность и ресурсы»

**Студент:** Давыдов Александр Владимирович
**Группа:** МИНДА251
**Дата:** 5 декабря 2026

## Задание 0. Окружение

**Шаг 1.** Нода `minikube` в `Ready`, v1.37.0. `metrics-server` включён. Образ `calc-app:v3` загружен в minikube.

![Задание 0: нода Ready и образ calc-app:v3](Screenshots/0.png)

**Шаг 2.** `kubectl top node`: CPU `245m` (1%), память `1057Mi` (3%).

![Задание 0: метрики узла](Screenshots/0.2.png)

## Задание 1. Деплой без проб

**Шаг 1.** Deployment без проб, `calc-app:v3`, порт 5000, `APP_VERSION=1`. Под `calc-app-848db7f554-4m4pl`, на `/config` ответ `pid: 1`.

![Задание 1: config до сбоя, pid 1](Screenshots/1.1.png)

**Шаг 2.** `GET /crash`. Имя пода то же, `pid` снова 1, `RESTARTS` стал 1, IP `10.244.120.98`.

![Задание 1: тот же под, RESTARTS 1](Screenshots/1.2.png)

### Вопросы

**1. Кто перезапустил приложение — Deployment, ReplicaSet или kubelet?** Kubelet. Имя пода не сменилось, сработал `restartPolicy: Always`.

**2. Изменился ли IP пода? Почему?** Нет. Контейнер подняли внутри того же Pod.

## Задание 2. Зависание

**Шаг 1.** `/hang` повесил обработчик `/health`. Запрос оборвался, `health:000`.

**Шаг 2.** `add 2+2` вернул `4.0`. Под `calc-app-848db7f554-4m4pl` остался `1/1`, `RESTARTS` так и 1.

![Задание 2: health оборвался, под жив, 2+2 = 4](Screenshots/2.1.png)

### Вопросы

**1. Почему Kubernetes считает под здоровым?** Пробы нет, kubelet смотрит только на процесс.

**2. Будет ли Service по-прежнему отправлять трафик на этот под?** Да, под в `Ready`.

**3. Чего не хватает, чтобы кластер сам заметил такой сбой?** Liveness probe.

## Задание 3. Liveness probe

**Шаг 1.** Проба `httpGet /health:5000`: задержка 3 с, период 5 с, таймаут 2 с, три провала.

**Шаг 2–3.** После нового `/hang` у пода `calc-app-5789585f9b-z78ds` в Events три `Unhealthy` (`context deadline exceeded`) и `Killing`.

![Задание 3: liveness трижды не дождалась /health и убила контейнер](Screenshots/3.png)

### Вопросы

**1. Почему перезапуск произошёл не мгновенно, а через десятки секунд?** Сначала `initialDelaySeconds`, потом `failureThreshold` проверок с паузой `periodSeconds`.

**2. Под перезапустился — значит ли это, что зависание решено?** Нет, kubelet снял симптом. Если баг повторяется каждый час, контейнер будут убивать снова.

## Задание 4. Ловушка liveness

**Шаг 1.** Путь пробы сменил на `/healthz`.

**Шаг 2.** Под `calc-app-6bf7c8cffb-pf24v` за 70 секунд: `Unhealthy` шесть раз, `statuscode: 404`, `Killing` дважды.

![Задание 4: проба на /healthz даёт 404 и Killing](Screenshots/4.1.png)

**Шаг 3.** Путь вернул на `/health`. Новый под `calc-app-5789585f9b-7t9b2` поднялся `1/1`, `RESTARTS` 0.

![Задание 4: путь /health вернули, рестартов нет](Screenshots/4.2.png)

### Вопросы

**1. Что отвечает приложение на `GET /healthz` и как это трактует проба?** 404. Код вне 200–399 для пробы провал, kubelet рестартит живой контейнер.

**2. Почему это хуже ситуации «пробы нет вообще»?** Без пробы процесс просто работает. Кривая проба сама его убивает.

**3. Какие тайминги выбрать для `/health`?** `periodSeconds: 10`, `timeoutSeconds: 2`, `failureThreshold: 3`. При `periodSeconds: 1` и `failureThreshold: 1` первая задержка рестартит пачку подов.

## Задание 5. Readiness probe

**Шаг 1.** Две реплики, liveness на `/health`, readiness на `/ready:5000`. Service `calc-service`, ClusterIP 80→5000. В endpoints `10.244.120.114:5000` и `10.244.120.115:5000`.

![Задание 5: в endpoints два пода](Screenshots/5.1.png)

**Шаг 2.** `/ready/off` вернул `{"ready":false}`. Под `calc-app-56b89777c5-5k4pd` стал `0/1`, `RESTARTS` 0. В endpoints остался `10.244.120.115:5000`.

![Задание 5: один под не Ready, в endpoints один адрес](Screenshots/5.2.png)

**Шаг 3.** `/ready/on`. Оба пода снова `1/1`, оба адреса вернулись.

![Задание 5: готовность включена, снова два адреса](Screenshots/5.3.png)

### Вопросы

**1. Чем реакция на провал readiness отличается от liveness? Почему readiness не перезапускает под?** Readiness вынимает под из Service. Liveness убивает контейнер. «Не готов» — нормальное состояние, под при этом жив.

**2. Когда под жив, но трафик принимать не должен?** Пока греется кэш или пул к базе.

**3. Почему liveness нельзя проверять базу, а readiness можно?** Короткий сбой базы перезапустит все поды. Readiness только снимет их с трафика.

## Задание 6. Readiness и обновление

**Шаг 1.** `kubectl apply -f templates/deployment-readiness.yaml` не прошёл: `map[value:10] does not contain declared merge key: name`. У `STARTUP_DELAY` поле `value` оказалось отдельным элементом списка, без `name`.

![Задание 6: apply не разобрал env](Screenshots/6.1.png)

**Шаг 2.** `rollout status` написал `successfully rolled out` по уже стоявшему Deployment.

![Задание 6: rollout status по старому выкату](Screenshots/6.2.png)

**Шаг 3.** Цикл из хода работы: `port-forward` на порт 5000 не сел, `address already in use`. В выводе только `"app_version":"1"`.

![Задание 6: порт занят, в цикле версия 1](Screenshots/6.3.png)

Повторный `port-forward` печатал только `"app_version":"2"`. Он держится за один под, чередования версий нет.

![Задание 6: цикл показывает только версию 2](Screenshots/6.4.png)

Ещё один `port-forward` снова не занял порт. Первый оборвался: `connection refused`, `Lost connection to pod`.

![Задание 6: port-forward потерял под](Screenshots/6.5.png)

### Вопросы

**1. Почему без readiness-пробы Kubernetes считает под готовым сразу?** Пробы нет, kubelet ставит Ready, как только процесс контейнера запущен.

**2. Какое сочетание даёт обновление без простоя при медленном старте?** Readiness, `maxUnavailable: 0` и `maxSurge` хотя бы 1.

**3. Зачем вернуть readiness до задания 12?** Иначе `maxUnavailable: 0` не мешает новому поду стать Ready сразу и получить трафик, пока порт ещё закрыт. В файле пробу вернул.

## Задание 7. Startup probe

**Шаг 1.** `STARTUP_DELAY=60`, у liveness задержка 5 с, период 5 с, три провала. Под `calc-app-7fcf7f7859-7gqg1` остался `0/1`, в 46 секунд уже `RESTARTS` 1.

![Задание 7: под 0/1, RESTARTS 1](Screenshots/7.1.png)

**Шаг 2.** `startupProbe` на `/health`: период 5 с, `failureThreshold: 30`. Выкат прошёл, под `calc-app-566b8bb4f8-bp7cm` в 65 секунд `1/1`, `RESTARTS` 0. Старый под ушёл в `Terminating`.

![Задание 7: startup прошёл, рестартов нет](Screenshots/7.2.png)

### Вопросы

**1. Почему `liveness initialDelaySeconds: 90` — плохое решение?** Задержка слепит kubelet и после обычного рестарта: зависание тоже ждут эти 90 секунд.

**2. После успеха startupProbe кто продолжает проверять под?** Liveness и readiness.

**3. Какие параметры startupProbe оставить для старта 5–10 секунд?** `periodSeconds: 5`, `failureThreshold: 6`, запас около 30 секунд. `STARTUP_DELAY` в шаблоне вернул в `"0"`.

## Задание 8. Requests и limits

**Шаг 1.** Requests `100m` / `64Mi`, limits `500m` / `128Mi`. Под `calc-app-765b9b6c9f-k9gxf`.

**Шаг 2.** QoS `Burstable`. На ноде requests CPU `1200m` (6%), limits CPU `500m` (2%), память requests `434Mi`. `kubectl top`: `11m` CPU и `21Mi`.

![Задание 8: Burstable, бронь ноды и top](Screenshots/8.1.png)

**Шаг 3.** `requests.cpu: "10"` при лимите `500m` API не принял: request больше limit.

![Задание 8: request больше limit](Screenshots/8.2.png)

Лимит CPU тоже поставил `"10"`. Выкат прошёл, под `calc-app-8648448b7-7jt2h` стал `1/1`. На ноде 18 ядер.

![Задание 8: request 10 сел на ноду](Screenshots/8.3.png)

Requests и limits вернул на `100m` и `500m`. Под `calc-app-765b9b6c9f-8bwtz` снова `1/1`, `RESTARTS` 0.

![Задание 8: бронь 100m и 500m](Screenshots/8.4.png)

### Вопросы

**1. Что будет при `requests.cpu: "10"`, если в minikube два ядра?** С лимитом `500m` API отверг файл. Когда лимит тоже `10`, под сел: здесь 18 ядер, не 2. На ноде с двумя ядрами тот же request остался бы `Pending`, `Insufficient cpu`.

**2. Чем requests отличается от limits с точки зрения планировщика?** Планировщик смотрит только на requests. Limits держит cgroup уже у запущенного контейнера.

**3. Почему `kubectl top` может показывать меньше, чем requests?** Request — бронь, не факт. В простое под ел `11m` и `21Mi` при брони `100m` и `64Mi`.

## Задание 9. OOMKilled

**Шаг 1.** Лимит памяти снизил до `64Mi`. Выкат прошёл, новый под `calc-app-5dd7968448-shl22` стал `1/1`. Старый `calc-app-765b9b6c9f-8bwtz` ушёл в `Terminating`.

![Задание 9: лимит памяти 64Mi](Screenshots/9.1.png)

**Шаг 2.** `GET /mem?mb=100` оборвался: `Empty reply from server`. Под `calc-app-5dd7968448-shl22` в статусе `OOMKilled`, `0/1`, `RESTARTS` 0. Last State: `OOMKilled`, код 137.

![Задание 9: OOMKilled, код 137](Screenshots/9.2.png)

### Вопросы

**1. Что означает `OOMKilled` и код 137? Кто убил процесс?** Ядро Linux, cgroup OOM. Это не контроллер Kubernetes. 137 — это сигнал 9, `SIGKILL`.

**2. Почему память нельзя задросселировать, как CPU?** Байт либо выделен, либо процесс убивают. CPU можно просто реже давать ядро.

**3. Как подобрать memory limit?** Примерно вдвое выше пика по `kubectl top` под нагрузкой.

**Шаг 4.** Лимит памяти вернул на `128Mi`. Новый под `calc-app-765b9b6c9f-t6n98` стал `1/1`, `RESTARTS` 0. У старого `calc-app-5dd7968448-shl22` к этому моменту уже `RESTARTS` 1.

![Задание 9: лимит памяти снова 128Mi](Screenshots/9.3.png)

## Задание 10. CPU throttling

**Шаг 1.** При лимите CPU `500m` цикл `/cpu?sec=5` вернул `busy_sec: 5.0` и `21140811` итераций. `time` показал `real 0m5,020s`.

![Задание 10: замер при лимите 500m](Screenshots/10.1.png)

**Шаг 2.** Лимит CPU `100m`. Тот же цикл: `busy_sec: 5.0`, итераций `3625596`, `real 0m5,080s`. Под `calc-app-56cc798467-ntkhn` `1/1`, `RESTARTS` 0. Итераций меньше примерно в 5,8 раза, стенное время то же.

![Задание 10: замер при лимите 100m, рестартов нет](Screenshots/10.2.png)

### Вопросы

**1. Почему при превышении CPU-лимита под не убивают?** CPU не забирает процесс, а реже даёт ему ядро. Под остался `1/1`, `RESTARTS` 0. Память в задании 9 убила контейнер.

**2. Как отличить throttling от бага в коде?** При throttling полезная работа падает вместе с лимитом: итераций стало в 5,8 раза меньше, а `busy_sec` всё те же 5. Баг в коде так к лимиту не привязан. `kubectl top` при этом сидит около limit.

**3. Ставить ли CPU limits?** На этом приложении жёсткий лимит не ставил бы: по статусу под здоров, а за те же 5 секунд делает в разы меньше.

**Шаг 4.** Лимит CPU вернул на `500m`. Новый под `calc-app-765b9b6c9f-5v78v` стал `1/1`, `RESTARTS` 0.

![Задание 10: лимит CPU снова 500m](Screenshots/10.3.png)

## Задание 11. QoS

**Шаг 1–2.** Три пода в `demo`, все `1/1`. `qos-guaranteed` → Guaranteed, `qos-burstable` → Burstable, `qos-besteffort` → BestEffort.

![Задание 11: три QoS-класса](Screenshots/11.1.png)

### Вопросы

**1. Почему requests == limits называется Guaranteed? Что гарантируется?** Бронь равна потолку и по CPU, и по памяти. Нода обязана отдать ровно эту долю, сверх неё под не выйдет.

**2. В каком порядке kubelet выселит эти поды, если кончилась память?** Сначала BestEffort: у него нет брони. Потом Burstable, если он ест сверх своего request. Guaranteed в конце.

**3. Какой класс для базы, веба и разового батча?** Базе Guaranteed, вебу Burstable, разовому батчу BestEffort.

**Шаг 4.** Три пода QoS удалил. В `demo` остался только `calc-app-765b9b6c9f-5v78v`, `1/1`.

![Задание 11: в demo остался calc-app](Screenshots/11.2.png)

## Задание 12. Стратегия и rollback

**Шаг 1.** `RollingUpdate`, `maxSurge: 1`, `maxUnavailable: 0`, реплик 3. Выкат прошёл, три пода `765b9b6c9f` все `1/1`: `5v78v`, `jxtmx`, `szq54`.

![Задание 12: три реплики](Screenshots/12.1.png)

**Шаг 2.** `APP_VERSION` сменил на `"4"`. `apply` прошёл. `rollout status` шёл волнами: сначала `1 of 3`, потом `2 of 3`, затем старые реплики в `pending termination`, в конце `successfully rolled out`. В кадре нет `kubectl get pods -w`. После выката три пода нового шаблона `7795646b68`: `546s2`, `fzr9h`, `h52gn`.

![Задание 12: выкат версии 4](Screenshots/12.2.png)

**Шаг 3.** `rollout undo` вернул предыдущую ревизию. History — список ревизий с пустым change-cause. Выкат прошёл, `port-forward` встал на `127.0.0.1:5000`.

![Задание 12: history и undo](Screenshots/12.3.png)

`/config` ответил `"app_version":"3"`, hostname `calc-app-765b9b6c9f-dlwbt`. Три пода `765b9b6c9f` все `1/1`: `dlwbt`, `l88pn`, `w5v8f`.

![Задание 12: версия снова 3](Screenshots/12.4.png)

**Шаг 4.** Стратегия `Recreate`, версия `"5"`. В `-w` старые поды `765b9b6c9f` (`dlwbt`, `l88pn`, `w5v8f`) ушли в `Terminating`, потом в `0/1 Error`. Новые `7569f54bd5` (`9x84d`, `fmr7x`, `qsh45`) в это время ещё `Pending` и `ContainerCreating`. Готового пода на этом промежутке не было.

![Задание 12: Recreate, окно без готовых подов](Screenshots/12.6.png)

**Шаг 5.** Два `undo` подряд. После первого `version=3 strategy=Recreate`. После второго `version=5 strategy=Recreate`.

![Задание 12: двойной undo вернул версию 5](Screenshots/12.7.png)

### Вопросы

**1. Почему `maxUnavailable: 0` бессмысленен без readiness?** Новый под становится Ready в момент старта процесса и сразу получает трафик. Поле не ждёт, пока приложение реально отвечает.

**2. Когда Recreate оправдан, несмотря на простой?** Когда две версии нельзя держать вместе: один RWO-том или несовместимая миграция.

**3. Что вернёт `rollout undo`, если откатить дважды подряд?** Первый откат ушёл на версию 3. Undo сам пишет новую ревизию, поэтому второй вернул версию 5, ту, от которой только что ушли. Стратегия оба раза осталась `Recreate`: в ревизии хранится шаблон пода, не `strategy`.

Стратегию вернул на `RollingUpdate`. `apply` прошёл: `version=5 strategy=RollingUpdate`.

![Задание 12: стратегия снова RollingUpdate](Screenshots/12.8.png)

## Задание 13. HPA

**Шаг 1.** Реплик стало 1. Под `calc-app-7569f54bd5-zpjf5` `1/1`. `kubectl top`: `2m` CPU и `21Mi`. metrics-server отвечает.

![Задание 13: один под и top](Screenshots/13.1.1.png)

**Шаг 2.** HPA `calc-app` создан: цель `cpu: 2%/50%`, min 1, max 5, реплика 1.

![Задание 13: HPA 2%/50%](Screenshots/13.2.png)

**Шаг 3.** Четыре цикла на `/cpu`. HPA дошёл до `cpu: 153%/50%`, реплик 4. Поды `7569f54bd5` все `1/1`: `59ssb`, `99cfc`, `pkcn9`, `zpjf5`.

![Задание 13: HPA 153%/50%, 4 реплики](Screenshots/13.3.1.png)

**Шаг 4.** Циклы остановил. TARGETS упал до `cpu: 11%/50%`, реплик при этом 5. Поды `7569f54bd5` все `1/1`: `59ssb`, `99cfc`, `pkcn9`, `s9v5t`, `zpjf5`.

![Задание 13: процент упал, 5 реплик ещё на месте](Screenshots/13.4.png)

### Вопросы

**1. Почему utilization считается от `requests.cpu`, а не от limits?** Процент — это доля от брони. На пике было `153%/50%`: под ел больше своего `100m`. Limit — потолок, от него HPA долю не считает.

**2. Почему scale down медленный?** Чтобы не дёргать реплики на каждом коротком всплеске. Здесь процент уже `11%`, а 5 подов всё ещё стоят. Окно стабилизации около 5 минут.

**3. Кто управляет `spec.replicas`?** HPA. `kubectl scale --replicas=1` под нагрузкой он перепишет на следующем цикле.

## Задание 14. Инцидент

**Шаг 1.** `/health` ответил `{"status":"ok"}`. Старые поды `7569f54bd5` ещё живы: `99cfc`, `s9v5t` и `zpjf5` в `1/1`, `59ssb` и `pkcn9` уже `Terminating`. Новый `calc-app-8994d5759-k6fng` в `0/1`. В endpoints три адреса старых подов: `10.244.120.125:5000`, `10.244.120.127:5000`, `10.244.120.77:5000`. Новый под туда не попал.

![Задание 14: health ещё ok, новый под 0/1](Screenshots/14.1.png)

**Шаг 2.** У `calc-app-8994d5759-k6fng` Ready false, рестартов уже 2, Last State код 137. Liveness смотрит `http://:5000/healthz`, readiness — `http://:8080/ready`. Request CPU `1500m`, limit CPU `2`.

![Задание 14: пробы /healthz и порт 8080](Screenshots/14.2.png)

В Events liveness падает с `statuscode: 404`, kubelet пишет `Killing`. Readiness: `dial tcp 10.244.120.78:8080: connect: connection refused`. Под при этом сел на ноду, `1500m` ей хватило.

![Задание 14: Events, 404 и connection refused](Screenshots/14.3.png)

**Шаг 3, первая поломка.** Liveness перевёл с `/healthz` на `/health`. Новый под `calc-app-75694d57f-tk72z` в 25 секунд `0/1`, `RESTARTS` 0. Старые `99cfc`, `s9v5t`, `zpjf5` ещё `1/1`. Рестарты кончились, в endpoints под по-прежнему не попадает.

![Задание 14: liveness починена, под всё ещё 0/1](Screenshots/14.4.png)

**Шаг 3, вторая поломка.** Readiness-порт сменил с `8080` на `5000`. Выкат дошёл до конца. Три новых пода `6bcb5f967b` все `1/1`, `RESTARTS` 0: `5mlqd`, `9gzw6`, `p9zrb`. Старые, включая `tk72z`, ушли в `Terminating`.

![Задание 14: readiness на 5000, три пода 1/1](Screenshots/14.5.png)

**Шаг 3, третья поломка.** Request CPU вернул на `100m`, limit на `500m`. Выкат прошёл. Новые поды `7f95f7dbbf` все `1/1`, `RESTARTS` 0: `fj8qq`, `j6s5k`, `rz7jh`. Внизу строка `requests=100m limits=500m`. Файл `templates/broken/02-deployment.yaml` оставил сломанным.

![Задание 14: бронь снова 100m и 500m](Screenshots/14.6.png)

**Шаг 4.** `/health` снова `{"status":"ok"}`. Три пода `7f95f7dbbf` `1/1`, `RESTARTS` 0: `fj8qq`, `j6s5k`, `rz7jh`. В endpoints `10.244.120.83:5000`, `10.244.120.84:5000`, `10.244.120.93:5000`.

![Задание 14: health ok, три пода в endpoints](Screenshots/14.7.png)

Три поломки, по одной:

1. Liveness на `/healthz` давала 404, kubelet убивал контейнер, код 137. Перевёл путь на `/health`. Рестарты встали, под остался `0/1`.
2. Readiness на порт `8080` получала `connection refused`. Перевёл порт на `5000`. Выкат дошёл, поды стали `1/1`.
3. `requests.cpu: 1500m`. В Events этого не было: ноде хватило 18 ядер, под сел. Вернул `100m` и limit `500m`.

Искал сверху вниз: `/health` и endpoints, потом `describe` неготового пода, потом Events. Сначала чинил то, что убивает контейнер.

## Задание 15. Разбор и челлендж

### Вопросы. Разбор инцидента

**1. Какие три слоя диагностики и в каком порядке?** Сначала Service и endpoints, потом Ready и рестарты, потом Events. Трафик ещё шёл на старые поды, поэтому чинить наугад было рано.

**2. Какая поломка была самой неочевидной?** `requests.cpu: 1500m`. Под сел на ноду, в Events про CPU ничего не было. Readiness и liveness как раз кричали: 404 и `connection refused`.

**3. Какие сигналы оказались самыми информативными?** Endpoints, колонка READY, Events и блок probes в `describe`.

**Челлендж.** Чистый `demo`. Два пода `5fd6f8bdc9` `1/1`, `RESTARTS` 0: `ghfz2` и `x5gnm`. HPA `cpu: 2%/50%`, min 2, max 4, реплик 2.

![Задание 15: два пода и HPA 2%/50%](Screenshots/15.1.1.png)

`/health` ответил `{"status":"ok"}`. После `/hang` liveness перезапустила `calc-app-5fd6f8bdc9-ghfz2`: он снова `1/1`, `RESTARTS` 1. HPA в это время показал `cpu: 168%/50%` и поднял реплики до 4. Рядом `962lj`, `gb7wh` и `x5gnm`, все `1/1`.

![Задание 15: ghfz2 перезапущен, реплик 4](Screenshots/15.2.1.png)

### Вопросы. На выход

**1. Чем liveness отличается от readiness по реакции кластера?** Liveness перезапускает контейнер. Readiness только вынимает под из endpoints.

**2. Чем OOMKilled отличается от CPU limit?** Память убивает процесс, код 137. CPU limit только реже даёт ядро, под остаётся Running.

**3. QoS: кто первый на выселение?** BestEffort, потом Burstable сверх request, Guaranteed последним.

**4. Что нужно для rolling update без простоя?** Readiness, `maxUnavailable: 0` и `maxSurge` хотя бы 1.

**5. Без чего не работает HPA?** Без metrics-server или без `requests` по метрике, от которой считается процент. Здесь это `requests.cpu`.
