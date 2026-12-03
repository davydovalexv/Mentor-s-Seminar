# Отчёт по лабораторной работе № 2
## «Конфигурация и доступ»

**Студент:** Давыдов Александр Владимирович
**Группа:** МИНДА251
**Дата:** 3 декабря 2026

Кластер тот же, что в блоке 1: профиль `minikube`, Kubernetes v1.37.0, драйвер docker, нода `192.168.49.2`.
Работа шла в namespace `demo`. Deployment `calc-app` — тот же объект, что остался после блока 1 (возраст 18 дней); образ сменился с `calc-app:v1` на `calc-app:v2`. Service `calc-app` (NodePort `5000:30080`) не трогался. Новый вход блока 2 — Service `calc-service`.

Приложение: Flask-калькулятор из `k8s-block2-students/app`, порт 5000, маршруты `/health`, `/calc`, `/config`.

---

## Задание 0. Окружение

Нода `minikube` в `Ready`. В `minikube image ls` есть `calc-app:v1` и `calc-app:v2`, аддон `ingress` включён. Системные поды `kube-system` (`coredns`, `etcd`, `kindnet` и остальные) на снимке в `Running`.

![Задание 0: нода, образы v1 и v2, ingress enabled](Screenshots/0.png)

```bash
docker build -t calc-app:v2 app/
minikube image load calc-app:v2
minikube addons enable ingress
```

`minikube image ls | grep calc-app` показывает оба тега:

```text
docker.io/library/calc-app:v2
docker.io/library/calc-app:v1
```

Аддон ingress включён. Контроллер `ingress-nginx-controller` дошёл до `1/1 Running`.

## Задание 1. Деплой без конфигурации

В `templates/deployment-v2.yaml` заполнено: имя `calc-app`, namespace `demo`, `replicas: 2`, label `app: calc-app`, образ `calc-app:v2`, `imagePullPolicy: Never`, `containerPort: 5000`. Блок `envFrom` на этом шаге оставлен закомментированным. Рядом в выводе `grep` видны умолчания в `app.py`.

![Задание 1: rollout без envFrom и getenv в app.py](Screenshots/1.1.png)

`/config` сразу после выката: `app_name` равен `calc-app`, `calc_precision` равен `2`. Поля базы ещё не заданы.

![Задание 1: /config на умолчаниях из кода](Screenshots/1.2.png)

```json
{"app_name":"calc-app","calc_precision":2,"db_user":"<не задан>","db_password":"<не задан>"}
```

В манифесте этих значений нет. Они заданы в коде образа, `app/app.py`:

```text
15:APP_NAME = os.getenv("APP_NAME", "calc-app")
16:CALC_PRECISION = int(os.getenv("CALC_PRECISION", "2"))
```

`os.getenv` читает переменную окружения и, если её нет, берёт второй аргумент. `docker run --rm calc-app:v2 env` их не покажет: это не `ENV` Dockerfile, а значения по умолчанию в Python. Читаются они один раз при импорте модуля, то есть при старте процесса.

Для prod это плохо: смена имени, точности или пароля требует новой сборки и нового тега. Один и тот же образ нельзя выкатить в стенд и в прод с разной конфигурацией.

## Задание 2. ConfigMap

`templates/configmap.yaml`: имя `calc-config`, namespace `demo`, `APP_NAME: "calc-prod"`. Поле `data` у ConfigMap имеет тип `map[string]string`, поэтому значение без кавычек — это число, и API server его не принимает.

![Задание 2: число без кавычек отклонено](Screenshots/2.1.png)

Пока в файле было `CALC_PRECISION: 4` без кавычек, `kubectl apply` завершился той же ошибкой `cannot convert int64 to string`. Объект в кластере не обновился: в нём по-прежнему строка `CALC_PRECISION: "1"`. Кавычки в выводе `kubectl get -o yaml` стоят именно потому, что иначе `1` снова прочиталось бы как число.

![Задание 2: в кластере значение осталось строкой](Screenshots/2.2.png)

Объект лежит в etcd. API server — единственный компонент, который пишет в etcd; `kubectl apply` доходит до него, и желаемое состояние ConfigMap сохраняется там же, где Deployment и Service из блока 1.

## Задание 3. ConfigMap через env

