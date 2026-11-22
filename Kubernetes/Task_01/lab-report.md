# Отчёт по лабораторной работе № 1
## «Развёртывание приложения в Kubernetes»

**Студент:** Давыдов Александр Владимирович
**Группа:** МИНДА251
**Дата:** 22 ноября 2026

Кластер: minikube v1.39.0, Kubernetes v1.37.0, драйвер docker, container runtime `containerd://2.3.4`.
Приложение: Flask-калькулятор `calc-app:v1`, порт 5000, маршруты `/health` и `/calc`.

---

## Задание 1. Кластер

Запуск кластера и первая проверка ноды:

![minikube start и kubectl get nodes](<screenshots/Снимок экрана от 2026-11-14 12-39-19.png>)

Вывод `kubectl get nodes -o wide` и Conditions ноды:

![get nodes -o wide и describe node](<screenshots/Снимок экрана от 2026-11-14 12-42-31.png>)

```text
NAME       STATUS   ROLES           AGE    VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION              CONTAINER-RUNTIME
minikube   Ready    control-plane   3m9s   v1.37.0   192.168.49.2   <none>        Debian GNU/Linux 12 (bookworm)   6.14.0-37-generic (amd64)   containerd://2.3.4
```

В кластере одна нода `minikube`. `minikube start --driver=docker` поднимает одноузловой кластер: control plane и рабочие поды живут на одной ноде, роль `control-plane`, taint на неё не повешен, поэтому обычные поды туда ставятся.

Capacity ноды: 18 CPU, 31839792 Ki памяти, до 110 подов. Conditions: `MemoryPressure=False`, `DiskPressure=False`, `PIDPressure=False`, `Ready=True`.

Системные поды `kube-system` на момент запуска были в `Running`: `coredns`, `etcd-minikube`, `kube-apiserver-minikube`, `kube-controller-manager-minikube`, `kube-scheduler-minikube`, `kube-proxy`, `kindnet`, `storage-provisioner`. Четыре компонента control plane — apiserver, etcd, scheduler, controller-manager — видны как поды на этой же ноде.

![namespaces и системные поды](<screenshots/Снимок экрана от 2026-11-14 12-43-30.png>)

## Задание 2. Pod

Образ собран и загружен в minikube:

```bash
docker build -t calc-app:v1 app/
minikube image load calc-app:v1
```

Команда запуска:

```bash
kubectl run calc-pod --image=calc-app:v1 --image-pull-policy=Never --port=5000
```

`imagePullPolicy: Never` нужен потому, что образа нет в реестре, он есть только локально в minikube.

![сборка образа, запуск calc-pod и его IP](<screenshots/Снимок экрана от 2026-11-14 12-49-27.png>)

```text
NAME       READY   STATUS    RESTARTS   AGE   IP           NODE
calc-pod   1/1     Running   0          27s   10.244.0.5   minikube
```

В Events: `Scheduled` → `Pulled` (`image already present`) → `Created` → `Started`. Лог Flask: `Running on http://0.0.0.0:5000`. В контейнере лежат `app.py`, `calculator.py`, `requirements.txt`.

![логи Flask и файлы внутри контейнера](<screenshots/Снимок экрана от 2026-11-14 12-51-18.png>)

Ответ на `/calc?op=mul&a=6&b=7` через `kubectl port-forward calc-pod 5000:5000`:

```text
{"result":42.0}
```

`/health` вернул `{"status":"ok"}`.

![port-forward: result 42.0 и health ok](<screenshots/Снимок экрана от 2026-11-14 13-04-28.png>)

Корень `/` у приложения не описан, поэтому браузер на адресе сервиса показывает Flask 404 «The requested URL was not found on the server». Это ответ приложения, а не ошибка Service.

После `kubectl delete pod calc-pod` под ушёл в `Terminating` и из списка исчез. Новый не появился: это был отдельный объект Pod, у него нет ReplicaSet и Deployment. Желаемое состояние «этот под должен существовать» никто не хранит.

![голый под после delete остаётся в Terminating](<screenshots/Снимок экрана от 2026-11-14 13-21-56.png>)

## Задание 3. Deployment

Создан namespace `demo`, применён `templates/deployment.yaml` (`replicas: 3`, label `app: calc-app`, образ `calc-app:v1`, `imagePullPolicy: Never`). `kubectl rollout status` закончился строкой `deployment "calc-app" successfully rolled out`.

