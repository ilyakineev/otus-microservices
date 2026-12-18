# ДЗ-3. Kubernetes

Тот же catalog, что в ДЗ-2. Порт 8000, `GET /health/` отдаёт `{"status":"OK"}`.

Образ: https://hub.docker.com/r/kineevdoker/blt-catalog  
тег `0.2.0`, public, собирал `--platform linux/amd64` (у меня Mac arm64).

## Манифесты

Лежат в `k8s/`. Deployment + Service + Ingress, реплик 2, пробы на `/health/`.

```bash
kubectl apply -f k8s/
```

Хост в Ingress: `arch.homework`, класс `nginx`.

Со звёздочкой: `curl http://arch.homework/otusapp/kineev/health` должен попадать в тот же `/health`. Rewrite повесил на второй Ingress — если аннотацию повесить на первый, ломается обычный `/health`.

## Ingress контроллер

Как в задании, не addon minikube. Values — `nginx-ingress.yaml`.

```bash
kubectl create namespace m && helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx/ && helm repo update && helm install nginx ingress-nginx/ingress-nginx --namespace m -f nginx-ingress.yaml
```

hosts:

```bash
echo "$(minikube ip) arch.homework" | sudo tee -a /etc/hosts
```

У меня docker-драйвер, с Mac `minikube ip` не открывается, поэтому в hosts `127.0.0.1` и port-forward на 80:

```bash
sudo kubectl -n m port-forward svc/nginx-ingress-nginx-controller 80:80
```

## Проверка

```bash
curl http://arch.homework/health
curl http://arch.homework/otusapp/kineev/health
newman run postman/catalog.postman_collection.json
```

Оба curl должны вернуть `{"status":"OK"}`.

## Удаление

```bash
kubectl delete -f k8s/
helm uninstall nginx -n m
kubectl delete namespace m
```