В `configmap.yaml` точность снова строка `"4"`. В `deployment-v2.yaml` блок `envFrom` раскомментирован, `configMapRef.name: calc-config`. Rollout прошёл, у подов образ `calc-app:v2`: шаблон сменил окружение, а не образ.

![Задание 3: ConfigMap подключён, образ остался calc-app:v2](Screenshots/3.1.png)

`/config` показывает `calc-prod` и precision `4`. Деление `10/3` округляется до четырёх знаков: `3.3333`.

![Задание 3: /config из ConfigMap и деление с точностью 4](Screenshots/3.2.png)

```json
{"app_name":"calc-prod","calc_precision":4,"db_user":"<не задан>","db_password":"<не задан>"}
```

```text
curl "http://localhost:5000/calc?op=div&a=10&b=3"
{"app":"calc-prod","result":3.3333}
```

## Задание 4. Ловушка с restart

`CALC_PRECISION` в ConfigMap изменён на `"1"` и применён. Поды `calc-app-6d56967bdc-*` не пересоздавались: на снимке им уже 4 минуты, это поколение из задания 3.

![Задание 4: ConfigMap применён, поды те же](Screenshots/4.1.png)

`/config` остался прежним, precision `4`:

![Задание 4: /config ещё со старой точностью](Screenshots/4.2.png)

```json
{"app_name":"calc-prod","calc_precision":4,...}
```

Процесс читает окружение при старте. У этого приложения чтение стоит на уровне модуля (`APP_NAME = os.getenv(...)`), ещё до первого запроса. kubelet подставляет env, когда создаёт контейнер, и в живой процесс новые значения не записывает. ConfigMap в кластере уже `"1"`, а процесс держит копию, снятую при старте.

`kubectl rollout restart` создал новые поды `calc-app-7cd95598b5-*`. Старые `6d56967bdc` ушли в `Terminating` только после того, как новые стали `Running`.

![Задание 4: rollout restart сменил поколение подов](Screenshots/4.3.png)

После этого precision стал `1`:

![Задание 4: /config после пересоздания подов](Screenshots/4.4.png)

```json
{"app_name":"calc-prod","calc_precision":1,...}
```

`rollout restart` не «перезагружает конфиг». Он меняет шаблон пода (аннотация с временем рестарта), и Deployment делает обычный rolling update: поднимает новое поколение и гасит старое. При `replicas > 1` и живом readiness это не полный простой: часть реплик всё время отвечает.

Для критичного сервиса env-конфиг меняют тем же rolling update. Если простой недопустим даже на время старта процесса, конфигурацию монтируют файлом, а приложение перечитывает файл по сигналу или по mtime. Сторонний вариант — контроллер вроде Reloader, который сам делает rollout при смене ConfigMap. Сам Kubernetes env у живого контейнера не обновляет.

## Задание 5. ConfigMap как файл

`templates/configmap-file.yaml`: ConfigMap `calc-file-config`, ключ `app.conf`. В `deployment-volume.yaml` том смонтирован в `/etc/calc`. Сразу после выката `cat` показывает `mode = production`.

![Задание 5: файл ConfigMap в поде, mode = production](Screenshots/5.1.png)

После замены на `mode = debug` и `kubectl apply` под не пересоздавался: `calc-app-56b4cd47c8-5w9qd` к этому моменту работал уже 3 минуты 52 секунды. Первый `cat` ещё видел `production`, следующий, без `rollout restart`, уже `mode = debug`.

![Задание 5: тот же под, файл обновился на mode = debug](Screenshots/5.2.png)

```text
# Конфигурация калькулятора
app_name = calc-file
precision = 4
mode = debug
```

kubelet периодически обновляет projected-том. Симлинк `..data` переключается на новый набор файлов, путь `/etc/calc/app.conf` начинает указывать на новый текст. Рестарт пода для этого не нужен. Приложение само файл не перечитывает: `/config` смотрит только на env, снятые при старте. Горячее обновление видно тем, кто читает файл заново (`cat` это и делает).

| | env (`envFrom`) | файл (volume) |
|---|---|---|
| Обновление без restart пода | нет, процесс хранит копию со старта | да, kubelet обновляет файлы тома примерно раз в минуту |
| Нужно ли приложению перечитать | да, фактически это новый процесс | да, само появление файла поведение не меняет |
| Целый конфиг-файл | неудобно: каждая строка — отдельная переменная | естественно: ключ ConfigMap и есть имя файла |