![namespace demo](<screenshots/Снимок экрана от 2026-11-14 13-24-24.png>)

![Deployment 3/3, ReplicaSet и три пода](<screenshots/Снимок экрана от 2026-11-14 13-30-14.png>)

Первый успешный вывод `kubectl get all -n demo`:

```text
NAME                            READY   STATUS    RESTARTS   AGE
pod/calc-app-6f4d77fd67-2r2xc   1/1     Running   0          75s
pod/calc-app-6f4d77fd67-kxtww   1/1     Running   0          75s
pod/calc-app-6f4d77fd67-ns469   1/1     Running   0          75s

NAME                       READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/calc-app   3/3     3            3           75s

NAME                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/calc-app-6f4d77fd67   3         3         3       75s
```


Имя пода `calc-app-6f4d77fd67-2r2xc` складывается из трёх частей:

- `calc-app` — имя Deployment;
- `6f4d77fd67` — хеш шаблона пода, он же суффикс ReplicaSet (`pod-template-hash`);
- `2r2xc` — случайный суффикс конкретного пода.

Цепочка владения: Deployment держит ReplicaSet, ReplicaSet держит поды с этим хешем.

Обновление и откат:

```bash
docker tag calc-app:v1 calc-app:v2
minikube image load calc-app:v2
kubectl set image deployment/calc-app calc-app=calc-app:v2 -n demo
kubectl rollout undo deployment/calc-app -n demo
```

`kubectl rollout history` после `set image`:

```text
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

Откат прошёл успешно:

![rollout undo](<screenshots/Снимок экрана от 2026-11-14 13-34-56.png>)

После `rollout undo` история стала `2` и `3`: откат записывается новой ревизией, а не стиранием второй. `CHANGE-CAUSE` пустой, потому что при изменении не передавался комментарий. Ревизия 1 — образ `calc-app:v1`, ревизия 2 — `calc-app:v2`, ревизия 3 — возврат к `v1`. Оба `rollout status` завершились `successfully rolled out`.

ReplicaSet нужен как слой одной версии шаблона. Deployment при смене образа создаёт новый ReplicaSet и переносит реплики со старого на новый. Старый ReplicaSet остаётся с `DESIRED 0`, и по нему делается откат. Сам Deployment хранит стратегию обновления и список ревизий, а число живых подов конкретной ревизии держит ReplicaSet.

После задания 6 Deployment был удалён и создан заново из файла. Текущая история поэтому снова из одной ревизии, а поды получили новые суффиксы: `calc-app-6f4d77fd67-9r6b6`, `-m9gc9`, `-vxmfw`. Хеш ReplicaSet тот же: шаблон в файле не менялся.

## Задание 4. Service

Применён `templates/service.yaml`: тип `NodePort`, `selector: app: calc-app`, `port: 5000`, `targetPort: 5000`, `nodePort: 30080`.

```text
NAME       TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
calc-app   NodePort   10.108.156.210   <none>        5000:30080/TCP   13s
```

`kubectl describe service calc-app -n demo` при трёх репликах:

```text
Selector:    app=calc-app
IP:          10.108.156.210
Port:        5000/TCP
TargetPort:  5000/TCP
NodePort:    30080/TCP
Endpoints:   10.244.0.12:5000,10.244.0.13:5000,10.244.0.14:5000
```

Три адреса совпали с IP подов из `kubectl get pods -n demo -o wide`. Selector попал в label подов.

![Service NodePort и Endpoints трёх подов](<screenshots/Снимок экрана от 2026-11-14 13-45-36.png>)

Из пода внутри кластера:

```bash
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never -- sh
curl "http://calc-app.demo:5000/calc?op=add&a=2&b=3"
```

Ответ: `{"result":5.0}`.

![curl по DNS-имени calc-app.demo](<screenshots/Снимок экрана от 2026-11-14 13-46-49.png>)

Имя `calc-app.demo` работает, потому что у Service есть стабильный ClusterIP и DNS-запись. CoreDNS отвечает на `<сервис>.<namespace>` (полная форма `calc-app.demo.svc.cluster.local`) адресом `10.108.156.210`. kube-proxy на ноде рассылает соединения с этого адреса по текущим Endpoints. Клиент не знает IP подов и не меняет URL, когда поды пересоздаются.

Снаружи `minikube service calc-app -n demo` открыл `http://192.168.49.2:30080`. Запрос на `/` дошёл до Flask и получил 404: такого маршрута нет. Рабочий URL `/health` отвечает `{"status":"ok"}`.

