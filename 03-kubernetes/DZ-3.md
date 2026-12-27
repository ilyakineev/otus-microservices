# ДЗ-3. Основы работы с Kubernetes

Взял сервис catalog из ДЗ-2 и развернул его в minikube. Сервис слушает порт 8000 и на `GET /health/` отвечает `{"status":"OK"}`.

Образ: [kineevdoker/blt-catalog:0.3.0](https://hub.docker.com/r/kineevdoker/blt-catalog). В ДЗ-2 он был только под amd64 и на моём Mac в minikube не запускался, поэтому новую версию собрал под две платформы (команда из папки с кодом сервиса):

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t kineevdoker/blt-catalog:0.3.0 --push .
```

## Как запустить

Нужны minikube, kubectl, helm и newman. Все команды выполняются из папки `03-kubernetes`.

Начинаю с пустого кластера. Если minikube уже был, `minikube delete` удалит его вместе со всем содержимым:

```bash
minikube delete
minikube start
```

Ingress-контроллер ставлю через Helm, встроенный в minikube не включаю:

```bash
kubectl create namespace m
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx/
helm repo update
helm install nginx ingress-nginx/ingress-nginx --namespace m -f nginx-ingress.yaml --wait
```

Потом сам сервис:

```bash
kubectl apply -f k8s/
kubectl rollout status deploy/catalog
kubectl get ingress
```

При первом запуске `rollout status` может долго стоять на `0 of 2`: образ скачивается с Docker Hub. Посмотреть, что происходит, можно в соседнем терминале через `kubectl describe pod -l app=catalog`.

В списке должны быть два Ingress: `catalog` и `catalog-otusapp`.

Осталось прописать хост. Здесь два варианта, нужен только один. Если `arch.homework` уже есть в `/etc/hosts`, старую строку надо убрать.

Linux:

```bash
echo "$(minikube ip) arch.homework" | sudo tee -a /etc/hosts
```

Mac с docker-драйвером (мой случай). Адрес minikube с хоста недоступен, поэтому хост ведёт на localhost:

```bash
echo "127.0.0.1 arch.homework" | sudo tee -a /etc/hosts
```

и в отдельном терминале, который нужно держать открытым, проброшен порт:

```bash
sudo kubectl -n m port-forward svc/nginx-ingress-nginx-controller 80:80
```

## Проверка

```bash
curl http://arch.homework/health
curl http://arch.homework/otusapp/kineev/health
```

В обоих случаях ответ `{"status":"OK"}`.

То же самое через newman (ставится командой `npm install -g newman`):

```bash
newman run postman/catalog.postman_collection.json
```

## Задание со звездой

Запросы с `/otusapp/kineev/*` уходят на catalog, префикс при этом отрезается. Для этого правила сделал отдельный Ingress: `rewrite-target` действует на все пути внутри одного Ingress, и обычный `/health` перестал бы работать.

## Удаление

```bash
kubectl delete -f k8s/
helm uninstall nginx -n m
kubectl delete namespace m
```