## Задание 6. Secret и base64

Secret `db-credentials` создан из литералов `username=calc_user` и `password=s3cret-pass`. В объекте пароль лежит как `password: czNjcmV0LXBhc3M=`, логин как `username: Y2FsY191c2Vy`. Открытого текста в YAML нет.

![Задание 6: Secret в кластере хранит base64](Screenshots/6.1.png)

Декодирование одной командой возвращает исходный пароль:

![Задание 6: base64 декодируется в s3cret-pass](Screenshots/6.2.png)

```text
kubectl get secret db-credentials -n demo -o jsonpath='{.data.password}' | base64 -d
s3cret-pass
```

base64 — это кодировка, не шифрование. Любой, кто может сделать `kubectl get secret`, получает пароль одной командой.

Secret лучше ConfigMap назначением и доступом. Это отдельный тип: RBAC можно выдать на `secrets`, не выдавая его на `configmaps`; в etcd для Secret включают шифрование at rest; в манифестах и аудите секрет не смешивается с обычными настройками. Secret не лучше ConfigMap как тайник: без шифрования etcd и без ограничения прав значение читается так же легко. Внутри пода оно и вовсе оказывается открытым текстом.

## Задание 7. Secret в поде

`templates/deployment-secret.yaml`: `DB_USER` из ключа `username`, `DB_PASSWORD` из ключа `password` секрета `db-credentials`. Rollout прошёл, port-forward поднят.

![Задание 7: Deployment только с Secret](Screenshots/7.1.png)

`/config` показывает умолчания приложения и уже подставленные поля базы. `env` внутри пода печатает пароль открытым текстом:

![Задание 7: /config и env с паролем в открытом виде](Screenshots/7.2.png)

```json
{"app_name":"calc-app","calc_precision":2,"db_user":"calc_user","db_password":"s3cret-pass"}
```

```text
DB_PASSWORD=s3cret-pass
DB_USER=calc_user
```

`APP_NAME` снова `calc-app`, точность снова 2. В `deployment-secret.yaml` нет `envFrom` на `calc-config`. Новый шаблон пода заменил предыдущий целиком, переменные из ConfigMap в контейнер не попали, и сработали умолчания из `app.py`.

Оба источника сразу — в `templates/deployment-both.yaml`: `envFrom` для ConfigMap и `env` для отдельных ключей Secret. Одноимённый ключ из `env` перекрыл бы `envFrom`, здесь имена разные.

![Задание 7: Deployment с ConfigMap и Secret](Screenshots/7.3.png)

После применения имя снова `calc-prod`, точность `1`, пароль на месте:

![Задание 7: /config из ConfigMap и Secret вместе](Screenshots/7.4.png)

```json
{"app_name":"calc-prod","calc_precision":1,"db_user":"calc_user","db_password":"s3cret-pass"}
```

Точность 1 — это значение, оставшееся в ConfigMap после задания 4.

## Задание 8. Гигиена

`kubectl get secret db-credentials -o yaml > my-secret.yaml` создал файл, и `git status` показывает его как новый: `?? my-secret.yaml`. Коммитить его нельзя: base64 обратим, в файле лежит тот же `czNjcmV0LXBhc3M=`, из которого пароль достаётся без ключа и без доступа к кластеру. Репозиторий после этого хранит секрет навсегда, включая форки и историю.

![Задание 8: выгруженный Secret виден git как новый файл](Screenshots/8.1.png)

Декларативный `templates/secret.yaml` — Secret `api-token`. `echo -n "newpassword" | base64` дал `bmV3cGFzc3dvcmQ=`. После apply декодирование вернуло `newpassword`. Файл `my-secret.yaml` удалён.

![Задание 8: свой base64 совпал со значением в Secret](Screenshots/8.2.png)

Даже декларативный Secret с учебным паролем не место для настоящего: в git кладут ссылку на внешнее хранилище (Sealed Secrets, External Secrets, Vault), а не само значение.

## Задание 9. Service ClusterIP

`templates/service-clusterip.yaml`: имя `calc-service`, тип `ClusterIP`, selector `app: calc-app`, порт сервиса 80, `targetPort: 5000`.

```text
NAME           TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
calc-service   ClusterIP   10.101.167.170   <none>        80/TCP    3h40m
```