![minikube service открывает NodePort](<screenshots/Снимок экрана от 2026-11-14 13-47-32.png>)

![браузер: /health отвечает ok](<screenshots/Снимок экрана от 2026-11-14 15-37-09.png>)

По логам с `--prefix=true` соседние запросы попали на разные поды (`dm8bf`, `f5jtx`, `g7gwb`), то есть Service балансирует между Endpoints.

На момент отчёта, после пересоздания подов, Endpoints уже другие: `10.244.0.105:5000`, `10.244.0.106:5000`, `10.244.0.107:5000`. ClusterIP `10.108.156.210` остался прежним.

## Задание 5. Scaling

Исходные три реплики в `Running`:

![kubectl get pods: три пода Running](<screenshots/Снимок экрана от 2026-11-14 16-32-48.png>)

`kubectl scale deployment calc-app --replicas=5 -n demo` меняет только живой объект. В Service ничего править не нужно: selector по-прежнему `app: calc-app`, новые поды получают эту метку из шаблона Deployment, контроллер EndpointSlice сам дописывает их IP. Точный `describe` сразу после пяти реплик в журнале терминала не сохранился. Тот же механизм виден на сохранённых состояниях: при 3 репликах в Endpoints было 3 адреса, после пересоздания подов ClusterIP не изменился, а список IP обновился сам.

Разница способов:

- `kubectl scale` сразу меняет `replicas` у Deployment в кластере. Файл `templates/deployment.yaml` остаётся с `replicas: 3`.
- Правка YAML и `kubectl apply` записывают желаемое состояние в файл и приводят к нему кластер. Файл можно хранить в git и повторить.

Для production выбран декларативный `apply`. Следующий apply воспроизводит файл. Ручной `scale` в файле не виден, и следующий apply вернёт число реплик из манифеста.

Эксперимент с нехваткой ресурсов. У контейнера в шаблоне `resources` пустой, поэтому запрос CPU равен нулю. `kubectl scale --replicas=50` поставил все 50 подов в `Running`: на ноде 18 CPU, и планировщику нечего вычитать. `grep Pending` был пуст.

После `kubectl set resources deployment/calc-app -n demo --requests=cpu=500m` часть новых подов осталась в `Pending`. На снимке видны три пода `Pending` сразу после обновления запроса:

![Pending после запроса cpu=500m](<screenshots/Снимок экрана от 2026-11-14 16-54-47.png>)

Дальше наблюдение: 38 `Running`, 16 `Pending`. У пода `calc-app-7cd46856b4-595nf`:

```text
Warning  FailedScheduling  default-scheduler  0/1 nodes are available: 1 Insufficient cpu. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.
```

Такой под не получает ноду и IP, контейнер не стартует, в Endpoints он не попадает. Он ждёт свободный CPU. Это не перезапуск и не CrashLoopBackOff.

Первая попытка `describe` упала с `NotFound`: в команду попало примерное имя `calc-app-7c9f8b6d5-abcde`, а не имя из `kubectl get pods`. У реального пода `grep -A2 Events` показал только шапку таблицы; строка `Insufficient cpu` идёт ниже, её видно с `-A5`.

## Задание 6. Self-healing

Наблюдение во втором терминале: `kubectl get pods -n demo -w`.

![watch: пересоздание пода, CrashLoopBackOff и Terminating после удаления Deployment](<screenshots/Снимок экрана от 2026-11-14 17-30-00.png>)

Удаление пода `calc-app-859ff7dbcc-xv99w`:

- старый под перешёл в `Terminating`, затем на короткое время показал `Error` — это остановка контейнера при удалении;
- ReplicaSet `calc-app-859ff7dbcc` создал `calc-app-859ff7dbcc-5ml2n`: `Pending` → `ContainerCreating` → `Running`;
- в событиях есть `Killing` для старого пода и `SuccessfulCreate` / `Created` для нового.

Имя и IP у замены другие, число реплик снова 3. На снимке `-w` видно и рост `RESTARTS` у `crash-demo`: `1`, затем `2`, статус `CrashLoopBackOff`.

Падающий под:

```bash
kubectl run crash-demo --image=python:3.12-slim --restart=Always -n demo -- \
  python3 -c "import time; time.sleep(3); exit(1)"
```

Процесс завершался с кодом 1 каждые 3 секунды. Имя пода не менялось. Колонка `RESTARTS` выросла с 0 до 2, статус чередовался `Running` → `Error` → `CrashLoopBackOff`. Событие: `BackOff` — `Back-off restarting failed container crash-demo`. `CrashLoopBackOff` — увеличивающаяся пауза между перезапусками упавшего контейнера, кластер при этом исправен. Под затем удалён вручную и не вернулся: это был одиночный Pod.

Удаление Deployment:

```bash
kubectl delete deployment calc-app -n demo
```

![события Killing и BackOff, поды Terminating, повторный apply](<screenshots/Снимок экрана от 2026-11-14 17-04-08.png>)

Поды `5ml2n`, `nw6d9`, `p7tp6` ушли в `Terminating` и не восстановились. Вместе с Deployment исчез ReplicaSet, который держал желаемое число 3. Желаемое состояние стало «этого Deployment нет», и контроллеру нечего приводить обратно. Три новых пода `calc-app-6f4d77fd67-...` появились только после повторного `kubectl apply -f templates/deployment.yaml`; `rollout status` снова дошёл до `successfully rolled out`.

Одной фразой: под восстанавливает ReplicaSet, контейнер перезапускает kubelet по `restartPolicy`.

## Задание 7. Разбор

### Цепочка от YAML до ответа

1. `templates/deployment.yaml` описывает желаемое состояние: 3 пода с образом `calc-app:v1` и меткой `app: calc-app`.
2. `kubectl apply` отправляет манифест в API server.
3. API server проверяет объект и записывает его в etcd. Это и есть desired state.
4. Контроллер Deployment создаёт ReplicaSet, контроллер ReplicaSet создаёт недостающие поды.
5. Scheduler выбирает ноду, где запрос ресурсов помещается. Здесь это единственная нода `minikube`.
6. kubelet на ноде забирает PodSpec и просит containerd создать контейнер.
7. Контейнер слушает `0.0.0.0:5000`, под становится `Running` и `Ready` (`1/1`).
8. Service `calc-app` не перечисляет IP. Его selector `app: calc-app` совпадает с меткой подов.
9. Контроллер EndpointSlice добавляет в Endpoints только Ready-поды и их `targetPort` 5000.
10. `curl` на ClusterIP или NodePort попадает в kube-proxy, тот выбирает один Endpoint. Flask отвечает `{"result":42.0}` на `/calc?op=mul&a=6&b=7`.

### Блиц-опрос

1. **Чем Pod отличается от контейнера?** Pod — объект Kubernetes и единица планирования: один IP, общие сеть, IPC и тома. Контейнер — процесс внутри пода, его запускает container runtime. В этой работе в поде один контейнер `calc-app`, но под и контейнер — разные уровни: ReplicaSet создаёт поды, kubelet перезапускает контейнеры.

2. **Зачем нужен ReplicaSet, если есть Deployment?** ReplicaSet удерживает число живых подов одного шаблона. Deployment при смене шаблона заводит новый ReplicaSet и уменьшает старый, а историю ревизий хранит у себя. Откат `rollout undo` — это возврат реплик предыдущему ReplicaSet. В лаборатории смена `v1` → `v2` и откат прошли как ревизии 1, 2 и 3.

3. **Почему нельзя обращаться к подам напрямую по IP?** IP выдаётся заново при каждом создании пода. У первого пода был `10.244.0.5`, у трёх реплик — `10.244.0.12–14`, после пересоздания — `10.244.0.105–107`. Service даёт постоянные ClusterIP `10.108.156.210` и DNS-имя `calc-app.demo`.

4. **Что такое desired state и кто его поддерживает?** Desired state — спецификация, записанная в etcd: сколько реплик, какой образ, какой selector. API server её хранит. Поддерживают контроллеры: Deployment и ReplicaSet — число подов, scheduler — назначение ноды, kubelet — запущенные контейнеры, контроллер EndpointSlice — список готовых адресов. Они сравнивают факт со спецификацией и устраняют разницу.