С хоста `curl --max-time 5 http://localhost/calc` завершился отказом соединения: «В соединении отказано» и на `::1:80`, и на `127.0.0.1:80`. ClusterIP `10.101.167.170` существует только в сети кластера. kube-proxy на ноде принимает пакеты к этому адресу и не публикует его на loopback хоста.

![Задание 9: ClusterIP с хоста недоступен](Screenshots/9.1.png)

Из пода внутри `demo` тот же адрес отвечает. `kubectl logs` показал тело ответа:

![Задание 9: из пода calc-service отвечает 42](Screenshots/9.2.png)

```text
curl -s "http://calc-service/calc?op=mul&a=6&b=7"
{"app":"calc-prod","result":42.0}
```

Имя `calc-service` резолвится CoreDNS в ClusterIP. Клиент не знает IP подов.

## Задание 10. Selector и endpoints

До поломки в `Endpoints` был адрес `10.244.0.12:5000`. После patch на `app=net-takogo` секция пустая.

![Задание 10: endpoints до поломки и после неверной метки](Screenshots/10.1.png)

Поды при этом живы и в `Running`: у них label `app=calc-app`, а сервис ищет `app=net-takogo`. Связка Service и Pod — это selector и labels, не имя Deployment и не список IP в манифесте. Контроллер EndpointSlice не нашёл совпадений, kube-proxy некуда отправлять трафик. `curl http://calc-service/health` из пода получил `Connection refused` к ClusterIP `10.101.167.170:80`.

![Задание 10: пустой сервис не принимает соединение](Screenshots/10.2.png)

Обратный patch `{"app":"calc-app"}` вернул тот же `Endpoints: 10.244.0.12:5000`.

![Задание 10: selector снова совпадает с подами](Screenshots/10.3.png)

## Задание 11. NodePort

```text
NAME           TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
calc-service   NodePort   10.101.167.170   <none>        80:32524/TCP   3h48m
```

`minikube service` напечатал `http://192.168.49.2:32524`.

![Задание 11: NodePort 80:32524](Screenshots/11.1.png)

```text
curl -s --max-time 8 "http://192.168.49.2:32524/calc?op=mul&a=6&b=7"
{"app":"calc-prod","result":42.0}
```

![Задание 11: ответ калькулятора через порт ноды](Screenshots/11.2.png)

Порт узла выбран из диапазона 30000–32767 и открыт на ноде. Для двухсот приложений это двести таких портов на каждой ноде, их легко перепутать, диапазон конечный, и каждое приложение торчит наружу своим портом. Один Ingress-контроллер заменяет эту россыпь: снаружи один адрес, а имя хоста и путь выбирают сервис внутри.

## Задание 12. Типы Service

Перед Ingress сервис возвращён в ClusterIP. Service `calc-app` блока 1 по-прежнему NodePort `5000:30080` и в этой таблице не участвует.

| | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| Где доступен | только из сети кластера | IP любой ноды и порт 30000–32767, плюс ClusterIP | внешний IP балансировщика, плюс NodePort и ClusterIP |
| Как ходить | DNS `calc-service.demo` из пода | `minikube service --url`, здесь `192.168.49.2:32524` | внешний IP из `kubectl get svc` |
| Сценарий | сервис для других подов | стенд, отладка, свой балансировщик поверх нод | публикация в облаке |

- PostgreSQL для внутреннего приложения — ClusterIP. Базе не нужен адрес снаружи, к ней ходят только поды.
- Публичный сайт в облаке — LoadBalancer, обычно перед Ingress. Облако даёт внешний IP, а правила хостов живут в Ingress.
- Демонстрация заказчику в аудитории — NodePort (или Ingress поверх уже включённого контроллера). Внешнего балансировщика у minikube нет, порт ноды открывается сразу.

## Задание 13. Ingress-контроллер

```text
NAME                                 TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
ingress-nginx-controller             NodePort    10.101.0.34      <none>        80:30969/TCP,443:32512/TCP   94s
ingress-nginx-controller-admission   ClusterIP   10.100.177.242   <none>        443/TCP                      94s
```

У контроллера тип NodePort: `80:30969` и `443:32512`. Под контроллера в `Running`. Снаружи трафик принимает он один: порт 80 ноды `192.168.49.2` уходит на этот Service. Остальным приложениям свой NodePort не нужен, им достаточно ClusterIP.

![Задание 13: контроллер NodePort и 404 без правила](Screenshots/13.1.png)

Запрос на `http://192.168.49.2/` без подходящего правила:

```text
HTTP/1.1 404 Not Found
```

Контроллер отвечает сам, когда ни одно правило не совпало с Host и путём. Все правила собраны в одном процессе: контроллер читает все объекты Ingress и собирает из них конфиг nginx. Поэтому снаружи одна точка входа, а маршрутов внутри может быть много.

## Задание 14. Правило calc.local

`templates/ingress.yaml`: имя `calc-ingress`, хост `calc.local`, сервис `calc-service`, порт 80. На шаге 14 применён вариант только с `calc.local`. Строку в `/etc/hosts` не добавлял: IP minikube с этой машины доступен напрямую, а `curl --resolve` подставляет тот же Host, что и запись в hosts, и не требует sudo.

```text
curl --resolve calc.local:80:192.168.49.2 http://calc.local/health
{"status":"ok"}

curl --resolve calc.local:80:192.168.49.2 "http://calc.local/calc?op=mul&a=6&b=7"
{"app":"calc-prod","result":42.0}
```

`kubectl get ingress` показывает класс `nginx`, хосты `calc.local,web.local` и адрес `192.168.49.2`. Проверка этого шага — `calc.local`: `/health` ответил `{"status":"ok"}`, умножение дало `{"result":42.0}`.

![Задание 14: calc.local через Ingress](Screenshots/14.1.png)

Цепочка запроса:

1. curl с `Host: calc.local` на `192.168.49.2:80`.
2. NodePort контроллера `ingress-nginx-controller` (`80:30969`).
3. nginx выбирает правило Ingress по имени хоста.
4. Service `calc-service`, ClusterIP `10.101.167.170:80`.
5. Endpoints и под `calc-app` на порту 5000, Flask отвечает `{"result":42.0}`.

## Задание 15. Два приложения

`templates/nginx.yaml`: Deployment `web`, 1 реплика, образ `nginx`, порт 80, и Service `web-service` типа ClusterIP. ClusterIP, потому что снаружи уже есть контроллер; свой NodePort nginx не нужен.

В `ingress.yaml` второе правило: `web.local` → `web-service:80`. Один объект Ingress может держать оба хоста, отдельные объекты тоже можно. Здесь хватило одного: контроллер всё равно склеивает правила в один nginx.

Один Ingress обслуживает оба имени. `web.local` отдал страницу nginx, `calc.local/health` остался `{"status":"ok"}`.

![Задание 15: web.local и calc.local через один Ingress](Screenshots/15.1.png)

```text
curl --resolve web.local:80:192.168.49.2 http://web.local/
<title>Welcome to nginx!</title>
<h1>Welcome to nginx!</h1>

curl --resolve calc.local:80:192.168.49.2 http://calc.local/health
{"status":"ok"}
```

## Задание 16. Инцидент

Применены `templates/broken/01-ingress.yaml`, `02-service.yaml`, `03-deployment.yaml`. `curl` на `calc.local/health` получил `503 Service Temporarily Unavailable` от nginx.

![Задание 16: calc.local отвечает 503](Screenshots/16.1.png)

Три поломки нашлись следующими командами. Правило Ingress указывает на `calc-svc`, а `kubectl get svc calc-svc` отвечает `NotFound`. У `calc-service` selector `app=calc-ap` и пустые Endpoints, хотя старый под `calc-app-bbfcf8bc-dphgk` ещё `Running` с меткой `app=calc-app`. Новый под `calc-app-cf494b4f5-cqh8c` в `ErrImageNeverPull`: образ `calc-app:v3` и `imagePullPolicy: Never`.

![Задание 16: три поломки — чужой сервис, пустые Endpoints, ErrImageNeverPull](Screenshots/16.2.png)

| Поломка | Как нашли | Как починили |
|---|---|---|
| Ingress шлёт на сервис `calc-svc`, такого объекта нет | jsonpath правила печатает `calc-svc`, `kubectl get svc calc-svc` → `NotFound` | снова применён `templates/ingress.yaml`: backend `calc-service`, для `web.local` сохранён `web-service` |
| selector сервиса `app=calc-ap`, endpoints пустые | `kubectl describe svc calc-service`: `Selector: app=calc-ap`, секция `Endpoints` пустая | `templates/service-clusterip.yaml`, selector `app: calc-app` |
| образ `calc-app:v3` и `imagePullPolicy: Never` | под `calc-app-cf494b4f5-cqh8c` в `ErrImageNeverPull`. Образа v3 в minikube нет, политика запрещает скачивание | `templates/deployment-both.yaml`: образ `calc-app:v2`, ConfigMap и Secret на месте |