5. **Что изолирует namespace, а что — нет?** Namespace `demo` отделяет имена объектов, DNS (`calc-app.demo`) и область команд `kubectl -n`. Секреты и квоты тоже живут внутри namespace. Нода, сеть кластера и сам control plane общие: поды `demo` встали на ту же ноду `minikube`, что и `kube-system`, и без NetworkPolicy доступны из другого namespace. Это показал `curl` из пода `curl-test` в `default` на `calc-app.demo`.

6. **Под не стартует. Три команды диагностики.** `kubectl get pods -n demo -o wide` — фаза, READY и нода. `kubectl describe pod <имя> -n demo` — Events, например `FailedScheduling` / `Insufficient cpu` или `ImagePullBackOff`. `kubectl logs <имя> -n demo` — вывод процесса, если контейнер уже создавался. Дополнительно полезен `kubectl get events -n demo --sort-by=.lastTimestamp`.

### Чек-лист команд

Все 12 видов команд из списка выполнялись по ходу заданий 1–6, с открытыми инструкциями:

| # | Команда | Где выполнялась |
|---|---|---|
| 1 | `kubectl get nodes` | задание 1, нода `minikube` `Ready` |
| 2 | `kubectl run ... --image=calc-app:v1` | `calc-pod`, затем `crash-demo` |
| 3 | `kubectl apply -f templates/deployment.yaml` | задания 3 и 6 |
| 4 | `kubectl get pods -n demo -w` | задания 5 и 6 |
| 5 | `kubectl describe pod` | `calc-pod` и Pending-под с `Insufficient cpu` |
| 6 | `kubectl logs` | лог Flask и `logs -l app=calc-app --prefix=true` |
| 7 | `kubectl exec -it ... -- sh` | внутри `calc-pod`, `ls` |
| 8 | `kubectl port-forward` | `5000` и затем `5001`, ответ `{"result":42.0}` |
| 9 | `kubectl apply -f templates/service.yaml` | Service `calc-app` создан |
| 10 | `kubectl scale deployment ... --replicas=N` | в том числе `--replicas=50` |
| 11 | `kubectl delete pod` | `calc-pod`, под Deployment и `crash-demo` |
| 12 | `kubectl rollout status` / `history` | ревизии 1–3, повторный rollout после apply |

Отдельный прогон этих команд без подглядывания в инструкции не проводился, поэтому число в самооценке ниже оставлено пустым.

Уборка из шага 4 (`kubectl delete namespace demo`) на момент отчёта не выполнялась: namespace `demo`, Deployment `3/3` и Service `calc-app` ещё существуют.

### Дополнительно

1. **requests и limits.** Планировщик смотрит на `requests`, а не на фактическое потребление. Пустой `resources` дал поставить 50 подов. Запрос `cpu: 500m` оставил 16 подов в `Pending` с `Insufficient cpu`; в `kubectl describe node` колонка Requests показывает, сколько CPU уже обещано. `limits` в планирование не входят: они ограничивают контейнер на ноде (CPU throttling и OOM при превышении памяти) уже после старта. Запросы `100m` CPU и `64Mi` памяти на три реплики на этой ноде помещаются свободно: свободно около 17 CPU.

2. **livenessProbe.** `restartPolicy: Always` перезапускает контейнер, когда его процесс завершился, как у `crash-demo`. Проба `httpGet` на `/health:5000` проверяет живой процесс. Если Flask завис и порт не отвечает, kubelet убивает контейнер, и `restartPolicy` поднимает его снова. Без пробы зависший процесс остаётся в `Running`.

3. **Namespace `production`.** В `templates/deployment.yaml` и `templates/service.yaml` поле `metadata.namespace` меняется с `demo` на `production`. Нужны `kubectl create namespace production` и apply обоих файлов. Во всех командах `-n demo` заменяется на `-n production`. DNS-имя становится `calc-app.production`. Selector `app: calc-app` и порт 5000 не зависят от namespace. Объекты в `demo` сами туда не переедут.

## Вывод

Desired state — это записанное в etcd описание того, что должно работать: три пода `calc-app`, Service с selector `app: calc-app`, их связь через Endpoints. Kubernetes называют декларативной системой, потому что команда описывает этот результат в YAML, а контроллеры сами создают, пересоздают и убирают объекты, пока факт не совпадёт со спецификацией. Удаление Deployment меняет саму спецификацию, поэтому поды после него не возвращаются.

---