503, а не 404: правило для `calc.local` нашлось, но живого backend за ним не было. 404 был в задании 13, когда не совпал ни один host. Сразу после `kubectl apply` nginx ещё отдавал 503: Endpoints не успели обновиться. Повторная проверка уже отвечает: `/health` даёт `ok`, `/config` снова показывает `calc-prod`, точность `1` и пользователя `calc_user`.

![Задание 16: calc.local после починки](Screenshots/16.3.png)

## Задание 17. Разбор

1. **Почему конфигурацию нельзя зашивать в образ.** Образ должен быть одним и тем же на стенде и в проде. Имя, точность и пароль из задания 1 были вторым аргументом `os.getenv` в `app.py`. Чтобы сменить их, пришлось бы пересобрать образ. ConfigMap и Secret меняют поведение без нового тега: в задании 3 образ остался `calc-app:v2`, а `/config` стал `calc-prod` и precision 4.

2. **ConfigMap и Secret.** Оба хранят пары ключ-значение и подключаются как env или файл. ConfigMap — для обычных настроек (`APP_NAME`, файл `app.conf`). Secret — для того, что не должно лежать рядом с ними: пароль, токен. Технически Secret в API хранится в base64 в поле `data`, ConfigMap — обычными строками в `data`. Назначение разное, шифрование само по себе не появляется.

3. **base64 — не защита.** `czNjcmV0LXBhc3M=` декодируется в `s3cret-pass` без ключа. Защищают RBAC (кто может `get secrets`), шифрование Secret в etcd и то, что значение не коммитят. В поде `env | grep DB_` показал пароль открытым текстом: доступ `exec` в под равен доступу к секрету.

4. **Почему env требует restart, а файл нет.** env попадает в окружение процесса при создании контейнера. Смена ConfigMap объект обновляет, процесс — нет: precision остался 4, пока `rollout restart` не создал новые поды. Файл тома kubelet подменяет на месте, тот же под через минуту показал `mode = debug`. Приложение обязано прочитать файл заново; этот калькулятор `app.conf` не читает.

5. **Что связывает Service и Pod.** Selector сервиса и labels пода. Пустой сервис диагностируется так: `kubectl get endpoints` / `describe svc` (пусто), затем `kubectl get pods --show-labels` и сравнение с selector. В задании 10 метка `net-takogo` не совпала с `calc-app`, поды были `Running`, а curl получил connection refused.

6. **Тип Service.** База — ClusterIP, она не должна быть достижима с ноды по высокому порту. Публичный сайт — LoadBalancer в облаке или Ingress за ним. NodePort годится для временного стенда, как `80:30308` в задании 11, и плохо масштабируется на много приложений.

7. **Путь через Ingress.** curl → `192.168.49.2:80` → Service контроллера NodePort → pod nginx → объект Ingress (`calc.local` → `calc-service:80`) → ClusterIP → Endpoints готового пода → контейнер на порту 5000.

### Финальный челлендж

Namespace `final`, манифесты в `k8s-block2-students/final/`: Deployment `calc-app:v2`, ConfigMap с `APP_NAME=calc-final`, Service ClusterIP, Ingress на `final.local`.

```text
curl --resolve final.local:80:192.168.49.2 http://final.local/config
{"app_name":"calc-final","calc_precision":2,"db_user":"<не задан>","db_password":"<не задан>"}
```

![Задание 17: final.local читает APP_NAME из своего ConfigMap](Screenshots/17.1.png)

Образ тот же `calc-app:v2`. Имя `calc-final` пришло из ConfigMap namespace `final`, не из `demo`. Поля базы не заданы: в этот Deployment Secret не подключался.

## Итог

Калькулятор v2 в `demo` отвечает на `http://calc.local` через Ingress, nginx — на `http://web.local`. Конфигурация `calc-prod` и учётные данные базы приходят из ConfigMap и Secret, образ для этого не пересобирался. Service `calc-app` блока 1 остался NodePort `5000:30080`. Рядом работает проверка в namespace `final`.
